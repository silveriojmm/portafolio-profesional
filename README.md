# Portafolio profesional

Copia del portafolio profesional de José Manuel Martínez Silverio, sin datos de contacto.

## Presentación

Muestra del trabajo en desarrollo de páginas web y aplicaciones, análisis de datos, automatización, diseño y presentaciones. Está orientada a mostrar proyectos verificables, su alcance y las habilidades que sustentan cada propuesta de servicio.

**Vista pública de esta copia:** [Portafolio profesional](https://silveriojmm.github.io/portafolio-profesional/).

## Proyectos y estado

| Proyecto | Objetivo y características | Estado |
|---|---|---|
| [Silver Sport RD](https://silversportrd.com/) | Plataforma deportiva con marcadores, fichas, estadísticas, noticias, multimedia y seguimiento de selecciones | Web en línea |
| [Urbana Magazine](https://urbanamag.com/) | Revista editorial con entrevistas, actualidad, emprendimiento, entretenimiento, estilo de vida y agenda cultural | En línea |
| Silver Trading | Simulación financiera con selección de activos, comparación gráfica y operaciones con saldo ficticio | En desarrollo |
| Silver Esport | Concepto de tienda deportiva con catálogo, fichas y compra móvil | En desarrollo |

Los prototipos se describen como tales; no se presentan como comercios operativos. El panel de seguimiento de casos dentro de Silver Sport usa datos ficticios, no institucionales. Esta copia no contiene una vía de contratación directa mediante datos personales.

## Arquitectura

Sitio estático, desarrollado con HTML5, CSS3 y JavaScript nativo. No requiere un servidor de aplicación ni una base de datos para servir el contenido. La versión actual reúne la presentación, los estilos y los comportamientos necesarios en `index.html`; los recursos gráficos complementan la navegación.

```mermaid
flowchart LR
    V[Visitante] --> G[GitHub Pages]
    G --> H[index.html]
    H --> N[Navegación y tarjetas]
    H --> A[Recursos gráficos locales]
    N --> P[Enlaces a proyectos externos]
```

El flujo de lectura empieza en el inicio, continúa por proyectos destacados, experiencia, formación y habilidades y finaliza con servicios. Las tarjetas amplían información sobre cada proyecto y enlazan a las muestras disponibles. No se conecta a un sistema de pagos ni recoge solicitudes privadas en esta copia.

## Estructura del código

| Ruta | Función |
|---|---|
| `index.html` | Contenido, metadatos, estilos y comportamiento de la copia del portafolio |
| `pf-jm-silver-sport.png`, `pf-jm-urbana-magazine.png`, `pf-jm-silver-trading.png` | Identidad visual de tarjetas de proyectos |
| `pf-jm-escena-*.webp` | Imágenes de las áreas de habilidades |
| `pf-jm-jose-manuel-traje-perfil.png` | Retrato profesional y vista previa de enlace |
| `README.md` | Documentación de esta versión |

El código usa navegación interna por identificadores de sección, contenido HTML semántico, tarjetas detalladas, imágenes y estilos adaptables. Las páginas de destino de proyectos externos tienen sus propias tecnologías y ciclos de mantenimiento; no se encuentran implementadas en este repositorio.

### Lenguajes y CSS

- **HTML5:** contiene secciones semánticas, encabezados, tarjetas de proyecto, imágenes, metadatos de vista previa y enlaces a las muestras. Las anclas `#inicio`, `#proyectos`, `#trayectoria`, `#credenciales`, `#habilidades` y `#contrataciones` coordinan el menú.
- **CSS3:** los estilos están incluidos en el bloque style del propio archivo. En :root, --bg (#070f20), --surface, --blue (#165bea), --red (#f73b50), --blue-lit y --line definen la paleta oscura, los acentos y el contraste. --space y --gutter usan clamp() para ajustar espacios de forma fluida al ancho de pantalla. Flexbox y Grid ordenan navegación, tarjetas e imágenes. Ajustes graduales con @media a 65, 56, 46, 27 y otros anchos en rem; focus y estados hover solo cuando el dispositivo lo admite. Respeta prefers-reduced-motion y contiene estilos específicos para impresión. Para modificar paleta, empezar por :root; para el ajuste móvil, revisar las reglas media de la sección correspondiente y verificar escritorio.
- **JavaScript nativo:** la lógica inline se inicia en DOMContentLoaded. Usa querySelector, matchMedia (56rem) y clases/aria-expanded para controlar el menú adaptable; conecta acciones con tarjetas, utiliza Web Animations API cuando está disponible y respeta la preferencia de movimiento reducido. La navegación permanece disponible sin scripts. No se requiere framework.

## Requisitos e instalación local

Git, Python 3 (o un servidor HTTP estático equivalente) y navegador moderno.

```bash
git clone https://github.com/silveriojmm/portafolio-profesional.git
cd portafolio-profesional
python -m http.server 8000
```

Abrir [http://localhost:8000/](http://localhost:8000/). El contenido principal no exige autenticación ni instalación de paquetes. La conexión a Internet es necesaria para abrir enlaces externos y verificar las muestras ajenas a esta copia.

## Configuración y actualización

1. Editar las secciones correspondientes del archivo principal, manteniendo los identificadores que usa el menú de navegación.
2. Al incorporar proyectos, conservar el patrón de tarjeta, icono y descripción; indicar si están publicados o en desarrollo.
3. Mantener enlaces relativos para recursos locales, pues Pages publica esta copia bajo la ruta del repositorio.
4. Confirmar que títulos, descripciones, imágenes y referencias correspondan a información verificable; no agregar datos de contacto, credenciales, identificadores personales, códigos de acceso ni documentos privados.
5. En un despliegue distinto, revisar metadatos y URLs de vista previa. Esta copia utiliza `noindex,nofollow`, una directiva para rastreadores que no equivale a control privado de acceso.

## Pruebas manuales antes de publicar

- Abrir la página en una pantalla amplia y en una pantalla móvil; verificar que no se corte el retrato ni el contenido.
- Probar el menú por secciones y la apertura/cierre de tarjetas.
- Verificar carga de las imágenes y navegación hacia sitios de muestras publicados.
- Comparar textos, estados y formación con los registros confirmados; las formaciones en progreso no deben aparecer como completadas.
- Comprobar que no se incluyeron información de contacto, documentos privados, formularios ni enlaces de contacto.
- Si una imagen falla, revisar nombre de archivo, extensión, mayúsculas/minúsculas y ruta relativa; si no abre un enlace externo, confirmar su vigencia sin sustituirlo por una URL no verificada.

## Despliegue

La copia se hospeda mediante GitHub Pages en la rama `main`, separada del portafolio alojado dentro de Silver Sport RD. Confirmar el diff, guardar únicamente el cambio previsto y revisar que Pages complete el despliegue. Verificar después la URL publicada y navegación móvil; el commit por sí solo no confirma publicación.

## Alcance y uso

Este repositorio documenta y presenta el portafolio; no es el código fuente de todos los proyectos que aparecen en sus tarjetas. Las muestras de sitios publicados y los conceptos en desarrollo tienen alcances diferentes. Las imágenes y marcas de proyectos se conservan como elementos de presentación y corresponden a sus titulares.


## Inventario técnico detallado — Portafolio profesional

**Proyecto:** copia demostrativa del portafolio, mantenida por José Manuel Martínez Silverio.  
**Sitio:** [portafolio-profesional](https://silveriojmm.github.io/portafolio-profesional/).  
**Repositorio y versión de referencia:** [`silveriojmm/portafolio-profesional`, commit `0fbf837`](https://github.com/silveriojmm/portafolio-profesional/tree/0fbf837592b9e5e1bae96caeb2f494f7db49f079).  
**Fecha de revisión:** 22 de diciembre de 2026. Este documento complementa el README existente; no modifica la interfaz ni el contenido comercial.

## 1. Dimensión del proyecto comprobada

El árbol de GitHub del commit de referencia contiene **17 archivos y 3,969,865 bytes** (aproximadamente 3.79 MiB de contenido sin comprimir). Todos están en la raíz. El código HTML/CSS/JS ocupa **1,756 líneas físicas**; se contabilizan los archivos por separado, sin sumar de nuevo el código incluido dentro de HTML.

| Tipo de archivo | Cantidad | Líneas físicas | Bytes |
|---|---:|---:|---:|
| HTML (`index.html`, con CSS y JS integrados) | 1 | 1,393 | 605,013 |
| CSS externo (`pf-jm-estilo.css`) | 1 | 269 | 15,520 |
| JavaScript externo (`pf-jm-habilidades.js`) | 1 | 94 | 3,635 |
| Markdown (README que precede a este inventario) | 1 | 91 | 7,270 |
| Imágenes WebP | 9 | No aplica | 1,053,982 |
| Imágenes PNG | 4 | No aplica | 2,284,445 |
| **Total** | **17** | **1,847 de texto** | **3,969,865** |

Las líneas del HTML contienen además SVG, estilos, scripts y fuentes tipográficas incrustadas; las líneas largas de Base64 y los datos gráficos no representan líneas de lógica de aplicación. No hay archivos SVG separados, Node package manifest, dependencias instalables o backend en esta revisión. El inventario aumentará un archivo y sus correspondientes bytes/líneas al publicar esta documentación.

### Desglose del archivo principal

| Bloque de index.html | Líneas en la revisión | Cantidad física |
|---|---|---:|
| Estilos incluidos, con etiquetas de bloque | 21–737 | 717 |
| JavaScript incluido, con etiquetas de bloque | 1182–1391 | 210 |
| Resto: encabezado, metadatos, marcado y SVG inline | restantes | 466 |
| **Archivo completo** | 1–1393 | **1,393** |

Se identificaron **52 etiquetas de apertura SVG** en el marcado (incluidos símbolos reutilizables, iconos y la cinta decorativa); no representan 52 archivos. Los formatos de imagen almacenados se cuentan como recursos, no como código.

## 2. Árbol completo y responsabilidades

```text
portafolio-profesional/
├── README.md
├── index.html
├── pf-jm-estilo.css
├── pf-jm-habilidades.js
├── pf-jm-escena-calidad-oscuro.webp
├── pf-jm-escena-com-oscuro.webp
├── pf-jm-escena-datos-oscuro.webp
├── pf-jm-escena-diseno-rostro.webp
├── pf-jm-escena-ia-oscuro.webp
├── pf-jm-escena-infra-oscuro.webp
├── pf-jm-escena-plan-oscuro.webp
├── pf-jm-escena-presentaciones-rostro.webp
├── pf-jm-escena-web-oscuro.webp
├── pf-jm-jose-manuel-traje-perfil.png
├── pf-jm-silver-sport.png
├── pf-jm-silver-trading.png
└── pf-jm-urbana-magazine.png
```

- `index.html`: punto único de entrada, encabezado y menú, metadatos de SEO y vista previa, secciones con contenido, estilos y lógica de interacción, fuentes DM Sans en Base64 con aviso de licencia SIL Open Font License y definiciones SVG. Varias ilustraciones también están codificadas como recursos incrustados.
- `pf-jm-estilo.css`: hoja externa conservada de una variante anterior. Contiene reglas de presentación, grillas, proyectos, experiencia/formación, habilidades ampliadas y responsive. **El HTML activo de este commit no la enlaza**; por ello modificarla sin integrar el cambio al archivo principal no cambia el sitio publicado.
- `pf-jm-habilidades.js`: script separado conservado, con lógica de ampliación modal de habilidades, historial y anclas, gestión de foco e IntersectionObserver. **No está referenciado por un script externo del HTML activo**; las interacciones vigentes están en el JavaScript integrado.
- Los nueve WebP representan habilidades: web, IA, diseño, datos, planificación, infraestructura, calidad, presentaciones y comunicación.
- Los cuatro PNG representan el retrato profesional, la identidad de Silver Sport, Silver Trading y Urbana Magazine.
- `README.md`: instrucciones de uso, alcance y despliegue.

## 3. Arquitectura del contenido y flujo

```mermaid
flowchart TB
    Navegador --> GH[GitHub Pages]
    GH --> I[index.html]
    I --> CSS[CSS integrado y fuentes locales]
    I --> JS[JS integrado]
    I --> IMG[Imágenes PNG / WebP]
    I --> SVG[SVG: iconos, bandera y cinta]
    JS --> MENU[Menú adaptable y aria-current]
    JS --> PANEL[Tarjetas details y enlaces por hash]
    JS --> FX[Animación de letras y SVG]
    PANEL --> PRO[Enlaces de proyectos externos]
```

La visita descarga HTML y recursos gráficos. No se ejecuta una API de datos propia, base de datos, comercio electrónico ni registro de usuarios en esta copia. El menú y las tarjetas presentan contenido estático por secciones y abren enlaces a proyectos independientes cuando procede. El JavaScript controla la experiencia de navegación, no almacena datos de clientes. GitHub Pages sirve los recursos de la rama `main`. Los vínculos externos son dependencias de navegación, no paquetes instalados en este repositorio.

## 4. Lenguajes y estructura HTML

- **HTML5:** el documento usa `lang="es-DO"` y bloques semánticos con identificadores accesibles: `#inicio`, `#proyectos`, `#trayectoria`, `#credenciales`, `#habilidades` y `#contrataciones`. El anidado `control-casos` muestra una demostración con datos ficticios. Los elementos `details/summary` permiten mostrar evidencia ampliada sin JavaScript; imágenes, estados y enlaces incluyen marcado identificable. El código de estado de proyectos evita confundir prototipos con servicios terminados.
- **CSS3:** combina variables del tema, tipografía local, selectores de componente, reglas responsive, Flexbox, Grid, formas y filtros. Las variables y clases son el mecanismo común de consistencia visual.
- **JavaScript nativo:** el bloque activo empieza en DOMContentLoaded, consulta nodos, gestiona clases y atributos de navegación, conserva rutas por hash y anima elementos si el navegador admite Web Animations API.
- **SVG:** símbolos definidos una vez y reutilizados con `use`, curvas Bézier para motivos ondulados, iconos escalables y degradados. El uso de aria-hidden evita ruido semántico para ilustraciones decorativas.
- **Markdown:** documentación leída por GitHub; no forma parte de la interfaz HTML.

## 5. CSS, sección por sección (bloque activo de index.html)

La declaración `:root` establece --bg `#070f20`, --band `#0b162a`, --surface `#10203a`, --blue `#165bea`, --blue-lit `#8ebdff`, --red `#f73b50`, --line `#293c59`, --ink `#f8fbff` y colores de texto secundario. --bar fija la barra a 4.65rem; --space y --gutter se calculan con clamp() para crear una escala fluida. --ease comparte la curva cúbica de transición.

| Bloque o selector | Función y orientación para modificarlo |
|---|---|
| Tipografía y estilos globales | Dos declaraciones @font-face para DM Sans 400/700; el body usa fallback de fuentes del sistema. Títulos fluidos con clamp(), texto equilibrado, foco de teclado visible, box-sizing y ancho limitado por .wrap. |
| Navegación (#barra, .bar, nav, .menu-toggle) | Barra sticky superior con backdrop-filter, menú Flexbox, subrayado tricolor animado y estados aria-current/aria-expanded que muestran el icono apropiado. |
| Portada (.hero, .hero-content, .kicker, .byline, .hero-actions, .ribbon) | Composición visual del retrato, encabezado, marca roja, datos profesionales y botones. El bloque posterior «Portada a sangre» redefine la composición y tamaños para pantallas anchas y móviles. Revisar las reglas posteriores de cascada antes de alterar portada. |
| Proyectos (.showcase, .project, .project-title, .logo-box, .project-heading, .project-status, .project-details) | Una tarjeta por fila, sin desbordamiento horizontal; Grid asigna logo, nombre, descripción y toggle. Logo cuadrado con object-fit, estado visual según clase live, panel expandible y disposición de ejemplos (.project-example, .case-body). |
| Expansión (details/summary, .expand, .toggle-mark) | Plus que rota al abrir, foco local, contraste y borde de apertura. La clase .folding permite la transición de cierre sin dejar incoherente el icono. |
| Trayectoria (.experience, .columns) | Grid de una columna, líneas de énfasis azul y rojo, separación de artículos y texto de ancho legible. |
| Formación (.education, .record, .record-list) | Tarjetas formativas y lista de credenciales; Grid separa fecha y contenido y permite texto secundario con .record-list small. |
| Habilidades (.skills, .skill-summary, .skill-shot, .skill-card, .skill-evidence) | Imágenes cuadradas con object-fit:contain, columnas de texto e icono, detalles de evidencia y estados de apertura. |
| Servicios (.services, .billing, .contact-card, .contact-actions) | Presentación de áreas profesionales, tarjetas con iconos y panel informativo; las clases de estilo no autorizan recuperar o añadir datos de contacto que fueron retirados de esta versión. |
| Pie (.foot) e impresión | Flexbox y distribución del pie; reglas @media print ocultan navegación, elementos de interacción y vistas de enlace, evitan cortar tarjetas. |

Los puntos de quiebre observados incluyen 65rem, 63rem, 56rem, 52rem, 46rem, 36rem, 27rem, 26.5rem, 26rem, 24.4rem, 23.4rem, 22rem y 21rem; hay reglas de escritorio a partir de 94.1rem y rangos intermedios específicos de la portada. El ancho en rem permite acomodar cambios de escala. Se mantiene contraste, outline de foco, estados táctiles, orientación de Grid y contenido completo sin desplazamiento lateral.

### CSS externo conservado

`pf-jm-estilo.css` tiene sus propias variables (--ink, --text, --blue, --navy, --panel), títulos mayúscula con ::after, portada .hero-grid, tarjetas y galería/diálogo de habilidades. Su responsive contiene 62rem, 48rem, 40rem, rango 22.5–36rem, 26rem y 23rem; incluye prefers-reduced-motion y keyframes de ingreso. Es un recurso histórico no enlazado por el index actual. Para mantener consistencia, modificar el bloque integrado activo; si se decide recuperar deliberadamente el externo, primero evaluar colisiones de selectores y cascada.

## 6. Motivo ondulado SVG real

En el encabezado se define `<symbol id="wave" viewBox="0 0 96 25">` con tres rutas. Cada sección lo reutiliza de forma declarativa sin recrear el código del dibujo:

```html
<symbol id="wave" viewBox="0 0 96 25">
  <path d="M0 9C24-17 65 23 96 1 68 32 27-6 0 9Z" fill="url(#azul)"/>
  <path d="M0 15C25-10 64 31 96 7 68 39 28 1 0 15Z" fill="#fff"/>
  <path d="M0 22C25-3 64 38 96 14 67 46 29 8 0 22Z" fill="url(#rojo)"/>
</symbol>
<svg aria-hidden="true" class="wave" viewBox="0 0 96 25">
  <use href="#wave"/>
</svg>
```

El símbolo depende de los gradientes azul y rojo declarados en el SVG de definiciones. `M` mueve el punto inicial, `C` crea curvas Bézier cúbicas y `Z` cierra el contorno. Las tres formas superpuestas evocan los colores dominicanos. El símbolo aparece seis veces: portada, proyectos, trayectoria, formación, habilidades y servicios.

La cinta inferior de portada es otro SVG real (`class="ribbon"`, `viewBox="0 0 1600 175"`, `preserveAspectRatio="none"`), dibujado con grupos `sea-blue`, `sea-white`, `sea-red`, gradientes `ocean`, `cloud`, `crimson` y trazos Bézier superpuestos. CSS posiciona .ribbon en absoluto, desactiva eventos del puntero y adapta altura mediante clamp(). Se modifica el trazado en HTML o dimensiones mediante CSS, no mediante una imagen rasterizada.

## 7. JavaScript activo, eventos y accesibilidad

El bloque activo define:

- `move()`: aplica Web Animations API solo cuando motion() está habilitado y registra animaciones para detenerlas al cambiar la preferencia de movimiento.
- `toggleMenu()` y `updateMenu()`: expanden/ocultan navegación móvil, actualizan atributos ARIA y responden al umbral de 56rem.
- `sectionInView()`: determina la sección actual para navegación.
- `prepareHeading()` y `playWave()`: distribuyen caracteres de encabezado y aplican animación; la onda se transforma durante 1,100 ms y cada letra durante 680 ms, con desfase máximo de 42 ms, alternando azul, blanco y rojo sin cambiar el contenido. Se integra con observación de visibilidad, evitando que la decoración impida leer.
- `openHash()`: abre el detalle relacionado con la ancla y ajusta desplazamiento, con escucha del evento hashchange.
- Eventos de botones y detalles: conservan navegación y lectura aun si Web Animations no está disponible.

El script histórico `pf-jm-habilidades.js` aporta showSkill(), followLink(), modal showModal(), clonación de contenido, restauración de foco y estado de historial. Incluye texto anterior de ejemplo que no debe reintroducirse inadvertidamente. No es el código que ejecuta este HTML publicado. No acoplarlo sin comprobar el marcado de la versión actual.

## 8. Construcción, registro e integración

**Stack:** HTML5/CSS3/JS nativo, SVG y recursos gráficos, Git y GitHub Pages. Sin instalación npm o backend para esta copia.

```bash
git clone https://github.com/silveriojmm/portafolio-profesional.git
cd portafolio-profesional
python -m http.server 8000
```

Abrir http://localhost:8000/. Comprobar también la ruta pública del subdirectorio de Pages. Para replicar la publicación con cuenta propia, crear repositorio en GitHub, añadir archivos y seleccionar rama y raíz en Settings > Pages. El sitio de referencia ya está servido en GitHub Pages. No se identificó un SDK de Firebase, analítica, red publicitaria, base de datos ni facturación enlazado en este HTML; esas integraciones de otros proyectos no se trasladan a esta copia. Enlaces externos se verifican como navegación.

## 9. Pruebas y mantenimiento

- Después de editar una regla, probar ancho amplio, tableta y teléfono pequeño; comprobar navegación sticky, tamaño y recorte del retrato, una tarjeta por fila, teclado/foco y animaciones desactivadas.
- Confirmar todos los hash, apertura/cierre de `details` y retorno a la sección correspondiente.
- Validar imágenes externas e incrustadas y fuente local. No confundir fallo de enlace externo con fallo del portafolio.
- Inspeccionar Console y Network en DevTools: ningún recurso local debe tener 404. Verificar que `pf-jm-estilo.css` y `pf-jm-habilidades.js` permanecen sin enlaces si no se incorporan deliberadamente.
- Guardar un commit que identifique el cambio, comprobar GitHub Pages y abrir la URL en una sesión nueva.
- Mantener estados de proyecto reales; no agregar contactos, credenciales ni información institucional. `noindex,nofollow` no es protección de acceso, el repositorio y la página son públicos.
- Si una modificación está solo en una hoja externa no enlazada, el navegador no la aplicará; revisar la pestaña Network y selector de estilos calculados.

Las cifras, selectores y estados describen el commit de referencia; repetir el inventario tras cambios para que la documentación siga siendo verificable.
