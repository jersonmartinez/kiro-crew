# ADR-016: Configuración AWS compartida con credenciales locales por instancia

## Estado

Aceptado

## Contexto

KiroCrew ya incluye herramientas de Google Cloud y conserva la autenticación GCP en cada home persistente de instancia. El soporte de AWS necesita un runtime igualmente reproducible, pero la configuración de AWS CLI tiene dos clases de riesgo diferentes:

- `config` normalmente contiene regiones no secretas, formatos de salida, nombres de perfiles, ARN de roles y ajustes de IAM Identity Center. Los operadores se benefician de conservar una plantilla reutilizable en el checkout del repositorio.
- `credentials` y la caché SSO son material secreto o sensible de portador. No deben agregarse a Git, incorporarse en una imagen ni compartirse silenciosamente entre Kiro A y Kiro B.

Un único directorio `.aws` administrado por el repositorio y montado directamente como `~/.aws` sería simple, pero compartiría todas las credenciales y cachés de tokens entre ambos agentes y colocaría material de portador en el checkout del host. Por el contrario, mantener todos los archivos únicamente dentro de volúmenes de instancia ocultaría la estructura deseada de proveedores cloud y obligaría a recrear manualmente los perfiles no secretos comunes.

## Decisión

Instalar AWS CLI v2 (`awscli-2`) en la imagen runtime compartida y separar el estado de AWS CLI según sensibilidad:

- Versionar únicamente plantillas en `cloud-providers/aws/.aws/config.example` y `cloud-providers/aws/.aws/credentials.example`.
- Generar el archivo local no secreto `cloud-providers/aws/.aws/config` con `make aws-init`; ignorarlo junto con todos los demás archivos generados en ese directorio.
- Montar `cloud-providers/aws/.aws` en `/opt/cloud-providers/aws/.aws` en ambas instancias y definir `AWS_CONFIG_FILE=/opt/cloud-providers/aws/.aws/config`.
- Definir `AWS_SHARED_CREDENTIALS_FILE=/home/kirocrew/.aws/credentials`, de modo que `aws configure` escriba secret access keys en el volumen home persistente de la instancia seleccionada.
- Mantener las cachés de tokens SSO bajo `/home/kirocrew/.aws/sso/cache`, también locales a cada instancia.
- Proporcionar los targets Make `aws-init`, `aws-configure`, `aws-sso-login` y `aws-test`, utilizables directamente mediante el servicio Dockerizado `make`.

Por tanto, el directorio AWS del repositorio es una frontera de configuración y documentación no secreta, no un almacén de credenciales.

## Alternativas consideradas

### Montar un único directorio `.aws` del repositorio como `~/.aws` en ambas instancias

Rechazado: access keys, session tokens y entradas de caché SSO serían compartidos por ambos agentes y vivirían en el checkout del repositorio. Incluso con reglas ignore, esto debilita la frontera de credenciales por instancia usada para GitHub, Kiro y GCP.

### Incorporar credenciales o configuración AWS completa en la imagen

Rechazado: las imágenes son artefactos reproducibles y pueden compartirse o cachearse. Las credenciales nunca deben embeberse en ellas.

### Mantener todo el estado AWS únicamente en volúmenes de instancia

Rechazado: es seguro para secretos, pero pierde la estructura solicitada en el repositorio y obliga a cada usuario a recrear manualmente la configuración no secreta habitual. También dificulta documentar y revisar convenciones de perfiles.

## Consecuencias

- AWS CLI v2 está disponible en ambas instancias de Kiro y puede verificarse en CI.
- Los usuarios pueden mantener múltiples cuentas AWS como perfiles nombrados en un archivo local ignorado derivado de una plantilla versionada.
- Kiro A y Kiro B pueden usar credenciales AWS diferentes porque los secretos permanecen en volúmenes persistentes separados.
- Los usuarios deben ejecutar `aws configure` o `aws sso login` una vez por instancia/perfil que necesite credenciales distintas.
- Cualquiera que pueda ejecutar comandos o prompts en una instancia puede usar las credenciales AWS de esa instancia; IAM debe permanecer en mínimo privilegio.
- Cuando `KIROCREW_SANDBOX_MIN_LEVEL=strict` está habilitado, los subprocesos de agente no pueden leer `/home/kirocrew/.aws`. Ese comportamiento de ocultación de credenciales tiene prioridad intencionalmente sobre el acceso AWS desde shells de agente.
- Credenciales reales, cachés SSO y archivos config generados permanecen fuera de Git y de los contextos de build Docker; solo se versionan plantillas `*.example`.
- El comportamiento de permisos de bind mounts en Docker Desktop puede requerir que el archivo compartido config tenga escritura para el usuario del contenedor aunque lo haya creado un contenedor helper como root. Esto es aceptable únicamente porque ese archivo es explícitamente no secreto; refuerza la regla de que access keys y tokens nunca deben almacenarse allí.
