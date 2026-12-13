
# Diagramas UML

## 1. Introducción

Los diagramas UML permiten representar la estructura, el comportamiento y las interacciones de los componentes del sistema VetCare.

La documentación se basa en el código fuente de la rama feature/service-pricing.

## 2. Diagrama de clases

El siguiente diagrama representa una vista parcial de las clases y dependencias relacionadas con la gestión de citas veterinarias.

```mermaid
classDiagram
    direction TB

    class AppointmentService {
        -AppointmentRepository appointmentRepository
        -PetRepository petRepository
        -FeeStrategy feeStrategy
        -DatabaseConnection billingDb
        -TransactionManager transactionManager
        +schedule(petId, vetId, when, reason) Appointment
        +findById(id) Appointment
        +findAll() List
        +cancel(id) void
        +attend(id) Appointment
        +attend(id, items) Appointment
        +registerAndCharge(petId, vetId, reason) Appointment
        +registerAndCharge(petId, vetId, reason, items) Appointment
        +schedule(petId, vetId, when, reason, items) Appointment
        +findVeterinarians() List
        +findEstimate(appointmentId) List
        -requireBilling() void
        -lockAppointment(id) void
        -applyServices(appointment, items) void
    }

    class Appointment {
        +getId() long
        +getVetId() long
        +getStatus() AppointmentStatus
        +cancel()
        +complete()
        +setFee(fee)
    }

    class AppointmentServiceItem {
        +serviceId()
        +quantity()
        +unitPrice()
        +subtotal()
    }

    class AppointmentStatus {
        <<enumeration>>
        SCHEDULED
        DONE
        CANCELLED
    }

    class AppointmentRepository {
        <<interface>>
        +findById(id)
        +findAll()
        +findByTimeSlot(when)
        +save(appointment)
        +update(appointment)
    }

    class PetRepository {
        <<interface>>
        +findById(id)
    }

    class FeeStrategy {
        <<interface>>
        +calculate(appointment)
    }

    class ServiceFeeStrategy

    class StandardFeeStrategy

    class EmergencyFeeStrategy

    class DatabaseConnection {
        +getConnection()
    }

    class TransactionManager {
        +execute(operation)
    }

    class JdbcAppointmentServiceItemRepository {
        +saveAll(appointmentId, items)
    }

    class JdbcAppointmentEstimateRepository {
        +saveAll(appointmentId, items)
        +findByAppointmentId(appointmentId)
    }

    AppointmentService --> AppointmentRepository
    AppointmentService --> PetRepository
    AppointmentService --> FeeStrategy
    AppointmentService --> DatabaseConnection
    AppointmentService --> TransactionManager
    AppointmentService ..> Appointment
    AppointmentService ..> AppointmentServiceItem
    AppointmentService ..> ServiceFeeStrategy
    AppointmentService ..> JdbcAppointmentServiceItemRepository
    AppointmentService ..> JdbcAppointmentEstimateRepository
    Appointment --> AppointmentStatus

    FeeStrategy <|.. ServiceFeeStrategy
    FeeStrategy <|.. StandardFeeStrategy
    FeeStrategy <|.. EmergencyFeeStrategy
```

El diagrama muestra las dependencias principales de AppointmentService y los componentes relacionados con el cálculo de tarifas.

## 3. Diagrama de casos de uso

El siguiente diagrama representa de manera conceptual las funcionalidades principales de VetCare.

```mermaid
flowchart LR
    U[Usuario del sistema]

    subgraph VetCare
        UC1([Iniciar sesion])
        UC2([Gestionar propietarios])
        UC3([Gestionar mascotas])
        UC4([Agendar citas])
        UC5([Cancelar citas])
        UC6([Atender citas])
        UC7([Gestionar servicios])
        UC8([Generar presupuestos])
        UC9([Registrar cobros])
        UC10([Generar reportes])
        UC11([Exportar PDF y CSV])
        UC12([Cerrar sesion])
    end

    U --- UC1
    U --- UC2
    U --- UC3
    U --- UC4
    U --- UC5
    U --- UC6
    U --- UC7
    U --- UC8
    U --- UC9
    U --- UC10
    U --- UC11
    U --- UC12
```

El sistema contempla los siguientes roles:

- ADMIN: administrador.
- VET: médico veterinario.
- RECEPTIONIST: recepcionista.

Los permisos específicos de cada rol deberán verificarse en los componentes de autenticación y autorización.

## 4. Diagrama de secuencia: agendar cita

Representa el proceso de registro de una cita veterinaria mediante el método schedule.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant C as Controlador
    participant S as AppointmentService
    participant P as PetRepository
    participant R as AppointmentRepository
    participant DB as PostgreSQL

    U->>C: Introducir datos de la cita
    C->>S: schedule(petId, vetId, when, reason)
    S->>P: findById(petId)
    P-->>S: Resultado de busqueda

    S->>S: Validar fecha y motivo

    S->>R: findByTimeSlot(when)
    R-->>S: Citas del horario

    alt Datos validos y horario disponible
        S->>S: Crear Appointment
        S->>R: save(appointment)
        R->>DB: INSERT
        DB-->>R: Resultado
        R-->>S: Operacion finalizada
        S-->>C: Appointment
        C-->>U: Cita agendada
    else Validacion incorrecta
        S-->>C: Excepcion
        C-->>U: Mostrar mensaje de error
    end
```

### Validaciones

- La mascota debe existir.
- La fecha y hora son obligatorias.
- El motivo no puede estar vacío.
- La fecha no puede ser anterior al momento actual.
- El veterinario no puede tener otra cita no cancelada en el mismo horario.

## 5. Diagrama de secuencia: cobro por servicios

Representa el proceso de atención de una cita existente utilizando servicios seleccionados.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant C as Controlador
    participant S as AppointmentService
    participant T as TransactionManager
    participant DB as PostgreSQL
    participant F as ServiceFeeStrategy
    participant R as JdbcAppointmentServiceItemRepository
    participant A as AppointmentRepository

    U->>C: Seleccionar servicios
    C->>S: attend(id, items)
    S->>S: requireBilling()
    S->>T: execute(operation)
    T->>S: Ejecutar operacion
    S->>DB: Bloquear cita con FOR UPDATE
    S->>A: findById(id)
    A-->>S: Appointment
    S->>S: complete()

    loop Cada servicio seleccionado
        S->>DB: Consultar servicio con FOR SHARE
        DB-->>S: Datos del servicio
        S->>S: Validar disponibilidad, cantidad y precio
    end

    S->>F: calculate(appointment)
    F-->>S: Total calculado
    S->>S: setFee(total)
    S->>R: saveAll(appointmentId, items)
    S->>A: update(appointment)
    S-->>T: Appointment
    T-->>S: Resultado
    S-->>C: Cita atendida
    C-->>U: Mostrar resultado del cobro
```

### Reglas de negocio del cobro

- Debe seleccionarse al menos un servicio.
- No se permiten servicios duplicados.
- Los servicios deben estar activos.
- La cantidad debe estar entre 1 y 100.
- Los precios no pueden ser negativos.
- Los precios admiten hasta dos posiciones decimales.
- El total no puede superar 99999999.99.

## 6. Diagrama de estados

Representa el ciclo de vida conceptual de una cita veterinaria.

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED
    SCHEDULED --> DONE : Atender cita
    SCHEDULED --> CANCELLED : Cancelar cita
    DONE --> [*]
    CANCELLED --> [*]
```

| Estado | Descripción |
|---|---|
| SCHEDULED | Cita agendada. |
| DONE | Cita atendida. |
| CANCELLED | Cita cancelada. |

Las transiciones definitivas dependen de las validaciones implementadas en la entidad Appointment.

## 7. Diagrama de actividades: generar presupuesto

```mermaid
flowchart TD
    A([Inicio]) --> B[Seleccionar servicios]
    B --> C{Hay servicios seleccionados?}
    C -- No --> E[Mostrar error]
    C -- Si --> D[Validar servicios]
    D --> F{Datos validos?}
    F -- No --> E
    F -- Si --> G[Calcular subtotales]
    G --> H[Calcular total estimado]
    H --> I{Total permitido?}
    I -- No --> E
    I -- Si --> J[Agendar cita]
    J --> K[Guardar presupuesto]
    K --> L([Fin])
    E --> M([Operacion rechazada])
```

El presupuesto se registra mediante JdbcAppointmentEstimateRepository dentro de una operación gestionada por TransactionManager.

## 8. Patrones de diseño

| Patrón | Componentes | Propósito |
|---|---|---|
| Singleton | DatabaseConnection | Administrar una instancia compartida de conexión. |
| Repository | Interfaces Repository e implementaciones JDBC | Separar el acceso a datos. |
| Strategy | FeeStrategy y sus estrategias | Intercambiar algoritmos de cálculo de tarifas. |
| Factory | ReportExporterFactory | Centralizar la creación de exportadores. |
| Observer | AppointmentListener y componentes relacionados | Gestionar notificaciones de citas. |

## 9. Consideraciones técnicas

Los diagramas representan vistas parciales del sistema y no incluyen todos los atributos y métodos de cada clase.

Las relaciones y comportamientos de los componentes cuyo código fuente no se ha revisado completamente deberán validarse durante el mantenimiento de la documentación.

---

[Anterior: Diseño de base de datos](Diseno-de-base-de-datos) | [Inicio](Home) | [Siguiente: Tecnologías utilizadas](Tecnologias-utilizadas)
