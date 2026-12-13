
# Diseño de base de datos

## 1. Introducción

VetCare utiliza PostgreSQL como sistema gestor de bases de datos relacionales, alojado en la plataforma Supabase.

La comunicación entre la aplicación Java y la base de datos se realiza mediante JDBC.

El diseño permite organizar la información, mantener la integridad referencial y establecer relaciones entre las diferentes entidades del sistema.

## 2. Características de la base de datos

| Característica | Descripción |
|---|---|
| Motor | PostgreSQL |
| Alojamiento | Supabase |
| Modelo | Relacional |
| Conexión | JDBC |
| Autenticación | Supabase Auth |
| Tablas propias | 9 |
| Script principal | database/01_schema.sql |
| Datos iniciales | database/02_seed.sql |

## 3. Modelo entidad-relación

El siguiente diagrama representa las entidades y relaciones definidas en el script SQL del proyecto.

```mermaid
erDiagram
    AUTH_USERS ||--o| APP_USERS : autentica
    OWNERS ||--o{ PETS : posee
    PETS ||--o{ APPOINTMENTS : recibe
    VETS ||--o{ APPOINTMENTS : atiende
    APPOINTMENTS ||--o| CONSULTATIONS : genera
    CONSULTATIONS ||--o| INVOICES : genera
    INVOICES ||--o{ INVOICE_ITEMS : contiene
    SERVICES ||--o{ INVOICE_ITEMS : incluye

    AUTH_USERS {
        uuid id PK
    }

    APP_USERS {
        uuid id PK,FK
        varchar username UK
        varchar full_name
        varchar role
        boolean active
        timestamptz created_at
    }

    OWNERS {
        bigint id PK
        varchar document_id UK
        varchar full_name
        varchar phone
        varchar email UK
    }

    PETS {
        bigint id PK
        bigint owner_id FK
        varchar name
        varchar species
        varchar breed
        date birth_date
    }

    VETS {
        bigint id PK
        varchar license_number UK
        varchar full_name
        varchar specialty
    }

    APPOINTMENTS {
        bigint id PK
        bigint pet_id FK
        bigint vet_id FK
        timestamptz scheduled_at
        varchar reason
        varchar status
        numeric fee
    }

    SERVICES {
        bigint id PK
        varchar name UK
        numeric price
    }

    CONSULTATIONS {
        bigint id PK
        bigint appointment_id FK,UK
        varchar reason
        text diagnosis
        text treatment
    }

    INVOICES {
        bigint id PK
        bigint consultation_id FK,UK
        numeric total
        timestamptz issued_at
    }

    INVOICE_ITEMS {
        bigint id PK
        bigint invoice_id FK
        bigint service_id FK
        int quantity
        numeric subtotal
    }
```

## 4. Diccionario de datos

### Nomenclatura

- PK: clave primaria.
- FK: clave foránea.
- UNIQUE: valor único.
- NOT NULL: campo obligatorio.
- CHECK: restricción de validación.
- DEFAULT: valor predeterminado.
- IDENTITY: identificador generado automáticamente.

### 4.1. Tabla app_users

Almacena los perfiles de los usuarios asociados a Supabase Auth.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | UUID | No | PK, FK | Identificador de Supabase Auth |
| username | VARCHAR(50) | No | UNIQUE | Nombre de usuario |
| full_name | VARCHAR(120) | No | NOT NULL | Nombre completo |
| role | VARCHAR(20) | No | CHECK | Rol del usuario |
| active | BOOLEAN | No | DEFAULT TRUE | Estado del usuario |
| created_at | TIMESTAMPTZ | No | DEFAULT now() | Fecha de creación |

Roles permitidos:

- ADMIN
- VET
- RECEPTIONIST

### 4.2. Tabla owners

Almacena la información de los propietarios de las mascotas.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador del propietario |
| document_id | VARCHAR(20) | No | UNIQUE | Documento de identidad |
| full_name | VARCHAR(120) | No | NOT NULL | Nombre completo |
| phone | VARCHAR(20) | No | NOT NULL | Número telefónico |
| email | VARCHAR(120) | Sí | UNIQUE | Correo electrónico |

### 4.3. Tabla pets

Almacena los registros de las mascotas.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador de la mascota |
| owner_id | BIGINT | No | FK | Propietario asociado |
| name | VARCHAR(60) | No | NOT NULL | Nombre de la mascota |
| species | VARCHAR(20) | No | CHECK | Especie |
| breed | VARCHAR(60) | Sí | - | Raza |
| birth_date | DATE | Sí | - | Fecha de nacimiento |

Especies permitidas:

- DOG
- CAT
- BIRD
- OTHER

### 4.4. Tabla vets

Almacena los datos de los médicos veterinarios.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador del veterinario |
| license_number | VARCHAR(20) | No | UNIQUE | Número de licencia |
| full_name | VARCHAR(120) | No | NOT NULL | Nombre completo |
| specialty | VARCHAR(60) | No | NOT NULL | Especialidad |

### 4.5. Tabla appointments

Almacena las citas veterinarias.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador de la cita |
| pet_id | BIGINT | No | FK | Mascota asociada |
| vet_id | BIGINT | No | FK | Veterinario asignado |
| scheduled_at | TIMESTAMPTZ | No | NOT NULL | Fecha y hora de la cita |
| reason | VARCHAR(200) | No | NOT NULL | Motivo de la cita |
| status | VARCHAR(20) | No | CHECK, DEFAULT SCHEDULED | Estado de la cita |
| fee | NUMERIC(10,2) | No | CHECK, DEFAULT 0 | Tarifa de atención |

Estados permitidos:

- SCHEDULED: agendada.
- DONE: atendida.
- CANCELLED: cancelada.

La tarifa debe ser mayor o igual a cero.

### 4.6. Tabla services

Almacena el catálogo de servicios veterinarios.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador del servicio |
| name | VARCHAR(100) | No | UNIQUE | Nombre del servicio |
| price | NUMERIC(10,2) | No | CHECK | Precio del servicio |

El precio no puede ser negativo.

### 4.7. Tabla consultations

Almacena la información clínica de las consultas veterinarias.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador de la consulta |
| appointment_id | BIGINT | No | FK, UNIQUE | Cita asociada |
| reason | VARCHAR(255) | No | NOT NULL | Motivo de consulta |
| diagnosis | TEXT | No | NOT NULL | Diagnóstico |
| treatment | TEXT | No | NOT NULL | Tratamiento |

### 4.8. Tabla invoices

Almacena la información de las facturas.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador de la factura |
| consultation_id | BIGINT | No | FK, UNIQUE | Consulta asociada |
| total | NUMERIC(10,2) | No | CHECK | Importe total |
| issued_at | TIMESTAMPTZ | No | DEFAULT now() | Fecha de emisión |

El importe total debe ser mayor o igual a cero.

### 4.9. Tabla invoice_items

Almacena los servicios incluidos en cada factura.

| Campo | Tipo | Nulo | Restricciones | Descripción |
|---|---|---|---|---|
| id | BIGINT | No | PK, IDENTITY | Identificador del detalle |
| invoice_id | BIGINT | No | FK | Factura asociada |
| service_id | BIGINT | No | FK | Servicio asociado |
| quantity | INT | No | CHECK | Cantidad del servicio |
| subtotal | NUMERIC(10,2) | No | CHECK | Importe parcial |

Restricciones adicionales:

- La cantidad debe ser mayor que cero.
- El subtotal no puede ser negativo.
- La combinación invoice_id y service_id debe ser única.

## 5. Relaciones y cardinalidades

| Entidad principal | Entidad relacionada | Cardinalidad |
|---|---|---|
| auth.users | app_users | 1 a 0..1 |
| owners | pets | 1 a muchos |
| pets | appointments | 1 a muchos |
| vets | appointments | 1 a muchos |
| appointments | consultations | 1 a 0..1 |
| consultations | invoices | 1 a 0..1 |
| invoices | invoice_items | 1 a muchos |
| services | invoice_items | 1 a muchos |

## 6. Integridad de los datos

La base de datos utiliza diferentes mecanismos para mantener la consistencia de la información:

- Claves primarias para identificar registros.
- Claves foráneas para mantener la integridad referencial.
- Restricciones UNIQUE para evitar duplicados.
- Restricciones CHECK para validar valores.
- Restricciones NOT NULL para campos obligatorios.
- Identificadores generados automáticamente.
- Valores predeterminados mediante DEFAULT.

## 7. Manejo de valores monetarios

Los importes monetarios se almacenan utilizando NUMERIC(10,2), lo que permite trabajar con valores decimales exactos y evitar los problemas de precisión asociados a los tipos de punto flotante.

## 8. Autenticación

La tabla app_users se relaciona con auth.users de Supabase mediante un identificador UUID.

Supabase Auth administra la autenticación, mientras que app_users almacena la información complementaria del perfil y su rol.

La relación utiliza ON DELETE CASCADE para eliminar el perfil asociado cuando se elimina el usuario de autenticación.

## 9. Scripts SQL

Los scripts se encuentran en el directorio database del repositorio.

- 01_schema.sql: definición de tablas y restricciones.
- 02_seed.sql: datos iniciales del sistema.

## 10. Estado de la documentación

Este modelo corresponde al contenido de database/01_schema.sql de la rama feature/service-pricing.

La existencia de una tabla en el esquema no implica que todas sus operaciones estén implementadas en la interfaz gráfica.

Las ampliaciones del esquema deberán documentarse después de verificar su implementación.

---

[Anterior: Arquitectura de software](Arquitectura-de-software) | [Inicio](Home) | [Siguiente: Diagramas UML](Diagramas-UML)
