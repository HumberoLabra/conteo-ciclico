# conteo-ciclico

Página de conteo cíclico para celulares.

- Lee códigos de barras con la cámara del celular y genera un archivo Excel con el conteo.
- No envía datos a ningún servidor: todo se procesa en el celular (la página bloquea conexiones externas).
- Solo contiene el catálogo de códigos de barras y descripciones; no incluye existencias, costos ni ventas.
- Cada celular se configura con la clave de su tienda (código QR de la página de oficina). El archivo del conteo sale cifrado (.cic) y solo oficina lo abre.
- `recuentos.json`: listas del 2º y 3º conteo, cifradas por tienda. Lo genera la página de oficina y se sube aquí reemplazando el anterior.
