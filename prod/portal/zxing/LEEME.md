# Lector de códigos de barras (web)

Copia de [zxing-wasm](https://github.com/Sec-ant/zxing-wasm) 3.1.8 (licencia MIT).
La usa `mobile_scanner` en los navegadores que no traen lector propio (iPhone, Firefox).
Está copiada acá para no depender de un servidor ajeno.

- `lector.js` = `dist/iife/reader/index.js` + el bloque final que busca el `.wasm` en esta carpeta.
- `zxing_reader.wasm` = `dist/reader/zxing_reader.wasm`.

Al actualizar `mobile_scanner`, copiar la versión que diga su archivo
`lib/src/web/web_library_versions.dart`.
