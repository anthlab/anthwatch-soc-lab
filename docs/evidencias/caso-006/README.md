# Evidencia seleccionada · Caso 006

El archivo [cronologia.csv](cronologia.csv) es una **transcripción manual de campos** visibles en las salidas de Wazuh del 8 de diciembre de 2026, no una copia byte a byte de `alerts.json`. Se han seleccionado alertas de `anthwatch-server` para mostrar el flujo de detección sin publicar registros completos ni credenciales.

**Trazabilidad:** los IDs de petición sirven para cotejar las respuestas HTTP con los eventos `events.jsonl` y `alerts.json` en el laboratorio original. Las capturas y registros originales deben conservarse localmente, revisarse antes de publicarse y, si se publican en el futuro, acompañarse de sus hashes SHA-256 reales.

**Límites:** no se publican credenciales de laboratorio, cookies ni tokens. La IP Docker `172.18.0.2` no permite atribuir el origen real de la petición. La regla `110503` es un rechazo de validación, no un detector específico de SQLi.
