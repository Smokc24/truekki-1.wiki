Welcome to the truekki-1 wiki!
1. Convenciones de Commit (Ejemplo de Commit Correcto)

FIX(JIRA-789): Corrección del bug que impedía subir imágenes en Truekki
Se corrigió la validación del archivo en el backend y se reemplazó la dependencia obsoleta del servicio de almacenamiento, que generaba errores de firma y permisos. Se actualizó también la configuración de CORS para permitir el flujo correcto entre frontend–API–S3.

2. Artículo de Wiki: “Decisión de Arquitectura:
** Criterio para Selección de Dependencias**

**Problema:**
* Durante la carga de imágenes en Truekki, la dependencia encargada de generar las firmas para S3 presentaba vulnerabilidades de compatibilidad y errores como SignatureDoesNotMatch y AccessDenied.
 Esto afectaba directamente la disponibilidad de la funcionalidad clave del sistema (publicar productos).

* Decisión:
Se decidió reemplazar la librería de manejo de firma S3 por una versión más moderna que sigue SemVer, mantiene actualizaciones frecuentes y asegura compatibilidad con los servicios de AWS.
 También se estandarizó la configuración de permisos y CORS.

**Implicaciones en Calidad**:

Esta decisión reduce riesgos futuros porque:
* Evita fallos relacionados con versiones incompatibles.
* Aumenta la estabilidad al depender de una librería moderna con soporte activo.
* Disminuye errores críticos en la subida de imágenes.
* Protege la funcionalidad esencial del sistema (publicar productos).
* En conjunto, mejora la mantenibilidad, seguridad, y confiabilidad del módulo multimedia.

3. Proceso de Notificación (CI/CD)
Sin mencionar herramientas específicas:
* Cada vez que un desarrollador hace un comit con un FIX, el servidor de automatización ejecuta automáticamente las pruebas unitarias.
* Si todas las pruebas pasan, se genera un reporte con los resultados.
* Ese reporte se publica automáticamente en la herramienta ALM mediante una integración configurada.


El ALM muestra:
* pruebas pasadas/falladas
* cobertura
* historial de cambios

Esto sirve como evidencia automática de que el FIX:
* no rompió código existente
* no introdujo nuevos bugs
* mantiene la calidad del sistema
