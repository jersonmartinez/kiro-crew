# Proveedores de nube

[English](README.md) · [Español](README.es.md)

Este directorio mantiene el material de bootstrap de proveedores de nube separado del código de proyectos y de las imágenes runtime.

## Estructura

```text
cloud-providers/
└── aws/
    ├── README.md              # AWS setup and operations guide
    ├── README.es.md           # Guía de AWS en español
    └── .aws/
        ├── config.example     # Plantilla no secreta de AWS CLI
        └── credentials.example # Referencia de formato únicamente
```

## Modelo de seguridad

- Las plantillas pueden contener regiones, formatos de salida, nombres de perfiles y ejemplos comentados.
- No agregues al repositorio access keys, secret keys, session tokens, entradas de caché SSO ni datos privados específicos de una cuenta.
- Los archivos AWS generados bajo `cloud-providers/aws/.aws/` están ignorados por Git y por el contexto de build de Docker, excepto las dos plantillas `*.example`.
- Las credenciales runtime son locales a cada instancia: Kiro A y Kiro B escriben secretos en sus propios volúmenes persistentes, no en este directorio del repositorio.
- El mount compartido de configuración AWS es únicamente para configuración CLI no secreta.

Consulta [aws/README.es.md](aws/README.es.md) para setup, comandos Make dockerizados, perfiles, SSO y troubleshooting.
