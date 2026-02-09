## Limitaciones del Proyecto

Aunque las decisiones tomadas favorecen la velocidad y la simplicidad, existen ciertas limitaciones que deben tenerse en cuenta para el crecimiento futuro de la plataforma:

### 1. Escalabilidad de Contenido
Al tener la información de los **colegios asociados** escrita directamente en el código (hardcoded), el proceso de actualización requiere conocimientos básicos de HTML/JS. 
* **Impacto:** Si la lista de colegios crece a cientos, el archivo HTML podría volverse difícil de leer y mantener. En ese punto, sería recomendable migrar a un archivo JSON externo o una base de datos simple.

### 2. Gestión de Imágenes y Peso del Repositorio
Guardar todas las imágenes dentro de las carpetas del código hace que el repositorio crezca en tamaño cada vez que se suben fotos de alta resolución.
* **Impacto:** Si se suben demasiadas imágenes pesadas, el tiempo de descarga del código fuente aumentará. Para el futuro, se recomienda optimizar (comprimir) todas las imágenes antes de subirlas o usar un servicio de almacenamiento en la nube (CDN).

### 3. Falta de Interactividad Compleja
Al no usar una base de datos, el sitio es **puramente informativo (unidireccional)**.
* **Impacto:** Los usuarios no pueden registrarse, dejar comentarios en los proyectos o llenar formularios que se guarden automáticamente en un panel de administración dentro del mismo sitio.

### 4. Actualizaciones en Tiempo Real
Cualquier cambio en la información (como una nueva línea de investigación o un cambio de logo de un colegio) requiere realizar un nuevo "commit" y un nuevo despliegue en el servidor. 
* **Impacto:** No es posible realizar cambios instantáneos desde un panel de control; siempre se debe modificar el código fuente.