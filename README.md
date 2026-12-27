# Skills

Mis skills de Claude, en carpetas por tema.

## Rendimiento

Tres pasos, en este orden, y un skill que los recorre todos. Sirven para cualquier aplicación, en Windows o Linux.

| Paso | Skill | Para qué |
|---|---|---|
| 1. Medir | [otel-distributed-tracing](rendimiento/otel-distributed-tracing/SKILL.md) | Instala OpenTelemetry y Grafana, y deja trazas, métricas, logs y flame graphs |
| 2. Estresar | [estresar-sistema](rendimiento/estresar-sistema/SKILL.md) | Prueba de carga con k6: cuánto aguanta y dónde deja de cumplir |
| 3. Diagnosticar | [diagnosticar-rendimiento](rendimiento/diagnosticar-rendimiento/SKILL.md) | Lista priorizada de qué corregir, con evidencia |
| Todo el proceso | [optimizar-rendimiento](rendimiento/optimizar-rendimiento/SKILL.md) | Usa los tres, corrige lo aprobado y compara antes y después |

## Instalar en Claude Code

Claude Code busca cada skill en `~/.claude/skills/<skill>/`, sin la carpeta del tema. Estos comandos, desde la raíz del repo, copian todos y reemplazan los archivos que ya existan con el mismo nombre.

Linux:

```bash
mkdir -p ~/.claude/skills && cp -r */*/ ~/.claude/skills/
```

Windows (PowerShell):

```powershell
$dest = "$HOME\.claude\skills"
New-Item -ItemType Directory -Force $dest | Out-Null
Get-ChildItem -Directory | Get-ChildItem -Directory | Copy-Item -Destination $dest -Recurse -Force
```

Los cambios de este repo no llegan solos a claude.ai ni a las computadoras: hay que volver a copiar.

## Agregar un skill

1. Guardarlo en `<tema>/<nombre-del-skill>/SKILL.md`, con `name` y `description` al inicio.
2. Sumarlo a la tabla de su tema en este archivo.
3. Revisar que no lleve contraseñas, tokens ni nombres de servidores internos.
