Este diagrama ER muestra el esquema de la base de datos e ilustra las relaciones entre las entidades.

```mermaid
erDiagram
  COMPANY:::Company {
    bigint id PK, UK "Unique Identifier"
    string name "Legal Name"
    string tax_id "CIF/NIF/NIE"
    string address "Physical Address"
    string city "City"
    string province "Province"
    string zip_code "Zip code"
    string phone "Phone"
    string email "Email address"
    string website "Website"
    string currency "Currency"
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
    string first_name "First name"
    string last_name "Last name"
    date date_of_birth "Date of birth"
    string phone "Phone"
    string dni UK "DNI"
    bool status "Enabled/Disabled"
  }
  MEMBER:::Member {
    bigint id PK "Unique Identifier"
    bigint person_id FK "Person"
    bigint venue_id FK "Venue"
    bool status "Enabled/Disabled"
  }
  EMPLOYEE:::Employee {
    bigint id PK "Unique Identifier"
    bigint person_id FK "Person"
    date hire_date "Hire date"
    string department "Department"
    decimal salary "Salary"
    bigint venue_id FK "Venue"
    bool status "Enabled/Disabled"
  }
  TRAINER:::Trainer {
    bigint id PK "Unique Identifier"
    bigint employee_id FK "Employee"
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
    bigint booking_id FK "Booking reference"
  }
  BOOKING:::Booking {
    bigint id PK "Unique Identifier"
    bigint t_session_id FK "Training Session"
    bigint member_id FK "Member"
    datetime booking_date "Booking date"
  }
  INSTALMENT_PLAN:::InstalmentPlan {
    bigint id PK "Unique Identifier"
    string name "Name"
    int duration "Duration in number"
    decimal price "Price"
    bool status "Enabled/Disabled"
  }
  RECRUITMENT:::Recruitment {
    bigint id PK "Unique Identifier"
    bigint member_id FK "Member"
    bigint instalment_plan_id FK "Instalment Plan"
    bigint venue_id FK "Venue"
    datetime start_date "Start date"
    datetime end_date "End date"
    string status "Status"
  }
  PAYMENTS:::Payments {
    bigint id PK "Unique Identifier"
    bigint recruitment_id FK "Recruitment"
    decimal amount "Amount"
    datetime payment_date "Payment date"
  }
  ACCESS_CONTROL:::AccessControl {
    bigint id PK "Unique Identifier"
    bigint member_id FK "Member"
    bigint employee_id FK "Employee"
    bigint venue_id FK "Venue"
    enum access_method "Access method"
    string manually_motif "Manually Motif"
    datetime access_date "Access date"
    enum result "Result"
  }
  COMPANY ||--o{ VENUE : has
  VENUE ||--o{ MEMBER : has
  VENUE ||--o{ EMPLOYEE : employs
  VENUE ||--o{ RECRUITMENT : initiates
  VENUE ||--o{ TRAINING_SESSION : hosts
  MEMBER ||--o{ RECRUITMENT : "make contracts"
  MEMBER ||--o{ ACCESS_CONTROL : "log in"
  MEMBER ||--o{ BOOKING : books
  EMPLOYEE |o--o{ ACCESS_CONTROL : "manually logs"
  EMPLOYEE ||--o{ TRAINER : "may be assigned trainer role"
  PERSON ||--o{ EMPLOYEE : "may become"
  PERSON ||--o{ MEMBER : "may become"
  RECRUITMENT ||--o{ PAYMENTS : generates
  INSTALMENT_PLAN ||--o{ RECRUITMENT : "sets out"
  TRAINING_SESSION ||--o{ BOOKING: "can be booked"
  TRAINING_SESSION ||--o{ TRAINER: "is led by"
```

**NOTA:** Generado con el [generador de diagramas ER en Markdown](https://markdown.org/tools/diagrams/er-database/).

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

## Relaciones y cardinalidad
| Relación | Cardinalidad | Explicación |
|---|---|---|
| member → recruitment | 1 a N | Un ``member`` puede tener varias recruitments a lo largo del tiempo |
| instalment_plan → recruitment | 1 a N | Un ``instalment plan`` puede contratarlo muchos members |
| recruitment → payments | 1 a N | Cada ``recruitment`` genera uno o varios ``payments`` |
| member → access_control | 1 a N | Un ``member`` puede registrar muchos ``access control`` |
| trainer → training_session | 1 a N | Un ``trainer`` puede impartir varias ``training sessions`` |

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