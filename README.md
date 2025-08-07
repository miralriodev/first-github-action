# Landing Page with GitHub CI/CD

Este proyecto implementa una landing page estática utilizando un flujo de trabajo con github actions el proyecto muestra como configurar un pipeline de una web estatica
## Características

- Página web estática con HTML y CSS
- Flujo de trabajo de CI/CD configurado con GitHub Actions
- Despliegue automático en GitHub Pages
- Documentación completa en LaTeX

## Requisitos previos

- Git instalado en tu sistema
- Un navegador web moderno
- Opcional: Un editor de código (VS Code, Sublime Text, etc.)

## Cómo ejecutar el proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/miralriodev/first-github-action.git
   cd first-github-action
   ```


2. Para realizar cambios:
   - Modifica los archivos en la carpeta `src/`
   - Haz commit y push de tus cambios
   - El sitio se actualizará automáticamente en GitHub Pages

## GitHub Pages

La versión en vivo de esta landing page está disponible en: [GitHub Pages](https://miralriodev.github.io/first-github-action/)

Cada vez que se realiza un push a la rama principal (`main`), GitHub Actions ejecuta automáticamente el flujo de trabajo definido en `.github/workflows/deploy.yml`, que despliega los cambios en GitHub Pages.

## Estructura del Proyecto

```
landing-page-project/
├── .github/
│   └── workflows/
│       └── deploy.yml    # Configuración del flujo de trabajo de GitHub Actions
├── doc/
│   └── main.tex         # Documentación en LaTeX
├── src/
│   ├── index.html       # Archivo HTML principal
│   └── style.css        # Estilos CSS
└── README.md            # Este archivo
```

## Repositorio

El código fuente de este proyecto está disponible en: [GitHub Repository](https://github.com/miralriodev/first-github-action)
