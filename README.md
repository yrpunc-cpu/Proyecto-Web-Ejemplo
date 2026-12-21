# Proyecto-Web-Ejemplo

Proyecto web de ejemplo desarrollado para practicar control de versiones con **Git** y **GitHub** (Edutin). Está construido con **HTML5** y **CSS3** con un diseño limpio, moderno y adaptable a dispositivos móviles.

## Estructura del proyecto

```text
Proyecto-Web-Ejemplo/
├── index.html   # Estructura principal del sitio web
├── styles.css   # Estilos visuales, animaciones y diseño responsive
└── README.md    # Documentación del proyecto
```

## Cómo clonar y ejecutar en un entorno local

### 1. Clonar el repositorio

Abre una terminal y ejecuta:

```bash
git clone https://github.com/yrpunc-cpu/Proyecto-Web-Ejemplo.git
```

### 2. Entrar a la carpeta del proyecto

```bash
cd Proyecto-Web-Ejemplo
```

### 3. Ejecutar el proyecto en local

Como es un sitio web estático (HTML y CSS), no requiere instalación de dependencias. Puedes abrirlo de cualquiera de estas formas:

- **Desde el explorador de archivos:** haz doble clic sobre `index.html`.
- **Desde la terminal (Linux):**
  ```bash
  xdg-open index.html
  ```
- **Con un servidor local (opcional, si tienes Python 3):**
  ```bash
  python3 -m http.server 8000
  ```
  Luego abre `http://localhost:8000` en tu navegador.
- **Con VS Code:** abre la carpeta del proyecto y usa la extensión **Live Server** sobre `index.html`.

## Ramas del proyecto

| Rama | Estado | Descripción y funcionalidad implementada |
| --- | --- | --- |
| `main` | Principal | Contiene la versión estable e integrada del sitio web: estructura inicial en `index.html` y `styles.css`, además de las mejoras de estilo fusionadas mediante Pull Request y esta documentación. |
| `featuremejoraestilo` | Integrada en `main` ([PR #1](https://github.com/yrpunc-cpu/Proyecto-Web-Ejemplo/pull/1)) | Rama creada para mejorar el estilo y la presentación visual del proyecto:<br>• Paleta de colores refinada, sombras suaves y desplazamiento suave (`scroll-behavior: smooth`).<br>• Encabezado translúcido con desenfoque (`backdrop-filter`) y *hero* con gradiente radial.<br>• Insignia superior (`HTML5 · CSS3 · Git & GitHub`), botón secundario en el *hero* y subtítulo en la sección de proyectos.<br>• Etiquetas de categoría en las tarjetas con efecto *hover* de elevación.<br>• Pie de página oscuro, animación sutil de entrada (`fadeUp`), ajustes *responsive* para móviles y soporte para `prefers-reduced-motion`. |

## Flujo de trabajo utilizado

1. Clonación del repositorio desde GitHub.
2. Creación y subida de los archivos base (`index.html` y `styles.css`) a `main`.
3. Creación de la rama `featuremejoraestilo` para trabajar en las mejoras visuales con commits descriptivos.
4. Apertura e integración del **Pull Request #1** hacia `main`.
5. Actualización de `README.md` con las instrucciones locales y el detalle de las ramas.
