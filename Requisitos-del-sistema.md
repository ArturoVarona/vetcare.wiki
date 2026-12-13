
# Requisitos del sistema

## 1. Introducción

Este documento establece los requisitos funcionales y no funcionales del sistema VetCare, definiendo las funcionalidades que debe ofrecer y las condiciones necesarias para su funcionamiento.

## 2. Requisitos funcionales (RF)

Los requisitos funcionales describen las operaciones que debe permitir realizar el sistema.

| ID | Requisito | Prioridad |
|---|---|---|
| RF-001 | Permitir el inicio de sesión de usuarios. | Alta |
| RF-002 | Permitir el registro de propietarios. | Alta |
| RF-003 | Consultar los propietarios registrados. | Alta |
| RF-004 | Actualizar la información de propietarios. | Alta |
| RF-005 | Eliminar propietarios según las reglas del sistema. | Alta |
| RF-006 | Registrar mascotas. | Alta |
| RF-007 | Consultar mascotas registradas. | Alta |
| RF-008 | Actualizar la información de las mascotas. | Alta |
| RF-009 | Eliminar mascotas según las reglas del sistema. | Alta |
| RF-010 | Asociar mascotas con sus propietarios. | Alta |
| RF-011 | Registrar citas veterinarias. | Alta |
| RF-012 | Consultar citas veterinarias. | Alta |
| RF-013 | Actualizar citas veterinarias. | Alta |
| RF-014 | Gestionar el estado de las citas. | Alta |
| RF-015 | Registrar cobros por consultas. | Alta |
| RF-016 | Generar reportes administrativos. | Media |
| RF-017 | Exportar reportes en formato PDF. | Media |
| RF-018 | Exportar reportes en formato CSV. | Media |
| RF-019 | Permitir el cierre de sesión. | Alta |

## 3. Requisitos no funcionales (RNF)

Los requisitos no funcionales establecen las características de calidad que debe cumplir el sistema.

| ID | Categoría | Requisito |
|---|---|---|
| RNF-001 | Seguridad | Proteger las credenciales de acceso. |
| RNF-002 | Seguridad | Evitar almacenar credenciales directamente en el código fuente. |
| RNF-003 | Usabilidad | Proporcionar una interfaz gráfica intuitiva. |
| RNF-004 | Rendimiento | Procesar las operaciones en tiempos razonables. |
| RNF-005 | Mantenibilidad | Utilizar una arquitectura de software por capas. |
| RNF-006 | Integridad | Mantener la consistencia de los datos almacenados. |
| RNF-007 | Fiabilidad | Gestionar adecuadamente los errores y excepciones. |
| RNF-008 | Compatibilidad | Permitir la ejecución en equipos con Java compatible. |
| RNF-009 | Escalabilidad | Facilitar la incorporación de nuevas funcionalidades. |
| RNF-010 | Documentación | Mantener actualizada la documentación técnica del proyecto. |

## 4. Reglas de negocio

| ID | Regla |
|---|---|
| RN-001 | Cada mascota debe estar asociada a un propietario. |
| RN-002 | No deben existir propietarios con documentos de identidad duplicados. |
| RN-003 | Cada cita debe estar asociada a una mascota. |
| RN-004 | Los datos obligatorios deben validarse antes de guardarse. |
| RN-005 | El acceso al sistema requiere autenticación. |
| RN-006 | Los cobros deben contener importes válidos. |

## 5. Requisitos técnicos

- Java JDK compatible con el proyecto.
- Apache Maven.
- JavaFX.
- PostgreSQL.
- Supabase.
- Conexión a Internet.
- Variables de entorno correctamente configuradas.

## 6. Validación de requisitos

Los requisitos serán evaluados mediante pruebas unitarias, pruebas funcionales y verificaciones manuales de la aplicación.

Su cumplimiento deberá comprobarse durante las etapas de desarrollo y mantenimiento del sistema.

---

[Anterior: Descripción del proyecto](Descripcion-del-proyecto) | [Inicio](Home) | [Siguiente: Arquitectura de software](Arquitectura-de-software)
