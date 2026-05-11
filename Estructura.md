# 🛠️ Guía de Configuración y Estructura del Proyecto

Este documento detalla la configuración del entorno de trabajo y la organización de archivos del proyecto **TecnoAcademia**.

---

## 1. Configuración de Git
Para asegurar que los aportes queden registrados correctamente, el entorno local debe estar configurado con las siguientes credenciales:

### Identidad del Usuario
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-correo@ejemplo.com"

# 📂 Estructura del Proyecto
La organización del código sigue una arquitectura modular y atómica, separando los componentes reutilizables de la lógica específica de cada página.

TecnoAcademia/
├── components/          # Fragmentos de HTML reutilizables (Header, Footer)
│   ├── footer.html
│   └── header.html
├── css/                 # Hojas de estilo organizadas por contexto
│   ├── pages/           # Estilos específicos para secciones internas
│   │   ├── lineas/      # Estilos para laboratorios de investigación
│   │   ├── equipo.css
│   │   ├── orientacion.css
│   │   └── proyectos.css
│   └── layout.css       # Estilos base y estructura global
├── img/                 # Recursos gráficos y multimedia
├── js/                  # Lógica de programación (JavaScript)
│   ├── components/      # Scripts asociados a componentes específicos
│   ├── pages/           # Lógica para páginas específicas
│   │   └── lineas/      # Funcionalidad de la sección de líneas
│   └── main.js          # Archivo JS principal
├── pages/               # Vistas principales del sitio (HTML)
│   ├── lineas/          # Páginas de los laboratorios de formación
│   ├── equipo.html      
│   └── proyectos.html   
├── .gitignore           # Archivos excluidos del control de versiones
├── index.html           # Punto de entrada principal (Home)
└── README.md            # Documentación técnica básica


### 🛠️ Descripción de la Arquitectura

| Directorio | Responsabilidad Técnica |
| :--- | :--- |
| **`/components`** | Almacena fragmentos HTML que se repiten en el sitio, permitiendo actualizaciones globales desde un solo archivo. |
| **`/css`** | Implementa una jerarquía donde `layout.css` maneja el diseño general y la carpeta `pages/` los estilos visuales únicos. |
| **`/js`** | Contiene la interactividad del sitio. Está modularizado para cargar solo los scripts necesarios según la página. |
| **`/pages`** | Centraliza las secciones internas del sitio, manteniendo la carpeta raíz limpia. |
| **`index.html`** | Es la Landing Page del proyecto y el punto de acceso inicial para el usuario. |