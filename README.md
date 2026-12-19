# EZKANDA · Catálogo técnico

Web estática publicada en https://catalogo.ataigestion.com (Netlify).
Cada cambio en la rama `main` se publica solo.

- `index.html`: la página. `PEDIDOS = false` = modo solo consulta.
- `products.json`: referencias (sin precios).
- `montaje.json`, `img/`, `pdf/`: manuales, fichas y fotos.

## Publicación

Netlify publica automáticamente cada push a `main` (sin compilación, ver `netlify.toml`).
Los precios NO van en este repositorio: es público.
