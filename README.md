# omoran-portafolio
Mi portafolio personal

## Páginas privadas

- `videos-para-ver/` está protegida con **Cloudflare Access** (Zero Trust › Aplicaciones › "Videos para ver (privado)").
  Solo entran los correos de la política "Solo Oscar", con un código de un solo uso enviado por correo.
  Cubre `oscarmorantrejo.com`, `omoran-portafolio.pages.dev` y sus vistas previas `*.omoran-portafolio.pages.dev`.
  Además tiene `noindex` y está bloqueada en `robots.txt`.
- Para dar acceso a alguien más, agregar su correo en esa política; no hace falta tocar el código.

## Documentos de clientes

- Las propuestas, reportes y planes para clientes llevan `noindex, nofollow` y no se enlazan desde el portafolio.
- Un cliente con documentos recurrentes tiene su carpeta: `/<cliente>/` es un índice y cada documento va en una subcarpeta con su tipo y periodo. Ejemplo: `clientes/espeled/` → `clientes/espeled/reporte-abr-2026/` y `clientes/espeled/plan-dic-2026-ene-2027/`. Al agregar un documento, sumarlo al índice del cliente.

## Redirecciones

- `_redirects` (en la raíz) son redirecciones de Cloudflare Pages. Si se mueve una página que ya se envió a un cliente, agregar ahí un 301 del enlace viejo al nuevo y no borrarlo.

## Juegos personales

- `juegos/islas-del-cielo/`: juego 3D para el sobrino de Oscar. `noindex` y sin enlaces desde el portafolio. Se genera en `OscarMoran/Videojuegos/Aventura3D/` (no editarlo aquí): copiar `dist/index.html` y `dist/LICENCIA-three.txt`.
- `juegos/orbita/`: «Órbita: Explorador de Mundos», para el mismo sobrino. Se genera en `OscarMoran/Videojuegos/ExploradorDeMundos/` (no editarlo aquí): copiar `dist/index.html`, `dist/LICENCIA-three.txt` y `dist/LICENCIA-estrellas.txt`.
- `juegos/isla-de-bloques/`: primer juego (2D). Copia exacta de `OscarMoran/Videojuegos/IslaDeBloques/index.html`; el original no se modifica. El `noindex` de `/juegos/*` está en `_headers`.
