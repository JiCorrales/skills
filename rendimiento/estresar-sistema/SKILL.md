---
name: "estresar-sistema"
description: "Prueba de carga con k6 para saber cuánto aguanta un sistema y dónde deja de cumplir. Usar al pedir estrés, carga, picos, capacidad o cuántos usuarios soporta una app o API."
---

# Estresar un sistema con k6

Es el segundo de tres pasos: **medir** (`otel-distributed-tracing`), **estresar** (este) y **diagnosticar** (`diagnosticar-rendimiento`). También sirve solo. Para hacer todo el recorrido: `optimizar-rendimiento`.

**Terminado** significa: hay una tabla por escalón con lo pedido, lo atendido, p95 y errores; se sabe en cuál escalón dejó de cumplir, o que no se llegó al límite; y quedaron guardados los `trace_id` para diagnosticar. Que k6 termine no cuenta.

## Reglas

1. **La persona elige la base de datos.** Antes de la primera carga, preguntar contra cuál base se puede correr y esperar la respuesta. Recomendar una base aislada: en una compartida, la carga frena a los demás, y una copia en el mismo servidor no aísla, porque comparte CPU, disco y memoria. Si aun así la persona elige una compartida, empezar con `max` 10, `maxVUs` 10 y `timeoutSeconds` 5, coordinar un turno con quien la usa y no subir sin otra aprobación. Con ese tope quizá no se encuentre el límite.
2. **Nunca producción** ni un servicio de terceros (login institucional, correo, pasarela de pago). Si el flujo pasa por uno, simularlo o sacarlo de la prueba.
3. **Solo lectura por defecto.** Escribir crea miles de filas, correos o registros de bitácora: pide aprobación aparte y un plan de limpieza. Iniciar sesión también suele escribir. **Un GET puede escribir** (auditoría, contadores, caché que se llena): comprobarlo en el código de cada ruta antes de incluirla.
4. Los candados del script (`DB_APPROVED`, `ALLOW_HOST`, `ALLOW_WRITES`) representan una aprobación de la persona. No llenarlos por cuenta propia ni quitarlos.
5. Usuarios y datos ficticios. Los tokens van en variables de entorno, nunca en el config, el log ni el reporte.
6. Empezar siempre por `smoke`. Si falla, no subir la carga.
7. Avisar antes de correr: contra qué, cuánto dura y cómo se detiene (Ctrl+C).

## Desde cero

k6 es el programa que simula a los usuarios. Es un solo ejecutable, sin servicios.

1. Si ya se usó `otel-distributed-tracing`, k6 quedó en su carpeta `otel-local/bin`. Buscarlo ahí primero.
2. Si no, mostrar qué se va a instalar, esperar el sí y elegir uno:

| Sistema | Instalación |
|---|---|
| Windows | `winget install k6 --source winget` |
| macOS | `brew install k6` |
| Fedora | `sudo dnf install https://dl.k6.io/rpm/repo.rpm` y `sudo dnf install k6` |
| Debian, Ubuntu | Repositorio `dl.k6.io/deb`, según https://grafana.com/docs/k6/latest/set-up/install-k6/ |
| Sin administrador | Archivo de https://github.com/grafana/k6/releases, comprobando su sha256 |

3. Comprobar con `k6 version`.
4. Sin Tempo, Prometheus ni Grafana la prueba corre igual y da la tabla. Faltarían las trazas para saber **por qué** se pone lento: ofrecer `otel-distributed-tracing`.

## Fase 0 - Preparar

Leer del repo las rutas, la autenticación y los límites de peticiones (rate limit). Preguntar, todo junto, solo lo que falte:

- Base autorizada y si alguien más la usa.
- Uso esperado: cuántas personas a la vez y en qué momento. Para un examen importa el pico de inicio.
- Qué es aceptable. Si no hay respuesta, usar p95 < 500 ms y menos de 1 % de errores, y decir que es un supuesto.

Pasar de personas a peticiones por segundo: `personas activas x peticiones por pantalla / segundos entre pantallas`. Ejemplo: 300 personas, 4 peticiones y 30 segundos dan 40 por segundo.

Antes de medir:
- Compilar en Release o producción. El modo desarrollo mide otra cosa.
- Tener la base con un volumen de datos parecido al real. Con pocas filas todo parece rápido.
- Calentar la app con `smoke` y descartar ese resultado.
- Tener el pipeline de `otel-distributed-tracing` arriba y comprobar que un trace llega.
- Revisar el muestreo del collector. Con mucha carga, 100 % llena el disco: conservar errores y lentos, y bajar el resto.
- Un rate limit activo responde 429 y tapa el límite real. Decidir con la persona si se sube en el entorno de prueba.
- Cerrar compilaciones, pruebas y profilers en esa máquina, y acordar que nadie los corra durante la carga.
- Levantar la app en un puerto aparte, sin tocar la que otros usan, y anotar el commit exacto.
- Con sesión: tomar la cookie o el token una vez, dejarlo solo en memoria y no apagar la app de prueba hasta terminar también las repeticiones. Al apagarla se puede perder la sesión y haría falta otro ingreso. Si después se va a comparar con una versión corregida, planear un solo ingreso que sirva para las dos.
- Guardar ids y orden de una respuesta por ruta, para comprobar luego que un arreglo no cambia el resultado.

## Fase 1 - Script

Comprobado con k6 2.3.0 y 2.4.0 en diciembre de 2026. Verificar la versión vigente antes de instalar: la 2.0 quitó `externally-controlled`, `k6 pause`, `k6 status` y `--no-summary`.

`stress.config.json`, uno por sistema:

```json
{
  "system": "demo",
  "baseUrl": "http://localhost:7001",
  "database": "NOMBRE_DE_LA_BASE_AUTORIZADA",
  "timeoutSeconds": 10,
  "rates": { "normal": 5, "max": 40 },
  "limits": { "p95Ms": 500, "errorRate": 0.01 },
  "headers": { "Authorization": "Bearer ${API_TOKEN}" },
  "requests": [
    { "name": "GET /items", "path": "/items?page={page}", "params": { "page": [1, 20] }, "weight": 3 },
    { "name": "GET /items/{id}", "path": "/items/{id}", "params": { "id": [1, 100] }, "weight": 1 }
  ]
}
```

- `rates` está en peticiones por segundo y se redondea a enteros: con `max` 10, los escalones son 1, 3, 5, 8 y 10. `weight` reparte la mezcla según el uso real.
- `maxVUs` (opcional) es el tope de peticiones simultáneas. Evita acumular consultas si la base se frena.
- Para una cookie: `"Cookie": "nombre=${SESSION}"`.
- `params` son rangos de enteros. Variarlos evita medir solo la caché.
- `status` cambia el código esperado (por defecto 200). `method` y `body` son para escrituras aprobadas.
- Sin autenticación, borrar `headers`. `${API_TOKEN}` se toma del entorno.

`stress.js`, igual para todos los sistemas:

```js
import http from 'k6/http';
import exec from 'k6/execution';
import { check } from 'k6';

const cfg = JSON.parse(open(__ENV.CONFIG || './stress.config.json'));
const profile = __ENV.PROFILE || 'smoke';
const scale = Number(__ENV.SCALE || 1); // 0.1 = ensayo diez veces más corto
const host = cfg.baseUrl.split('/')[2];
const isLocal = /^(localhost|127\.0\.0\.1)(:|$)/.test(host);
if (!isLocal && __ENV.ALLOW_HOST !== host) throw new Error(`${host} no es local: falta ALLOW_HOST=${host}, con aprobación`);
if (!cfg.database || __ENV.DB_APPROVED !== cfg.database) throw new Error('DB_APPROVED debe repetir "database" del config: la base que la persona aprobó');

const writes = cfg.requests.filter((r) => r.method && r.method !== 'GET').map((r) => r.name);
if (writes.length && __ENV.ALLOW_WRITES !== 'yes') throw new Error(`Escriben: ${writes.join(', ')}. Falta ALLOW_WRITES=yes, con aprobación`);

const { normal, max } = cfg.rates; // iteraciones por segundo
const up = (n) => Math.max(1, Math.round(n));
const plans = { // [nombre, peticiones por segundo, segundos]
  smoke: [['smoke', 1, 30]],
  load: [['load', normal, 300]],
  stress: [0.1, 0.25, 0.5, 0.75, 1].map((p, i) => [`step${i + 1}`, max * p, 120]),
  spike: [['before', normal, 60], ['spike', max, 60], ['after', normal, 120]],
  soak: [['soak', normal, 3600]],
};
if (!plans[profile]) throw new Error(`PROFILE debe ser: ${Object.keys(plans).join(', ')}`);
const pause = profile === 'spike' ? 0 : 10; // deja vaciar la cola entre escalones
const timeout = cfg.timeoutSeconds || 10;
const maxVUs = cfg.maxVUs || 1000; // tope de peticiones simultáneas
const only = __ENV.ONLY ? __ENV.ONLY.split(',') : null; // repetir solo algunos escalones
const { p95Ms, errorRate } = cfg.limits;

const scenarios = {}, thresholds = {}, steps = [], rateOf = {};
let at = 0;
for (const [name, r, s] of plans[profile]) {
  if (only && !only.includes(name)) continue;
  const rate = up(r), seconds = up(s * scale), vus = Math.min(maxVUs, Math.ceil(rate * timeout));
  scenarios[name] = {
    executor: 'constant-arrival-rate', rate, timeUnit: '1s', duration: `${seconds}s`, startTime: `${at}s`,
    preAllocatedVUs: Math.min(vus, Math.ceil(rate * 2)), maxVUs: vus, gracefulStop: `${timeout}s`,
  };
  thresholds[`http_req_duration{scenario:${name}}`] = [`p(95)<${p95Ms}`, { threshold: `p(95)<${p95Ms * 5}`, abortOnFail: true, delayAbortEval: '15s' }];
  thresholds[`checks{scenario:${name}}`] = [`rate>${1 - errorRate}`, { threshold: 'rate>0.8', abortOnFail: true, delayAbortEval: '15s' }];
  thresholds[`http_reqs{scenario:${name}}`] = ['count>=0'];           // solo para que salga en el resumen
  thresholds[`dropped_iterations{scenario:${name}}`] = ['count<1'];
  steps.push({ name, rate, seconds });
  rateOf[name] = rate; // para guardar cerca de un trace normal por segundo
  at += seconds + pause;
}
if (!steps.length) throw new Error(`ONLY no coincide con ningún escalón de ${profile}`);
export const options = { scenarios, thresholds, summaryTrendStats: ['med', 'p(95)', 'p(99)', 'max'] };

const hex = (n) => Array.from({ length: n }, () => Math.floor(Math.random() * 16).toString(16)).join('');
const env = (v) => v.replace(/\$\{(\w+)\}/g, (_, k) => { if (!__ENV[k]) throw new Error(`Falta la variable ${k}`); return __ENV[k]; });
const headers = Object.fromEntries(Object.entries(cfg.headers || {}).map(([k, v]) => [k, env(v)]));
const totalWeight = cfg.requests.reduce((n, r) => n + (r.weight || 1), 0);
const pick = () => { let n = Math.random() * totalWeight; return cfg.requests.find((r) => (n -= r.weight || 1) < 0) || cfg.requests[0]; };
const fill = (path, params = {}) => path.replace(/\{(\w+)\}/g, (_, k) => {
  const [a, b] = params[k]; return a + Math.floor(Math.random() * (b - a + 1));
});

export default function () {
  const r = pick(), trace = hex(32);
  const res = http.request(r.method || 'GET', cfg.baseUrl + fill(r.path, r.params), r.body ? JSON.stringify(r.body) : null, {
    headers: { ...(r.body ? { 'Content-Type': 'application/json' } : {}), ...headers, traceparent: `00-${trace}-${hex(16)}-01` },
    tags: { name: r.name }, timeout: `${timeout}s`, // name fijo: una serie por ruta, no por URL
    redirects: 0, // un 302 al login no debe contar como éxito
  });
  check(res, { 'estado esperado': (x) => x.status === (r.status || 200) }, { name: r.name });
  const kind = res.status !== (r.status || 200) ? 'error' : res.timings.duration > p95Ms ? 'slow' : Math.random() < Math.max(0.02, 1 / rateOf[exec.scenario.name]) ? 'sample' : null;
  if (kind) console.log(`TRACE ${kind} ${trace} ${Math.round(res.timings.duration)} ${r.name}`);
}

export function handleSummary(data) {
  const m = (metric, name) => (data.metrics[`${metric}{scenario:${name}}`] || { values: {} }).values;
  const rows = steps.map((s) => {
    const d = m('http_req_duration', s.name), n = m('http_reqs', s.name).count || 0;
    const row = { ...s, requests: n, achieved: n / s.seconds, ...(n ? { p50: d.med, p95: d['p(95)'], p99: d['p(99)'] } : {}),
      errorRate: n ? 1 - m('checks', s.name).rate : 0, dropped: m('dropped_iterations', s.name).count || 0 };
    row.ok = n > 0 && row.p95 < p95Ms && row.errorRate < errorRate && row.dropped === 0;
    return row;
  });
  const f = (v) => (v === undefined ? '-' : v.toFixed(0));
  const bad = rows.findIndex((r) => r.requests > 0 && !r.ok);
  const table = ['| Escalón | Pedidas/s | Atendidas/s | p50 ms | p95 ms | p99 ms | Errores | Descartadas | Cumple |', '|---|---|---|---|---|---|---|---|---|',
    ...rows.map((r) => `| ${r.name} | ${r.rate} | ${r.achieved.toFixed(1)} | ${f(r.p50)} | ${f(r.p95)} | ${f(r.p99)} | ${(r.errorRate * 100).toFixed(1)} % | ${r.dropped} | ${r.requests ? (r.ok ? 'sí' : 'NO') : 'no corrió'} |`)].join('\n');
  const verdict = bad < 0 ? 'Todos los escalones que corrieron cumplen.' : `Deja de cumplir en ${rows[bad].name} (${rows[bad].rate}/s).${bad ? ` El último que cumple: ${rows[bad - 1].rate}/s.` : ''}`;
  const out = `${__ENV.OUT || profile}-result`;
  return {
    stdout: `\n${table}\n\n${verdict}\n`,
    [`${out}.md`]: `# ${cfg.system}: ${profile}\n\nBase: ${cfg.database}. Límites: p95 < ${p95Ms} ms, errores < ${errorRate * 100} %.\n\n${table}\n\n${verdict}\n`,
    [`${out}.json`]: JSON.stringify({ system: cfg.system, profile, database: cfg.database, limits: cfg.limits, steps: rows }, null, 2),
  };
}
```

Por qué está hecho así:
- **Ritmo de llegada fijo** (`constant-arrival-rate`), no usuarios fijos. Con usuarios fijos, cuando el sistema se frena, k6 también manda menos y el resultado se ve mejor de lo que es.
- **Un escenario por escalón**, para tener p95 y errores de cada uno. Un p95 de toda la corrida esconde el punto de quiebre.
- **Se detiene solo** si el p95 pasa de 5 veces el límite o falla más del 20 %.
- **Cada petición lleva `traceparent`**: los lentos, los fallidos y una muestra de los normales quedan en el log con su `trace_id`.

## Fase 2 - Correr

| Perfil | Pregunta | Duración |
|---|---|---|
| `smoke` | ¿Funciona el script? | 30 s |
| `load` | ¿Cumple con el uso normal? | 5 min |
| `stress` | ¿Dónde deja de cumplir? | 11 min |
| `spike` | ¿Aguanta que entren todos de golpe y se recupera? | 4 min |
| `soak` | ¿Se degrada con el tiempo (memoria, conexiones)? | 1 h |

PowerShell:

```powershell
$env:DB_APPROVED = 'NOMBRE_DE_LA_BASE_AUTORIZADA'
$env:API_TOKEN = Read-Host 'Token'   # no escribirlo en el comando
$env:K6_NO_USAGE_REPORT = 'true'     # no enviar estadísticas de uso
$env:K6_PROMETHEUS_RW_SERVER_URL = 'http://127.0.0.1:9090/api/v1/write'
$env:K6_PROMETHEUS_RW_TREND_STATS = 'p(50),p(95),p(99)'
$env:PROFILE = 'stress'
$env:OUT = 'stress-01'
k6 run --quiet -o experimental-prometheus-rw --console-output stress-01.log stress.js
```

Bash:

```bash
read -rs API_TOKEN && export API_TOKEN   # no escribirlo en el comando
export DB_APPROVED=NOMBRE_DE_LA_BASE_AUTORIZADA K6_NO_USAGE_REPORT=true
export K6_PROMETHEUS_RW_SERVER_URL=http://127.0.0.1:9090/api/v1/write K6_PROMETHEUS_RW_TREND_STATS='p(50),p(95),p(99)'
PROFILE=stress OUT=stress-01 k6 run --quiet -o experimental-prometheus-rw --console-output stress-01.log stress.js
```

- **Durante la carga**, anotar cada 10 segundos la CPU de la máquina, la CPU y memoria de la app y la RAM libre. Sin eso no se sabe si el límite es el sistema o la PC. Parar si queda menos de 1 GB libre.
- **Repetir solo un tramo:** `ONLY=step2,step3` con otro `OUT`. Usarlo si algo ajeno corrió en ese rato; conservar el original y marcarlo como contaminado.
- `experimental-prometheus-rw` funciona en k6 2.4 aunque no sale en la ayuda, y se quitará en k6 3. Su reemplazo es `-o opentelemetry`, con otros nombres de métricas.

- **Un `OUT` y un log nuevos por corrida.** `--console-output` agrega al final del archivo: repetir el nombre mezcla corridas.
- Prometheus necesita `--web.enable-remote-write-receiver`. Sin Prometheus, quitar `-o ...`; los resultados salen igual.
- Ver en vivo sin Grafana: `K6_WEB_DASHBOARD=true` abre http://localhost:5665, y `K6_WEB_DASHBOARD_EXPORT=reporte.html` guarda la página.
- `SCALE=0.1` acorta todo para ensayar. No usar esos números como resultado. En una base compartida, `SCALE=0.5` reduce la molestia y todavía deja suficientes peticiones; decirlo en el reporte.
- Código de salida: 0 cumple; 99 no cumplió un límite, que es un resultado y no una falla del script; 107 error del script o candado sin llenar.

En Prometheus los tiempos de k6 quedan en **segundos**. Consultas comprobadas:

```
sum by (scenario) (rate(k6_http_reqs_total[30s]))     # atendidas por segundo
max by (scenario) (k6_http_req_duration_p95)          # p95 por escalón
k6_dropped_iterations_total                          # no se pudieron ni enviar
```

## Fase 3 - Leer el resultado

| Se ve | Significa |
|---|---|
| Atendidas/s igual a pedidas/s y p95 plano | Todavía sobra capacidad |
| Atendidas/s se queda atrás y p95 sube | Pasó el límite: se forma una cola |
| Descartadas > 0 | k6 se quedó sin usuarios libres. Normalmente es el sistema lento; confirmar que no sea k6 sin CPU |
| Errores suben con p95 bajo | Rechazo rápido: rate limit, conexiones agotadas o caída |
| p95 sube con el mismo ritmo (`soak`) | Fuga de memoria o de conexiones, o tabla que crece |
| `after` no vuelve a los números de `before` | No se recupera del pico |

- Si todos los escalones cumplen, el límite **no se encontró**: subir `max` o decirlo así. No escribir "aguanta X usuarios" más allá de lo probado.
- Si k6, la app y la base corren en la misma máquina, compiten por CPU. Los números sirven para comparar antes y después, no como capacidad de producción.
- Repetir la corrida que se va a reportar. Si dos iguales difieren más de 10 %, hay ruido que explicar primero.

## Entrega

- Config del sistema, `*-result.md`, `*-result.json` y el log con los `trace_id`.
- Una lectura en tres líneas: cuánto aguanta, qué pasa después y qué tan confiable es el número.
- Entorno: máquina, tipo de compilación, base, volumen de datos, versión del código.
- Seguir con `diagnosticar-rendimiento`, usando el log de `load` y el de `stress`.

Documentación en español, identificadores en inglés. Diagramas en Excalidraw, nunca Mermaid.