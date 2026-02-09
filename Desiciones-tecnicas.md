# 🧠 Decisiones Técnicas del Proyecto

Este documento describe las bases tecnológicas del sitio web de la **Tecnoacademia**. Se han tomado decisiones enfocadas en la ligereza, la estabilidad y la facilidad de comprensión para cualquier persona interesada en la ciencia y la tecnología.

---

## 1. Stack Tecnológico: Vanilla Web Stack
**Decisión:** Uso exclusivo de **HTML5, CSS3 y JavaScript "puro"** (sin frameworks).

* **Contexto:** Se buscaba crear una plataforma educativa que no dependiera de herramientas externas complejas.
* **Justificación:** Al evitar frameworks como React o Angular, el sitio es extremadamente ligero. Esto asegura que los estudiantes y colegios con conexiones a internet lentas puedan acceder a la información sin problemas.
* **Consecuencia:** El código es más pedagógico, permitiendo que otros aprendices de la Tecnoacademia puedan leerlo y entender cómo funciona la web desde sus bases.

## 2. Estilos: CSS3 Custom (Desde Cero)
**Decisión:** Diseño arquitectado totalmente a mano sin librerías de terceros (como Bootstrap).

* **Contexto:** La interfaz debía ser moderna y representar la innovación de la Tecnoacademia.
* **Justificación:** Escribir el CSS desde cero nos permite tener un control total sobre el diseño responsivo, asegurando que el sitio se vea bien tanto en los computadores de los laboratorios como en los celulares de los visitantes.
* **Consecuencia:** Se eliminó el código innecesario, logrando un rendimiento óptimo y una identidad visual única.

## 3. Manejo de Datos: Contenido Estático e Integrado
**Decisión:** La información de los **colegios asociados** y líneas de formación está escrita directamente en el código.

* **Contexto:** Los datos de las instituciones aliadas son institucionales y no requieren cambios en tiempo real.
* **Justificación:** Al no depender de una base de datos externa, el sitio es más seguro y rápido. No hay tiempos de espera para cargar la lista de colegios; la información está disponible al instante.
* **Consecuencia:** Facilidad de mantenimiento. Para agregar un nuevo colegio, solo se necesita editar una etiqueta en el HTML o un objeto en el JS.

## 4. Gestión de Recursos (Assets)
**Decisión:** Almacenamiento local de imágenes en el repositorio.

* **Contexto:** El sitio requiere fotos de proyectos, laboratorios y logotipos.
* **Justificación:** Guardar las imágenes en carpetas internas (`/img` o `/assets`) garantiza que el contenido nunca se rompa por enlaces externos caídos.
* **Consecuencia:** El proyecto es totalmente autónomo y puede previsualizarse sin conexión a internet una vez descargado el código.

## 5. Preparación para el Despliegue
**Decisión:** Arquitectura de archivos estáticos.

* **Contexto:** El hosting final aún no está definido.
* **Justificación:** Al ser un proyecto de archivos puros, es compatible con el 100% de los servicios de hosting (GitHub Pages, Vercel, servidores locales, etc.).
* **Consecuencia:** Flexibilidad total para migrar el sitio en el futuro sin realizar cambios técnicos.