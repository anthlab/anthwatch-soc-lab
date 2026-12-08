# Caso 006 · Pruebas web sobre Vigía y detección con Wazuh

[Índice de documentación](../README.md) · [Código de Vigía](https://github.com/anthlab/vigia-anthwatch)

## Resumen

- **Objetivo:** comprobar qué registra Anthwatch ante intentos de autenticación, limitación de peticiones y acceso a una incidencia de otra cuenta.
- **Método:** pruebas controladas contra mi aplicación Vigía, instalada en `anthwatch-server`, desde `anthwatch-client`; contraste de respuestas HTTP con las alertas del manager.
- **Resultado:** alertas reales `110501` (`login_failed`), `110506` (`rate_limited`) y `110502` (`access_denied`); respuestas HTTP 401, 429 y 404, respectivamente.
- **Límites:** Hydra dio un falso positivo, no comprobé acceso correcto no autorizado y las reglas de validación **no** son detectores específicos de SQL Injection.

## Contexto y alcance

Realicé las pruebas el **8 de diciembre de 2026**, en un laboratorio propio y autorizado. La primera parte del proyecto final de clase, PPS, se trabajó el 1 de diciembre; los eventos analizados aquí son del día 8, no del 2 ni del 3.

| Equipo | IP host-only | Función |
| --- | --- | --- |
| `anthwatch-client` | `192.168.56.101` | Peticiones y herramientas de prueba |
| `anthwatch-server` | `192.168.56.102` | Vigía (FastAPI, SQLite, Docker y Nginx), agente Wazuh 001 |
| `anthwatch-wazuh` | `192.168.56.103` | Wazuh 4.14.9, manager e indexación |

Tras el endurecimiento de PPS, el backend FastAPI solo está expuesto dentro de la red de Docker; Nginx publica `127.0.0.1:8080` en la VM. Accedí con un túnel SSH a ese puerto. Vigía registra en `/home/anthlab/vigia/logs/events.jsonl`, que el agente lee con `log_format=json`. El decodificador JSON de Wazuh extrae `app`, `event`, `srcip` y `request_id`. La IP `172.18.0.2` vista en Vigía corresponde a la red del proxy Docker, **no demuestra la IP de origen del usuario**.

## Reglas y validación

Adapté el [archivo de reglas de Vigía](../../rules/vigia_rules.xml) desde el [repositorio de la aplicación](https://github.com/anthlab/vigia-anthwatch/blob/main/wazuh/vigia_rules.xml). Antes de instalarlo comprobé que el rango estuviera libre, ejecuté `wazuh-analysisd -t` y después `wazuh-logtest`:

| ID | Nivel | Evento | Qué significa |
| --- | ---: | --- | --- |
| `110500` | 3 | evento genérico `vigia` | El manager reconoce registros de la aplicación |
| `110501` | 5 | `login_failed` | Login rechazado |
| `110506` | 5 | `rate_limited` | La aplicación aplicó un límite |
| `110502` | 6 | `access_denied` | Recurso inexistente o no autorizado |
| `110503` | 3 | `validation_failed` | Entrada incorrecta; no equivale por sí misma a un ataque |

El evento sintético `login_failed` activó `110501` en `wazuh-logtest`. Después comprobé la **ingesta real**: el manager emitió alertas del agente `001`, con `location=/home/anthlab/vigia/logs/events.jsonl`. No confundí la prueba aislada de `logtest` con la recepción de un evento desde el agente.

## Cronología de las pruebas

Las horas de la columna izquierda están en **UTC**, tal como aparecen en `alerts.json`; España peninsular estaba en **CET (UTC+1)**. La [transcripción de campos seleccionados](../evidencias/caso-006/cronologia.csv) no sustituye al JSON original del manager.

| Hora UTC | Observado | Interpretación / contexto de la prueba |
| --- | --- | --- |
| 17:52:25 | `110501`, `login_failed`; respuesta manual HTTP 401 a `/api/login` | Mi comprobación previa de credenciales incorrectas |
| 17:57:51–17:57:58 | Varias alertas `110501` | Coinciden con la ejecución local de Hydra; **la regla no identifica a Hydra** |
| 17:57:58 | Primera alerta `110506`, `rate_limited` | El limitador ya estaba activo antes del bucle de nueve solicitudes `curl` |
| 17:59:25–17:59:33 | Nuevas alertas `110506`; las nueve respuestas observadas con `curl` fueron HTTP 429 | Solicitudes posteriores rechazadas; **no** originaron el primer bloqueo |
| 18:23:49 | `110501`, `login_failed` | Corresponde a mi prueba con una comilla simple en el correo (HTTP 401 a las 18:23:47) |
| 18:24–18:27 | `110503`, `validation_failed` | Entradas rechazadas por validación, no detecciones SQLi |
| 18:32:52 | `110502`, `access_denied`, `resource=incidents`, `resource_id=8` | La cuenta de prueba `prueba456` recibió HTTP 404 al consultar la incidencia 8 de `prueba123` |

## Autenticación y rate limiting

Primero probé `POST /api/login` con credenciales ficticias y recibí HTTP 401. El campo `x-request-id` de la respuesta coincidía con el `request_id` recogido por Wazuh.

Después lancé Hydra con un diccionario corto. Mostró errores al interpretar el HTTP 401 de esta API JSON y terminó anunciando `1 valid password found` para `Password123!`. **No lo considero una contraseña recuperada**: la salida incluye errores de interpretación y no encontré alertas `110504` (`login_ok`) del agente durante la ventana filtrada de las 17:50–17:59 UTC. Esta ausencia no descarta cualquier login fuera del filtro. Las contraseñas que aparecen en la prueba son ficticias.

En una comprobación posterior envié nueve solicitudes con `curl`: **las nueve devolvieron HTTP 429**. El manager emitió `110506`. Como la primera alerta de limitación era anterior a ese bucle, no atribuyo la activación del límite al noveno intento ni a ese bucle.

## SQL Injection e IDOR: controles comprobados

- **SQLi:** una comilla simple en el correo devolvió 401 y la condición `' OR '1'='1` devolvió 422 por formato inválido. Creé una incidencia cuyo título era `' UNION SELECT 1,2,3 --` y Vigía la almacenó como texto. En el código revisé consultas SQLite parametrizadas (`?`). No encontré SQLi en estas operaciones, pero fueron pocas entradas y no equivalen a auditar todas las consultas. `110501` y `110503` registran autenticación o validación, **no** una firma SQLi.
- **IDOR:** con la cuenta `prueba456` solicité `GET /api/incidents/8`, recurso de `prueba123`. Obtuve `404 {"detail":"Recurso no disponible."}`. El manager generó `110502` para el recurso 8. Solo comprobé **lectura GET**, no escritura ni borrado; el 404 no prueba por sí solo todos los controles de autorización.
- **Enumeración:** `ffuf` con 16 rutas identificó `/health` (200), `/zona-privada` (403) y `/static` (307); el resto del diccionario dio 404. El 403 de `/zona-privada` corresponde al control de Nginx añadido en PPS. No he validado una regla de detección específica para enumeración.

## Triaje y respuesta

**Clasificación:** simulación autorizada de intentos repetidos de autenticación y prueba de acceso horizontal no permitido. **Impacto observado:** autenticaciones rechazadas, limitación de peticiones y una lectura ajena denegada; no hay evidencia de compromiso en las pruebas revisadas.

Si sucediera fuera del laboratorio, contrastaría primero `request_id`, agente, usuario, ruta, marcas de tiempo y registros de Nginx. Contendría la fuente o limitaría el acceso sin bloquear indiscriminadamente usuarios legítimos. Revisaría si hay sesiones sospechosas, restablecería credenciales afectadas y revocaría sesiones si correspondiera, verificaría la recuperación con nuevas pruebas autorizadas y reforzaría MFA, registros de origen fiables y alertas por secuencias repetidas. Estas medidas **son propuestas**, no cambios ejecutados durante el caso.

## Evidencias y procedencia

Las pruebas se realizaron en mis tres VMs el 8/12/2026. Guardé capturas de la terminal, de Firefox y de las alertas: código 401, salida de Hydra con el falso positivo, nueve 429, reglas `110501`/`110506`, entrada SQL como texto y GET IDOR con `404` y `110502`.

Publico aquí un [extracto tabular de campos observados](../evidencias/caso-006/cronologia.csv) sin contraseñas, cookies, tokens ni cuerpos de formularios. **Es una transcripción de las salidas revisadas, no un archivo `alerts.json` original ni un export íntegro**. Los originales y capturas no se han publicado en este repositorio en esta actualización; puedo incorporarlos tras revisar los datos sensibles. El XML de reglas procede del proyecto [Vigía](https://github.com/anthlab/vigia-anthwatch), y fue validado en mi manager antes de usarlo.

No usé Nmap, Gobuster o Burp en esta ejecución; el reconocimiento web se hizo con `curl` y `ffuf`.
