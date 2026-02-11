# ⚠️ Limitaciones y Consideraciones Futuras

Aunque la arquitectura actual favorece la velocidad y simplicidad, hemos identificado los siguientes puntos clave para tener en cuenta a medida que la plataforma crezca:

---

### 📈 1. Escalabilidad de Contenido
*La información de colegios asociados está integrada directamente en el código (hardcoded).*

* **El Reto:** Si la lista de colegios crece a cientos, el archivo HTML/JS se volverá extenso y difícil de gestionar.
* **Impacto:** Las actualizaciones requieren conocimientos básicos de programación.
* **🚀 Solución Futura:** Migrar la información a un archivo **JSON externo** o implementar una base de datos ligera (como Supabase o Firebase).

---

### 🖼️ 2. Gestión de Almacenamiento (Assets)
*Las imágenes de alta resolución se guardan directamente en el repositorio.*

* **El Reto:** El peso total del código fuente aumenta con cada nueva fotografía de proyectos o laboratorios.
* **Impacto:** Tiempos de descarga más lentos para los desarrolladores al clonar el proyecto.
* **🚀 Solución Futura:** Implementar un flujo de **compresión de imágenes** obligatorio o utilizar un **CDN** (Content Delivery Network) para servir multimedia.

---

### 🧩 3. Interactividad y Dinamismo
*El sitio es actualmente una plataforma informativa unidireccional.*

* **El Reto:** Al no contar con una base de datos, el flujo de información es estático.
* **Impacto:** No es posible el registro de usuarios, comentarios en proyectos o formularios autogestionados.
* **🚀 Solución Futura:** Integrar servicios de terceros (como Formspree para contactos) o una capa de backend para interactividad compleja.

---

### 🔄 4. Ciclo de Actualizaciones
*Cada cambio requiere un nuevo despliegue (commit/push).*

* **El Reto:** No existe un panel de administración (CMS) para cambios instantáneos.
* **Impacto:** Cualquier ajuste en logos o textos depende de una modificación directa en el código fuente.
* **🚀 Solución Futura:** Evaluar el uso de un **Headless CMS** (como Contentful o Strapi) para permitir ediciones sin tocar el código.

---

### 🔍 Resumen de Impacto

| Limitación | Nivel de Prioridad | Solución Recomendada |
| :--- | :--- | :--- |
| **Crecimiento de Datos** | Media | Migración a JSON |
| **Peso de Imágenes** | Alta | Optimización/Compresión |
| **Interactividad** | Baja | Herramientas externas |
| **Actualización Real-time** | Media | Automatización de Despliegue |



---
> **Nota:** Estas limitaciones son una decisión de diseño consciente para mantener el proyecto ligero en su fase inicial.