# AWS CLI para KiroCrew

[English](README.md) · [Español](README.es.md)

La imagen runtime de KiroCrew incluye AWS CLI v2. El repositorio también proporciona un directorio `.aws` estructurado para que cada usuario pueda iniciar la configuración no secreta sin editar archivos Compose.

## Cómo encajan las piezas

```text
cloud-providers/aws/.aws/config.example
  -> `make aws-init` lo copia a cloud-providers/aws/.aws/config (ignorado)
  -> se monta en ambas instancias como /opt/cloud-providers/aws/.aws/config

aws configure / aws sso login dentro de kiro-a o kiro-b
  -> secretos y caché de tokens permanecen en el volumen persistente de esa instancia
```

Compose define estas rutas en ambas instancias:

- `AWS_CONFIG_FILE=/opt/cloud-providers/aws/.aws/config` — configuración CLI compartida y no secreta.
- `AWS_SHARED_CREDENTIALS_FILE=/home/kirocrew/.aws/credentials` — secretos por instancia dentro de `kiro-a-home` o `kiro-b-home`.

Esta separación permite mantener perfiles reutilizables en el checkout del repositorio sin meter access keys ni caché SSO en Git, y sin compartir secretos entre instancias.

## Setup inicial

Inicializa el archivo local ignorado de configuración:

```bash
make aws-init
```

O, sin Make instalado en el host, usa el helper Make dockerizado:

```bash
docker compose --profile tools run --rm make aws-init
```

Edita `cloud-providers/aws/.aws/config` si necesitas perfiles nombrados, roles o configuración de IAM Identity Center. El archivo está ignorado por Git. No coloques secret access keys ahí.

## Configurar credenciales

Para credenciales de larga duración de un usuario IAM, ejecuta el flujo interactivo de AWS CLI en la instancia que debe ser propietaria de esas credenciales:

```bash
make aws-configure INSTANCE=kiro-a
make aws-configure INSTANCE=kiro-b
```

Equivalente usando solo Docker:

```bash
docker compose --profile tools run --rm make aws-configure INSTANCE=kiro-a
docker compose --profile tools run --rm make aws-configure INSTANCE=kiro-b
```

`aws configure` escribe access keys en `/home/kirocrew/.aws/credentials` dentro del volumen de la instancia seleccionada. Los valores de región y salida se escriben en el archivo compartido de configuración no secreta.

## Múltiples cuentas de AWS

Usa perfiles nombrados. Descomenta o adapta los ejemplos en `cloud-providers/aws/.aws/config` y luego configura credenciales por perfil:

```bash
make aws-configure INSTANCE=kiro-a AWS_PROFILE=example-readonly
make aws-test INSTANCE=kiro-a AWS_PROFILE=example-readonly
```

Equivalente usando solo Docker:

```bash
docker compose --profile tools run --rm make aws-configure INSTANCE=kiro-a AWS_PROFILE=example-readonly
docker compose --profile tools run --rm make aws-test INSTANCE=kiro-a AWS_PROFILE=example-readonly
```

Usa políticas IAM de mínimo privilegio. Un perfil destinado a descubrimiento de solo lectura no debe tener permisos de escritura.

## IAM Identity Center (SSO)

Adapta el perfil comentado `example-sso` en `cloud-providers/aws/.aws/config` y ejecuta:

```bash
make aws-sso-login INSTANCE=kiro-a AWS_PROFILE=example-sso
make aws-test INSTANCE=kiro-a AWS_PROFILE=example-sso
```

Equivalente usando solo Docker:

```bash
docker compose --profile tools run --rm make aws-sso-login INSTANCE=kiro-a AWS_PROFILE=example-sso
docker compose --profile tools run --rm make aws-test INSTANCE=kiro-a AWS_PROFILE=example-sso
```

Los archivos de caché de tokens SSO se escriben bajo `/home/kirocrew/.aws/sso/cache` en el volumen de la instancia seleccionada. No se almacenan en el repositorio.

## Verificación

`make aws-test` verifica:

1. `aws --version` está disponible en la imagen runtime.
2. `aws configure list` puede leer la configuración activa de CLI.
3. `aws sts get-caller-identity` funciona con el perfil seleccionado.

La llamada STS debe fallar hasta que existan credenciales válidas o una sesión SSO. Ese fallo es útil: confirma si la instancia está realmente autenticada.

Ejemplos:

```bash
make aws-test INSTANCE=kiro-a
make aws-test INSTANCE=kiro-b AWS_PROFILE=example-readonly
```

## Troubleshooting

### `Permission denied` al escribir `/opt/cloud-providers/aws/.aws/config`

Docker Desktop puede crear archivos bind-mounted como propiedad de root cuando `aws-init` se ejecuta dentro del contenedor Dockerizado de Make. Vuelve a ejecutar el inicializador después de actualizar este cambio:

```bash
docker compose --profile tools run --rm make aws-init
```

El inicializador conserva el contenido existente de config y lo normaliza para que el usuario runtime pueda escribirlo. Esta es otra razón por la que el archivo compartido de configuración nunca debe contener secretos.

## Notas importantes de seguridad

- `cloud-providers/aws/.aws/credentials.example` es solo una referencia de formato; no se usa en runtime.
- Nunca agregues credenciales reales ni caché SSO al repositorio. Los archivos generados bajo `cloud-providers/aws/.aws/` están ignorados, excepto `config.example` y `credentials.example`.
- Kiro A y Kiro B no comparten material secreto de AWS porque cada uno tiene un volumen home persistente separado.
- Si habilitas `KIROCREW_SANDBOX_MIN_LEVEL=strict`, los subprocesos de agente no pueden leer `/home/kirocrew/.aws`; esto es aislamiento intencional de credenciales. Revisa ADR-014 y ADR-016 antes de combinar strict mode con agentes que dependan de AWS.
- Cualquiera que pueda ejecutar comandos o prompts en una instancia puede usar las credenciales AWS de esa instancia. Usa roles de mínimo privilegio y prefiere credenciales SSO de corta duración cuando sea posible.
