
# Pruebas de software

Las pruebas de VetCare tienen como objetivo verificar el funcionamiento de los componentes y detectar errores durante el desarrollo.

## Herramientas utilizadas

- JUnit 5.
- Apache Maven.
- Java.
- PostgreSQL.
- Supabase.

## Pruebas unitarias

Se han desarrollado pruebas relacionadas con:

- Registro de propietarios.
- Registro de mascotas.
- Operaciones CRUD.
- Conexión a la base de datos.
- Autenticación.
- Patrones de diseño.
- Gestión de transacciones.
- Permisos de usuarios.

## Pruebas funcionales

| Funcionalidad | Resultado |
|---|---|
| Inicio de sesión | Verificado |
| Gestión de dueños | Verificado |
| Gestión de mascotas | Verificado |
| Gestión de citas | Verificado |
| Cobro de consultas | Verificado |
| Exportación CSV y PDF | Verificado |
| Restricción visual de servicios | Verificado |

## Pruebas de permisos

La ejecución de RolePermissionTest obtuvo los siguientes resultados:

- Pruebas ejecutadas: 8.
- Fallos: 0.
- Errores: 0.
- Pruebas omitidas: 0.
- Resultado: BUILD SUCCESS.

## Ejecución de pruebas

Para compilar el proyecto:

    mvn clean compile

Para ejecutar las pruebas:

    mvn test

Algunas pruebas de integración requieren configurar previamente la conexión a Supabase.

## Conclusión

Las pruebas permiten mejorar la estabilidad del sistema y verificar los cambios realizados durante su desarrollo.

[Volver al inicio](Home)
