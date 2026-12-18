# Guía simplificada para la defensa

## Portfolio web personal e interactivo - Tobías Mislej

Esta versión sirve como ayuda memoria. Resume solamente el orden general del proyecto, el recorrido de la defensa y respuestas breves para las preguntas más probables.

Repositorio: <https://github.com/Striven100/maimo-prog4-2026-FINAL>

Portfolio: <https://maimo-prog4-2026-final-4tyb.vercel.app/>

---

## 1. El proyecto en una frase

Es un portfolio personal hecho con AstroJS que reúne proyectos, experiencias y datos profesionales en una interfaz visual; permite explorar detalles mediante ventanas y administrar el contenido desde un editor conectado a una fuente dinámica.

---

## 2. Orden general de funcionamiento

### Cuando una persona visita el portfolio

1. La persona abre la URL publicada en Vercel.
2. Astro solicita el contenido público al repositorio de datos.
3. El repositorio lee `data/portfolio.json` en local o Vercel Blob en producción.
4. Astro entrega los datos a las páginas y componentes.
5. Los componentes construyen proyectos, experiencias, perfil y demás secciones.
6. `page.js` activa filtros, ventanas, galerías, navegación y animaciones.
7. La persona recorre la información sin modificar la base de datos.

```text
VISITA
  -> ASTRO
  -> REPOSITORIO
  -> JSON / VERCEL BLOB
  -> COMPONENTES
  -> INTERACCIONES
```

### Cuando se edita contenido

1. La persona autorizada inicia sesión en `/admin`.
2. Completa o modifica un formulario.
3. `admin.js` envía una solicitud `POST`, `PUT` o `DELETE`.
4. La ruta API comprueba la sesión y recibe los datos.
5. El normalizador limpia y valida la información.
6. El repositorio crea, actualiza o elimina el registro.
7. El servicio de almacenamiento guarda la base.
8. Al recargar, Astro muestra el contenido actualizado.

```text
FORMULARIO
  -> ADMIN.JS
  -> API
  -> VALIDACIÓN
  -> REPOSITORIO
  -> JSON / VERCEL BLOB
  -> RECARGA
```

### Idea clave

La interfaz no escribe directamente en los datos. Cada parte tiene una responsabilidad:

- Astro construye la página.
- Los componentes muestran el contenido.
- JavaScript controla las interacciones.
- La API recibe las acciones del editor.
- El repositorio modifica los registros.
- JSON o Vercel Blob conservan los cambios.

---

## 3. Orden sugerido para presentar el proyecto

1. **Intención:** explicar que el objetivo fue transformar un portfolio fragmentado en una experiencia personal, visual y administrable.
2. **Recorrido:** mostrar la portada, los filtros, una ventana de proyecto y una experiencia.
3. **Páginas:** abrir `/trabajos` y un caso individual.
4. **Arquitectura:** resumir Astro, componentes, JavaScript, API y almacenamiento.
5. **Fuente dinámica:** explicar la diferencia entre JSON local y Vercel Blob.
6. **Editor:** mostrar que se puede crear, editar, ocultar o eliminar contenido.
7. **Responsive y accesibilidad:** mostrar escritorio y celular, navegación, foco y reducción de movimiento.
8. **Estados:** señalar selección, vacío, error, autenticación y guardado.
9. **Proceso:** mencionar las etapas, decisiones, pruebas y problemas resueltos.
10. **Cambio en vivo:** realizar una modificación pequeña, verificarla y explicar qué archivo fue afectado.

---

## 4. Requisitos principales y dónde se cumplen

| Requisito | Aplicación en el portfolio |
|---|---|
| AstroJS | Páginas, rutas y componentes `.astro`. |
| Tres componentes propios | `ProjectDialog`, `InfoDialog`, `ProjectGallery` y otros. |
| Navegación | Menú, anclas, archivo de trabajos y páginas individuales. |
| Interacción significativa | Filtros, diálogos, galería, selector celular/notebook y editor. |
| Fuente dinámica | JSON en local y Vercel Blob en producción. |
| Estados | Selección, vacío, error, carga, autenticación y conflicto. |
| Responsive | La estructura cambia en distintos anchos; no se limita a reducirse. |
| Accesibilidad | HTML semántico, foco, ARIA, teclado, contraste y movimiento reducido. |
| Deploy | Publicación funcional en Vercel. |
| Repositorio | Código, historial, README y evidencia disponibles en GitHub. |

---

## 5. Preguntas probables y respuestas breves

### ¿Cuál es la intención del portfolio?

Presentar mi perfil, mis proyectos y mi experiencia como una muestra de cómo organizo información y diseño recorridos, no solamente como un currículum tradicional.

### ¿Por qué elegiste AstroJS?

Porque el portfolio depende principalmente de contenido. Astro genera HTML claro desde el servidor, permite reutilizar componentes y limita JavaScript a las interacciones que realmente lo necesitan.

### ¿Cómo está organizado el código?

Las páginas organizan la experiencia, los componentes muestran bloques reutilizables, los scripts controlan el navegador, las rutas API reciben cambios y los archivos del servidor validan y guardan los datos.

### ¿Cuáles son los componentes propios más importantes?

`ProjectDialog` muestra los casos, `InfoDialog` reutiliza ventanas informativas y `ProjectGallery` administra las imágenes. También existen componentes para vistas responsive, arte alternativo e iconos.

### ¿Cómo llegan los datos a la portada?

Astro llama a `getPublicPortfolio()`. El repositorio obtiene la base, ordena los registros, oculta los que no están publicados y devuelve la información que las páginas convierten en HTML.

### ¿Cuál es la fuente dinámica?

En desarrollo se utiliza `data/portfolio.json`. En producción se usa Vercel Blob con la misma estructura. Así el editor puede guardar cambios sin depender de una nueva compilación manual.

### ¿La portada consume la API desde el navegador?

No. Astro obtiene el contenido directamente desde el repositorio en el servidor. La API se utiliza principalmente para el editor y para ofrecer respuestas JSON.

### ¿Cuál es la interacción significativa?

Los filtros cambian el conjunto de proyectos visible, las ventanas permiten profundizar sin abandonar la portada, el selector cambia la vista del caso y el editor modifica contenido persistente.

### ¿Qué estados contempla?

Selección activa, resultados vacíos, guardado, error, autenticación, conflicto de edición, contenido ausente y ruta inexistente. Sólo se implementaron estados que pueden ocurrir realmente.

### ¿Cómo funciona el editor?

El formulario envía una solicitud a la API. La API verifica la sesión, valida los datos y pide al repositorio crear, actualizar o eliminar un registro. Luego se guarda la base y se recarga la interfaz.

### ¿Dónde se guardan los cambios?

En local se escribe el archivo JSON de forma atómica. En Vercel se guardan en Blob y se utiliza una versión `etag` para evitar que una edición antigua sobrescriba otra más reciente.

### ¿Cómo se protege el editor?

La clave se almacena como variable de entorno. El servidor crea una cookie firmada y cada operación de escritura comprueba la sesión antes de modificar información.

### ¿Cómo resolviste el responsive?

Los bloques cambian de columnas, navegación y jerarquía según el ancho. La versión celular reorganiza la experiencia en lugar de reducir proporcionalmente la versión de escritorio.

### ¿Qué decisiones de accesibilidad aplicaste?

HTML semántico, navegación por teclado, devolución del foco al cerrar ventanas, estados ARIA, textos alternativos, contraste, controles amplios y respeto por `prefers-reduced-motion`.

### ¿Qué ocurre si falta una imagen?

El componente `ProjectArtwork` genera una alternativa visual. Así el proyecto sigue siendo comprensible y la composición no queda rota.

### ¿Qué ocurre sin JavaScript?

El contenido principal y las páginas individuales siguen llegando como HTML. Se pierden las mejoras interactivas como filtros, ventanas, autoplay y navegación activa.

### ¿Qué limitación reconocés?

El editor no optimiza ni crea miniaturas automáticamente. Las imágenes deben prepararse antes de subirlas y Blob no debería usarse como almacenamiento privado de documentos sensibles.

### ¿Cómo utilizaste inteligencia artificial?

La utilicé como apoyo para explorar alternativas, revisar código, organizar documentación y detectar problemas. Yo definí el alcance, seleccioné las soluciones, adapté el resultado y comprobé el funcionamiento.

### ¿Qué parte mejorarías después?

Incorporaría optimización automática de imágenes, pruebas automatizadas más completas y una administración más visual para ordenar galerías y previsualizar cambios antes de publicarlos.

---

## 6. Modificación menor en vivo

### Método general

1. Repetir qué cambio fue solicitado.
2. Identificar si afecta contenido, interfaz, estilo, interacción o datos.
3. Localizar el archivo correspondiente.
4. Modificar solamente lo necesario.
5. Guardar y ejecutar la comprobación disponible.
6. Recargar el sitio y mostrar el resultado.
7. Explicar por qué el cambio no afecta otras partes.

### Guía rápida para encontrar el archivo

| Cambio solicitado | Lugar probable |
|---|---|
| Texto o información | `/admin` o `data/portfolio.json` |
| Orden o estructura | `src/pages` o `src/components` |
| Color, espacio o tamaño | `src/styles/global.css` |
| Filtro, ventana o galería | `src/scripts/page.js` |
| Formulario del editor | `src/scripts/admin.js` y `admin.astro` |
| Validación o guardado | `src/pages/api` y `src/server` |

### Cambios simples que conviene practicar

- Cambiar el título principal desde el editor.
- Cambiar el color de un proyecto.
- Ocultar o volver a publicar una experiencia.
- Modificar el texto de un estado vacío.
- Cambiar la velocidad de la galería.
- Ajustar un espacio o tamaño en `global.css`.

### Comprobación

```bash
npm run validate:content
npm run check
npm run build
```

---

## 7. Lista final antes de la defensa

- La URL de Vercel abre correctamente.
- La portada funciona en escritorio y celular.
- Los proyectos, ventanas y navegación responden.
- `/trabajos` y una página individual funcionan.
- `/api/health` responde.
- El editor permite guardar un cambio pequeño.
- GitHub contiene código, historial, README y evidencia.
- Puedo nombrar tres componentes y explicar su responsabilidad.
- Puedo explicar el recorrido de los datos sin leer el código.
- Tengo preparada una modificación menor.

### Frase para recordar

> Astro presenta, los componentes organizan, JavaScript interactúa, la API recibe, el repositorio modifica y el almacenamiento conserva.
