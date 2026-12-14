# ADR-015: Seguir el runtime de Amazon Linux 2023

## Estado
Aceptado

## Contexto

La imagen oficial actual de KiroCrew se basa en Amazon Linux 2023 en lugar de Debian. La imagen de runtime downstream asumía antes `apt-get`, nombres de paquetes Debian y la disposición de `site-packages` de Python en Debian. Reutilizar esa receta falla antes de la etapa de parches del runtime.

Amazon Linux 2023 proporciona las bibliotecas de ejecución de Chromium y el cliente OpenSSH con nombres de paquetes RPM, y Google publica un repositorio Yum para Google Cloud CLI, kubectl y el plugin de autenticación de GKE. Amazon Linux 2023 no proporciona un paquete LibreOffice soportado en sus repositorios habilitados, y la imagen oficial upstream no incluye un CLI completo de FFmpeg. KiroCrew tiene su propio flujo de decodificador de audio FFmpeg verificado por digest para la transcripción local.

## Decisión

Seguir la migración oficial del sistema operativo upstream. Construir el runtime con `dnf`, usar nombres de paquetes de Amazon Linux 2023, instalar las herramientas de Google Cloud desde el repositorio Yum de Google y resolver los archivos Python de KiroCrew bajo `/usr/lib/python3.12/site-packages`.

No ocultar la brecha de distribución mezclando repositorios de otra distribución ni instalando LibreOffice interactivamente en los contenedores. Dejar LibreOffice y el CLI completo de FFmpeg fuera de la imagen compartida hasta que exista una ruta de instalación mantenida y reproducible apropiada para Amazon Linux 2023.

## Alternativas consideradas

### Mantener la imagen upstream antigua basada en Debian

Rechazada: congelaría el proyecto en una versión antigua de KiroCrew y bloquearía correcciones de seguridad y de producto de upstream.

### Mezclar repositorios de Debian, Ubuntu, Rocky Linux o Fedora en Amazon Linux 2023

Rechazada: la mezcla de paquetes entre distribuciones hace el runtime más difícil de reproducir y auditar, y puede crear comportamiento de dependencias indefinido.

### Incorporar una descarga manual de LibreOffice o una build completa de FFmpeg

Rechazada por ahora: añade un artefacto grande de terceros y una obligación separada de actualizaciones de seguridad. Puede reconsiderarse en un cambio dedicado con un mecanismo de actualización fijado, verificado y mantenido.

## Consecuencias

- El runtime puede seguir las imágenes oficiales actuales de KiroCrew.
- `gcloud`, `kubectl`, `gke-gcloud-auth-plugin` y `ssh` siguen disponibles en ambas instancias.
- Se preserva el soporte de bibliotecas de ejecución de Chromium.
- Las miniaturas PPTX y previsualizaciones PDF dependientes de LibreOffice no están disponibles hasta que exista una ruta de instalación sostenible.
- El comando general `ffmpeg` no está disponible; el flujo de decodificador de audio fijado de KiroCrew sigue siendo el mecanismo soportado de transcripción.
- Las actualizaciones futuras de la imagen upstream deben validar cambios de sistema operativo y de disposición de instalación en lugar de asumir Debian.
