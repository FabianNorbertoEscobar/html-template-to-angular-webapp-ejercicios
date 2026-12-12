# Portafolio – de template HTML a Angular

Ejercicio de migración de un template HTML5 de portafolio ([URKU / PIXEDEN v1.0.5](URKU-Portfolio-Template-HTML5-PIXEDEN-v.1.0.5)) a una web app en **Angular 13** (TypeScript, SCSS, Angular Router, HttpClient).

🔗 **Demo:** https://fabiannorbertoescobar.github.io/html-template-to-angular-webapp-ejercicios/

> **Estado actual:** Firebase dejó de responder, así que temporalmente los productos y el equipo se leen de JSON locales en `src/assets/data/` (copias de los exports en `src/assets/buckups/`). Para volver a Firebase, restaurar las URLs marcadas con `TEMPORAL` en `src/app/services/`.

## Historia y proceso del proyecto

Este proyecto vale más por el recorrido que por el resultado: muestra cómo un template HTML estático se convierte en una web app Angular con datos en la nube, y cómo se la mantiene viva cuando el backend desaparece.

> **Nota sobre la fuente:** el historial original de git quedó como un único commit (`4943d06`, 17/02/2022, "dejando listo para prod"). Las etapas 1 a 6 están reconstruidas a partir del código, la estructura de carpetas y la versión de Angular CLI (13.2.3, de febrero de 2022). Las etapas 7 a 9 están documentadas con certeza, porque ocurrieron con commits propios.

### Etapa 1 – El punto de partida: un template HTML5

Se parte de [URKU Portfolio Template](URKU-Portfolio-Template-HTML5-PIXEDEN-v.1.0.5) de Pixeden: un sitio estático con páginas sueltas (`index.html`, `about.html`, `portfolio-*.html`, `blog.html`, `contact.html`, etc.), su CSS (Aurora Pack y un tema propio) y JS. Cada página repite el mismo header y footer, y todo el contenido está escrito a mano en el HTML, con texto Lorem ipsum.

La carpeta original se conserva en el repo como referencia.

### Etapa 2 – Crear el proyecto Angular

Se genera la app con Angular CLI 13.2.3 (`ng new`, con rutas y SCSS, modo `strict`). Los estilos y scripts del template se copian a `src/assets/css` y `src/assets/js`, y se enlazan desde `src/index.html` en lugar de pasar por el pipeline de Angular. Así se conserva el aspecto original sin reescribir el CSS.

### Etapa 3 – Dividir el HTML en componentes

Lo que se repetía en todas las páginas pasa a componentes reutilizables:

- `shared/header` y `shared/footer`, que se montan una sola vez en `app.component.html` alrededor del `<router-outlet>`.
- Cada página del template que se migró se vuelve un componente de `pages/`: `portafolio` (home), `item` (detalle), `search` y `about`.

Los enlaces `*.html` se reemplazan por `routerLink`, y las rutas se definen en `app-routing.module.ts`. Se usa `useHash: true` para que funcione en un hosting estático sin configurar redirecciones, y `**` redirige a `home`.

### Etapa 4 – Sacar los datos del HTML

Lo que antes estaba escrito a mano pasa a ser datos:

- Se definen interfaces TypeScript (`InfoPage`, `Persona`, `Producto`, `ProductoDescripcion`).
- `InfoPaginaService` carga los datos del sitio (título, email, redes) desde `assets/data/data-page.json`, y el header y el footer los muestran con interpolación.
- Las listas se pintan con `*ngFor` en lugar de duplicar bloques de HTML.
- Se agrega un estado de carga (spinner "Cargando...") mientras llegan los datos.

### Etapa 5 – Un backend en la nube con Firebase

Para que el contenido no dependiera del código, se creó una **Firebase Realtime Database** (`portafolio-hmtl-to-angular`) que se consume por su API REST con `HttpClient`, sin SDK:

| Nodo | Uso |
| --- | --- |
| `/productos_idx` | Índice liviano para la galería y la búsqueda |
| `/productos/{id}` | Detalle completo de cada producto |
| `/equipo` | Integrantes de la página About |

Separar el índice del detalle evita descargar todos los textos para dibujar la galería. `ProductosService` además guarda el listado en memoria para que la búsqueda no vuelva a pedirlo.

Los datos se cargaron desde archivos JSON y quedaron exportados en `src/assets/buckups/`. Las fotos del equipo se alojaron en Firebase Storage.

### Etapa 6 – Detalle y búsqueda

- **Detalle:** `item` lee el parámetro `:id` de la ruta, pide `/productos/{id}` y usa el id también para armar la ruta de las imágenes (`assets/productos/{id}/main.jpg`, `pic-1.jpg`, `pic-2.jpg`).
- **Búsqueda:** el buscador del header navega a `/search/:termino`. El filtro corre en el cliente sobre el índice y compara título y categoría sin distinguir mayúsculas. Si el índice todavía no se cargó (por ejemplo, al entrar directo a la URL), primero lo pide y después filtra.

### Etapa 7 – Publicación en GitHub Pages (17/02/2022)

El commit `4943d06` ("dejando listo para prod") deja la app lista para publicar. La build de producción se genera en `docs/` y GitHub Pages sirve esa carpeta desde `main`. Como el router usa hash y los recursos son relativos, no hace falta tocar nada del servidor. El comando está en la sección [Deploy](#deploy-github-pages).

### Etapa 8 – Cuando el backend se cae (12/12/2026)

Años después, la demo mostraba el header y el footer pero la galería se quedaba en "Cargando..." para siempre. El diagnóstico:

- Lo que cargaba bien era lo local (`data-page.json`), y lo que fallaba era todo lo que venía de Firebase. La causa más probable es que la base fue eliminada o que sus reglas de lectura vencieron, algo habitual en bases de prueba antiguas. (No se pudo comprobar directamente, porque no hubo acceso a la consola de Firebase.)
- El código no manejaba errores: sin callback de error, `cargando` nunca pasaba a `false`.

La solución fue **mockear el backend** con los exports que ya estaban en el repo:

1. Se copiaron los datos a `src/assets/data/` (`productos_idx.json`, `productos.json`, `equipo.json`).
2. Los servicios pasaron a leer esos archivos con `HttpClient`, que sigue siendo una llamada HTTP. Por eso el resto de la app no cambió.
3. `getProducto(id)` ahora toma la entrada de `productos.json` con `map`, que replica el nodo `/productos/{id}`.
4. `equipo.json` conserva el wrapper `{ "equipo": [...] }` del export, y el servicio lo desenvuelve.
5. Se agregó manejo de error: si falla la carga, el spinner se apaga en lugar de quedar girando.
6. Se corrigió un dato (`project-1.jpg` pasó a `project-1`, porque la plantilla ya agrega `.jpg`).
7. Cada cambio está marcado con un comentario `TEMPORAL` junto a la URL original de Firebase, para poder revertirlo.

Además se regeneró `docs/` y se hizo push a `main`.

### Etapa 9 – Contenido real en vez de Lorem ipsum (12/12/2026)

- Se revisaron las 15 imágenes de producto: son mockups de diseño (papelería, packaging, ropa, accesorios, apps y web). Con eso, y con los títulos, se reescribieron `desc1`, `desc2` y `resumen` de cada producto, conservando los subtítulos originales.
- Se reescribieron los textos del About sin inventar clientes ni datos personales.
- Se corrigió el botón del About, que apuntaba a `portfolio.html`, un archivo del template original que no existe en la app. Ahora es `routerLink="/home"`.

### Cómo volver a un backend en la nube

Cuando exista una base nueva (Firebase u otro servicio), el cambio es pequeño y no toca los componentes:

1. Importar `src/assets/buckups/*.json` (o los `data/`) en la base nueva, respetando los nodos `productos_idx`, `productos` y `equipo`.
2. Dejar reglas de lectura públicas para esos nodos.
3. En `src/app/services/`, reemplazar las URLs marcadas con `TEMPORAL` por las de la base nueva, y quitar el `.equipo` del servicio de info si la base devuelve el arreglo directo.
4. Para que la app resista otra caída, se puede mantener el JSON local como respaldo si la llamada falla.

### Pendientes y deuda conocida

- Las fotos del equipo siguen apuntando a Firebase Storage y probablemente no cargan.
- La página de detalle muestra un cliente, una web y una fecha de ejemplo ("Agency Design Studio", "12 August, 2015").
- Hay dos exports de Firebase en `buckups/`, y el equipo de los exports tiene textos de ejemplo.
- Faltan tests: los `.spec.ts` son los generados por el CLI.
- Angular 13 y Node 14/16 están desactualizados.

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
