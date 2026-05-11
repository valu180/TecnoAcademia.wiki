# 🗺️ Mapa del Sitio

Un **mapa del sitio** (*Sitemap*) representa la estructura jerárquica de la plataforma web **TecnoAcademia**, permitiendo visualizar la organización de páginas, secciones y rutas de navegación del proyecto.

Este documento funciona como una guía de referencia para comprender la arquitectura del sitio y facilitar el mantenimiento de la aplicación web.

---

## 🌐 Navegación Principal

| 🏠 Inicio | 👥 Nosotros | 🧩 Líneas | 💡 Orientación Vocacional | 📋 Proyectos |
| :---: | :---: | :---: | :---: | :---: |

---

## 📂 Estructura de Contenidos

A continuación, se describe la distribución funcional de cada sección principal del sitio web.

### 1. 🏠 Inicio
Página principal de acceso a la plataforma.

**Contenido:**
- Presentación general de TecnoAcademia.
- Información introductoria.
- Accesos rápidos a las diferentes secciones.

---

### 2. 👥 Nosotros
Sección institucional enfocada en la identidad del programa.

**Subsecciones:**
- Quiénes somos.
- Historia institucional.
- Equipo de trabajo.

---

### 3. 🧩 Líneas
Contiene las áreas de formación e investigación disponibles dentro de TecnoAcademia.

**Subsecciones:**
- Diseño de productos.
- TICs e Inteligencia Artificial.
- Materiales y Biotecnología.
- Economía popular y campesina.

---

### 4. 💡 Orientación Vocacional
Espacio destinado al acompañamiento y orientación de los estudiantes.

**Contenido:**
- Herramientas de apoyo.
- Recursos vocacionales.
- Información de orientación académica.

---

### 5. 📋 Proyectos
Muestra los proyectos desarrollados dentro del programa.

**Contenido:**
- Proyectos realizados por aprendices y practicantes.
- Evidencias y muestras de trabajo.
- Información de iniciativas desarrolladas.

---

## 🗺️ Diagrama de Flujo Visual

```text
index.html
├── pages/
│   ├── nosotros/
│   │   ├── historia.html
│   │   └── equipo.html
│   │
│   ├── lineas/
│   │   ├── diseno-productos.html
│   │   ├── tics-ia.html
│   │   ├── materiales-biotecnologia.html
│   │   └── economia-popular.html
│   │
│   ├── orientacion.html
│   └── proyectos.html
│
├── components/
│   ├── header.html
│   └── footer.html
│
├── css/
│   ├── layout.css
│   └── pages/
│
├── js/
│   ├── main.js
│   └── pages/
│
└── img/
```