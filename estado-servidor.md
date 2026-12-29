# Estado del servidor, versión 1

Lo escribe `murta-servidor` (repositorio `panel-proxmox`) y lo lee la barra
(repositorio `escritorio`).

- Archivo: `/run/murta/servidor`, texto UTF-8 de hasta 1 KiB, una línea
  `clave=valor` por dato.
- Quien escribe reemplaza el archivo entero de una vez (archivo temporal y
  cambio de nombre).
- Si el archivo no existe, no se sabe nada del servidor y no se muestra.

| Clave | Valor |
|---|---|
| `version` | `1` |
| `estado` | `ok`: responde. `caido`: no responde desde este equipo. `viejo`: no hay red |
| `minutos` | Solo con `estado=viejo`: hace cuántos minutos respondió por última vez |

`caido` no distingue un servidor apagado de una red que no deja llegar a él.

## Cómo crece sin romper

Quien lee ignora las claves que no conoce. Un dato nuevo va en una clave nueva
(por ejemplo `problema=` cuando el servidor responde pero una máquina está
colgada), sin cambiar los valores de `estado`. Cambiar el significado de algo
existente pide una versión 2.
