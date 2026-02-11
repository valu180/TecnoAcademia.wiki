# 🚀 Decisiones Técnicas del Proyecto

Este documento describe las bases tecnológicas del sitio web de la **Tecnoacademia**. Las decisiones están enfocadas en la **ligereza, estabilidad y facilidad de comprensión** para cualquier persona interesada en la ciencia y la tecnología.

---

### 🛠️ Stack Tecnológico: Vanilla Web Stack
*Uso exclusivo de HTML5, CSS3 y JavaScript "puro" (sin frameworks).*

* **Contexto:** Se buscaba una plataforma educativa que no dependiera de herramientas externas complejas.
* **Justificación:** Al evitar frameworks como React o Angular, el sitio es extremadamente ligero, asegurando acceso en conexiones lentas.
* **💡 Consecuencia:** El código es **pedagógico**, permitiendo que otros aprendices puedan leerlo y entender la web desde sus bases.

---

### 🎨 Estilos: CSS3 Custom (Desde Cero)
*Diseño arquitectado totalmente a mano sin librerías de terceros.*

* **Contexto:** La interfaz debía representar la innovación y modernidad de la Tecnoacademia.
* **Justificación:** Escribir el código desde cero permite un control total sobre el diseño responsivo (adaptable a PC y móviles).
* **💡 Consecuencia:** Rendimiento óptimo al eliminar código innecesario y una identidad visual única.

---

### 📊 Manejo de Datos: Contenido Estático
*Información integrada directamente en el código.*

* **Contexto:** Los datos de instituciones aliadas son institucionales y no requieren cambios en tiempo real.
* **Justificación:** Al no depender de una base de datos externa, el sitio es **más seguro y rápido**. No hay tiempos de espera para cargar la información.
* **💡 Consecuencia:** Facilidad de mantenimiento; para agregar un colegio solo se edita una etiqueta HTML o un objeto JS.

---

### 📦 Gestión de Recursos (Assets)
*Almacenamiento local de imágenes y multimedia.*

| Recurso | Estrategia | Ventaja |
| :--- | :--- | :--- |
| **Imágenes** | Carpeta `/assets` | Evita enlaces rotos por fuentes externas caídas. |
| **Portabilidad** | Archivos Locales | El proyecto puede previsualizarse sin conexión a internet. |

---

### 🚀 Preparación para el Despliegue
*Arquitectura de archivos estáticos universales.*

* **Justificación:** Al ser archivos puros, es compatible con el **100% de los servicios de hosting** (GitHub Pages, Vercel, servidores locales).
* **💡 Consecuencia:** Flexibilidad total para migrar el sitio en el futuro sin realizar cambios técnicos complejos.

---
> **Nota de desarrollo:** Cada decisión técnica fue tomada pensando en que el sitio sea un ejemplo de buenas prácticas y eficiencia tecnológica.