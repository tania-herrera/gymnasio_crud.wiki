## Diagrama entidad-relación (Mermaid)

Este nuevo diagrama ER muestra el esquema de la base de datos e ilustra las relaciones entre las entidades.

```mermaid
erDiagram
  COMPANY:::Company {
    bigint id PK, UK "Unique Identifier"
    string name "Legal Name"
    string tax_id UK "CIF/NIF/NIE"
    string address "Physical Address"
    string city "City"
    string province "Province"
    string zip_code "Zip code"
    string phone "Phone"
    string email "Email address"
    string website "Website"
    string currency "ISO 4217 currency code"
    bool status "Enabled/Disabled"
  }
  VENUE:::Venue {
    bigint id PK, UK "Unique Identifier"
    bigint company_id FK "Company"
    string name "Name"
    string address "Physical Address"
    string city "City"
    string province "Province"
    string zip_code "Zip code"
    string email "Email address"
    string phone "Phone"
    bool status "Enabled/Disabled"
  }
  PERSON:::Person {
    bigint id PK "Unique Identifier"
    string dni_nie UK "DNI/NIE"
    string first_name "First name"
    string last_name "Last name"
    date date_of_birth "Date of birth"
    string address "Physical Address"
    string email "Email address"
    string phone "Phone"
    bool status "Enabled/Disabled"
  }
  MEMBER:::Member {
    bigint id PK "Unique Identifier"
    bigint person_id FK, UK "Person"
    bigint venue_id FK "Venue"
    bool status "Enabled/Disabled"
  }
  EMPLOYEE:::Employee {
    bigint id PK "Unique Identifier"
    bigint person_id FK, UK "Person"
    date hire_date "Hire date"
    string department "Department"
    decimal salary "Salary"
    bigint venue_id FK "Venue"
    bool status "Enabled/Disabled"
  }
  TRAINER:::Trainer {
    bigint id PK "Unique Identifier"
    bigint employee_id FK, UK "Employee"
    string specialization "Specialization"
    string certification "Certification"
    bigint venue_id FK "Venue"
    int years_experience "Years experience"
    bool status "Enabled/Disabled"
  }
  TRAINING_SESSION:::TrainingSession {
    bigint id PK "Unique Identifier"
    string name "Name"
    datetime t_session_date "Session date"
    bigint trainer_id FK "Trainer"
    bigint venue_id FK "Venue"
  }
  BOOKING:::Booking {
    bigint id PK "Unique Identifier"
    bigint t_session_id FK "Training Session"
    bigint member_id FK "Member"
    datetime booking_date "Booking date"
  }
  INSTALMENT_PLAN:::InstalmentPlan {
    bigint id PK "Unique Identifier"
    string name UK "Name"
    int duration "Duration in months"
    decimal price "Price"
    bool status "Enabled/Disabled"
  }
  CONTRACT::: Contract {
    bigint id PK "Unique Identifier"
    bigint member_id FK "Member"
    bigint instalment_plan_id FK "Instalment Plan"
    bigint venue_id FK "Venue"
    datetime start_date "Start date"
    datetime end_date "End date"
    enum status "pending_payment, pending_start, active, suspended, expired, cancelled"
  }
  PAYMENT::: Payment {
    bigint id PK "Unique Identifier"
    bigint contract_id FK, UK "Contract"
    decimal amount "Amount"
    datetime payment_date "Payment date"
  }
  ACCESS_CONTROL:::AccessControl {
    bigint id PK "Unique Identifier"
    bigint member_id FK "Member"
    bigint venue_id FK "Venue"
    enum access_method "manual"
    datetime access_date "Access date"
    enum result "allowed, denied"
  }

  COMPANY ||--o{ VENUE : "has"
  PERSON ||--o| MEMBER : "has profile (0..1)"
  PERSON ||--o| EMPLOYEE : "has profile (0..1)"
  VENUE ||--o{ MEMBER : "registers"
  VENUE ||--o{ EMPLOYEE : "employs"
  VENUE ||--o{ CONTRACT : "formalizes"
  VENUE ||--o{ ACCESS_CONTROL : "logs at"
  VENUE ||--o{ TRAINING_SESSION : "hosts"
  VENUE ||--o{ TRAINER : "has"
  MEMBER ||--o{ CONTRACT : "signs"
  MEMBER ||--o{ ACCESS_CONTROL : "attempts access"
  MEMBER ||--o{ BOOKING : "books"
  INSTALMENT_PLAN ||--o{ CONTRACT : "defines terms"
  CONTRACT ||--o| PAYMENT : "has at most one (0..1)"
  EMPLOYEE ||--o| TRAINER : "may be"
  TRAINER ||--o{ TRAINING_SESSION : "leads"
  TRAINING_SESSION ||--o{ BOOKING : "receives"
```

<!-- <img width="800" height="600" alt="diagrama_er_gimnasio" src="https://github.com/user-attachments/assets/505d6e79-573d-48fb-9761-7e051fbc6038" /> -->

---

Entidades y atributos

### member
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| ... | ... | ... | ... |

### venue
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| ... | ... | ... | ... |

### instalment_plan
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| ... | ... | ... | ... |

### recruitment
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| member_id | INT | FK → member | |
| instalment_plan_id | INT | FK → instalment_plan | |
| ... | ... | ... | ... |

### payments
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| recruitment_id | INT | FK → recruitment | |
| ... | ... | ... | ... |

### access_control
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| member_id | INT | FK → member | ``Member`` que accede |
| employee_id | INT | FK (nullable) | ``Employee`` que autoriza un ``acceso manual`` |
| access_method | ... | | Cómo se registró el acceso |
| manually_motif | ... | | Motivo si el acceso fue manual |
| ... | ... | ... | ... |

### trainer
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| ... | ... | ... | ... |

### training_session
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Unique Identifier |
| trainer_id | INT | FK → trainer | |
| ... | ... | ... | ... |

---
### Relaciones y cardinalidades adicionales o ajustadas

Se proponen los siguientes ajustes para reflejar la separación entre los datos personales y los perfiles que una persona puede tener dentro del gimnasio, así como completar las relaciones del control de acceso.

| Relación                       | Cardinalidad | Explicación                                                                                                                                                                | ¿Incluida en el alcance inicial?     |
| ------------------------------ | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| `COMPANY → VENUE`              | 1:N          | Una empresa puede tener varias sedes; cada sede pertenece a una única empresa.                                                                | Sí |
| `person` → `member`            | 1 a 0..1     | Una `person` puede no tener perfil de `member` o tener uno solo. Cada `member` debe corresponder a una única `person`.                                                     | Sí                                   |
| `person` → `employee`          | 1 a 0..1     | Una `person` puede no tener perfil de `employee` o tener uno solo. Cada `employee` debe corresponder a una única `person`.                                                 | Sí                                   |
| `venue` → `member`             | 1 a N        | Una `venue` puede tener asociados varios `members`. Cada `member` pertenece a una única `venue` de referencia.                                                             | Sí                                   |
| `venue` → `employee`           | 1 a N        | Una `venue` puede tener varios `employees`. Cada `employee` está asociado a una única `venue`.                                                                             | Sí                                   |
| `member` → `contract`          | 1 a N        | Un `member` puede tener varios `contracts` a lo largo del tiempo. Cada `contract` pertenece a un único `member`.                                                           | Sí                                   |
| `instalment_plan` → `contract` | 1 a N        | Un `instalment_plan` puede estar asociado a muchos `contracts`. Cada `contract` corresponde a un único plan.                                                               | Sí                                   |
| `venue` → `contract`           | 1 a N        | Una `venue` puede formalizar varios `contracts`. Cada `contract` registra una única `venue` de formalización.                                                              | Sí                                   |
| `contract` → `payments`        | 1 a 1        | Cada `contract` puede tener un `payments`. Cada `payment` corresponde a un único `contract`.                                                                     | Sí                                   |
| `member` → `access_control`    | 1 a N        | Un `member` puede tener muchos registros de `access_control`. Cada registro corresponde a un único `member`.                                                               | Sí                                   |
| `venue` → `access_control`     | 1 a N        | Una `venue` puede tener muchos registros de acceso. Cada registro de `access_control` corresponde a una única `venue`.                                                     | Sí                                   |
| `trainer` → `training_session` | 1 a N        | Un `trainer` puede impartir varias `training_sessions`. Cada sesión corresponde a un único `trainer`.                                                                      | No                                   |


## Aclaraciones sobre las relaciones y cardinalidades

### 1. Relación entre CONTRACT y PAYMENT

Se propone modificar la cardinalidad de la relación entre `CONTRACT` y `PAYMENT`, pasando de una relación de uno a muchos (`1:N`) a una relación de uno a uno opcional (`1:0..1`).

La propuesta consiste en simplificar la gestión de pagos para la primera versión del sistema, estableciendo que cada contratación pueda tener como máximo un pago, correspondiente al importe completo del contrato.

Con esta modificación:

- Cada `CONTRACT` podrá tener cero o un `PAYMENT`.
- Cada `PAYMENT` deberá estar asociado obligatoriamente a un único `CONTRACT`.
- No se contemplarán pagos parciales ni varios pagos asociados a una misma contratación.

Esta simplificación busca reducir la complejidad de implementación, las validaciones necesarias y las pruebas relacionadas con la gestión de pagos, permitiendo concentrar el desarrollo en el flujo principal de contratación y pago.

La propuesta requiere revisar las reglas definidas en el contrato de datos CT-04 para asegurar que sean coherentes con esta modificación.

### 2. Relación entre PERSON y MEMBER

Se establece una relación de uno a uno opcional (`1:0..1`).

Una persona podrá tener como máximo un perfil de socio. Cada socio deberá estar asociado obligatoriamente a una única persona.

### 3. Relación entre PERSON y EMPLOYEE

Se establece una relación de uno a uno opcional (`1:0..1`).

Una persona podrá tener como máximo un perfil de empleado. Cada empleado deberá estar asociado obligatoriamente a una única persona.

### 4. Relación entre VENUE y ACCESS_CONTROL

Se incorpora explícitamente la relación de uno a muchos (`1:N`).

Cada registro de acceso deberá identificar la sede en la que se produjo. Una sede podrá tener múltiples registros de acceso.

### 5. Identificación del usuario que registra un acceso

De acuerdo a lo que hablamos, no se contempla una relación directa entre `EMPLOYEE` y `ACCESS_CONTROL`.

La identificación del usuario que realiza la operación se gestionará mediante el sistema de autenticación y los mecanismos de registro de actividad de Django, evitando duplicar esa información en la entidad de control de acceso.



**Estado:** propuesta de ajuste pendiente de validación del equipo.
---

## Reglas de negocio reflejadas en el modelo
- Un ``member`` solo puede acceder si tiene una **contratación activa**.
- El ``access control`` requiere **id del empleado** y **motivo  del registro manual**.
- _(añade aquí otras reglas)_

---

## Decisiones de diseño
- **Pulsera:** queda fuera de esta versión. Se añadirá si hay tiempo, y entonces el ``access control`` pasará a asociarse con ella.
- **Normalización:** _(indica el nivel y por qué)_
- **Restricciones:** _(claves únicas, NOT NULL, ON DELETE, etc.)_

---

## Pendiente / mejoras futuras
- Incorporar la tabla `pulsera`.
- _(otras ideas)_