# Modern Art Gallery

Modern Art Gallery es un proyecto de desarrollo Front-End que implementa una interfaz de usuario atractiva, asimétrica y altamente responsiva para una galería de arte moderno. 

## 🎯 Objetivos del Proyecto
Este proyecto fue construido con el propósito de poner en práctica y consolidar conceptos avanzados de arquitectura web:
*   **Arquitectura Multi-Página (MPA):** Configuración de múltiples puntos de entrada HTML (`index.html` y `location.html`) dentro de un entorno de empaquetado moderno.
*   **Metodología BEM (Block Element Modifier):** Mantenimiento de clases CSS planas y predecibles.
*   **Arquitectura Sass 7-1:** Separación de preocupaciones mediante parciales (abstracts, base, layout, components) y uso de directivas modernas (`@use`, `@forward`).
*   **Diseño "Mobile-First":** Construcción progresiva comenzando desde resoluciones móviles hasta layouts complejos de escritorio utilizando Flexbox y CSS Grid.

## 📂 Estructura de Archivos
El proyecto sigue una arquitectura modular y organizada:

```text
/ (Raíz del proyecto)
├── index.html            # Página de inicio (Home)
├── location.html         # Página de ubicación (Location)
├── package.json          # Dependencias y scripts (build/dev)
├── vite.config.js        # Configuración del servidor Vite
├── .gitignore            # Reglas de exclusión para Git (incluye agent/ y template/)
├── README.md             # Esta documentación
└── src/
    ├── assets/           # Imágenes e íconos SVG
    │   ├── img/          # Fotografías de la galería y mapa
    │   └── icon/         # Iconografía social y marcadores
    └── scss/             # Código fuente de estilos
        ├── app.scss      # Archivo central de compilación
        ├── abstracts/    # Variables (colores, fuentes) y Mixins (media-queries)
        ├── base/         # Reset de estilos y utilidades tipográficas globales
        ├── layout/       # Componentes estructurales (_hero, _gallery, _footer)
        ├── components/   # Elementos reutilizables (_buttons)
        └── pages/        # Estilos específicos de cada vista (_home, _location)
```

## 🧩 Secciones del Sitio

### Header / Hero Section (`index.html`)
*   **Diseño Asimétrico:** Utiliza una grilla avanzada en escritorio para solapar el texto "MODERN ART GALLERY" sobre un fondo bicolor (negro y la imagen fotográfica).
*   **Efectos Especiales:** El título utiliza `mix-blend-mode: difference` para invertir automáticamente su color dependiendo del fondo sobre el que se posicione (blanco sobre negro, o fusionado sobre la fotografía).

### Categorías / Gallery Section (`index.html`)
*   **CSS Grid Asimétrico:** Se implementó una rejilla matemática exacta que acomoda diferentes proporciones de imágenes creando un layout tipo "Mondrian" con espacios calculados píxel a píxel.
*   **Espaciadores Fantasma:** Uso de columnas grid vacías (`125px` y `30px`) para controlar los espacios horizontales entre imágenes sin depender de `gap` uniformes.

### Location (`location.html`)
*   **Mapa Interactivo Visual:** Un mapa con un marcador SVG posicionado de manera absoluta, que incluye una sutil animación de "pulso" (`@keyframes`) y efectos interactivos `hover`.
*   **Reutilización de Componentes:** El footer oscuro de la página principal se reutiliza aquí aplicando un modificador BEM (`.footer--light`) para transformar su fondo a dorado y sus textos e íconos a negro puro usando filtros CSS (`filter: invert()`).

## 🛠️ Tecnologías Utilizadas
*   **HTML5** (Semántico)
*   **CSS3** (Flexbox, Grid, Animaciones, Filtros, Custom Properties)
*   **Sass (SCSS)** (Arquitectura modular, Dart Sass)
*   **Vite** (Dev server y bundler ultra-rápido)
*   **NPM** (Gestión de paquetes Node)

## 🚀 Instalación y Uso

1.  **Clonar el repositorio:**
    ```bash
    git clone [URL_DEL_REPOSITORIO]
    ```
2.  **Instalar dependencias:**
    ```bash
    npm install
    ```
3.  **Iniciar el servidor de desarrollo local:**
    ```bash
    npm run dev
    ```
4.  **Construir para producción (Build):**
    ```bash
    npm run build
    ```
    *Nota: El script de construcción está automatizado para copiar `README.md` y `.gitignore` directamente a la carpeta `/dist`, asegurando una sincronización perfecta para despliegues como GitHub Pages.*

## 🎨 Paleta de Colores
El proyecto se apega a una paleta estricta y contrastante:
*   ⬛ **Almost Black (`$ablack`): `#151515`** - Color principal para fondos oscuros y textos primarios en la página clara (`location`).
*   ⬜ **White (`$white`): `#ffffff`** - Color principal para fondos claros y tipografías invertidas.
*   🟫 **Gold (`$gold`): `#D5966C`** - Color de acento para botones, títulos destacados, íconos y el fondo del footer en el tema claro.
*   🔲 **Dark Gray (`$dgray`): `#444444`** - Tono secundario utilizado para suavizar los cuerpos de texto largos y mejorar la legibilidad frente al negro puro.

## 🔤 Tipografías
*   **Big Shoulders Display:** (Pesos: 800, 900) - Utilizada para titulares de altísimo impacto.
    *   *Heading XL:* Fluido (Clamp) aprox 96px
    *   *Heading L:* Fluido (Clamp) aprox 70px
    *   *Heading M:* Fluido (Clamp) aprox 60px
    *   *Heading S:* Fluido (Clamp) aprox 36px
*   **Outfit:** (Pesos: 300, 400) - Utilizada para cuerpos de texto largos y párrafos descriptivos, aportando una estética contemporánea.
    *   *Body M:* 22px
    *   *Body S:* 18px

## 💡 Aprendizajes Clave
1.  **Arquitectura de Múltiples Páginas en Vite (SPA vs MPA):** Navegar de forma nativa entre diferentes vistas HTML estáticas y mantener aislados los contextos de CSS por vista (`_home.scss` vs `_location.scss`). Se comprendió que Vite actúa por defecto como un empaquetador SPA, por lo que fue necesario modificar el archivo `vite.config.js` (`build.rollupOptions.input`) para forzar la compilación e inclusión de archivos HTML secundarios en la carpeta final de producción (`/dist`).
2.  **Solapamientos Inteligentes:** Dominio de coordenadas absolutas y CSS Grid para apilar elementos visuales, destacando el uso de `mix-blend-mode` para superposición avanzada de textos bicolores.
3.  **Reseteos Destructivos en CSS:** Comprensión de cómo evitar bugs estructurales al hacer zoom-out en el navegador, aplicando márgenes proporcionales en lugar de reseteos a cero (`padding: 0`) en breakpoints extremos.
