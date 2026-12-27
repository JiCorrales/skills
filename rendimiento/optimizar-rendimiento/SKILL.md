---
name: "optimizar-rendimiento"
description: "Optimiza un sistema de principio a fin: mide, estresa, diagnostica, corrige lo aprobado y compara antes y después. Usar al pedir hacer todo el proceso de rendimiento, no un solo paso."
---

# Optimizar el rendimiento de un sistema

Orquesta tres skills. **No repite lo que ellos explican**: en cada paso, cargar el skill y seguir sus reglas.

| Paso | Skill | Deja listo |
|---|---|---|
| 1. Medir | `otel-distributed-tracing` | Herramientas instaladas, app con trazas y métricas, línea base |
| 2. Estresar | `estresar-sistema` | Cuánto aguanta y los `trace_id` de cada corrida |
| 3. Diagnosticar | `diagnosticar-rendimiento` | Lista ordenada de qué corregir, con evidencia |
| 4. Corregir | ninguno | Un cambio por vez, solo lo que la persona aprobó |
| 5. Comparar | `estresar-sistema` y `diagnosticar-rendimiento` | Tabla de antes y después |

**Terminado** significa: hay números de antes y después de la misma prueba, o la persona decidió parar después del diagnóstico. Una lista de ideas sin medir no cuenta.

Si falta uno de los tres skills, decir cuál y qué parte queda sin hacer. No improvisar su contenido.

## Antes de empezar

1. Buscar `rendimiento/estado.md` en la carpeta de trabajo. Si existe, continuar desde ahí y no repetir pasos.
2. Leer el repo. Después preguntar **todo junto y una sola vez** lo que no se pueda leer:
   - Qué se siente lento o qué momento preocupa (inicio de un examen, cierre de mes).
   - Contra cuál base se puede cargar y quién más la usa.
   - Qué es aceptable. Si no hay respuesta: p95 < 500 ms y menos de 1 % de errores, como supuesto.
   - Si hace falta iniciar sesión: con cuál usuario de prueba y cuántos ingresos se permiten.
3. Decir en pocas líneas qué se va a hacer, qué se instala y qué no se va a tocar.

Explicar cada herramienta la primera vez que aparece, en una frase. Quien lo pide puede no conocerlas.

## Dónde parar y pedir permiso

Un sí cubre solo lo que se preguntó. No pasar por alto estos puntos aunque se haya pedido "hacé todo":

| Antes de | Se pide |
|---|---|
| Instalar | Qué se baja, cuánto ocupa y dónde queda |
| La primera carga | Base, ritmo máximo y duración |
| Iniciar sesión o escribir | Cuál usuario, cuántas veces y qué fila deja |
| Corregir código | Cuáles puntos de la lista |
| Subir el ritmo más allá de lo aprobado | Nuevo máximo |

Leer código, medir en local y analizar trazas no necesitan permiso. Mientras se espera una respuesta, avanzar en lo que no dependa de ella.

## Recorrido

1. **Medir** hasta validar una traza real. Sin eso, el paso 3 no tiene datos. Si ya hay telemetría, comprobar que funciona y seguir.
2. **Estresar**: `smoke`, `load` y `stress`. Guardar también los ids y el orden de una respuesta de cada ruta: sirven para probar que el arreglo no cambia el resultado.
3. **Diagnosticar** con los traces de `load` y de `stress`. Mostrar como máximo cinco puntos y recomendar por cuál empezar.
4. **Corregir** en una rama aparte, un punto por vez, con las pruebas del repo en verde.
5. **Comparar** con la misma prueba: mismo config, base, máquina, perfil y versión de la telemetría. La única diferencia debe ser el arreglo. Comprobar primero que las respuestas sean iguales.
6. Si no se cumple lo acordado, volver al paso 3: al quitar un cuello de botella aparece el siguiente. Parar al cumplirlo, o cuando la mejora sea menor que la diferencia entre dos corridas iguales.

Mientras corre una carga, nadie compila ni mide en esa máquina. Si pasa, repetir esos escalones y marcar los originales como contaminados.

## Estado

Actualizar `rendimiento/estado.md` al cerrar cada paso, sin credenciales ni datos personales:

```markdown
# Rendimiento: <sistema>

Paso actual: <1 a 5>
Límites acordados: <p95, errores, ritmo>
Permisos: <qué se aprobó, quién, cuándo y hasta dónde>
Entorno: <máquina, base, compilación, volumen de datos>

| Corrida | Commit | Perfil | p50 | p95 | Atendidas/s | Errores | Consultas por petición | Archivo |
|---|---|---|---|---|---|---|---|---|

Pendiente: <qué falta y de quién depende>
```

Fijar rutas de archivos, puertos y nombres de servicio ahí, para que otra persona u otra sesión pueda continuar.

## Entrega

En este orden y en palabras sencillas:

1. **Resultado en una línea:** "La lista pasó de X a Y ms con la misma carga", o "no mejoró".
2. Tabla de antes y después.
3. Qué se corrigió y dónde se revisa.
4. Qué sigue, si vale la pena, y qué no se pudo medir.
5. Qué quedó instalado o encendido y cómo apagarlo.

Si se detuvo la prueba antes de encontrar el límite, decir hasta cuánto se probó. No prometer capacidad de producción con números de una PC de desarrollo.