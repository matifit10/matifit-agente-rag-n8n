# Evidencia de pruebas HTTP

Transcripción de los resultados observados en Terminal el 17/12/2026. No es una captura ni un archivo de ejecución automatizado. Se omiten las cabeceras, cookies, URL personal de la instancia y el valor de la clave.

## Autenticación incorrecta
```text
HTTP 403
Authorization data is wrong!
```

## Consulta comercial mediante URL de prueba
```json
{"reply":"Hola! MatiFit ofrece servicios de entrenamiento y acompañamiento fitness, y también planes de entrenamiento personalizados. Si querés, te cuento más sobre el Reto de 21 días o sobre cómo empezar.","action":"RESPONDER","source":"webhook"}
```
HTTP 200.

## Validación de mensaje vacío
```json
{"reply":"¡Hola! Tu mensaje llegó vacío. ¿Me contás en qué te puedo ayudar con MatiFit?","action":"ACLARAR","source":"webhook"}
```
HTTP 400.

## Consulta comercial en producción (workflow publicado)
```json
{"reply":"MatiFit ofrece servicios de entrenamiento y acompañamiento fitness, además de planes de entrenamiento personalizados. También cuenta con un Reto de 21 días. Si querés, te puedo contar cómo pedir más info o contacto con Mati.","action":"RESPONDER","source":"webhook"}
```
HTTP 200. Se utilizó el endpoint de producción, no el de prueba ni la ejecución manual del editor.
