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


### Descripción de la Arquitectura

## Estructura del Proyecto

| Directorio / Archivo | Responsabilidad Técnica |
|----------------------|-------------------------|
| `/components` | Almacena fragmentos HTML reutilizables dentro del sitio web. |
| `/css` | Contiene la jerarquía de estilos, incluyendo `layout.css` y la carpeta `pages`. |
| `/js` | Gestiona la interactividad del sitio de forma modular según cada página. |
| `/pages` | Guarda las secciones internas del sitio, manteniendo limpia la raíz del proyecto. |
| `index.html` | Landing Page y punto de acceso principal de la aplicación web. |