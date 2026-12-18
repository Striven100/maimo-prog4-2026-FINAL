# Guía del código y preparación para la defensa

## Portfolio web personal e interactivo - Tobías Mislej

Esta guía explica el proyecto con un lenguaje pensado para la defensa oral. No busca memorizar cada línea, sino comprender qué responsabilidad tiene cada capa, cómo viajan los datos y dónde realizar una modificación menor sin romper el sistema.

Repositorio: <https://github.com/Striven100/maimo-prog4-2026-FINAL>

Portfolio: <https://maimo-prog4-2026-final-4tyb.vercel.app/>

---

## 1. El proyecto en una frase

Astro genera la interfaz a partir de una fuente dinámica; los componentes muestran el contenido; JavaScript controla las interacciones; las rutas API validan los formularios; y el repositorio guarda los cambios en JSON local o Vercel Blob.

### Modelo mental de cinco capas

| Capa | Pregunta que responde | Archivos principales |
|---|---|---|
| Presentación | ¿Qué HTML ve la persona? | `src/pages/*.astro`, `src/components/*.astro` |
| Interacción | ¿Qué cambia al hacer clic, filtrar o desplazarse? | `src/scripts/page.js`, `src/scripts/admin.js` |
| API | ¿Qué solicitud recibe el servidor? | `src/pages/api/**/*.js` |
| Lógica de datos | ¿Cómo se valida, ordena y modifica el contenido? | `src/server/*.js` |
| Persistencia | ¿Dónde quedan guardados los cambios? | `data/portfolio.json` o Vercel Blob |

### Esquema general

```mermaid
flowchart LR
    A[Persona] --> B[Página Astro]
    B --> C[Componentes]
    C --> D[page.js]
    B --> E[getPublicPortfolio]
    F[Panel admin] --> G[admin.js]
    G --> H[Rutas API]
    H --> I[Normalizadores]
    I --> J[Repositorio]
    E --> J
    J --> K{Entorno}
    K --> L[JSON local]
    K --> M[Vercel Blob]
```

La portada no consulta la API desde el navegador. Como Astro se ejecuta en el servidor, `index.astro` llama directamente a `getPublicPortfolio()` antes de generar el HTML. La API se utiliza principalmente para el panel de administración y para exponer contenido público en formato JSON.

---

## 2. Mapa simplificado de carpetas

```text
src/
├── pages/                 Páginas y endpoints
│   ├── index.astro        Portada completa
│   ├── trabajos/          Archivo y páginas por slug
│   ├── admin.astro        Editor privado
│   └── api/               Rutas GET, POST, PUT y DELETE
├── components/            Bloques reutilizables
├── scripts/               Comportamiento en el navegador
├── server/                Validación, CRUD y persistencia
├── styles/global.css      Sistema visual y responsive
└── layouts/BaseLayout.astro

data/portfolio.json        Base inicial y respaldo local
public/                    Imágenes, PDFs e íconos públicos
scripts/validate-content.mjs
```

### Regla práctica para encontrar un problema

- Si el contenido está mal escrito: revisar el editor o `data/portfolio.json`.
- Si el HTML aparece en el lugar incorrecto: revisar la página o el componente Astro.
- Si un clic no responde: revisar `src/scripts/page.js` o `admin.js`.
- Si guardar devuelve un error: revisar la ruta API, el normalizador y el repositorio.
- Si el cambio no persiste en Vercel: revisar `storage.service.js` y la conexión con Blob.
- Si se rompe sólo en celular: revisar los `@media` de `global.css`.

---

## 3. Qué sucede cuando se abre la portada

Archivo principal: `src/pages/index.astro`.

### Paso 1 - leer los datos

```js
const database = await getPublicPortfolio();
```

Astro espera el resultado antes de construir la página. `database` contiene perfil, contacto, proyectos, experiencias, habilidades, herramientas, formación e intereses.

### Paso 2 - combinar y preparar contenido

```js
const profile = { ...database.profile, ...database.contact };
const site = {
  heroLine: "Diseño experiencias",
  heroAccent: "claras, útiles y memorables.",
  ...(database.site || {})
};
```

- `profile` reúne datos personales y de contacto en un solo objeto.
- `site` define textos de respaldo.
- El operador `...database.site` aparece al final: si el editor contiene un valor, reemplaza el texto de respaldo.

### Paso 3 - seleccionar proyectos visibles

```js
const projects = database.projects
  .filter((project) => project.featured)
  .map((project, index) => ({
    ...project,
    number: String(index + 1).padStart(2, "0")
  }));
```

- `filter` conserva solamente proyectos destacados.
- `map` agrega el número editorial `01`, `02`, etc.
- La propiedad `visible` ya fue comprobada antes por `getPublicPortfolio()`.

### Diferencia entre `visible` y `featured`

- `visible: false`: el proyecto no aparece en ninguna salida pública.
- `featured: false`: el proyecto puede aparecer en `/trabajos`, pero no en la selección de portada.

### Paso 4 - generar filtros

```js
const tagFilters = [
  { key: "all", label: "Todos", count: projects.length },
  ...["ux", "branding", "producto"].map(/* contar coincidencias */)
];
```

El servidor calcula cuántos proyectos pertenecen a cada etiqueta. Luego el HTML imprime esos botones con atributos `data-project-filter`.

### Paso 5 - transformar datos en paneles

`profilePanels` y `experiencePanels` convierten información diferente a un formato común:

```js
{
  id,
  eyebrow,
  title,
  lead,
  facts,
  groups,
  action
}
```

Después todos se muestran con el mismo componente `InfoDialog`. Esta decisión evita construir un modal diferente para cada experiencia.

### Paso 6 - renderizar con `.map()`

```astro
{projects.map((project) => <ProjectDialog project={project} />)}
```

Astro recorre el arreglo y crea un componente por registro. El mismo patrón se aplica a servicios, herramientas, experiencias, educación, certificaciones e intereses.

---

## 4. Componentes propios y responsabilidades

### `BaseLayout.astro`

Define la estructura común de todas las páginas:

- idioma español;
- metadatos y descripción;
- título dinámico;
- favicon;
- enlace para saltar al contenido;
- importación de `global.css`;
- `<slot />`, donde cada página inserta su contenido.

El layout evita repetir la cabecera técnica en la portada, el archivo y cada caso.

### `ProjectGallery.astro`

Recibe un `project` y decide qué mostrar:

1. usa `project.gallery` si tiene imágenes;
2. si no, intenta usar `coverImage`;
3. si tampoco existe, muestra `ProjectArtwork` como alternativa generativa.

Sus atributos `data-gallery-frame`, `data-gallery-prev` y `data-gallery-next` conectan el HTML con `page.js`.

### `ProjectDialog.astro`

Construye la ventana de un proyecto con `<dialog>`:

- título y descripción;
- galería;
- desafío, proceso y resultado;
- vista celular/notebook;
- herramientas y entregables;
- enlaces y PDFs;
- acceso a `/trabajos/[slug]`.

La variable CSS `--project-accent` permite que cada proyecto reutilice su color en distintos bloques.

### `InfoDialog.astro`

Es un modal reutilizable para perfil, método, trayectoria, intereses y experiencias. Recibe un objeto `panel` y sólo imprime secciones que tienen datos.

```astro
{groups.length > 0 && <section>...</section>}
```

Esto es renderizado condicional: si no hay grupos, el bloque no se crea.

### `CaseStudyPreview.astro`

Muestra dos capturas extensas como pestañas:

- celular - 390 px;
- notebook - 1440 px.

Sólo se habilita si existen al menos dos imágenes y un PDF:

```js
const enabled = frames.length >= 2 && (project.pdfs?.length ?? 0) > 0;
```

Además incorpora roles ARIA de `tablist`, `tab` y `tabpanel`.

### `ProjectArtwork.astro`

Genera una portada visual cuando el proyecto no tiene imágenes cargadas. Es una degradación elegante: la tarjeta sigue funcionando aunque falte un recurso.

### `Icon.astro`

Centraliza los SVG. En vez de copiar cada ícono, los componentes solicitan un nombre y un tamaño.

---

## 5. Cómo se conectan Astro y JavaScript

Astro imprime HTML y atributos `data-*`. JavaScript busca esos atributos para añadir comportamiento.

```text
Astro: data-dialog-open="project-umbral"
                    ↓
page.js: querySelectorAll("[data-dialog-open]")
                    ↓
evento click
                    ↓
openDialog(button)
```

Esta estrategia separa contenido y comportamiento. Las clases CSS pueden cambiar sin romper el selector funcional.

---

## 6. Funciones de `src/scripts/page.js`

### `openDialog(button, updateHash)`

1. lee `button.dataset.dialogOpen`;
2. busca el `<dialog>` con ese `id`;
3. recuerda el botón para devolver el foco;
4. ejecuta `showModal()`;
5. bloquea el scroll del fondo;
6. actualiza el hash de la URL.

Ejemplo:

```text
clic en UMBRAL
→ data-dialog-open="project-project-umbral"
→ abre #project-project-umbral
→ la URL permite compartir ese estado
```

### `closeDialog(dialog)`

- comprueba que el diálogo esté abierto;
- si hay reducción de movimiento, cierra inmediatamente;
- si no, aplica `is-closing` y espera 170 ms para terminar la animación.

Al dispararse el evento `close`, limpia el estado, restaura la URL y devuelve el foco al botón original.

### Filtros de proyectos

No tienen una función con nombre, pero el evento realiza este proceso:

```js
const visible = filter === "all" || tags.includes(filter);
card.hidden = !visible;
```

También actualiza `aria-pressed` y muestra el estado vacío si no queda ninguna tarjeta.

### `activate(index, focus)` del visor responsive

Es una función interna creada para cada `CaseStudyPreview`:

- marca la pestaña seleccionada;
- oculta los paneles restantes;
- cambia `data-mode` entre `mobile` y `notebook`;
- reinicia el scroll del visor;
- permite usar flechas, `Home` y `End`.

### `sectionObserver`

Usa `IntersectionObserver` para reconocer qué sección ocupa la zona principal de la pantalla. Luego asigna `aria-current` al enlace correspondiente del menú.

### Galerías: `show`, `stop` y `start`

- `show(index)`: cambia el frame activo y actualiza el contador.
- `stop()`: detiene el intervalo.
- `start()`: inicia el cambio automático cada 3600 ms si corresponde.

El autoplay se detiene cuando:

- el cursor está sobre la galería;
- un elemento recibe foco;
- se abre un modal;
- la pestaña del navegador queda oculta;
- la persona prefiere menos movimiento.

### Animaciones de aparición

Otro `IntersectionObserver` añade `is-revealed` cuando un elemento entra en pantalla. El elemento deja de observarse después de aparecer para ahorrar trabajo.

### `updateScrollState()`

Calcula el porcentaje leído:

```js
ratio = scrollY / (altoTotal - altoVentana)
```

Ese valor escala la barra superior y activa el estado compacto de la navegación.

### `setMenu(open)`

Controla el menú móvil:

- actualiza `aria-expanded`;
- alterna `hidden`;
- guarda el estado en `body.dataset.menuOpen`;
- lo cierra al seleccionar un enlace o superar 840 px.

---

## 7. Archivo y páginas dinámicas

### `/trabajos/index.astro`

Obtiene todos los proyectos públicos, calcula sus números y extrae categorías sin repetir mediante `Set`.

```js
const categories = [...new Set(projects.map((project) => project.category))];
```

### `/trabajos/[slug].astro`

`[slug]` representa una parte variable de la URL.

```js
const { slug } = Astro.params;
const project = data.projects.find((item) => item.slug === slug);
if (!project) return Astro.redirect("/404");
```

Ejemplo:

```text
/trabajos/nara-plus
          └── slug = "nara-plus"
                    ↓
          busca el proyecto correspondiente
                    ↓
          genera una página completa
```

El enlace al siguiente proyecto usa el operador módulo `%`, por lo que después del último vuelve al primero.

---

## 8. La fuente dinámica

### Estructura de `data/portfolio.json`

```text
meta
site
profile
contact
projects[]
experiences[]
services[]
skills[]
tools[]
certifications[]
education[]
interests[]
```

Los objetos `site`, `profile` y `contact` son únicos. Las demás secciones son colecciones porque pueden contener varios registros.

### Campos que controlan la publicación

- `id`: identidad interna estable.
- `slug`: parte legible de la URL de un proyecto.
- `order`: posición dentro de una lista.
- `visible`: permite publicar u ocultar.
- `featured`: selecciona proyectos para la portada.
- `updatedAt`: registra la última modificación.

---

## 9. El repositorio de datos

Archivo: `src/server/portfolio.repository.js`.

El repositorio es una capa intermedia. Las páginas y las rutas API no necesitan saber si se usa JSON o Blob.

### Funciones auxiliares

| Función | Explicación simple |
|---|---|
| `ensureCollection(section)` | Rechaza categorías inexistentes. |
| `byOrder(items)` | Ordena registros por el campo `order`. |
| `queueMutation(callback)` | Ejecuta escrituras de a una para evitar choques dentro de la instancia. |

### Funciones de lectura

- `getDatabase()`: devuelve la base completa.
- `getPublicPortfolio()`: ordena, filtra `visible !== false` y devuelve sólo el contenido público.
- `listRecords(section)`: lista una colección para el administrador.
- `getRecord(section, idOrSlug)`: busca por `id` o por `slug` si es un proyecto.

### Funciones de escritura

- `insertRecord`: crea `id`, `createdAt` y `updatedAt`.
- `updateRecord`: combina datos existentes y nuevos sin perder el `id` original.
- `deleteRecord`: elimina el registro encontrado.
- `updateSingleton`: actualiza `site`, `profile` o `contact`.

Ejemplo de actualización:

```text
registro anterior + cambios del formulario
                  ↓
preserva id y createdAt
                  ↓
actualiza updatedAt
                  ↓
guarda la base completa
```

El repositorio también impide que dos proyectos tengan el mismo `slug` y devuelve un error 409.

---

## 10. Normalización y validación

Archivo: `src/server/record.normalizers.js`.

Normalizar significa convertir la entrada del formulario a una estructura predecible antes de guardarla.

### `normalizeExperience(body)`

- exige rol, organización y resumen;
- convierte `current` y `visible` a booleanos;
- vacía la fecha final si el puesto continúa;
- convierte responsabilidades, logros y habilidades en listas;
- asigna un orden numérico.

### `normalizeProject(form, existing)`

- crea un slug seguro;
- valida el color hexadecimal;
- procesa portada, galería y PDFs;
- conserva archivos que el usuario no eliminó;
- transforma herramientas, entregables y etiquetas en listas;
- conserva valores anteriores durante una edición.

### `normalizeGeneric(section, body)`

Usa una validación específica para servicios, skills, herramientas, certificados, educación e intereses.

### Utilidades de `http.js`

| Función | Uso |
|---|---|
| `required` | Lanza error 400 si falta un campo obligatorio. |
| `cleanText` | Elimina espacios sobrantes. |
| `toBoolean` | Interpreta `true`, `1`, `on`, etc. |
| `toNumber` | Convierte valores numéricos de forma segura. |
| `toList` | Separa texto por comas o saltos de línea. |
| `slugify` | Convierte un título en una URL: `NARA+` → `nara`. |
| `readJson` | Verifica el tipo de contenido y parsea JSON. |
| `json` | Devuelve una respuesta JSON sin caché. |
| `apiError` | Convierte excepciones en respuestas consistentes. |

---

## 11. Rutas API y métodos HTTP

Cada archivo dentro de `src/pages/api` se transforma en una URL.

| Método | Significado | Ejemplo |
|---|---|---|
| `GET` | leer | obtener proyectos |
| `POST` | crear | añadir un proyecto |
| `PUT` | reemplazar/actualizar | editar una experiencia |
| `DELETE` | eliminar | borrar una herramienta |

### Patrón común de una ruta

```js
export async function POST({ request }) {
  try {
    assertWriteAccess(request);
    const input = await normalizar(request);
    const record = await insertRecord("projects", input);
    return json({ ok: true, data: record }, 201);
  } catch (error) {
    return apiError(error);
  }
}
```

El patrón siempre es:

```text
autorizar → leer entrada → normalizar → operar → responder
                                         ↘ error controlado
```

`export const prerender = false` indica que la ruta debe ejecutarse en el servidor y no convertirse en un archivo estático durante el build.

---

## 12. Persistencia local y en Vercel

Archivo: `src/server/storage.service.js`.

### Selección del almacenamiento

```text
¿Existe configuración de Blob?
├── Sí → leer/escribir Vercel Blob
└── No
    ├── desarrollo local → usar data/portfolio.json
    └── producción Vercel → bloquear escritura con error 503
```

### Lectura

- `readLocalDatabase()` lee y parsea el JSON.
- `readBlobDatabase()` solicita el Blob sin caché y obtiene su `etag`.
- `readDatabaseState()` elige la fuente.

### Escritura local atómica

`writeLocalDatabase()` crea primero un archivo temporal y luego lo renombra. Así evita dejar un JSON incompleto si el proceso se interrumpe durante la escritura.

### Control de concurrencia con `etag`

Cuando se lee Blob también se recibe una versión. Al guardar, esa versión se envía como `ifMatch`.

```text
sesión A lee versión 8
sesión B lee versión 8
sesión A guarda → versión 9
sesión B intenta guardar versión 8 → error 409
```

De esta manera una sesión no sobrescribe silenciosamente el trabajo de otra.

### Migración no destructiva

`mergeBundledRelease()` compara `schemaVersion`. Puede incorporar proyectos nuevos incluidos con el código sin reemplazar textos personales ya editados en producción.

---

## 13. Seguridad y archivos

### Sesión de administración

La clave real vive en `PORTFOLIO_ADMIN_KEY`, fuera del repositorio.

1. el login envía la clave;
2. `verifyAdminKey()` la compara de forma segura;
3. el servidor crea una firma HMAC SHA-256;
4. la guarda en una cookie `HttpOnly`, `SameSite=Strict` y `Secure` en producción;
5. cada escritura llama a `assertWriteAccess()`.

La clave no se guarda en JavaScript del navegador.

### Carga de imágenes y PDF

`upload.service.js` valida:

- tipo MIME;
- extensión;
- límite de 4 MB;
- nombre de archivo seguro y único.

En local guarda dentro de `public/uploads`. En producción usa Vercel Blob.

---

## 14. Cómo funciona el editor

Archivo: `src/scripts/admin.js`.

### Funciones generales

| Función | Responsabilidad |
|---|---|
| `notify` | Muestra mensajes de éxito o error. |
| `apiFetch` | Ejecuta `fetch`, interpreta JSON y lanza errores legibles. |
| `activateTab` | Cambia la categoría visible del panel y actualiza el hash. |
| `setValue` | Carga datos existentes dentro de un formulario. |
| `formObject` | Convierte `FormData` en un objeto. |
| `startBusy` | Deshabilita campos y aplica `aria-busy` mientras se guarda. |
| `focusForm` | Lleva la vista y el foco al formulario. |

### Crear o editar

El campo oculto `id` decide la operación:

```js
await apiFetch(
  id ? `/api/experiences/${id}` : "/api/experiences",
  { method: id ? "PUT" : "POST" }
);
```

- sin `id`: `POST`, crea;
- con `id`: `PUT`, actualiza.

### Eliminar

El panel pide confirmación, elige la URL correcta y ejecuta `DELETE`. Si la API falla, vuelve a habilitar el botón.

### Estado de carga

Mientras la solicitud está activa:

- el formulario usa `aria-busy="true"`;
- los controles se deshabilitan;
- el botón cambia a “Guardando…”;
- al terminar se muestra un toast y se recarga la página.

---

## 15. Recorrido completo de una edición

Ejemplo: cambiar el título de un proyecto.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant A as admin.js
    participant R as Ruta API
    participant N as Normalizador
    participant P as Repositorio
    participant S as Storage
    U->>A: Envía formulario
    A->>R: PUT /api/projects/:id
    R->>N: normalizeProject
    N-->>R: Datos limpios
    R->>P: updateRecord
    P->>S: writeDatabaseState + etag
    S-->>P: Guardado
    P-->>R: Registro actualizado
    R-->>A: JSON ok
    A-->>U: Toast y recarga
```

Después de recargar, Astro vuelve a ejecutar `getPublicPortfolio()` y construye el HTML con el nuevo título.

---

## 16. CSS, responsive y accesibilidad

Archivo: `src/styles/global.css`.

### Variables y sistema visual

`:root` centraliza colores, tipografías y espaciado. Las variables permiten cambiar el sistema sin buscar cada valor por separado.

```css
:root {
  --paper: #f3f1eb;
  --ink: #121418;
  --blue: #3151ff;
  --acid: #cbff38;
}
```

### Responsive real

- a 1120 px, la sección de experiencia pasa de dos columnas a una;
- a 840 px, la navegación de escritorio se reemplaza por el menú móvil;
- a 600/560 px, se simplifican grillas, metadatos y controles.

Ejemplo:

```css
@media (max-width: 1120px) {
  .experience-stage { grid-template-columns: 1fr; }
  .experience-note { position: static; }
}
```

No se reduce toda la página proporcionalmente: los bloques cambian de estructura.

### Accesibilidad aplicada

- `<dialog>` nativo y cierre con `Escape`;
- devolución del foco al elemento que abrió el modal;
- `aria-pressed` en filtros;
- roles ARIA en pestañas;
- `aria-current` en navegación;
- texto alternativo en imágenes;
- enlace “Saltar al contenido”;
- controles táctiles amplios;
- estado `prefers-reduced-motion`.

---

## 17. Estados y errores que se pueden defender

| Estado | Implementación visible |
|---|---|
| Carga | Formularios deshabilitados, `aria-busy` y texto “Guardando…”. |
| Selección | Filtro activo, pestaña activa, sección actual del menú. |
| Vacío | Mensaje cuando un filtro no devuelve proyectos. |
| Error | Toast en admin y respuesta JSON con código HTTP. |
| Disponible | Contenido público y `/api/health`. |
| Autenticación | Login, cookie, cierre de sesión y error 401. |
| Conflicto | Error 409 por slug duplicado o `etag` desactualizado. |
| Sin persistencia | Error 503 si Vercel Blob no está configurado. |
| Recurso ausente | `ProjectArtwork` reemplaza imágenes faltantes. |
| Ruta inexistente | Redirección a `/404`. |

### Códigos principales

- `400`: entrada inválida o campo obligatorio ausente.
- `401`: sesión o clave incorrecta.
- `404`: registro o categoría inexistente.
- `409`: conflicto de slug o versión.
- `413`: archivo mayor a 4 MB.
- `415`: formato o tipo de contenido incorrecto.
- `503`: servicio de edición todavía no configurado.

---

## 18. Preguntas probables y respuestas breves

### ¿Por qué Astro?

Porque el sitio es principalmente contenido. Astro permite renderizar HTML semántico en el servidor, organizar la interfaz en componentes y cargar JavaScript sólo para las interacciones necesarias.

### ¿Por qué la salida es `server`?

El editor y las rutas API necesitan ejecutarse en cada solicitud. Una salida completamente estática no podría guardar cambios en producción.

### ¿Cuál es la fuente dinámica?

En desarrollo se usa `data/portfolio.json`. En producción se usa Vercel Blob con la misma estructura. Las páginas consultan el repositorio y el panel modifica la información mediante rutas API.

### ¿Qué interacción es significativa?

Los filtros modifican el conjunto visible; los diálogos cambian la profundidad de lectura; el selector celular/notebook cambia la representación del caso; y el editor modifica contenido persistente.

### ¿Por qué componentes en lugar de copiar HTML?

Porque cada componente resuelve una responsabilidad y recibe datos. Una mejora en `ProjectGallery` se aplica a portada, diálogo, archivo y página individual.

### ¿Qué ocurre sin JavaScript?

La portada, el archivo y las páginas individuales siguen llegando como HTML. Se pierden mejoras como filtros, modales, autoplay y navegación activa.

### ¿Cómo se evita perder cambios?

Las escrituras internas se encolan, el JSON local se reemplaza de forma atómica y Blob usa `etag` para detectar una versión desactualizada.

### ¿Cómo se protege el editor?

La clave está en una variable de entorno. El servidor crea una cookie firmada y cada ruta de escritura verifica la sesión.

### ¿Cuál es una limitación real?

El editor no optimiza ni genera miniaturas automáticamente. Las imágenes deben subirse ya preparadas y Blob público no debe almacenar documentos privados.

---

## 19. Modificaciones menores para realizar en vivo

### Opción A - cambiar el texto principal

Archivo: `data/portfolio.json`.

```json
"heroLine": "Diseño productos",
"heroAccent": "claros, útiles y memorables."
```

Qué explicar: `index.astro` toma este dato y reemplaza el valor de respaldo mediante el operador spread.

### Opción B - cambiar la velocidad de la galería

Archivo: `src/scripts/page.js`.

```js
window.setInterval(() => show(activeIndex + 1), 3600);
```

Cambiar `3600` por `5000`. Son milisegundos; la galería pasará de 3,6 a 5 segundos.

### Opción C - cambiar un color de proyecto

Modificar `accent` desde `/admin` o el JSON:

```json
"accent": "#ff624d"
```

Qué explicar: el color se envía a `--project-accent` y se reutiliza en tarjeta, diálogo y caso.

### Opción D - cambiar un texto de estado vacío

Archivo: `src/pages/index.astro`.

```astro
<p data-project-empty hidden>No hay casos visibles con este filtro.</p>
```

Es segura porque no modifica la lógica.

### Opción E - ocultar una experiencia

Desde el administrador, desmarcar “Visible”. `getPublicPortfolio()` la filtrará sin borrarla de la base.

### Protocolo para el cambio en vivo

1. indicar el archivo y la responsabilidad;
2. describir el resultado esperado;
3. realizar un cambio pequeño;
4. guardar;
5. ejecutar `npm run check` o `npm run verify`;
6. recargar y comprobar;
7. explicar por qué no afecta otras capas.

---

## 20. Recorrido sugerido para la defensa

1. Presentar el problema: transformar un portfolio fragmentado en una experiencia propia y administrable.
2. Mostrar la portada y explicar “ordenar decisiones”.
3. Filtrar proyectos y abrir un caso.
4. Alternar celular/notebook y recorrer la captura.
5. Abrir una experiencia y señalar que usa el mismo `InfoDialog`.
6. Visitar `/trabajos` y `/trabajos/[slug]`.
7. Entrar al administrador y editar un campo pequeño.
8. Abrir `/api/health` y explicar la fuente dinámica.
9. Relacionar la acción con las capas: interfaz, API, normalización, repositorio y storage.
10. Realizar una de las modificaciones preparadas.

### Comandos para comprobar el proyecto

```bash
npm install
npm run dev
npm run validate:content
npm run check
npm run build
npm run verify
```

### Frase final para recordar

> La interfaz no está conectada directamente al archivo de datos. Cada capa tiene una responsabilidad: Astro presenta, JavaScript interactúa, la API recibe, el normalizador valida, el repositorio modifica y el servicio de almacenamiento persiste.

