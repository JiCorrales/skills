---
name: "diagnosticar-rendimiento"
description: "Lee trazas, métricas, logs y pruebas de carga para dar una lista priorizada de qué corregir. Usar al pedir cuellos de botella, por qué algo va lento, qué optimizar o qué gráfico de Grafana usar."
---

# Diagnosticar rendimiento

Es el tercero de tres pasos: **medir** (`otel-distributed-tracing`), **estresar** (`estresar-sistema`) y **diagnosticar** (este). Para hacer todo el recorrido: `optimizar-rendimiento`.

## Desde cero

Hace falta Node 18 o superior y una aplicación que ya mande trazas a Tempo. Comprobarlo con `node --version` y abriendo `http://127.0.0.1:3200/ready`.

- Sin trazas: empezar por `otel-distributed-tracing`, que instala lo necesario en una PC sin nada.
- Con trazas pero sin prueba de carga: el reporte funciona con el uso normal, buscando por TraceQL. Avisar que no muestra qué pasa con muchos usuarios.
- Sin poder instalar nada: leer el código y entregar solo sospechas, marcadas como tales.

**Terminado** significa: una lista ordenada donde cada punto tiene la evidencia (un `trace_id` o una consulta), la causa en el código con archivo y línea, el cambio propuesto y cómo comprobar que mejoró. "La base está lenta" no es un diagnóstico.

## Reglas

1. **Sin medición no hay hallazgo.** Lo que solo se vio leyendo código va aparte, como sospecha.
2. Separar lo **medido** de lo **inferido**.
3. No corregir nada sin que la persona lo pida. Este skill entrega la lista.
4. Solo lectura sobre la base. Un plan de ejecución real corre la consulta: hacerlo solo en la base autorizada.
5. Si faltan datos, decir cuáles y seguir con lo que hay. No levantar carga desde aquí: eso es `estresar-sistema`, con su aprobación.
6. No copiar datos personales, tokens ni valores de parámetros al reporte.

## Orden de trabajo

1. **¿Qué ruta?** Ordenar por tiempo total (peticiones x duración), no solo por la más lenta. Una ruta de 200 ms que se llama mil veces pesa más que una de 3 s que se usa una vez al día.
2. **¿Qué sistema?** Tiempo propio por servicio en el trace.
3. **¿Qué operación?** Consulta repetida, consulta pesada, llamadas en serie o tiempo sin explicar.
4. **¿Qué función?** Flame graph de código, solo si el tiempo queda sin explicar.
5. **¿Por qué?** Abrir el código y encontrar la línea.
6. **¿Cuánto vale arreglarlo?** Tiempo asociado por petición, esfuerzo y riesgo.

### Comparar uso normal contra saturado

Correr el reporte **dos veces**: con los traces de `load` y con los de `stress`. Con el sistema saturado, casi todo el tiempo aparece como espera, y esa espera es el **síntoma**. La causa es lo que mantiene ocupado el recurso, y se ve mejor en la corrida normal.

Ejemplo comprobado con un servidor de prueba: saturado, 92 % del tiempo era espera de conexión y la consulta repetida apenas 6 %. En uso normal, esa misma consulta era el 78 %, y era la que retenía las conexiones.

## Reporte automático de trazas

Guardar como `perf-report.mjs` (Node 18+, sin dependencias). Lee los traces de Tempo y agrupa por ruta.

```bash
node perf-report.mjs load-01.log load-01-report.md           # log de estresar-sistema
node perf-report.mjs stress-01.log stress-01-report.md
node perf-report.mjs '{ span:kind = server && duration > 500ms }'   # sin prueba de carga: última hora
```

`TEMPO_URL` cambia el servidor, `HOURS` la ventana de búsqueda y `LIMIT` la cantidad de traces (200).

```js
import { readFile, writeFile } from 'node:fs/promises';
// node perf-report.mjs <run.log de k6 | TraceQL> [salida.md]
const [source, out = 'perf-report.md'] = process.argv.slice(2);
if (!source) throw new Error('Falta el log de k6 o una consulta TraceQL entre comillas');
const base = process.env.TEMPO_URL ?? 'http://127.0.0.1:3200';
const limit = Number(process.env.LIMIT ?? 200);
const get = async (path) => {
  const res = await fetch(base + path, { headers: { Accept: 'application/json' } });
  if (res.status === 404) return null;
  if (!res.ok) throw new Error(`Tempo respondió ${res.status} en ${path}`);
  return res.json();
};
let ids;
if (source.trim().startsWith('{')) {
  const now = Math.floor(Date.now() / 1000), hours = Number(process.env.HOURS ?? 1);
  const found = await get(`/api/search?q=${encodeURIComponent(source)}&start=${now - hours * 3600}&end=${now}&limit=${limit}`);
  ids = (found?.traces ?? []).map((t) => t.traceID.padStart(32, '0')); // Tempo quita los ceros iniciales
} else {
  const all = [...(await readFile(source, 'utf8')).matchAll(/TRACE \w+ ([0-9a-f]{32})/g)].map((m) => m[1]);
  const step = Math.max(1, all.length / limit); // repartidos en toda la corrida, no solo el inicio
  ids = Array.from({ length: Math.min(limit, all.length) }, (_, i) => all[Math.floor(i * step)]);
}
if (!ids.length) throw new Error('No hay traces para analizar');

const attr = (list, key) => { const v = list?.find((a) => a.key === key)?.value; return v?.stringValue ?? v?.intValue; };
const covered = (kids, s) => { // tiempo del span cubierto por hijos, sin contar dos veces los paralelos
  let sum = 0, cursor = s.start;
  for (const k of [...kids].sort((a, b) => a.start - b.start)) {
    const a = Math.max(k.start, cursor), b = Math.min(k.end, s.end);
    if (b > a) { sum += b - a; cursor = b; }
  }
  return sum;
};
const routes = new Map();
let missing = 0;
const traces = [];
for (let i = 0; i < ids.length; i += 10) traces.push(...await Promise.all(ids.slice(i, i + 10).map((id) => get(`/api/v2/traces/${id}`).then((d) => ({ id, d })))));
for (const { id, d } of traces) {
  const spans = ((d?.trace ?? d)?.resourceSpans ?? []).flatMap((r) => r.scopeSpans.flatMap((s) => s.spans.map((x) => {
    const t = BigInt(x.startTimeUnixNano);
    return { id: x.spanId, parent: x.parentSpanId, name: x.name, service: attr(r.resource?.attributes, 'service.name') ?? '?', t,
      ms: Number(BigInt(x.endTimeUnixNano) - t) / 1e6, server: [2, 'SPAN_KIND_SERVER'].includes(x.kind), error: [2, 'STATUS_CODE_ERROR'].includes(x.status?.code),
      route: attr(x.attributes, 'http.route'), db: attr(x.attributes, 'db.system.name') ?? attr(x.attributes, 'db.system'),
      sql: attr(x.attributes, 'db.query.text') ?? attr(x.attributes, 'db.statement'), kids: [] };
  })));
  if (!spans.length) { missing++; continue; }
  const t0 = spans.reduce((m, s) => (s.t < m ? s.t : m), spans[0].t);
  const byId = new Map(spans.map((s) => [s.id, s]));
  for (const s of spans) { s.start = Number(s.t - t0) / 1e6; s.end = s.start + s.ms; byId.get(s.parent)?.kids.push(s); }
  // Entrada = primer span de servidor; una llamada entre APIs queda dentro de esa ruta.
  const entry = spans.filter((s) => s.server).sort((a, b) => a.start - b.start)[0] ?? spans.sort((a, b) => b.ms - a.ms)[0];
  const key = `${entry.service} · ${entry.route ? `${entry.name.split(' ')[0]} ${entry.route}` : entry.name}`;
  const r = routes.get(key) ?? { ms: [], errors: 0, own: new Map(), sql: new Map(), gap: 0, before: 0, after: 0, worst: { ms: -1 } };
  routes.set(key, r);
  r.ms.push(entry.ms); if (spans.some((s) => s.error)) r.errors++;
  if (entry.ms > r.worst.ms) r.worst = { ms: entry.ms, id };
  const seen = new Map();
  const walk = (s) => {
    const group = s.db ? `${s.service} · ${s.db}` : s.service, self = Math.max(0, s.ms - covered(s.kids, s));
    r.own.set(group, (r.own.get(group) ?? 0) + self);
    if (s.server) r.gap += self;
    if (s.db) { const q = (s.sql ?? s.name).replace(/\s+/g, ' ').trim(), c = seen.get(q) ?? { n: 0, ms: 0 }; c.n++; c.ms += s.ms; seen.set(q, c); }
    s.kids.forEach(walk);
  };
  walk(entry);
  for (const [q, c] of seen) { const t = r.sql.get(q) ?? { n: 0, ms: 0, traces: 0, max: 0 }; t.n += c.n; t.ms += c.ms; t.traces++; t.max = Math.max(t.max, c.n); r.sql.set(q, t); }
  if (entry.kids.length) { // dónde cae el tiempo sin explicar de la entrada: antes, entre o después de sus hijos
    r.before += Math.max(0, Math.min(...entry.kids.map((k) => k.start)) - entry.start);
    r.after += Math.max(0, entry.end - Math.max(...entry.kids.map((k) => k.end)));
  }
}
const pct = (list, p) => [...list].sort((a, b) => a - b)[Math.min(list.length - 1, Math.ceil(list.length * p) - 1)];
const f = (n) => n.toFixed(n < 10 ? 1 : 0);
const cell = (t) => String(t).replace(/\|/g, '\\|').slice(0, 300);
const findings = [];
for (const [route, r] of routes) {
  const n = r.ms.length, total = r.ms.reduce((a, b) => a + b, 0);
  const add = (type, what, ms, min = 0.1) => { if (ms / total >= min) findings.push({ route, type, what, perRequest: ms / n, share: ms / total, total: ms, trace: r.worst.id }); };
  for (const [q, s] of r.sql) {
    const times = s.n / s.traces;
    if (times >= 3) add('Consulta repetida', `${f(times)} veces por petición, hasta ${s.max}: \`${q}\``, s.ms * (1 - 1 / times), 0); // queda una; se reporta siempre, aunque la espera la tape
    else add('Consulta pesada', `${f(s.ms / s.n)} ms cada una: \`${q}\``, s.ms);
  }
  add('Tiempo sin explicar', `sin spans hijos: código o espera. Por petición: ${f(r.before / n)} ms antes del primer hijo, ${f(Math.max(0, r.gap - r.before - r.after) / n)} ms entre hijos, ${f(r.after / n)} ms al final`, r.gap);
}
findings.sort((a, b) => b.total - a.total);
const lines = ['# Diagnóstico de rendimiento', '', `Traces pedidos: ${ids.length}. Analizados: ${ids.length - missing}. No encontrados en Tempo: ${missing}. Fuente: \`${source}\`.`, '',
  '## Qué revisar primero', '', '| # | Ruta | Tipo | Qué se ve | Tiempo asociado por petición | Parte de la ruta | Trace |', '|---|---|---|---|---|---|---|',
  ...findings.map((x, i) => `| ${i + 1} | ${cell(x.route)} | ${x.type} | ${cell(x.what)} | ${f(x.perRequest)} ms | ${f(x.share * 100)} % | \`${x.trace}\` |`), '',
  '## Rutas', '', '| Ruta | Traces | p50 ms | p95 ms | Con error | Tiempo propio por sistema (promedio) |', '|---|---|---|---|---|---|',
  ...[...routes].sort((a, b) => pct(b[1].ms, 0.95) - pct(a[1].ms, 0.95)).map(([k, r]) => `| ${cell(k)} | ${r.ms.length} | ${f(pct(r.ms, 0.5))} | ${f(pct(r.ms, 0.95))} | ${r.errors} | ${[...r.own].sort((a, b) => b[1] - a[1]).map(([g, v]) => `${g}: ${f(v / r.ms.length)} ms`).join('; ')} |`), ''];
await writeFile(out, lines.join('\n'));
console.log(lines.join('\n'));
```

Límites del reporte:
- El "tiempo asociado" es un **máximo** de lo que se puede ganar, no una promesa. Traer 20 registros en una consulta cuesta más que traer uno.
- "Tiempo sin explicar" se divide en tres. Mucho **antes** del primer hijo y creciendo con la carga apunta a espera de conexión o de hilo; estable, a trabajo previo a la consulta. **Entre** hijos, a leer y armar filas. **Al final**, a serializar la respuesta. Son pistas: confirmarlas con un flame graph.
- Las veces por consulta son un promedio y un máximo. Una última página con pocas filas baja el promedio.
- La muestra del log favorece a los lentos y fallidos. Los p95 oficiales son los de k6 o Prometheus, no los de esta tabla.
- Muchos "no encontrados" significan que el muestreo los descartó o que Tempo todavía no los recibe. Esperar 20 segundos y repetir.
- No detecta llamadas en serie que podrían ir en paralelo ni consultas concatenadas (cada una parece distinta). Mirar el trace de ejemplo a mano.
- `db.query.text` sale en el reporte: revisar que esté parametrizado antes de compartirlo.

## De síntoma a causa

| Evidencia | Causa probable | Cómo confirmarla |
|---|---|---|
| La misma consulta 3 o más veces por petición | N+1 | Buscar el ciclo o la carga diferida del ORM |
| Una consulta larga | Falta índice o trae filas de más | Plan de ejecución: filas leídas contra devueltas |
| Consulta rápida y mucho tiempo después | Se carga todo y se filtra o pagina en memoria | Flame graph; `ToList()` antes de `Skip/Take` |
| Spans seguidos sin depender uno del otro | Llamadas en serie | Leer el código; paralelizar solo si cada una usa su propia conexión |
| Hueco **antes** de la primera consulta, crece con la carga | Espera de conexión o de hilo | Conexiones activas contra el máximo; cola del thread pool |
| Hueco con CPU alta | Cálculo o serialización | Flame graph de código |
| Todas las rutas se frenan a la vez | Recurso compartido: CPU, conexiones, bloqueo, GC | Métricas de la máquina y de la base en ese minuto |
| Solo p99 alto | Bloqueos, GC, caché fría o un cliente con muchos datos | Comparar un trace lento con uno normal de la misma ruta |
| Servidor rápido y pantalla lenta | Bundle, cascada de peticiones o render | Faro (LCP, INP) y panel Performance |
| Lento solo la primera vez | Arranque en frío | Repetir ya caliente antes de reportarlo |

En .NET revisar además llamadas síncronas sobre asíncronas (`.Result`, `.Wait()`), que agotan los hilos con CPU baja.

## Otras fuentes

Usar las que existan. Los nombres `http_server_request_duration_seconds_*` se comprobaron con una API .NET y el pipeline de `otel-distributed-tracing`: ahí `http_route` sale **sin** barra inicial (`api/items`) y el servicio en `service_name`. Con otro exporter, confirmarlos en `/api/v1/label/__name__/values` de Prometheus.

| Pregunta | Consulta |
|---|---|
| Peticiones por segundo por ruta | `sum by (http_route) (rate(http_server_request_duration_seconds_count[1m]))` |
| p95 por ruta | `histogram_quantile(0.95, sum by (le, http_route) (rate(http_server_request_duration_seconds_bucket[5m])))` |
| Tasa de errores | `sum(rate(http_server_request_duration_seconds_count{http_response_status_code=~"5.."}[5m])) / sum(rate(http_server_request_duration_seconds_count[5m]))` |
| Tiempo total por ruta | `topk(10, sum by (http_route) (rate(http_server_request_duration_seconds_sum[5m])))` |
| Cola de hilos en .NET 9 o superior | `dotnet_thread_pool_queue_length` |
| Pausas de memoria en .NET 9 o superior | `rate(dotnet_gc_pause_time_seconds_total[1m])` |
| Logs de un trace (Loki) | `{service_name="mi-api"} \|= "<trace_id>"` |

- Las métricas `dotnet.*` integradas existen desde .NET 9. En .NET 8 usar el paquete `OpenTelemetry.Instrumentation.Runtime`, con otros nombres.
- SQL Server: Query Store o `sys.dm_exec_query_stats` para consultas acumuladas, y `sys.dm_os_wait_stats` para esperas. Requieren permiso; si no lo hay, pedirlo y no buscar un rodeo.
- No promediar percentiles entre servidores: calcularlos desde el histograma.
- Nunca usar `trace_id`, usuario o URL completa como etiqueta en Prometheus o Loki: multiplica las series.

## Qué visualización de Grafana usar

Revisadas las 25 de la documentación oficial en diciembre de 2026: https://grafana.com/docs/grafana/latest/panels-visualizations/visualizations/

**Para investigar, en este orden:**

| Visualización | Pregunta que responde | Fuente |
|---|---|---|
| Time series | ¿Cuándo empezó y qué más cambió en ese momento? | Prometheus |
| Heatmap | ¿Son todas las peticiones o un grupo lento? Dos franjas = dos comportamientos | Histograma |
| Table | ¿Cuáles rutas o consultas pesan más? | Prometheus, Tempo |
| Traces | ¿En qué paso de esta petición se fue el tiempo? | Tempo |
| Flame graph | ¿Qué función consume? | Pyroscope o captura |
| Logs | ¿Qué pasó en ese instante? | Loki |
| Node graph | ¿Quién llama a quién y dónde están los errores? | Tempo con métricas de grafo |

**Para vigilar:**

| Visualización | Uso |
|---|---|
| Stat | Número actual: p95, errores, peticiones por segundo |
| Gauge | Qué tan cerca está de un límite conocido: conexiones, memoria, disco |
| Bar gauge | Comparar el mismo límite entre servicios |
| State timeline | Cuánto duró cada estado: bien, lento, caído. Junta los iguales |
| Status history | Resultado de cada revisión periódica, sin juntarlos |
| Alert list | Qué alerta está activa |
| Annotations list | Despliegues y pruebas de carga, para cruzarlos con un cambio |

**Para analizar pruebas:**

| Visualización | Uso |
|---|---|
| XY chart | Peticiones por segundo contra p95: la curva se dobla en el límite |
| Trend | Igual, con el escalón en el eje X y varias líneas |
| Histogram | Distribución de duraciones de una sola corrida, sin el tiempo |
| Bar chart | Antes contra después por ruta |

**De apoyo:** Text (cómo leer el tablero), Dashboard list (navegación), Canvas (mapa del sistema con valores en vivo; trabajo manual) y Pie chart (reparto del tiempo entre SQL, API y navegador, con 5 partes o menos; no muestra cambios, y una barra se compara mejor).

**No aportan aquí:** Candlestick (finanzas), Geomap (solo si hay usuarios en varias zonas) y News (RSS).

### Tablero recomendado

1. Arriba, Stat: p95, errores, peticiones por segundo. Color por umbral, no por gusto.
2. Time series: peticiones, p95 y errores, con el cursor compartido entre paneles. Si hay prueba, k6 en el mismo tiempo.
3. Heatmap de duración al lado de una Table de rutas por tiempo total.
4. Recursos en Time series: CPU, memoria, hilos, conexiones.
5. Abajo, Logs y búsqueda de Traces con las mismas variables de servicio y ruta.

Una pregunta por panel, unidad siempre definida y anotación al inicio y fin de cada prueba.

## Entrega

`diagnostico.md`:

```markdown
# Diagnóstico: <sistema>, <fecha>

**En corto:** <qué limita al sistema y qué arreglar primero, en dos líneas>

Entorno: <versión, base, compilación, perfil de carga>

## Qué corregir, en orden
### 1. <título en palabras simples>
- **Qué pasa:**
- **Evidencia:** <números, trace_id o consulta>
- **Dónde:** <archivo:línea>
- **Cambio propuesto:**
- **Ganancia máxima:** <ms por petición> | **Esfuerzo:** bajo/medio/alto | **Riesgo:**
- **Cómo comprobarlo:** <misma prueba y qué número debe bajar>

## Sospechas sin medir
## Lo que no se pudo ver
```

Orden: primero mayor tiempo total con menor esfuerzo. Máximo cinco puntos; el resto en una lista corta.

Incluir el flame chart del trace más representativo (`trace-flame.mjs`, del skill `otel-distributed-tracing`), con un color por sistema.

## Después de corregir

1. Un cambio a la vez. Con dos juntos no se sabe cuál ayudó.
2. Repetir la **misma** prueba: mismo config, base, máquina, perfil y telemetría. Si el arreglo está en otra rama, combinarlo en una rama local sobre la versión que se midió, para que sea la única diferencia. Comprobar antes que las respuestas traen los mismos ids, en el mismo orden y con el mismo total.
3. Tabla de antes y después con p50, p95, errores y consultas por petición.
4. Una mejora menor que la diferencia entre dos corridas iguales no cuenta.
5. Volver a correr el reporte: al quitar un cuello de botella aparece el siguiente. Parar cuando se cumple el límite acordado.

Documentación en español, identificadores en inglés. Diagramas en Excalidraw, nunca Mermaid.