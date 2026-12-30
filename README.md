# DevFolio — Proyecto Informático UPSO

Plataforma web multiusuario donde cada desarrollador crea su cuenta, carga habilidades con nivel y publica sus proyectos en un portfolio público.

Proyecto en equipo. El repositorio original es privado, por eso comparto esta descripción de mi participación.

## Tecnologías
- Python y Flask (API REST)
- MySQL
- HTML, CSS y JavaScript puro
- JWT y contraseñas cifradas
- Bruno para pruebas de la API
- Git y GitHub (ramas y pull requests)

## Mi participación: seguridad y servidor
Programé el bloque de seguridad del servidor Flask:
- Autenticación con token JWT de 30 minutos
- Control de permisos: cada usuario solo modifica sus datos
- Integración con la API oficial de lenguajes y tecnologías
- Copia local del catálogo para seguir funcionando si la API externa falla
- Clave de la API protegida en el servidor, nunca expuesta al navegador

## Pruebas
53 acciones y 61 controles automáticos en Bruno, incluyendo verificar que un usuario no pueda editar datos de otro.