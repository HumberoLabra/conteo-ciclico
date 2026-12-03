# conteo-ciclico

Página de conteo cíclico para celulares.

- Lee códigos de barras con la cámara del celular y genera un archivo Excel con el conteo.
- No envía datos a ningún servidor: todo se procesa en el celular (la página bloquea conexiones externas).
- Solo contiene el catálogo de códigos de barras y descripciones; no incluye existencias, costos ni ventas.
- Cada celular se configura con la clave de su tienda (código QR de la página de oficina). El archivo del conteo sale cifrado (.cic) y solo oficina lo abre.
- `ciclico.json`: cíclico del día (muebles de cada tienda con artículo y existencia, sin costos), cifrado por tienda. Lo genera la página de oficina cada mañana y se sube aquí reemplazando el anterior. Con él, el celular arma solo el 2º conteo (misma persona) y el 3º (otra persona) y manda un solo archivo con los tres conteos.
