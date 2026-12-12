# Portafolio – de template HTML a Angular

Ejercicio de migración de un template HTML5 de portafolio ([URKU / PIXEDEN v1.0.5](URKU-Portfolio-Template-HTML5-PIXEDEN-v.1.0.5)) a una web app en **Angular 13** (TypeScript, SCSS, Angular Router, HttpClient).

🔗 **Demo:** https://fabiannorbertoescobar.github.io/html-template-to-angular-webapp-ejercicios/

> **Estado actual:** Firebase dejó de responder, así que temporalmente los productos y el equipo se leen de JSON locales en `src/assets/data/` (copias de los exports en `src/assets/buckups/`). Para volver a Firebase, restaurar las URLs marcadas con `TEMPORAL` en `src/app/services/`.

## Funcionalidades

- **Home (`#/home`)**: galería masonry de productos con loader mientras se cargan.
- **Detalle (`#/item/:id`)**: título, categoría, resumen y descripciones de un producto.
- **Búsqueda (`#/search/:termino`)**: filtra productos por título o categoría (sin distinguir mayúsculas), desde el buscador del header.
- **About (`#/about`)**: equipo de trabajo.
- Header y footer compartidos, con datos del sitio (nombre, email, redes) tomados de `assets/data/data-page.json`.
- Cualquier ruta desconocida redirige a `home`.

## Stack

Angular 13.2 · RxJS 7.5 · TypeScript 4.5 · Karma/Jasmine · CSS del template (Aurora Pack).

## Estructura

```
src/
├── app/
│   ├── app-routing.module.ts   # rutas (useHash: true)
│   ├── interfaces/             # InfoPage, Persona, Producto, ProductoDescripcion
│   ├── pages/                  # portafolio (home), item, search, about
│   ├── services/
│   │   ├── info-pagina.service.ts  # info del sitio (JSON local) + equipo
│   │   └── productos.service.ts    # listado, detalle y búsqueda
│   └── shared/                 # header y footer
└── assets/                     # CSS/JS del template, imágenes, data-page.json
docs/                           # build de producción servido por GitHub Pages
URKU-Portfolio-Template-.../    # template HTML original de referencia
```

### Origen de datos

| Dato | Fuente |
| --- | --- |
| Info del sitio | `src/assets/data/data-page.json` |
| Listado de productos | `src/assets/data/productos_idx.json` (antes Firebase `/productos_idx.json`) |
| Detalle de producto | `src/assets/data/productos.json` (antes Firebase `/productos/{id}.json`) |
| Equipo | `src/assets/data/equipo.json` (antes Firebase `/equipo.json`) |

Base Firebase original: `https://portafolio-hmtl-to-angular-default-rtdb.firebaseio.com`. Las imágenes de productos están en `src/assets/productos/`.

## Desarrollo

Requisitos: Node 14/16 y npm.

```bash
npm install
npm start        # http://localhost:4200
npm test         # tests unitarios (Karma)
npm run build    # build en dist/
```

## Deploy (GitHub Pages)

GitHub Pages sirve la carpeta `docs/` de la rama `main`. Para actualizar el deploy:

```bash
npx ng build --output-path docs
git add docs && git commit -m "deploy" && git push
```

El router usa hash (`#/home`), por lo que no hace falta configurar redirecciones en el servidor.
