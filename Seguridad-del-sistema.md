
# Seguridad del sistema

VetCare incorpora mecanismos de autenticación, validación de datos y control de acceso para proteger las operaciones de la clínica veterinaria.

## Autenticación

El sistema utiliza Supabase Auth para verificar las credenciales de los usuarios.

## Control de acceso basado en roles (RBAC)

Se establecen tres roles principales:

| Rol | Responsabilidad |
|---|---|
| Administrador | Administración general del sistema. |
| Recepcionista | Registro de propietarios, mascotas, citas y cobros. |
| Veterinario | Consulta de información y atención veterinaria. |

## Gestión de permisos

La arquitectura incorpora las clases Role, Permission y User para centralizar los permisos de acceso.

El módulo de servicios restringe visualmente las operaciones administrativas a los usuarios autorizados.

La protección de los demás módulos mediante permisos específicos se encuentra en proceso de implementación.

## Protección de credenciales

Las credenciales de conexión se almacenan mediante variables de entorno y archivos de configuración excluidos del repositorio.

## Validación de datos

- Validación de campos obligatorios.
- Prevención de registros duplicados.
- Validación de precios y fechas.
- Manejo de excepciones.
- Uso de consultas parametrizadas mediante JDBC.

## Mejoras de seguridad

Se contempla reforzar la autorización en la capa de negocio y trasladar las operaciones sensibles a un backend seguro.

[Volver al inicio](Home)
