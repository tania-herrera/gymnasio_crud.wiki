```mermaid
erDiagram
  COMPANY:::Company {
    bigint id PK, UK "Unique Identifier"
    string name "Legal Name"
    string email "Email address"
    string address "Physical Address"
    string zip_code "Zip code"
    string currency "Currency"
    bool status "Enabled/Disabled"
  }
  VENUE:::Venue {
    bigint id PK, UK "Unique Identifier"
    bigint company_id FK "Company"
    string name "Name"
    string email "Email address"
    string address "Physical Address"
    string zip_code "Zip code"
    bool status "Enabled/Disabled"
  }
  PERSON:::Person {
    bigint id PK "Unique Identifier"
    string first_name "First name"
    string last_name "Last name"
    int dni UK "DNI"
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
    bigint venue_id FK "Venue"
    bool status "Enabled/Disabled"
  }
  TRAINER:::Trainer {
    bigint id PK
    bigint employee_id FK "Employee"
    bigint venue_id FK "Venue"
    bool status "Enabled/Disabled"
  }
  TRAINING_SESSION:::TrainingSession {
    bigint id PK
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
    string name "Name"
    int duration "Duration in number"
    decimal price "Price"
    bool status "Enabled/Disabled"
  }
  RECRUITMENT:::Recruitment {
    bigint id PK "Unique Identifier"
    bigint member_id FK "Member"
    bigint venue_id FK "Venue"
    datetime start_date "Start date"
    datetime end_date "End date"
    string status
  }
  PAYMENTS:::Payments {
    bigint id PK "Unique Identifier"
    bigint recruitment_id FK
    decimal amount
    datetime payment_date
  }
  ACCESS_CONTROL:::AccessControl {
    bigint id PK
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
  EMPLOYEE ||--o{ TRAINER : "can be"
  PERSON ||--o{ EMPLOYEE : "can be"
  PERSON ||--o{ MEMBER : "can be"
  BOOKING ||--o{ PAYMENTS : generates
  INSTALMENT_PLAN ||--o{ RECRUITMENT : "sets out"
  TRAINING_SESSION ||--o{ BOOKING: "can be booked"
  TRAINING_SESSION ||--o{ TRAINER: "is led by"
```

<!-- <img width="800" height="600" alt="diagrama_er_gimnasio" src="https://github.com/user-attachments/assets/505d6e79-573d-48fb-9761-7e051fbc6038" /> -->


Entidades y atributos

### socio
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | Identificador del socio |
| ... | ... | ... | ... |

### sede
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| ... | ... | ... | ... |

### plan_cuota
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| ... | ... | ... | ... |

### contratacion
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| socio_id | INT | FK → socio | |
| plan_cuota_id | INT | FK → plan_cuota | |
| ... | ... | ... | ... |

### pago
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| contratacion_id | INT | FK → contratacion | |
| ... | ... | ... | ... |

### control_acceso
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| socio_id | INT | FK → socio | Socio que accede |
| empleado_id | INT | FK (nullable) | Empleado que autoriza un acceso manual |
| metodo_acceso | ... | | Cómo se registró el acceso |
| motivo_manual | ... | | Motivo si el acceso fue manual |
| ... | ... | ... | ... |

### entrenador
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| ... | ... | ... | ... |

### clase
| Columna | Tipo | Clave | Descripción |
|---|---|---|---|
| id | INT | PK | |
| entrenador_id | INT | FK → entrenador | |
| ... | ... | ... | ... |

## 4. Relaciones y cardinalidad
| Relación | Cardinalidad | Explicación |
|---|---|---|
| socio → contratacion | 1 a N | Un socio puede tener varias contrataciones a lo largo del tiempo |
| plan_cuota → contratacion | 1 a N | Un plan puede contratarlo muchos socios |
| contratacion → pago | 1 a N | Cada contratación genera uno o varios pagos |
| socio → control_acceso | 1 a N | Un socio puede registrar muchos accesos |
| entrenador → clase | 1 a N | Un entrenador puede impartir varias clases |

## 5. Reglas de negocio reflejadas en el modelo
- Un socio solo puede acceder si tiene una **contratación activa**.
- El acceso manual requiere `empleado_id` y `motivo_manual`.
- _(añade aquí otras reglas)_

## 6. Decisiones de diseño
- **Pulsera:** queda fuera de esta versión. Se añadirá si hay tiempo, y entonces `control_acceso` pasará a asociarse con ella.
- **Normalización:** _(indica el nivel y por qué)_
- **Restricciones:** _(claves únicas, NOT NULL, ON DELETE, etc.)_

## 7. Pendiente / mejoras futuras
- Incorporar la tabla `pulsera`.
- _(otras ideas)_