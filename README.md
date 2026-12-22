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

