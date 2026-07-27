# Doppli — propuesta de aplicación

Landing de presentación para la propuesta estratégica y técnica de la aplicación móvil de Doppli en Salina Cruz, Oaxaca.

## Estructura

```text
.
├── index.html
├── assets/
│   ├── css/
│   │   └── styles.css
│   └── js/
│       └── main.js
└── README.md
```

## Uso local

No requiere instalación ni proceso de compilación. Abre `index.html` directamente en el navegador o sirve la carpeta con cualquier servidor estático.

Por ejemplo, con VS Code puedes usar Live Server. Para publicar, la carpeta es compatible con GitHub Pages, Netlify, Vercel o cualquier hosting estático.

## Características

- Diseño responsive para móvil, tablet y escritorio.
- Navegación accesible y menú móvil.
- Animaciones respetuosas con `prefers-reduced-motion`.
- Vista de impresión optimizada para presentar o exportar como PDF.
- Metadatos básicos para SEO y vista previa social.
- Sin dependencias de JavaScript ni herramientas de compilación.

## Personalización

Todos los estilos del proyecto viven en `assets/css/styles.css`; la interacción se encuentra en `assets/js/main.js`.
