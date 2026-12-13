
# Arquitectura de software

## 1. Introducción

VetCare utiliza una arquitectura por capas que permite separar las responsabilidades de los componentes del sistema, facilitando el mantenimiento, la reutilización del código y la incorporación de nuevas funcionalidades.

## 2. Arquitectura general

El sistema está organizado en diferentes capas que se encargan de la presentación, la lógica de negocio, la persistencia y la configuración.

```mermaid
flowchart TD
    A[Usuario] --> B[Interfaz JavaFX y FXML]
    B --> C[Controladores]
    C --> D[Capa de servicios]
    D --> E[Capa de repositorios]
    E --> F[JDBC]
    F --> G[(PostgreSQL - Supabase)]
    D --> H[Supabase Auth]
```

## 3. Estructura del proyecto

El código fuente se organiza mediante paquetes Java.

```text
com.vetcare/
├── App.java
├── config/
├── domain/
├── exception/
├── repository/
│   └── jdbc/
├── report/
├── service/
└── ui/
```

## 4. Descripción de las capas

### 4.1. Capa de presentación (UI)

Responsable de la interacción entre el usuario y el sistema.

Utiliza JavaFX y FXML para construir las interfaces gráficas y gestionar los eventos generados por el usuario.

### 4.2. Capa de dominio (Domain)

Contiene las entidades que representan los elementos principales del sistema.

Entre sus clases se encuentran:

- Owner
- Pet
- Appointment
- User
- Role
- Species
- AppointmentStatus

### 4.3. Capa de servicios (Service)

Contiene la lógica de negocio, las validaciones y la coordinación de las operaciones del sistema.

Clases principales:

- OwnerService
- PetService
- AppointmentService
- AuthService

### 4.4. Capa de persistencia (Repository)

Responsable del acceso a los datos almacenados en PostgreSQL.

Utiliza interfaces de repositorio e implementaciones JDBC para separar la lógica de negocio de las operaciones de base de datos.

Interfaces principales:

- OwnerRepository
- PetRepository
- AppointmentRepository
- UserRepository

### 4.5. Capa de configuración (Config)

Administra la configuración general de la aplicación y la conexión con la base de datos.

Clases principales:

- AppConfig
- DatabaseConnection

Las credenciales se gestionan mediante variables de entorno para evitar su exposición directa en el código fuente.

### 4.6. Gestión de excepciones (Exception)

Centraliza las excepciones relacionadas con las operaciones del sistema.

Permite gestionar errores de autenticación, acceso a datos, validaciones y reglas de negocio.

### 4.7. Generación de reportes (Report)

Contiene los componentes encargados de generar y exportar reportes administrativos.

Clases principales:

- CsvReportGenerator
- PdfReportGenerator

## 5. Patrones de diseño

### Repository

Separa las operaciones de acceso a datos de la lógica de negocio mediante interfaces e implementaciones.

### Singleton

Se utiliza en DatabaseConnection para administrar una instancia compartida del componente de conexión a la base de datos.

### Service Layer

Centraliza las reglas de negocio y coordina las operaciones entre los controladores y los repositorios.

## 6. Flujo de una operación

El siguiente diagrama representa el flujo conceptual del registro de un propietario.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant C as Controlador
    participant S as OwnerService
    participant R as OwnerRepository
    participant DB as PostgreSQL

    U->>C: Introducir datos
    C->>S: Solicitar registro
    S->>S: Validar información
    S->>R: Guardar propietario
    R->>DB: Ejecutar operación SQL
    DB-->>R: Resultado
    R-->>S: Resultado de operación
    S-->>C: Confirmación
    C-->>U: Mostrar resultado
```

## 7. Beneficios de la arquitectura

- Separación de responsabilidades.
- Mayor facilidad de mantenimiento.
- Reutilización de componentes.
- Organización del código fuente.
- Facilidad para realizar pruebas.
- Incorporación de nuevas funcionalidades.
- Separación entre la interfaz y la base de datos.

---

[Anterior: Requisitos del sistema](Requisitos-del-sistema) | [Inicio](Home) | [Siguiente: Diseño de base de datos](Diseno-de-base-de-datos)
