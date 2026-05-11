## 🚀 Futuras Mejoras y Escalabilidad

Para las próximas fases del proyecto, se han identificado las siguientes optimizaciones técnicas para mejorar la interactividad y la gestión de datos:

### 1. Sistema de Contacto Automatizado (Formulario a Excel)
Implementar un módulo de contacto dinámico que permita capturar consultas de los usuarios y centralizar la información de manera automática.
* **Integración:** Uso de la API de Google Sheets o servicios como EmailJS/SheetBest para enviar datos directamente desde el frontend a un archivo de Excel (Google Sheets) sin necesidad de un backend complejo.
* **Validación:** Implementar validaciones en tiempo real con JavaScript para asegurar que los correos y teléfonos tengan el formato correcto.

### 2. Dashboard de Administración (Backoffice)
Crear un panel de acceso restringido para que los instructores puedan gestionar el contenido del sitio.
* **Funcionalidad:** Permitir la actualización de la información de las líneas de investigación (textos e imágenes) sin necesidad de tocar el código fuente.
* **Seguridad:** Implementación de un sistema de login básico con sesiones para proteger el acceso a la gestión de datos.

### 3. Optimización de Performance y SEO
* **Carga Diferida (Lazy Loading):** Implementar la carga asíncrona de imágenes en las galerías de proyectos para mejorar la velocidad inicial del sitio.
* **SEO Técnico:** Configuración de etiquetas meta dinámicas y Open Graph para que al compartir el enlace de TecnoAcademia en redes sociales, aparezca una previsualización profesional con imagen y descripción.

### 4. Accesibilidad Web (WAI-ARIA)
* Ajustar el contraste de colores y añadir etiquetas de accesibilidad para asegurar que el sitio sea navegable por personas con discapacidades visuales, cumpliendo con estándares internacionales.

---

### 🛠️ Stack Tecnológico Propuesto para Mejoras

| Mejora | Tecnología Sugerida |
| :--- | :--- |
| Registro en Excel | Google Apps Script / Fetch API |
| Panel Administrativo | PHP / MySQL o Firebase |
| Validaciones | Formik / Yup (o Vanilla JS) |
| Despliegue | Vercel / GitHub Pages |
