# Rifa con destino a México

Página de la rifa: muestra el afiche con los puestos vendidos marcados con un avioncito y permite guardar la imagen para compartir.

- `index.html`: la página.
- `afiche.jpg`: plantilla original del afiche, usada para generar la imagen.
- `data.json`: los puestos vendidos (nombre, celular, si pagó). La página lo actualiza sola cuando se administra.

## Administrar

1. Abre la página y toca **Administrar**.
2. Pega una clave de GitHub (token *fine-grained*) que tenga acceso solo a este repo con permiso **Contents: Read and write**.
3. Toca los números para venderlos o marcar pagos; cada cambio se guarda en `data.json`.
