---
name: "otel-distributed-tracing"
description: "Mide una aplicación desde cero con OpenTelemetry y Grafana: instala lo que falte y deja trazas, métricas, logs y flame graphs. Usar al pedir trazas, spans, waterfall o flame graph, preparar una PC para medir, hallar qué operación es lenta, o arreglar trazas rotas."
---

# OpenTelemetry Distributed Tracing (transferible)

Objetivo: que un request real produzca **un solo trace** con spans de frontend, APIs y base de datos, visible como waterfall en Grafana (Tempo).

**Terminado** significa: se consultó en Tempo un `trace_id` concreto y ahí aparecen todos los servicios esperados y al menos un span de DB. Que la app arranque o que el collector no dé errores no cuenta. Si algo no se pudo ejecutar, decirlo explícitamente en la entrega.

## Paso 1 de 3: medir

Este skill es el primero de tres y también sirve solo:

1. **Medir** (este): instala las herramientas y deja la aplicación mandando datos.
2. **`estresar-sistema`**: le pone carga con k6 mientras se mide.
3. **`diagnosticar-rendimiento`**: lee todo y da la lista de qué corregir primero. Después de corregir, volver a medir igual y comparar.

Al terminar, decir qué quedó listo para el paso 2 y ofrecerlo; no arrancar carga desde aquí. Entregarle al siguiente paso: carpeta `otel-local/`, direcciones de Prometheus (`127.0.0.1:9090`), Tempo (`:3200`) y Loki (`:3100`), `service.name` de cada servicio, rutas ya medidas con su línea base (mediana, p95, consultas SQL por petición, commit) y cómo repetir la medición. Si alguno de los otros dos no está instalado, decirlo y seguir sin él.

## Desde cero

Sirve en una PC sin nada instalado y con una aplicación sin telemetría. Orden:

1. **Fase 0**: leer el repo y saber qué hay que medir.
2. **Fase 1**: revisar la máquina, instalar lo que falte y probar el pipeline con datos falsos.
3. **Fase 2**: instrumentar un servicio a la vez.
4. **Fase 3**: validar una traza real.
5. **Fase 4**: flame graphs, para saber qué sistema y qué función tardan.

Explicar cada paso en una o dos frases sencillas, porque quien lo usa puede no conocer estas herramientas: Tempo guarda trazas, Prometheus números en el tiempo, Loki logs, Faro lo que pasa en el navegador, k6 simula usuarios, el collector recibe y limpia todo, y Grafana lo muestra.

## Reglas

1. **No preguntar lo que se puede leer del repo.** Preguntar solo los huecos, todos juntos.
2. **Verificar versiones antes de escribir código.** Este ecosistema renombra paquetes y opciones seguido. Consultar el registro (`npm view <pkg> version deprecated engines`, NuGet, PyPI) y confirmar las opciones en los tipos o README del paquete *instalado*; la web oficial puede ir desfasada. Las versiones de este documento se comprobaron en diciembre de 2026.
3. **Cambios mínimos.** Auto-instrumentación primero, configuración por variables `OTEL_*` y sin tocar lógica de negocio. Debe poder apagarse con `OTEL_SDK_DISABLED=true`.
4. **Un servicio a la vez**: instrumentar, validar, seguir con el próximo.
5. **Nada de datos personales en spans** (ver Privacidad).
6. **No tocar producción** ni desplegar sin aprobación. Primero local.
7. Si el repo ya tiene OpenTelemetry, un APM (Datadog, New Relic, App Insights) o un collector, reutilizarlo o preguntar; nunca registrar dos SDK en el mismo proceso.

## Fase 0 - Detección del stack

| Señal | Dónde |
|---|---|
| Node/TS | `package.json` (express, fastify, nestjs, next), versión de Node, `"type": "module"` |
| .NET | `*.csproj` (`TargetFramework`), `*.sln`, `Program.cs`, `appsettings.json` |
| Java | `pom.xml`, `build.gradle` |
| Python | `requirements.txt`, `pyproject.toml`, `manage.py` |
| Go | `go.mod` |
| DB | drivers (`pg`, `mysql2`, `Microsoft.Data.SqlClient`, `psycopg`) y config (`DATABASE_URL`); no copiar credenciales a ningún entregable |
| Frontend | `next`, `vite`, `react`; bundler; ¿mismo origen que la API? |
| Colas/jobs | BullMQ, RabbitMQ, Kafka, cron |
| Despliegue | `Dockerfile`, compose, `k8s/`, Helm, proxy (Caddy, nginx, IIS) |
| Telemetría previa | grep de `opentelemetry`, `OTEL_`, `traceparent`, APMs |

Salida: `stack-report.md` con (a) lo detectado y el archivo que lo prueba, (b) mapa de saltos `frontend -> API -> servicio -> DB/cola`, (c) dónde podría romperse el contexto, (d) huecos por confirmar.

## Fase 1 - Pipeline local

Levantarlo **antes** de instrumentar, para tener dónde validar. Crear una carpeta `otel-local/` con los archivos de abajo, fuera del repo o ignorada por git (`bin/`, `data/`, `secretos/`, `.env`).

### Preparar la máquina

1. Hace falta Node 18 o superior para el script. Si no está, proponer instalarlo (nodejs.org, `winget`, `apt`, `brew`) y esperar el sí.
2. `node otel-local.mjs revisar`: muestra sistema, RAM, herramientas, qué falta y qué puertos están ocupados.
3. Mostrar a la persona qué se va a bajar, cuánto ocupa (cerca de 1 GB comprimido; Grafana es la mitad) y dónde. Pedir **una sola** confirmación. Es portable: sin administrador, sin servicios, y se quita borrando la carpeta.
4. Elegir camino según lo encontrado:

| Situación | Camino |
|---|---|
| Docker funcionando | `docker compose up -d` |
| Sin Docker, Windows o Linux x64 | `node otel-local.mjs instalar` y `subir` |
| macOS o ARM | Docker; el script no trae esos binarios |
| Menos de 3 GB de RAM libre | Avisar antes. Empezar solo con collector, Tempo y Grafana |

5. `node otel-local.mjs probar`: manda traza, log y evento de navegador **falsos**. Tiene que decir que los tres llegaron y sin datos personales. No instrumentar nada real hasta que pase. Sirve igual con Docker.

No instalar Docker, WSL ni SDK por cuenta propia: cambian el sistema y a veces piden administrador.

`otel-local.mjs`

```js
// node otel-local.mjs revisar | instalar | subir | bajar | probar     (Node 18+, sin dependencias, sin administrador)
import { execFileSync, spawn } from 'node:child_process';
import { createHash, randomBytes } from 'node:crypto';
import { existsSync, mkdirSync, openSync, readFileSync, readdirSync, rmSync, writeFileSync } from 'node:fs';
import { createServer } from 'node:net';
import { freemem, totalmem } from 'node:os';
import { dirname, join, resolve } from 'node:path';
import { fileURLToPath } from 'node:url';

const root = dirname(fileURLToPath(import.meta.url));
const at = (...p) => join(root, ...p);
const win = process.platform === 'win32';
const os = `${process.platform}-${process.arch}`;
const gh = 'https://github.com';
// Archivo y sha256 publicados por cada proyecto. Al cambiar de versión, cambiar los dos.
const tools = {
  tempo: { v: '3.1.2', url: `${gh}/grafana/tempo/releases/download/v3.1.2/`, ports: [3200, 14317, 9096],
    'linux-x64': ['tempo_3.1.2_linux_amd64.tar.gz', '93a1ee385673eb9b9bfc1a02c7ca63493364b68f17418fb428a701f43b504b2b'],
    'win32-x64': ['tempo_3.1.2_windows_amd64.tar.gz', '97002d9482c2ba71a69ac66c90726a19045fd6e9caa15241dfb3a59970448575'],
    bin: /^tempo(\.exe)?$/, args: () => ['-target=all', `-config.file=${at('config', 'tempo.yaml')}`, '-config.expand-env=true'] },
  loki: { v: '3.7.11', url: `${gh}/grafana/loki/releases/download/v3.7.11/`, ports: [3100, 9097],
    'linux-x64': ['loki-linux-amd64.zip', '85063c20203a7c1f24c2eaab3b057ae088a849118a1ee7828351785ce195af79'],
    'win32-x64': ['loki-windows-amd64.exe.zip', '25614f6ac51ffc596a699a77a37ebf6a814587565ea23eb2d4c49e3b7a71efbb'],
    bin: /^loki-.*amd64(\.exe)?$/, args: () => [`-config.file=${at('config', 'loki.yaml')}`, '-config.expand-env=true'] },
  prometheus: { v: '3.17.0', url: `${gh}/prometheus/prometheus/releases/download/v3.17.0/`, ports: [9090],
    'linux-x64': ['prometheus-3.17.0.linux-amd64.tar.gz', '9a73a05033c76ccec9dba2285eabdd897d347186908fa79417356f915fdb9427'],
    'win32-x64': ['prometheus-3.17.0.windows-amd64.zip', '855e5b8faef5b332da9ee49dd18cb14eaa8e215cdccf0a7e54c3f24cec39f3d9'],
    bin: /^prometheus(\.exe)?$/, args: () => [`--config.file=${at('config', 'prometheus.yml')}`, `--storage.tsdb.path=${at('data', 'prometheus')}`, '--storage.tsdb.retention.time=3d', '--storage.tsdb.retention.size=1GB', '--web.listen-address=127.0.0.1:9090', '--web.enable-otlp-receiver', '--web.enable-remote-write-receiver'] },
  collector: { v: '0.167.0', url: `${gh}/open-telemetry/opentelemetry-collector-releases/releases/download/v0.167.0/`, ports: [4317, 4318, 8027],
    'linux-x64': ['otelcol-contrib_0.167.0_linux_amd64.tar.gz', 'd18d46290e760f6bdd3bed1a5d867e3431609532f429976d70082f37418872b8'],
    'win32-x64': ['otelcol-contrib_0.167.0_windows_amd64.tar.gz', 'ef35fd842f49c3627c3b252a4ff59842114753160fd97fdac877b3dc218dd51a'],
    bin: /^otelcol-contrib(\.exe)?$/, args: () => ['--config', at('config', 'collector.yaml')] },
  k6: { v: '2.4.0', url: `${gh}/grafana/k6/releases/download/v2.4.0/`, ports: [],
    'linux-x64': ['k6-v2.4.0-linux-amd64.tar.gz', '5a5ecf23529ccf93135bc7e5b0c1cd5126ecf5f2672e22eed1556a0ab74abb87'],
    'win32-x64': ['k6-v2.4.0-windows-amd64.zip', 'aaa90b3afc336faf90172c7addf45c4f41305f6f188e3d564f79466e80ac68e3'], bin: /^k6(\.exe)?$/ },
  grafana: { v: '13.4.1', url: 'https://dl.grafana.com/grafana/release/13.4.1/', ports: [3000],
    'linux-x64': ['grafana_13.4.1_50820429376_linux_amd64.tar.gz', 'b5b19a018c5cd20bb94b6fdbe248a1572a04a51b060e9cf4ee16275ccc8f32ba'],
    'win32-x64': ['grafana_13.4.1_50820429376_windows_amd64.tar.gz', '01e7d5df278d1da4d50d26c22dc32d384723cdde177685500e3e2d8fe56a5dbc'],
    bin: /^grafana(\.exe)?$/, args: (bin) => ['server', '--homepath', resolve(bin, '..', '..')] },
};
const find = (dir, re) => { if (!existsSync(dir)) return; for (const e of readdirSync(dir, { withFileTypes: true })) { const p = join(dir, e.name); if (e.isDirectory()) { const r = find(p, re); if (r) return r; } else if (re.test(e.name)) return p; } };
const binOf = (n) => find(at('bin', `${n}-${tools[n].v}`), tools[n].bin);
const free = (port) => new Promise((ok) => { const s = createServer().once('error', () => ok(false)).once('listening', () => s.close(() => ok(true))).listen(port, '127.0.0.1'); });
const pids = existsSync(at('data', 'pids.json')) ? JSON.parse(readFileSync(at('data', 'pids.json'), 'utf8')) : {};
const isOurs = (n) => { // evita matar otro programa que haya reutilizado el PID
  if (!pids[n]) return false;
  try { return (win ? execFileSync('tasklist', ['/FI', `PID eq ${pids[n]}`, '/FO', 'CSV', '/NH'], { encoding: 'utf8' }) : readFileSync(`/proc/${pids[n]}/cmdline`, 'utf8')).toLowerCase().includes(binOf(n).split(/[\\/]/).pop().toLowerCase()); } catch { return false; }
};
const has = (cmd, args = ['--version']) => { try { return execFileSync(cmd, args, { encoding: 'utf8', stdio: ['ignore', 'pipe', 'ignore'] }).trim().split('\n')[0]; } catch { return null; } };

const actions = {
  async revisar() {
    console.log(`Sistema ${os}, Node ${process.version}, RAM libre ${(freemem() / 2 ** 30).toFixed(1)} de ${(totalmem() / 2 ** 30).toFixed(1)} GB`);
    for (const [c, a] of [['docker', ['compose', 'version']], ['git'], ['dotnet'], ['java', ['--version']], ['python3']]) console.log(`${c}: ${has(c, a) ?? 'no está'}`);
    for (const [n, t] of Object.entries(tools)) {
      const busy = []; for (const p of t.ports) if (!(await free(p))) busy.push(p);
      console.log(`${n} ${t.v}: ${!t[os] ? 'sin binario configurado para este sistema' : binOf(n) ? 'instalado' : 'FALTA'}${isOurs(n) ? ', corriendo' : busy.length ? `, puertos ocupados por otro programa: ${busy}` : ''}`);
    }
  },
  async instalar() {
    for (const [n, t] of Object.entries(tools)) {
      if (binOf(n)) { console.log(`${n}: ya estaba`); continue; }
      if (!t[os]) throw new Error(`${n} no tiene binario configurado para ${os}: usar Docker`);
      const [file, sha] = t[os], dir = at('bin', `${n}-${t.v}`);
      const res = await fetch(t.url + file); if (!res.ok) throw new Error(`${n}: descarga ${res.status}`);
      const buf = Buffer.from(await res.arrayBuffer()), got = createHash('sha256').update(buf).digest('hex');
      if (got !== sha) throw new Error(`${n}: sha256 distinto al publicado, no se instala`);
      mkdirSync(dir, { recursive: true }); writeFileSync(join(dir, file), buf);
      if (file.endsWith('.zip') && !win) execFileSync('unzip', ['-qo', file], { cwd: dir }); else execFileSync(win ? join(process.env.SystemRoot, 'System32', 'tar.exe') : 'tar', ['-xf', file], { cwd: dir });
      rmSync(join(dir, file)); console.log(`${n} ${t.v}: instalado`);
    }
  },
  async subir() {
    const pass = at('secretos', 'grafana-admin.txt'); mkdirSync(at('secretos'), { recursive: true }); mkdirSync(at('data'), { recursive: true });
    if (!existsSync(pass)) writeFileSync(pass, randomBytes(18).toString('base64url'), { mode: 0o600 });
    for (const [n, t] of Object.entries(tools)) {
      if (!t.args || isOurs(n)) continue;
      const bin = binOf(n); if (!bin) throw new Error(`${n} no está instalado: correr "instalar"`);
      for (const p of t.ports) if (!(await free(p))) throw new Error(`${n}: el puerto ${p} lo usa otro programa`);
      const log = openSync(at('data', `${n}.log`), 'a');
      const env = { ...process.env, BIND: '127.0.0.1', DATA: at('data', n).replaceAll('\\', '/'), TEMPO_HOST: '127.0.0.1', PROM_HOST: '127.0.0.1', LOKI_HOST: '127.0.0.1' };
      if (n === 'grafana') Object.assign(env, { GF_SERVER_HTTP_ADDR: process.env.GRAFANA_ADDR ?? '127.0.0.1', GF_SECURITY_ADMIN_PASSWORD: readFileSync(pass, 'utf8').trim(), GF_PATHS_DATA: at('data', n), GF_PATHS_LOGS: at('data', n, 'log'), GF_PATHS_PROVISIONING: at('config', 'grafana'), GF_AUTH_ANONYMOUS_ENABLED: 'false', GF_USERS_ALLOW_SIGN_UP: 'false', GF_ANALYTICS_REPORTING_ENABLED: 'false' });
      const child = spawn(bin, t.args(bin), { cwd: root, env, detached: true, windowsHide: true, stdio: ['ignore', log, log] });
      child.unref(); pids[n] = child.pid; writeFileSync(at('data', 'pids.json'), JSON.stringify(pids));
    }
    const g = process.env.GRAFANA_ADDR ?? '127.0.0.1';
    for (const [n, u] of [['tempo', 'http://127.0.0.1:3200/ready'], ['loki', 'http://127.0.0.1:3100/ready'], ['prometheus', 'http://127.0.0.1:9090/-/ready'], ['grafana', `http://${g}:3000/api/health`]]) {
      let ok = false; for (let i = 0; i < 90 && !ok; i++) { ok = await fetch(u).then((r) => r.ok, () => false); if (!ok) await new Promise((r) => setTimeout(r, 1000)); }
      console.log(`${n}: ${ok ? 'listo' : `NO respondió, ver data/${n}.log`}`); if (!ok) process.exitCode = 1;
    }
    console.log(`Grafana: http://${g}:3000, usuario admin, contraseña en ${pass}`);
  },
  async bajar() {
    const mine = Object.keys(pids).filter(isOurs);
    for (const n of mine) process.kill(pids[n]);
    for (let i = 0; i < 40 && mine.some(isOurs); i++) await new Promise((r) => setTimeout(r, 1000));
    const left = mine.filter(isOurs);
    console.log(left.length ? `Siguen cerrando: ${left}` : `Detenidos: ${mine}`);
    if (left.length) process.exitCode = 1; else rmSync(at('data', 'pids.json'), { force: true });
  },
  // Manda traza, log y evento de navegador con datos falsos; falla si algo personal se guarda o si algo no llega.
  async probar() {
    const id = randomBytes(16).toString('hex'), span = randomBytes(8).toString('hex'), now = BigInt(Date.now()) * 1000000n;
    const kv = (o) => Object.entries(o).map(([key, stringValue]) => ({ key, value: { stringValue } }));
    const resource = { attributes: kv({ 'service.name': 'prueba-otel-local' }) };
    const send = (p, b) => fetch(`http://127.0.0.1:4318/v1/${p}`, { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify(b) }).then((r) => { if (!r.ok) throw new Error(`collector ${p}: ${r.status}`); });
    await send('traces', { resourceSpans: [{ resource, scopeSpans: [{ spans: [{ traceId: id, spanId: span, name: 'GET prueba', kind: 2, startTimeUnixNano: `${now}`, endTimeUnixNano: `${now + 5000000n}`, status: { code: 2, message: 'falla de ana@ejemplo.test' }, attributes: kv({ 'http.route': 'prueba', 'url.query': 'cedula=199990999', 'url.full': 'http://x/p?cedula=199990999', 'http.request.header.cookie': 'galleta-falsa', 'db.query.parameter.0': '199990999' }), events: [{ name: 'exception', timeUnixNano: `${now}`, attributes: kv({ 'exception.type': 'E', 'exception.message': 'ana@ejemplo.test' }) }] },
      { traceId: id, spanId: randomBytes(8).toString('hex'), parentSpanId: span, name: 'SELECT prueba', kind: 3, startTimeUnixNano: `${now}`, endTimeUnixNano: `${now + 2000000n}`, attributes: kv({ 'db.system.name': 'prueba', 'db.query.text': "SELECT * FROM t WHERE correo = 'ana@ejemplo.test' AND id = 199990999", 'db.query.parameter.0': '2020999' }) }] }] }] });
    await send('logs', { resourceLogs: [{ resource, scopeLogs: [{ logRecords: [{ timeUnixNano: `${now}`, traceId: id, spanId: span, severityText: 'Error', severityNumber: 17, body: { stringValue: 'falla de ana@ejemplo.test cedula 199990999 en /p?carnet=2020999' }, attributes: kv({ 'user.email': 'ana@ejemplo.test', ruta: '/p?carnet=2020999' }) }] }] }] });
    const when = new Date().toISOString();
    const faro = await fetch('http://127.0.0.1:8027/faro', { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify({ meta: { app: { name: 'prueba-otel-local' }, user: { email: 'ana@ejemplo.test' }, page: { url: 'http://x/persona/199990999?carnet=2020999' } }, measurements: [{ type: 'web-vitals', values: { lcp: 1234 }, timestamp: when }], exceptions: [{ type: 'Error', value: 'falla de ana@ejemplo.test', timestamp: when }] }) });
    if (!faro.ok) throw new Error(`faro: ${faro.status}`);
    await new Promise((r) => setTimeout(r, 35000)); // muestreo + envío de métricas
    const logs = (f) => `http://127.0.0.1:3100/loki/api/v1/query_range?query=${encodeURIComponent('{service_name="prueba-otel-local"}' + f)}&since=10m`, m = encodeURIComponent('traces_span_metrics_calls_total{service_name="prueba-otel-local"}');
    const got = { traza: `http://127.0.0.1:3200/api/v2/traces/${id}`, log: logs(' | trace_id="' + id + '"'), navegador: logs(' | kind="measurement"'), metrica: `http://127.0.0.1:9090/api/v1/query?query=${m}` };
    for (const [k, u] of Object.entries(got)) {
      const text = await fetch(u, { headers: { accept: 'application/json' } }).then((r) => r.text());
      const leak = ['ana@ejemplo', '199990999', '2020999', 'galleta-falsa'].filter((s) => text.includes(s)), here = text.includes('prueba-otel-local');
      console.log(`${k}: ${here ? 'llegó' : 'NO LLEGÓ'}${leak.length ? `, FUGA de ${leak}` : ', sin datos personales'}`); if (!here || leak.length) process.exitCode = 1;
    }
  },
};
const action = actions[process.argv[2]];
if (!action) { console.log('Uso: node otel-local.mjs revisar | instalar | subir | bajar | probar'); process.exit(1); }
await action();
```

En Windows, no encadenar `subir` con un pipe de bash: los procesos heredan la salida y el comando no termina.

Las configuraciones van en `config/` y sirven para los dos caminos.

`docker-compose.yml` (con `GRAFANA_ADMIN_PASSWORD` en `.env`)

```yaml
x-env: &env { BIND: 0.0.0.0, TEMPO_HOST: tempo, PROM_HOST: prometheus, LOKI_HOST: loki, WEB_ORIGIN: "${WEB_ORIGIN:-http://localhost:5173}" }
services:
  collector:
    image: otel/opentelemetry-collector-contrib:0.167.0
    command: ["--config=/etc/otel/collector.yaml"]
    environment: *env
    volumes: ["./config:/etc/otel:ro"]
    ports: ["127.0.0.1:4317:4317", "127.0.0.1:4318:4318", "127.0.0.1:8027:8027"]
    depends_on: [tempo, loki, prometheus]
  tempo:
    image: grafana/tempo:3.1.2
    command: ["-target=all", "-config.file=/etc/otel/tempo.yaml", "-config.expand-env=true"]
    environment: *env
    volumes: ["./config:/etc/otel:ro", "tempo:/var/tempo"]
    ports: ["127.0.0.1:3200:3200"]
  loki:
    image: grafana/loki:3.7.11
    command: ["-config.file=/etc/otel/loki.yaml", "-config.expand-env=true"]
    environment: *env
    volumes: ["./config:/etc/otel:ro", "loki:/loki"]
    ports: ["127.0.0.1:3100:3100"]
  prometheus:
    image: prom/prometheus:v3.17.0
    command: ["--config.file=/etc/otel/prometheus.yml", "--storage.tsdb.path=/prometheus", "--storage.tsdb.retention.time=3d", "--web.enable-otlp-receiver", "--web.enable-remote-write-receiver"]
    volumes: ["./config:/etc/otel:ro", "prometheus:/prometheus"]
    ports: ["127.0.0.1:9090:9090"]
  grafana:
    image: grafana/grafana:13.4.1
    environment:
      <<: *env
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD:?definir GRAFANA_ADMIN_PASSWORD en .env}
      GF_USERS_ALLOW_SIGN_UP: "false"
    volumes: ["./config/grafana:/etc/grafana/provisioning:ro", "grafana:/var/lib/grafana"]
    ports: ["127.0.0.1:3000:3000"]
    depends_on: [tempo, loki, prometheus]
volumes: { tempo: {}, loki: {}, prometheus: {}, grafana: {} }
```

`config/collector.yaml` (`WEB_ORIGIN` es el origen del frontend)

```yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: "${env:BIND:-127.0.0.1}:4317" }
      http:
        endpoint: "${env:BIND:-127.0.0.1}:4318"
        cors: { allowed_origins: ["${env:WEB_ORIGIN:-http://localhost:5173}"], allowed_headers: ["*"] }
  faro:  # estado alpha
    endpoint: "${env:BIND:-127.0.0.1}:8027"
    cors: { allowed_origins: ["${env:WEB_ORIGIN:-http://localhost:5173}"], allowed_headers: ["*"] }
connectors:
  forward/sampling: {}
  span_metrics:  # antes del muestreo: si no, las métricas salen sesgadas
    exclude_dimensions: [span.name]  # solo dimensiones de pocos valores, nunca IDs ni URL
    dimensions: [{ name: http.route }, { name: http.request.method }, { name: http.response.status_code }, { name: db.system.name }]
    histogram: { unit: s, explicit: { buckets: [5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2500ms, 5s, 10s] } }
    metrics_flush_interval: 15s
    aggregation_cardinality_limit: 2000
processors:
  memory_limiter: { check_interval: 1s, limit_mib: 256, spike_limit_mib: 64 }
  transform/traces:
    error_mode: propagate  # si una regla falla se descarta el lote, nunca pasa sin redactar
    trace_statements:  # un grupo por contexto: mezclados, los spans sin eventos (los de SQL) pasan sin redactar
      - context: resource
        statements:
          - delete_matching_keys(resource.attributes, "^(host\\.(name|id)|process\\.(owner|command.*|executable.*))$")
      - context: span
        statements:
          - delete_key(span.attributes, "url.query")
          - delete_matching_keys(span.attributes, "^(http\\.(request|response)\\.header|db\\.(query|operation)\\.parameter|enduser|user)\\..*")
          - delete_matching_keys(span.attributes, "^(client|net\\.peer|net\\.sock\\.peer|network\\.peer)\\.(address|ip|addr)$")
          - replace_pattern(span.attributes["url.full"], "[?#].*$", "")
          - replace_pattern(span.attributes["http.url"], "[?#].*$", "")
          - replace_pattern(span.attributes["http.target"], "[?#].*$", "")
          - replace_pattern(span.attributes["db.query.text"], "N?'[^']*'", "'?'")
          - replace_pattern(span.attributes["db.statement"], "N?'[^']*'", "'?'")
          - replace_pattern(span.name, "[?#].*$", "")
          - set(span.status.message, "")
          - delete_matching_keys(span.attributes, "^(error\\.message|exception\\.(message|stacktrace))$")
      - context: spanevent
        statements:
          - delete_matching_keys(spanevent.attributes, "^(error\\.message|exception\\.(message|stacktrace)|enduser\\..*|user\\..*)$")
  transform/logs:  # lista de atributos PERMITIDOS; el cuerpo debe ser la plantilla del log, sin valores
    error_mode: propagate
    log_statements:
      - context: resource
        statements: ['keep_keys(resource.attributes, ["service.name", "service.version", "telemetry.sdk.language"])']
      - context: log
        statements:
          - keep_keys(log.attributes, ["exception.type", "http.route", "http.request.method", "http.response.status_code"])
          - replace_pattern(log.body, "[?][^ \"']*", "?***") where IsString(log.body)
          - replace_pattern(log.body, "(?i)(bearer|basic) +[A-Za-z0-9._~+/=-]+", "$$1 ***") where IsString(log.body)
          - replace_pattern(log.body, "(?i)(password|pwd|contrase.a|token|secret|clave|user id|uid) *[=:] *[^ ;,]+", "$$1=***") where IsString(log.body)
  transform/faro:  # Faro manda todo en el cuerpo: se separa y solo queda lo permitido
    error_mode: propagate
    log_statements:
      - context: resource
        statements: ['keep_keys(resource.attributes, ["service.name", "service.version"])']
      - context: log
        statements:
          - merge_maps(log.attributes, ParseKeyValue(log.body), "upsert") where IsString(log.body)
          - keep_matching_keys(log.attributes, "^(kind|type|page_url|browser_name|browser_mobile|(value_)?(lcp|cls|inp|fcp|ttfb|fid)|context_rating|context_navigation_type)$")
          - set(log.body, "faro")
          - replace_pattern(log.attributes["page_url"], "[?#].*$", "")
          - replace_pattern(log.attributes["page_url"], "/[0-9]+", "/:id")
  redaction/pii:  # segunda red, sobre cualquier valor. Ajustar los formatos de identificación al país
    allow_all_keys: true
    blocked_values:
      - "[A-Za-z0-9._%+-]+(@|%40)[A-Za-z0-9.-]+"
      - "\\b[0-9]{7,12}\\b"
      - "\\b[0-9]-[0-9]{4}-[0-9]{4}\\b"
      - "eyJ[A-Za-z0-9_-]{8,}[.][A-Za-z0-9_.-]+"
    summary: silent
  tail_sampling:
    decision_wait: 10s
    num_traces: 5000
    policies:
      - name: drop-health
        type: drop
        drop:
          drop_sub_policy:
            - { name: health-path, type: string_attribute, string_attribute: { key: url.path, values: ["/health", "/healthz", "/ready"] } }
      - { name: errors, type: status_code, status_code: { status_codes: [ERROR] } }
      - { name: slow, type: latency, latency: { threshold_ms: 500 } }
      - { name: baseline, type: probabilistic, probabilistic: { sampling_percentage: 100 } }  # producción: 5-20
exporters:
  otlp_grpc/tempo:
    endpoint: "${env:TEMPO_HOST:-127.0.0.1}:14317"
    tls: { insecure: true }  # solo red interna
    sending_queue: { batch: { flush_timeout: 1s, min_size: 512 } }
  otlp_http/prometheus: { endpoint: "http://${env:PROM_HOST:-127.0.0.1}:9090/api/v1/otlp" }
  otlp_http/loki: { endpoint: "http://${env:LOKI_HOST:-127.0.0.1}:3100/otlp" }
service:
  telemetry: { metrics: { level: none } }
  pipelines:
    traces/in: { receivers: [otlp], processors: [memory_limiter, transform/traces, redaction/pii], exporters: [span_metrics, forward/sampling] }
    traces/tempo: { receivers: [forward/sampling], processors: [tail_sampling], exporters: [otlp_grpc/tempo] }
    metrics: { receivers: [otlp, span_metrics], processors: [memory_limiter, redaction/pii], exporters: [otlp_http/prometheus] }
    logs: { receivers: [otlp], processors: [memory_limiter, transform/logs, redaction/pii], exporters: [otlp_http/loki] }
    logs/faro: { receivers: [faro], processors: [memory_limiter, transform/faro, redaction/pii], exporters: [otlp_http/loki] }
```

`config/tempo.yaml` (recibe en 14317 porque el collector usa 4317)

```yaml
stream_over_http_enabled: true
server: { http_listen_address: "${BIND:-127.0.0.1}", http_listen_port: 3200, grpc_listen_address: 127.0.0.1, grpc_listen_port: 9096 }
memberlist: { bind_addr: ["${BIND:-127.0.0.1}"] }
distributor:
  receivers: { otlp: { protocols: { grpc: { endpoint: "${BIND:-127.0.0.1}:14317" } } } }
storage:
  trace: { backend: local, wal: { path: "${DATA:-/var/tempo}/wal" }, local: { path: "${DATA:-/var/tempo}/blocks" } }
usage_report: { reporting_enabled: false }
```

`config/loki.yaml`

```yaml
auth_enabled: false
server: { http_listen_address: "${BIND:-127.0.0.1}", http_listen_port: 3100, grpc_listen_address: 127.0.0.1, grpc_listen_port: 9097 }
common:
  instance_addr: 127.0.0.1
  path_prefix: "${DATA:-/loki}"
  replication_factor: 1
  ring: { kvstore: { store: inmemory } }
  storage: { filesystem: { chunks_directory: "${DATA:-/loki}/chunks", rules_directory: "${DATA:-/loki}/rules" } }
schema_config:
  configs: [{ from: 2024-01-01, store: tsdb, object_store: filesystem, schema: v13, index: { prefix: index_, period: 24h } }]
limits_config: { retention_period: 72h, allow_structured_metadata: true }
compactor: { retention_enabled: true, delete_request_store: filesystem }
analytics: { reporting_enabled: false }
```

`config/prometheus.yml`

```yaml
otlp:
  promote_resource_attributes: [service.name, service.version, deployment.environment.name]
```

`config/grafana/datasources/otel.yaml`

```yaml
apiVersion: 1
datasources:
  - name: Tempo
    uid: tempo
    type: tempo
    url: http://$TEMPO_HOST:3200
    isDefault: true
    jsonData:
      tracesToLogsV2: { datasourceUid: loki, filterByTraceID: true, tags: [{ key: service.name, value: service_name }] }
      tracesToMetrics: { datasourceUid: prometheus }
  - { name: Prometheus, uid: prometheus, type: prometheus, url: "http://$PROM_HOST:9090" }
  - name: Loki
    uid: loki
    type: loki
    url: http://$LOKI_HOST:3100
    jsonData:
      derivedFields: [{ name: trace, matcherType: label, matcherRegex: trace_id, datasourceUid: tempo, url: "$${__value.raw}" }]
```

Para verlo desde otro equipo, exponer **solo Grafana** y solo en una red privada (por ejemplo la IP de Tailscale en `GRAFANA_ADDR`), con la aprobación de la persona. Nunca `0.0.0.0` en una red compartida.

Notas:
- Usar la imagen `-contrib` del collector: `tail_sampling` no viene en la básica.
- El procesador `batch` está deprecado; el batching va en `sending_queue.batch` del exporter.
- No descartar `/health` con el procesador `filter` por `url.path`: borra solo el span del servidor y deja huérfanos a sus hijos. La política `drop` descarta el trace entero.
- Tempo 3 eliminó ingesters, compactor y el modo `scalable-single-binary`. Ejemplos de la 2.x con esos bloques no sirven. No hay downgrade a 2.x.
- El service graph es opcional: necesita `metrics_generator` en Tempo **y** Prometheus. No prometerlo sin ambos.
- Pyroscope (flame graphs en vivo) no publica servidor para Windows: ahí necesita Docker o una máquina Linux. Sin él, ver Fase 4.
- Validar con `otelcol-contrib validate --config ...` y `docker compose config -q`.

## Fase 2 - Instrumentación

Variables comunes a todo servicio:

```bash
OTEL_SERVICE_NAME=orders-api            # único y estable por servicio
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=local,service.version=1.0.0
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318   # si la app corre dentro del compose: http://collector:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf           # 4318 = HTTP, 4317 = gRPC
OTEL_PROPAGATORS=tracecontext,baggage   # el mismo W3C TraceContext en todos
OTEL_METRICS_EXPORTER=otlp
OTEL_LOGS_EXPORTER=none                 # pasar a otlp cuando se hayan revisado los logs
```

Agregar las señales en orden: trazas, métricas, logs. **Los logs son el mayor riesgo de datos personales**: antes de activarlos, leer qué escribe la aplicación, exportar solo Warning o más, y mandar la plantilla del mensaje (`Login de {UserId}`) y no el texto con valores.

### Node / TypeScript

El SDK 3.x exige Node >= 22.15. Con un Node anterior: actualizarlo, o fijar la línea 2.x y decirlo.

```bash
npm i @opentelemetry/api @opentelemetry/auto-instrumentations-node

# CommonJS (incluye TS compilado a CJS)
node --import @opentelemetry/auto-instrumentations-node/register dist/server.js

# ESM: agregar el hook
node --experimental-loader=@opentelemetry/instrumentation/hook.mjs \
     --import @opentelemetry/auto-instrumentations-node/register dist/server.js
```

- **ESM sin el hook falla a medias**: hay traces, pero el span del servidor queda como `GET` sin `http.route`, y no se puede agrupar por endpoint.
- La instrumentación debe cargar antes que `express`, `pg`, etc. Un `import './tracing'` dentro de la app suele llegar tarde.
- **SIGTERM**: con el SDK registrado, un proceso con servidor abierto puede no terminar solo. Agregar un handler que cierre el servidor y salga, y probarlo con `kill -TERM`; si no, cada deploy espera al SIGKILL.
- Fastify usa `@fastify/otel`; ya no viene en el paquete automático.
- Ruido: `OTEL_NODE_DISABLED_INSTRUMENTATIONS=net,dns`.

### Next.js

`instrumentation.ts` en la raíz (o en `src/`), con `registerOTel({ serviceName })` de `@vercel/otel`. No combinarlo con `--import .../register`: serían dos SDK. `NEXT_OTEL_VERBOSE=1` muestra más spans. Si faltan los spans de DB, pasar las instrumentaciones del driver o usar `NodeSDK` manual en `instrumentation.node.ts`, cargado solo si `NEXT_RUNTIME === 'nodejs'`.

### .NET

`OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`, `OpenTelemetry.Instrumentation.AspNetCore`, `.Http` y `.SqlClient`.

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddSqlClientInstrumentation()
        .AddSource("MyCompany.Orders")   // spans manuales; sin esto no se exportan
        .AddOtlpExporter())
    .WithMetrics(m => m                  // AddRuntimeInstrumentation: paquete OpenTelemetry.Instrumentation.Runtime
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddOtlpExporter());
```

- En Prometheus la latencia sale como `http_server_request_duration_seconds_*`, con `http_route` sin barra inicial.
- `System.Data.SqlClient` 4.8.6 con Entity Framework 6 sí produce spans de SQL con la instrumentación 1.22.

- `Microsoft.Data.SqlClient` 3.x no funciona con la instrumentación; usar 4.0 o superior.
- La instrumentación de EF Core es prerelease. Con SQL Server basta SqlClient; activar ambas duplica spans.
- MySQL y PostgreSQL: `AddSource("MySqlConnector")` o el paquete `Npgsql.OpenTelemetry`.
- App legacy o sin acceso al código: auto-instrumentación de .NET (zero-code).
- `OTEL_DOTNET_EXPERIMENTAL_SQLCLIENT_ENABLE_TRACE_CONTEXT_PROPAGATION=true` lleva el contexto a SQL Server, con un round-trip extra por consulta. Solo para diagnóstico.
- Un stored procedure es un solo span. Para ver por dentro: Query Store o plan de ejecución.

### Java, Python y Go

- **Java**: `java -javaagent:opentelemetry-javaagent.jar -jar app.jar`.
- **Python**: `pip install opentelemetry-distro opentelemetry-exporter-otlp-proto-http && opentelemetry-bootstrap -a install`; arrancar con `opentelemetry-instrument`. No usar con `--reload`; con gunicorn y varios workers, inicializar en `post_fork`.
- **Go**: no hay carga automática equivalente. Usar `otelhttp`, `otelsql` o el contrib del framework, y pasar `ctx` en toda la cadena.

### Frontend web

`@opentelemetry/sdk-trace-web` y `sdk-trace-base` están **deprecados**. Usar el SDK de navegador (experimental: fijar versión exacta).

```js
// primer import del entry point; probado con browser-sdk 0.11 y browser-instrumentation 0.15
import { quickStartBrowserSdk } from '@opentelemetry/browser-sdk';
import { FetchInstrumentation } from '@opentelemetry/browser-instrumentation/experimental/fetch';

quickStartBrowserSdk({
  serviceName: 'web',
  serviceVersion: '1.0.0',
  exportBaseUrl: 'http://localhost:4318', // la documentación web dice exportUrl; el paquete instalado usa este
  instrumentations: [
    new FetchInstrumentation({
      propagateTraceHeaderCorsUrls: [/^http:\/\/localhost:3001\//], // solo APIs propias
    }),
  ],
});
```

Hay **dos CORS distintos** y fallan por separado:
1. Navegador -> collector: `cors.allowed_origins` del receiver.
2. Navegador -> API: la API permite `traceparent`, `tracestate` y `baggage` en `Access-Control-Allow-Headers`. Si falta, **se rompe la petición del usuario**, no solo el trace: desplegar este cambio en la API antes que el frontend.

Si usa axios o XHR: agregar también la instrumentación de XHR. No propagar headers a dominios de terceros.

**Faro (opcional)**: tiempos de carga y errores que vive la persona en su navegador. Usar `@grafana/faro-web-sdk` contra `http://localhost:8027/faro`, solo con las instrumentaciones de web vitals y de errores, y apagado por defecto. No agregar `@grafana/faro-web-tracing`: depende de `sdk-trace-web`, deprecado, y registra un segundo SDK.

### Colas y jobs

El contexto no cruza una cola solo. Si no hay instrumentación para esa librería, hacer `propagation.inject` en los datos del job y `propagation.extract` en el worker. En lotes o jobs diferidos usar span links en vez de padre-hijo.

### Spans manuales

Solo donde el waterfall muestre un hueco sin explicar (cálculo pesado, firma, generación de PDF). Nombre estable y de baja cardinalidad (`invoice.generate`, no `invoice.generate.8123`); registrar excepción, marcar estado de error y cerrar en `finally`.

## Fase 3 - Validación end-to-end

Generar un `trace_id` propio para saber cuál buscar:

```bash
TID=$(openssl rand -hex 16)
curl -s -H "traceparent: 00-$TID-00f067aa0ba902b7-01" http://localhost:3001/orders/1
sleep 20   # decision_wait + envío a Tempo
curl -s http://localhost:3200/api/v2/traces/$TID -H 'Accept: application/json' \
  | jq -r '.trace.resourceSpans[] | (.resource.attributes[] | select(.key=="service.name").value.stringValue) as $s | .scopeSpans[].spans[] | "\($s)\t\(.name)"'
```

Con este `curl` Grafana indica "root span not yet received": es normal, el padre es inventado. Después repetir **desde el navegador** (Playwright o a mano) y tomar el `trace_id` del header `traceparent` de la petición.

Checklist:
- [ ] Aparecen todos los servicios del mapa bajo el mismo `trace_id`
- [ ] Hay span de DB con `db.system.name` y `db.query.text` parametrizado, sin valores
- [ ] Los spans de servidor tienen `http.route` (`GET /orders/:id`)
- [ ] La raíz es el frontend al entrar desde el navegador
- [ ] Un error provocado sale con `status = error`
- [ ] `/health` no genera traces
- [ ] La app sigue respondiendo con el collector apagado
- [ ] El proceso termina con SIGTERM

TraceQL:

```
{ span:kind = server && duration > 500ms }
{ status = error }
{ resource.service.name = "web" } >> { span.db.system.name != nil }
{ span.db.system.name != nil } | quantile_over_time(duration, .95) by (span.db.query.text)
```

Entregar un dashboard base con p95 por ruta, tasa de error por servicio y consultas más lentas. Cerrar con una **lectura del trace real**: cuál operación domina el tiempo y qué revisar (N+1, llamadas en serie paralelizables, conexión nueva por request, huecos sin span).

## Fase 4 - Flame graph

Hay dos gráficos parecidos que responden preguntas distintas. No mezclarlos en una misma imagen:

| | Flame chart del trace | Flame graph de código |
|---|---|---|
| Pregunta | ¿Qué sistema tarda más en este request? | ¿Qué función tarda más dentro de un servicio? |
| Datos | Spans de Tempo | Profiler del proceso |
| Color | Un color por servicio, otro para su DB | Por función o módulo |
| Alcance | Todos los sistemas a la vez | Un proceso a la vez |

Orden: primero el del trace, para ubicar el servicio lento; después el de código, solo en ese servicio y solo si el hueco no se explica con sus spans.

### Flame chart del trace (todos los sistemas)

Grafana muestra el trace como waterfall. Para tener una imagen con bloques de color por sistema, guardar esto como `trace-flame.mjs` (Node 18+, sin dependencias) y correr `node trace-flame.mjs <trace_id> salida.html`. `TEMPO_URL` cambia el servidor.

```js
import { readFile, writeFile } from 'node:fs/promises';
const [src, out = 'trace-flame.html'] = process.argv.slice(2);
if (!src) throw new Error('Falta el trace_id o el archivo JSON');
const base = process.env.TEMPO_URL ?? 'http://127.0.0.1:3200';
let data;
if (/^[0-9a-f]{32}$/i.test(src)) {
  const res = await fetch(`${base}/api/v2/traces/${src}`, { headers: { Accept: 'application/json' } });
  if (!res.ok) throw new Error(`Tempo respondió ${res.status}`);
  data = await res.json();
} else data = JSON.parse(await readFile(src, 'utf8'));

const attr = (list, key) => list?.find((a) => a.key === key)?.value?.stringValue;
const raw = ((data.trace ?? data).resourceSpans ?? []).flatMap((r) =>
  r.scopeSpans.flatMap((s) => s.spans.map((x) => ({ x, service: attr(r.resource?.attributes, 'service.name') ?? '?' }))));
if (!raw.length) throw new Error('El trace no tiene spans');
const t0 = raw.reduce((m, { x }) => (BigInt(x.startTimeUnixNano) < m ? BigInt(x.startTimeUnixNano) : m), BigInt(raw[0].x.startTimeUnixNano));
const ms = (n) => Number(BigInt(n) - t0) / 1e6;
const spans = raw.map(({ x, service }) => {
  const db = attr(x.attributes, 'db.system.name') ?? attr(x.attributes, 'db.system');
  return { id: x.spanId, parent: x.parentSpanId, name: x.name, group: db ? `${service} · ${db}` : service,
    start: ms(x.startTimeUnixNano), end: ms(x.endTimeUnixNano), error: [2, 'STATUS_CODE_ERROR'].includes(x.status?.code), kids: [] };
});
const byId = new Map(spans.map((s) => [s.id, s]));
const roots = [];
for (const s of spans) (byId.get(s.parent)?.kids ?? roots).push(s);

// Una fila por nivel; los hermanos en paralelo bajan a la siguiente fila libre.
const rows = [];
const place = (s, min) => {
  let r = min;
  while (rows[r]?.some((o) => s.start < o.end && o.start < s.end)) r++;
  (rows[r] ??= []).push(s); s.row = r;
  s.kids.sort((a, b) => a.start - b.start).forEach((k) => place(k, r + 1));
};
roots.sort((a, b) => a.start - b.start).forEach((s) => place(s, 0));

// Tiempo propio = duración menos lo que cubren los hijos.
const own = new Map();
for (const s of spans) {
  let covered = 0, cursor = s.start;
  for (const k of s.kids) { const a = Math.max(k.start, cursor), b = Math.min(k.end, s.end); if (b > a) { covered += b - a; cursor = b; } }
  s.self = Math.max(0, s.end - s.start - covered);
  own.set(s.group, (own.get(s.group) ?? 0) + s.self);
}
const total = Math.max(...spans.map((s) => s.end)) || 1;
const palette = ['#2f6fb0', '#2e8b57', '#b5541c', '#7a4fb3', '#a83a6b', '#0f7c86', '#8a6d00', '#5a6472'];
const color = new Map([...own.keys()].map((g, i) => [g, palette[i % palette.length]]));
const esc = (t) => String(t).replace(/[&<>"]/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' })[c]);
const f = (n) => `${n.toFixed(n < 10 ? 1 : 0)} ms`;
const H = 34;
const bars = spans.map((s) => `<div class="b${s.error ? ' e' : ''}" title="${esc(`${s.group}\n${s.name}\n${f(s.end - s.start)} (propio ${f(s.self)})`)}" style="left:${(s.start / total) * 100}%;width:${Math.max(0.15, ((s.end - s.start) / total) * 100)}%;top:${s.row * H}px;background:${color.get(s.group)}">${esc(s.name)} · ${f(s.end - s.start)}</div>`).join('');
const legend = [...own].sort((a, b) => b[1] - a[1]).map(([g, v]) => `<li><i style="background:${color.get(g)}"></i>${esc(g)}: <b>${f(v)}</b> de tiempo propio</li>`).join('');
const axis = [0, 0.25, 0.5, 0.75, 1].map((p) => `<span>${f(total * p)}</span>`).join('');
await writeFile(out, `<!doctype html><html lang="es"><meta charset="utf-8"><meta name="viewport" content="width=device-width"><title>Flame chart del trace</title>
<style>body{font:14px system-ui;margin:20px;background:#fff;color:#1c2127}h1{font-size:20px;margin:0 0 4px}.a{display:flex;justify-content:space-between;color:#59636e;margin:16px 0 4px}.c{position:relative;height:${rows.length * H}px}.b{position:absolute;box-sizing:border-box;height:${H - 3}px;line-height:${H - 3}px;padding:0 6px;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;color:#fff;border-radius:3px}.e{outline:2px solid #d1242f;outline-offset:-2px}ul{list-style:none;padding:0;display:flex;flex-wrap:wrap;gap:8px 24px}i{display:inline-block;width:12px;height:12px;border-radius:2px;margin-right:6px}</style>
<h1>${esc(process.env.TITLE ?? 'Flame chart del trace')}</h1><div>${f(total)} en total, ${spans.length} spans. Más ancho = más tiempo. Borde rojo = error.</div><ul>${legend}</ul><div class="a">${axis}</div><div class="c">${bars}</div></html>`);
console.log(`${out}: ${spans.length} spans, ${f(total)}`);
```

- Solo junta sistemas que participan en el **mismo request**. Dos sistemas que no se llaman entre sí quedan en traces separados: sacar una imagen por flujo y compararlas, sin unirlas a mano.
- Elegir un request representativo, no el primero tras arrancar (mide el arranque en frío), y decir cuál se eligió.
- El tiempo propio por sistema puede sumar más que el total cuando hay llamadas en paralelo.
- Los nombres de span salen en la imagen: revisar datos personales antes de compartirla.

### Flame graph de código (un servicio)

- **.NET**: `dotnet tool install --global dotnet-trace` y `dotnet-trace collect -p <PID> --duration 00:00:00:30 --format Speedscope`, generando carga durante la captura. En Windows no pide administrador. El perfil por defecto mide tiempo de hilo, que incluye esperas, no solo CPU.
- **Node**: `node --cpu-prof`, y abrir el `.cpuprofile` en Chrome DevTools.
- **React**: pestaña Profiler de React DevTools; para el navegador completo, panel Performance de Chrome.
- **Continuo**: Grafana Pyroscope, que se integra con Tempo. En .NET sobre Windows está en vista previa pública (solo x64); revisar el estado actual antes de proponerlo.
- Abrir los archivos con Speedscope. No subir a servicios externos perfiles de sistemas con datos sensibles.
- **Dentro de Grafana sin Pyroscope**: el panel Flame graph acepta un frame en nested set (`level`, `value`, `self`, `label`, en orden depth-first). La fuente TestData, incluida en Grafana, lo carga con el escenario `raw_frame`. Es una captura fija: decirlo en el panel.
- **Cómo explicarlo**: cada bloque es una función, el ancho es el tiempo, y de izquierda a derecha no es el orden en que ocurrió. *Self* alto: la función es lenta. *Self* bajo y *Total* alto: es lento algo que ella llama.

## Diagnóstico

| Síntoma | Causa probable |
|---|---|
| No llega nada | Puerto y protocolo cruzados (4317 gRPC, 4318 HTTP); `localhost` dentro de un contenedor; `OTEL_SDK_DISABLED`. Agregar el exporter `debug` al collector y `OTEL_LOG_LEVEL=debug` en Node |
| Llega al collector y no a Tempo | Endpoint o TLS del exporter; o el sampling lo descartó |
| Dos traces en vez de uno | `traceparent` perdido: CORS, un proxy que filtra headers, cliente HTTP sin instrumentar, cola |
| Span de servidor sin ruta | ESM sin hook |
| Faltan spans de DB | SDK cargado tarde, driver no soportado o app empaquetada (marcar los drivers como external) |
| Spans duplicados | Dos SDK, o EF Core y SqlClient a la vez |
| Spans con padre inexistente | Filtrado de spans sueltos; un collector que decide sin ver el trace completo |
| Duraciones imposibles entre servicios | Relojes desincronizados (NTP) |

## Privacidad

- No registrar cuerpos, tokens, cookies, contraseñas, cédulas, correos ni notas. Identificar con IDs internos.
- Las consultas concatenadas filtran valores en `db.query.text`: parametrizarlas, que además corrige una inyección SQL.
- `url.path` y `url.query` pueden llevar identificadores personales: redactarlos en el collector.
- Revisar un trace real buscando datos personales antes de dar por cerrada la entrega.

## Paso a producción

Entregar como notas; ejecutar solo con aprobación.

- Tempo y Grafana sin exponer: red interna, o detrás del proxy con TLS y autenticación.
- El endpoint del navegador es público por naturaleza y CORS no es autenticación: exponer solo `/v1/traces` y `/v1/logs`, con rate limit y tamaño máximo.
- Bajar `baseline` a 5-20 %; errores y lentos se conservan siempre.
- `tail_sampling` exige que todos los spans de un trace lleguen al mismo collector. Con varias réplicas, poner delante el exporter `loadbalancing` por `traceID`.
- Definir retención y espacio en disco; con volumen alto, almacenamiento de objetos.
- Medir latencia y CPU con y sin instrumentación.
- VPS con Docker: mismo compose. Kubernetes: Collector por Helm u Operator; Tempo monolítico no se recomienda ahí en producción.
- Rollback: `OTEL_SDK_DISABLED=true` y reiniciar.

## Entregables

- `stack-report.md`
- Instrumentación por servicio y `.env.example` con las `OTEL_*`
- Carpeta `otel-local/` (script, `config/`, compose), sin `bin/`, `data/` ni secretos, y dashboard JSON
- Resultado de `node otel-local.mjs probar`
- Flame chart del trace validado (HTML y PNG), con un color por sistema
- `README.md`: cómo levantar, validar, apagar y diagnosticar, con un diagrama en Excalidraw (servicios -> collector -> Tempo -> Grafana), nunca Mermaid
- Evidencia: `trace_id` validado, servicios y spans encontrados, y qué quedó sin probar

Documentación en español, identificadores de código en inglés.