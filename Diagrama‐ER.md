# Modelo de datos

> **Versión:** 0.7
> **Fecha:** 17/12/2026
> **Estado de esta copia:** Ajuste aplicado en la documentación de trabajo conforme a DEC-016 para la relación `PERSON`–`DJANGO_USER`–`MEMBER`. La Wiki compartida conserva su contenido publicado hasta que se autorice y verifique la actualización.
> **Versión base anterior:** 0.6 (cierre documental interno de la PR #36; no equivale a aprobación del equipo ni publicación).

> **Nota de reconciliación · 16/12/2026:** [PR #50 de código](https://github.com/tania-herrera/gymnasio_crud/pull/50) fusionada en `develop`. El cambio estructural `PERSON.user_id` opcional y único está reflejado en esta versión candidata; no se deduce de ello que la vinculación de una persona preexistente mediante coincidencia de correo esté autorizada (OBS-01 pendiente en PR documental #36). No publicar esta copia sin revisión y autorización. Las definiciones de `INSTALMENT_PLAN`, `CONTRACT`, `CONTRACT_STATUS_HISTORY` y `PAYMENT` se preservan sin alteración en esta reconciliación.

> **Propuesta adicional · US-07 (Issue #22), 16/12/2026:** se documenta una estructura técnica auxiliar creada localmente para idempotencia. No forma parte de `develop` ni modifica el modelo funcional aprobado. En el corte del 16/12 permanecía pendiente de revisión del equipo y validación técnica. **Actualización posterior del corte local · 17/12/2026:** opción 1B — Implementada y validada localmente, pendiente de revisión e integración. Pendiente de aprobación del equipo; no integrada en `develop`.

## Objetivo

Este documento recoge el modelo de datos propuesto para el sistema Gymnasio CRUD.

Su objetivo es definir las entidades, sus atributos, las relaciones y cardinalidades, así como las reglas de negocio y decisiones de diseño que permiten mantener la coherencia e integridad de la información.

El modelo se elabora a partir de la propuesta funcional, las historias de usuario, sus dependencias y los contratos de datos y API definidos para el proyecto.

También identifica las entidades y funcionalidades previstas para futuras iteraciones, diferenciándolas de las que forman parte del alcance de la primera entrega.

## 1. Diagrama entidad-relación (Mermaid)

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
  DJANGO_USER:::User {
    int id PK "Unique Identifier"
    string username UK "Username"
    string password "Password"
    string email "Email address"
    string first_name "First name"
    string last_name "Last name"
    bool is_active "Is active?"
    bool is_staff "Is staff?"
    bool is_superuser "Is superuser?"
    datetime date_joined "Date joined"
    datetime last_login "Last login"
  }
  DJANGO_GROUP:::Group {
    bigint id PK, UK "Unique Identifier"
    string name "Name"
  }
  DJANGO_USER_GROUPS:::UserGroups {
    bigint id PK "Unique Identifier"
    int user_id FK "User"
    bigint groups_id FK "Groups"
  }
  PERSON:::Person {
    bigint id PK "Unique Identifier"
    int user_id FK, UK "Optional functional Django account"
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
  }
  CONTRACT_STATUS_HISTORY:::ContractStatusHistory {
    bigint id PK "Unique Identifier"
    bigint contract_id FK "Contract"
    enum status "pending_payment, pending_start, active, expired, cancelled"
    datetime changed_at "Status change date"
    string observation "Status change observation"
  }
  PAYMENT::: Payment {
    bigint id PK "Unique Identifier"
    bigint contract_id FK, UK "Contract"
    decimal amount "Amount"
    datetime payment_date "Payment date"
  }
  ACCESS_CONTROL:::AccessControl {
    bigint id PK "Unique Identifier"
    bigint member_id FK "Member profile (MEMBER; NOT NULL)"
    int registered_by_id FK "Employee account (DJANGO_USER)"
    bigint venue_id FK "Venue"
    enum access_method "manual"
    datetime access_date "Access date"
    enum result "allowed, denied"
  }

  %% Django authentication tables: represented here, not implemented as project models.
  DJANGO_USER ||--o{ DJANGO_USER_GROUPS : "belongs to groups"
  DJANGO_GROUP ||--o{ DJANGO_USER_GROUPS : "contains users"
  COMPANY ||--o{ VENUE : "has"
  DJANGO_USER o|--o| PERSON : "optional account link"
  PERSON ||--o| MEMBER : "has profile (0..1)"
  PERSON ||--o| EMPLOYEE : "has profile (0..1)"
  VENUE ||--o{ MEMBER : "registers"
  VENUE ||--o{ EMPLOYEE : "employs"
  VENUE ||--o{ CONTRACT : "formalizes"
  VENUE ||--o{ ACCESS_CONTROL : "logs at"
  VENUE ||--o{ TRAINING_SESSION : "hosts"
  VENUE ||--o{ TRAINER : "has"
  MEMBER ||--o{ CONTRACT : "signs"
  MEMBER ||--o{ ACCESS_CONTROL : "member_id (member)"
  MEMBER ||--o{ BOOKING : "books"
  INSTALMENT_PLAN ||--o{ CONTRACT : "defines terms"
  CONTRACT ||--o| PAYMENT : "has at most one (0..1)"
  CONTRACT ||--o{ CONTRACT_STATUS_HISTORY : "has status history"
  EMPLOYEE ||--o| TRAINER : "may be"
  TRAINER ||--o{ TRAINING_SESSION : "leads"
  TRAINING_SESSION ||--o{ BOOKING : "receives"
  DJANGO_USER ||--o{ ACCESS_CONTROL : "registered_by_id (employee)"
```

**Criterio de esta revisión:** `ACCESS_CONTROL.member_id` se define como FK obligatoria (`NOT NULL`) hacia `MEMBER`. La operación registra únicamente intentos de socios identificados mediante DNI/NIE. Cuando no exista una persona o un perfil de socio asociado al documento introducido, no se crea un registro en `ACCESS_CONTROL`. La persistencia de denegaciones de socios identificados queda descrita como comportamiento funcional del contrato CT-06, no como una FK opcional.

**Regla de negocio — no solapamiento de contrataciones:** una misma persona no puede tener dos contrataciones formalizadas cuyos periodos de vigencia se solapen. La validación se realiza a través de su perfil `MEMBER`. Una contratación cancelada no bloquea una nueva.

---

### 1.1. Modelo físico complementario · idempotencia de US-07 (propuesta)

El diagrama funcional anterior se conserva íntegro. El siguiente fragmento representa únicamente la estructura auxiliar de persistencia propuesta para formalizar contrataciones; `DJANGO_USER` y `CONTRACT` son referencias a las entidades del modelo general, no entidades nuevas. `CONTRACT_IDEMPOTENCY` es técnica, no una entidad de negocio.

```mermaid
erDiagram
    DJANGO_USER ||--o{ CONTRACT_IDEMPOTENCY : "registra"
    CONTRACT |o--o| CONTRACT_IDEMPOTENCY : "resultado de formalizacion"
    DJANGO_USER {
        INT id PK
    }
    CONTRACT {
        BIGINT id PK
    }
    CONTRACT_IDEMPOTENCY {
        BIGINT id PK
        INT registered_by_id FK "NOT NULL; tipo según DJANGO_USER.id"
        VARCHAR idempotency_key_hash "64; SHA-256 hex; NOT NULL"
        VARCHAR request_fingerprint "64; SHA-256 del contenido"
        BIGINT contract_id FK, UK "nullable en reserva"
        JSON response "nullable en reserva"
    }
```

La clave compuesta única propuesta es `(registered_by_id, idempotency_key_hash)`. Véanse atributos, restricciones y estado de validación en §2.12.

## 2. Entidades y atributos

Esta sección describe las entidades que componen el modelo de datos, sus atributos, tipos y restricciones de integridad.

Los nombres de las entidades y sus atributos se mantienen en inglés, utilizando la misma nomenclatura definida en el diagrama entidad-relación.

### 2.1. Convenciones

Para interpretar las tablas se utilizan las siguientes abreviaturas:

| Abreviatura | Significado |
|---|---|
| PK | Primary Key: clave primaria. |
| FK | Foreign Key: clave foránea. |
| UK | Unique Key: restricción de unicidad. |

La columna **Obligatorio** indica si el atributo debe tener un valor para poder registrar la entidad. Los campos pendientes de definición se identifican como «Por validar».


### 2.2. Entidad `COMPANY`

Representa la empresa titular de una o varias sedes del gimnasio.

En la primera entrega se contempla una única empresa y una sede operativa. La relación con `VENUE` permite representar la ampliación futura a varias sedes de esa misma empresa. La existencia de la entidad `COMPANY` no implica que el sistema ya implemente multi-tenant ni que garantice el aislamiento de varias empresas independientes.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la empresa. |
| `name` | STRING | | Sí | Razón social de la empresa. |
| `tax_id` | STRING | UK | Sí | Identificador fiscal (CIF/NIF/NIE). |
| `address` | STRING | | Sí | Dirección física de la empresa. |
| `city` | STRING | | Sí | Ciudad. |
| `province` | STRING | | Sí | Provincia. |
| `zip_code` | STRING | | Sí | Código postal. |
| `phone` | STRING | | Sí | Teléfono de contacto. |
| `email` | STRING | | Sí | Correo electrónico de contacto. |
| `website` | STRING | | Por validar | Sitio web de la empresa. |
| `currency` | STRING | | Sí | Código de moneda ISO 4217. Valor inicial y único admitido: `EUR`. |
| `status` | BOOL | | Sí | Estado de la empresa (Enabled/Disabled). |

### 2.3. Entidad `VENUE`

Representa cada sede o establecimiento perteneciente a una empresa. La primera entrega utiliza una sede; la estructura permite asociar varias sedes a una misma empresa en una ampliación multisede.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la sede. |
| `company_id` | BIGINT | FK | Sí | Empresa a la que pertenece la sede. |
| `name` | STRING | | Sí | Nombre de la sede. |
| `address` | STRING | | Sí | Dirección física de la sede. |
| `city` | STRING | | Sí | Ciudad. |
| `province` | STRING | | Sí | Provincia. |
| `zip_code` | STRING | | Sí | Código postal. |
| `email` | STRING | | Sí | Correo electrónico de contacto. |
| `phone` | STRING | | Sí | Teléfono de contacto. |
| `status` | BOOL | | Sí | Estado de la sede (Enabled/Disabled). |

### 2.4. Entidad `PERSON`

Almacena los datos personales y de identificación de las personas que pueden tener un perfil de socio, de empleado o ambos. La relación con una cuenta de autenticación de Django mediante `user_id` es opcional para `PERSON`: un empleado puede existir sin cuenta cuando no necesita operar la aplicación. Una persona que tenga un perfil `MEMBER` sí debe estar vinculada obligatoriamente a una cuenta Django. Una cuenta administrativa o técnica también puede existir sin registro `PERSON`.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la persona. |
| `user_id` | INT | FK, UK | No | Cuenta de autenticación asociada en `DJANGO_USER`, cuando la persona necesita operar la aplicación. La relación es única cuando existe; puede quedar vacía para personas sin acceso al sistema. Todo `PERSON` con perfil `MEMBER` debe tenerla informada. |
| `dni_nie` | STRING | UK | Sí | Documento identificativo de la persona. |
| `first_name` | STRING | | Sí | Nombre. |
| `last_name` | STRING | | Sí | Apellidos. |
| `date_of_birth` | DATE | | Sí | Fecha de nacimiento. |
| `address` | STRING | | No | Dirección física. |
| `email` | STRING | | Sí* | Correo electrónico. |
| `phone` | STRING | | No | Teléfono de contacto. |
| `status` | BOOL | | Sí | Estado de la persona (Enabled/Disabled). |

\* La obligatoriedad de `email` se conserva para el registro de socios conforme a los requisitos actuales. Su aplicación a personas que únicamente tengan otros perfiles deberá revisarse al definir el contrato de empleados.

### 2.5. Entidad `MEMBER`

Representa el perfil de socio de una persona dentro del gimnasio.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del socio. |
| `person_id` | BIGINT | FK, UK | Sí | Persona asociada al perfil de socio. |
| `venue_id` | BIGINT | FK | Sí | Sede de referencia del socio. |
| `status` | BOOL | | Sí | Estado del perfil de socio (Enabled/Disabled). |

**Reglas de integridad propuestas para `PERSON` y `MEMBER`:**

- `PERSON.user_id` es opcional y único. Cuando contiene un valor, referencia una cuenta existente de `DJANGO_USER` y una misma cuenta no puede vincularse a varias personas.
- Cada `MEMBER` debe estar asociado a un único `PERSON` mediante `MEMBER.person_id`, que es obligatorio y único.
- Todo `PERSON` que tenga un perfil `MEMBER` debe conservar `PERSON.user_id` informado. La condición se valida en la lógica de la aplicación al crear el perfil y al modificar la vinculación.
- Una persona sin perfil `MEMBER` puede existir sin cuenta cuando no necesite operar la aplicación.
- Una cuenta administrativa o técnica puede existir sin un registro `PERSON`.
- No se incorpora `user_id` a `MEMBER`: la relación con la cuenta se mantiene exclusivamente a través de `PERSON.user_id`.

**Protección de la cuenta:** la propuesta de implementación utiliza `on_delete=PROTECT` en `PERSON.user`, para impedir que se elimine una cuenta mientras esté vinculada a una persona. Esta protección se refiere a la eliminación de la cuenta Django; no sustituye la regla que obliga a conservarla cuando existe un perfil `MEMBER`.

### 2.6. Entidad `EMPLOYEE`

Representa el perfil laboral de una persona dentro de la empresa. Para la primera entrega se contempla registrar aquí al personal que necesite acceder y operar el sistema; la recepción es el primer caso de uso identificado. No se requiere una entidad específica `RECEPTIONIST`: la función de recepción se gestionará mediante grupos o permisos de Django. La configuración de grupos, permisos y alta de cuentas queda pendiente de definición en Diseño técnico.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del empleado. |
| `person_id` | BIGINT | FK, UK | Sí | Persona asociada al perfil de empleado. |
| `hire_date` | DATE | | Por validar | Fecha de contratación del empleado. |
| `department` | STRING | | Por validar | Departamento al que pertenece. |
| `salary` | DECIMAL | | Por validar | Salario del empleado. |
| `venue_id` | BIGINT | FK | Sí | Sede a la que está asociado. |
| `status` | BOOL | | Sí | Estado del empleado (Enabled/Disabled). |

### 2.7. Entidad `INSTALMENT_PLAN`

Representa los planes comerciales disponibles para la contratación de los servicios del gimnasio.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del plan. |
| `name` | STRING | UK | Sí | Nombre del plan. |
| `duration` | INT | | Sí | Duración del plan expresada en meses. |
| `price` | DECIMAL | | Sí | Precio total del plan. |
| `status` | BOOL | | Sí | Estado del plan (Enabled/Disabled). |

`INSTALMENT_PLAN.status` controla exclusivamente la disponibilidad del plan para nuevas contrataciones. Desactivar un plan no modifica, invalida ni suspende las contrataciones existentes que lo referencian. La vigencia y el acceso de cada socio se determinan mediante su `CONTRACT`, el pago registrado en `PAYMENT`, el estado vigente de `CONTRACT_STATUS_HISTORY` y las fechas de la contratación.

La entidad no contempla una frecuencia de pago, ya que la operativa definida para la primera versión establece un único pago por contratación.

### 2.8. Entidad `CONTRACT`

Representa la contratación de un plan por parte de un socio.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la contratación. |
| `member_id` | BIGINT | FK | Sí | Socio que realiza la contratación. |
| `instalment_plan_id` | BIGINT | FK | Sí | Plan contratado. |
| `venue_id` | BIGINT | FK | Sí | Sede donde se formaliza la contratación. |
| `start_date` | DATETIME | | Sí | Fecha y hora de inicio de la contratación. |
| `end_date` | DATETIME | | Sí | Fecha y hora de finalización de la contratación. |

### 2.9. Entidad `CONTRACT_STATUS_HISTORY`

Registra el historial de cambios de estado de una contratación. Cada vez que una contratación cambia de estado, se genera un nuevo registro, conservando los estados anteriores para mantener la trazabilidad de su evolución.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del registro de historial. |
| `contract_id` | BIGINT | FK | Sí | Contratación a la que corresponde el cambio de estado. |
| `status` | ENUM | | Sí | Nuevo estado de la contratación. |
| `changed_at` | DATETIME | | Sí | Fecha y hora en que se registra el cambio de estado. |
| `observation` | TEXT | | Condicional | Observación asociada al cambio de estado. Es obligatoria cuando el estado es `cancelled`. |

Valores permitidos para `status`:

- `pending_payment`
- `pending_start`
- `active`
- `expired`
- `cancelled`

**Reglas de funcionamiento:**

- `pending_payment` se utiliza como estado inicial transitorio dentro de la transacción de formalización. En una contratación confirmada puede conservarse como primer evento del historial; no se mantiene como borrador independiente ni como estado actual después de completar la operación.
- Cuando el pago se confirma, se guardan la contratación, el registro inicial del historial, el pago y la transición al estado final (`pending_start` o `active`) dentro de una única transacción.
- Si el pago no se confirma o la persona que registra abandona el proceso, la transacción se revierte y no queda persistida una contratación, un pago, un historial ni un borrador.
- Cada cambio de estado formalizado genera un nuevo registro en `CONTRACT_STATUS_HISTORY`. Los registros anteriores no se modifican ni se eliminan.
- El atributo `changed_at` registra el momento en que se produce cada transición.
- Cuando una contratación pasa al estado `cancelled`, el atributo `observation` debe incluir el motivo de la cancelación.
- El estado actual de la contratación se obtiene consultando el registro más reciente de su historial.

### 2.10. Entidad `PAYMENT`

Representa el pago asociado a una contratación.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del pago. |
| `contract_id` | BIGINT | FK, UK | Sí | Contratación a la que corresponde el pago. |
| `amount` | DECIMAL | | Sí | Importe abonado. |
| `payment_date` | DATETIME | | Sí | Fecha y hora del pago. |

La restricción de unicidad de `contract_id` permite asociar como máximo un pago a cada contratación.

### 2.11. Entidad `ACCESS_CONTROL`

Registra los intentos de acceso manual de los socios identificados y la cuenta del empleado que realiza la operación.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del registro de acceso. |
| `member_id` | BIGINT | FK | Sí | Perfil `MEMBER` al que corresponde el intento. La FK es obligatoria (`NOT NULL`). |
| `registered_by_id` | INT | FK | Sí | Cuenta autenticada de `DJANGO_USER` del empleado que registra el intento. |
| `venue_id` | BIGINT | FK | Sí | Sede donde se registra el intento de acceso. |
| `access_method` | ENUM | | Sí | Método utilizado para registrar el acceso. |
| `access_date` | DATETIME | | Sí | Fecha y hora del intento de acceso. |
| `result` | ENUM | | Sí | Resultado del intento de acceso. |

Valores permitidos:

- `access_method`: `manual`.
- `result`: `allowed`, `denied`.

`member_id` identifica de forma obligatoria el perfil del socio, sin pasar por su cuenta de Django ni añadir una relación con `PERSON`. El perfil permite llegar a la persona y a su DNI/NIE. `registered_by_id` conserva una finalidad diferente: identifica la cuenta Django autenticada del empleado que realiza el registro. La aplicación debe comprobar que esa cuenta corresponde a un perfil `EMPLOYEE` activo. Los intentos con DNI/NIE sin persona o perfil `MEMBER` asociado no generan un registro en esta entidad.

### 2.12. Estructura técnica auxiliar `CONTRACT_IDEMPOTENCY` (propuesta US-07)

Modelo Django local: `ContractIdempotency`; tabla física: `contract_idempotency`. No modifica los atributos ni las relaciones funcionales de `CONTRACT`, `CONTRACT_STATUS_HISTORY` o `PAYMENT`.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador técnico. |
| `registered_by_id` | INT (según PK de `DJANGO_USER`; confirmar migración local) | FK | Sí | Cuenta Django autenticada que realiza la solicitud; no se recibe como identidad elegida por el cliente. |
| `idempotency_key_hash` | VARCHAR(64) | UK compuesta | Sí | Huella SHA-256 hexadecimal de la clave recibida, después de aplicar `strip()`; no se almacena la clave original en esta tabla. |
| `request_fingerprint` | VARCHAR(64) | | Sí | Huella SHA-256 independiente del contenido funcional validado y normalizado de la solicitud; no identifica la clave de idempotencia. |
| `contract_id` | BIGINT | FK, UK | Condicional | Contratación formalizada; temporalmente vacío durante la reserva. |
| `response` | JSON | | Condicional | Respuesta original de la formalización; temporalmente vacía durante la reserva. |

- `DJANGO_USER` 1:N `CONTRACT_IDEMPOTENCY`: cada registro técnico tiene exactamente un usuario; un usuario puede tener 0..N registros.
- `CONTRACT` 0..1:0..1 `CONTRACT_IDEMPOTENCY`: la reserva transitoria puede no tener contrato y una contratación sin clave puede no tener registro técnico; un contrato informado es único.
- Unicidad de `(registered_by_id, idempotency_key_hash)` y de `contract_id`. Ambas referencias se protegen mediante `on_delete=PROTECT`.
- `contract_id` y `response` deben estar ambos vacíos o ambos informados. La restricción de fila no impide por sí sola confirmar una reserva vacía: el servicio debe garantizar que no queden reservas incompletas confirmadas.
- La tabla y la migración `0004_contract_idempotency.py` se crearon localmente según reporte del 16/12/2026. La validación estructural de la versión anterior superó SQLite y MySQL (comunicado el 17/12/2026); se detectó una divergencia de colación al comparar claves de texto, por lo que se propone sustituir el atributo `idempotency_key` de la primera versión candidata por `idempotency_key_hash`. Los demás atributos, restricciones y relaciones funcionales no cambian. **Actualización del 17/12/2026:** opción 1B implementada y validada localmente según reporte de la titular; migraciones `0001–0004` aplicadas desde cero en SQLite y MySQL 8.4.13; seis escenarios de concurrencia real superados, sin reservas incompletas ni duplicación de contratos, pagos o eventos en los escenarios evaluados. Estado: **Implementada y validada localmente, pendiente de revisión e integración**. En curso la sincronización con `develop` y el contraste de historias dependientes; la aprobación del equipo e integración siguen pendientes. No se verificó aquí el esquema local ni se reejecutaron las pruebas. Cabecera y comportamiento externo: CT-03 en [Contratos de datos y API](Contratos-de-datos-y-API). Normalización y cálculo de la huella: propuesta para Diseño técnico.

## 3. Entidades previstas para futuras iteraciones

El modelo entidad-relación contempla entidades adicionales que permiten ampliar las funcionalidades del sistema en futuras iteraciones.

Aunque estas entidades forman parte del diseño general de la base de datos, su implementación no se considera prioritaria para la primera entrega.

Su incorporación dependerá de la planificación del equipo, del tiempo disponible y de la validación del alcance del proyecto.

### 3.1. Entidad `TRAINER`

Representa el perfil de entrenador de un empleado.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del entrenador. |
| `employee_id` | BIGINT | FK, UK | Sí | Empleado asociado al perfil de entrenador. |
| `specialization` | STRING | | Por validar | Especialidad del entrenador. |
| `certification` | STRING | | Por validar | Certificación del entrenador. |
| `venue_id` | BIGINT | FK | Sí | Sede a la que está asociado. |
| `years_experience` | INT | | Por validar | Años de experiencia. |
| `status` | BOOL | | Sí | Estado del entrenador (Enabled/Disabled). |

### 3.2. Entidad `TRAINING_SESSION`

Representa una sesión o actividad de entrenamiento impartida por un entrenador en una sede.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la sesión. |
| `name` | STRING | | Por validar | Nombre de la sesión. |
| `t_session_date` | DATETIME | | Sí | Fecha y hora de la sesión. |
| `trainer_id` | BIGINT | FK | Sí | Entrenador responsable de la sesión. |
| `venue_id` | BIGINT | FK | Sí | Sede donde se realiza la sesión. |

### 3.3. Entidad `BOOKING`

Representa la reserva realizada por un socio para una sesión de entrenamiento.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la reserva. |
| `t_session_id` | BIGINT | FK | Sí | Sesión de entrenamiento reservada. |
| `member_id` | BIGINT | FK | Sí | Socio que realiza la reserva. |
| `booking_date` | DATETIME | | Sí | Fecha y hora de la reserva. |

### 3.4. Criterio de incorporación

Las entidades anteriores podrán incorporarse al desarrollo cuando el equipo determine que existe tiempo y capacidad suficientes para abordar sus funcionalidades.

Su inclusión en el diagrama no implica que deban implementarse necesariamente en la primera entrega.

La incorporación de estas entidades requerirá revisar las historias de usuario correspondientes, sus dependencias y las relaciones con el resto del modelo.



---
## 4. Relaciones y cardinalidades

La cardinalidad define cuántos registros de una entidad pueden relacionarse con los registros de otra. En el modelo se utilizan relaciones de uno a muchos (1:N) y de uno a cero o uno (1:0..1).

### 4.1. Relaciones de las entidades de la primera entrega

| Entidad de origen | Entidad relacionada | Cardinalidad | Descripción |
|---|---|---|---|
| `COMPANY` | `VENUE` | 1:N | Una empresa puede tener varias sedes. Cada sede pertenece a una única empresa. En la primera entrega se contempla una empresa y una sede; la ampliación multisede queda prevista para el futuro. |
| `DJANGO_USER` | `PERSON` | 0..1:0..1 | Una cuenta puede estar vinculada a cero o una persona y una persona puede tener cero o una cuenta. Si existe el vínculo, es único en ambos extremos. La obligatoriedad de la cuenta se exige cuando la persona tiene perfil `MEMBER`; una persona sin ese perfil puede existir sin cuenta cuando no necesita operar la aplicación. |
| `PERSON` | `MEMBER` | 1:0..1 | Una persona puede tener un perfil de socio o no tenerlo. Cada perfil de socio corresponde a una única persona. Si la persona aún no tiene cuenta vinculada en `PERSON.user_id`, recepción debe gestionar primero su registro o vinculación de cuenta. El empleado realiza esta gestión con su propia cuenta autenticada y vinculada a su `PERSON`; después registra el perfil `MEMBER`. La cuenta del empleado nunca se asigna al socio. |
| `PERSON` | `EMPLOYEE` | 1:0..1 | Una persona puede tener un perfil de empleado o no tenerlo. Cada perfil de empleado corresponde a una única persona. |
| `VENUE` | `MEMBER` | 1:N | Una sede puede registrar varios socios. Cada socio queda asociado a una única sede. |
| `VENUE` | `EMPLOYEE` | 1:N | Una sede puede tener varios empleados. Cada empleado queda asociado a una única sede. |
| `VENUE` | `CONTRACT` | 1:N | Una sede puede formalizar varias contrataciones. Cada contratación se formaliza en una única sede. |
| `MEMBER` | `CONTRACT` | 1:N | Un socio puede tener varias contrataciones sucesivas, pero no dos contrataciones formalizadas con periodos de vigencia solapados. Cada contratación pertenece a un único socio. Una contratación cancelada no bloquea una nueva. |
| `INSTALMENT_PLAN` | `CONTRACT` | 1:N | Un plan puede estar asociado a varias contrataciones. Cada contratación utiliza un único plan. |
| `CONTRACT` | `PAYMENT` | 1:0..1 | Una contratación puede no tener todavía un pago o tener un único pago asociado. Cada pago corresponde a una única contratación. |
| `CONTRACT` | `CONTRACT_STATUS_HISTORY` | 1:N | Una contratación puede tener varios registros de historial de estado. Cada registro de historial corresponde a una única contratación. |
| `VENUE` | `ACCESS_CONTROL` | 1:N | Una sede puede registrar múltiples eventos de control de acceso. Cada registro corresponde a una única sede. |
| `MEMBER` | `ACCESS_CONTROL` | 1:N | Un perfil de socio puede aparecer en múltiples registros de acceso. Cada registro de acceso corresponde obligatoriamente a un único perfil `MEMBER`. |
| `DJANGO_USER` (empleado) | `ACCESS_CONTROL` | 1:N | Una cuenta de empleado puede aparecer en múltiples registros como la persona que registra el acceso (`registered_by_id`). |

### 4.2. Relaciones previstas para futuras iteraciones

Las siguientes relaciones corresponden a entidades contempladas en el modelo, pero que quedan fuera del alcance de la primera entrega.

| Entidad de origen | Entidad relacionada | Cardinalidad | Descripción |
|---|---|---|---|
| `VENUE` | `TRAINER` | 1:N | Una sede puede tener varios entrenadores. Cada entrenador queda asociado a una única sede. |
| `EMPLOYEE` | `TRAINER` | 1:0..1 | Un empleado puede tener un perfil de entrenador o no tenerlo. Cada perfil de entrenador corresponde a un único empleado. |
| `VENUE` | `TRAINING_SESSION` | 1:N | Una sede puede organizar varias sesiones de entrenamiento. Cada sesión se realiza en una única sede. |
| `TRAINER` | `TRAINING_SESSION` | 1:N | Un entrenador puede dirigir varias sesiones. Cada sesión tiene asignado un único entrenador. |
| `TRAINING_SESSION` | `BOOKING` | 1:N | Una sesión puede recibir varias reservas. Cada reserva corresponde a una única sesión. |
| `MEMBER` | `BOOKING` | 1:N | Un socio puede realizar varias reservas. Cada reserva corresponde a un único socio. |

### 4.3. Consideraciones sobre las cardinalidades

- En las relaciones 1:N, una entidad del lado de origen puede estar relacionada con cero o más registros de la entidad dependiente.
- Cada registro del lado dependiente debe estar vinculado a una única entidad de origen.
- Las relaciones 1:0..1 permiten que una entidad tenga como máximo un registro relacionado, sin exigir que exista.
- Las relaciones entre `PERSON` y sus perfiles se implementan mediante claves foráneas únicas (`UK`) en `MEMBER.person_id` y `EMPLOYEE.person_id`.
- La relación entre `CONTRACT` y `PAYMENT` se limita a un máximo de un pago por contratación. La unicidad de `PAYMENT.contract_id` permite garantizar esta restricción.
- La relación entre `EMPLOYEE` y `TRAINER` también queda limitada a un máximo de un perfil de entrenador por empleado, mediante la unicidad de `TRAINER.employee_id`.

## 5. Aclaraciones sobre relaciones y cardinalidades

Esta sección recoge las restricciones y particularidades de las relaciones del modelo de datos que requieren una explicación adicional para evitar interpretaciones incorrectas.

### 5.1. Relación entre PERSON y MEMBER

- Una persona puede tener como máximo un perfil de socio.
- La relación se implementa mediante `MEMBER.person_id`, que funciona como clave foránea (`FK`) y tiene una restricción de unicidad (`UK`).
- Los datos personales se almacenan en `PERSON`, evitando duplicarlos en `MEMBER`.

### 5.2. Relación entre PERSON y EMPLOYEE

- Una persona puede tener como máximo un perfil de empleado.
- La relación se implementa mediante `EMPLOYEE.person_id`, que funciona como clave foránea (`FK`) y tiene una restricción de unicidad (`UK`).
- Los datos personales se almacenan en `PERSON`, mientras que `EMPLOYEE` contiene únicamente la información propia de la relación laboral.
- El modelo permite que una misma persona tenga simultáneamente un perfil de socio y uno de empleado.

### 5.3. Relación entre EMPLOYEE y TRAINER

- Un empleado puede tener como máximo un perfil de entrenador.
- Cada perfil de entrenador corresponde a un único empleado.
- La relación se implementa mediante `TRAINER.employee_id`, con una restricción de unicidad (`UK`).
- Esta entidad queda prevista para futuras iteraciones.

### 5.4. Relación entre CONTRACT y PAYMENT

- Una contratación puede existir sin tener todavía un pago asociado.
- Cada contratación puede tener como máximo un pago.
- Cada pago debe corresponder a una única contratación.
- La restricción de unicidad (`UK`) sobre `PAYMENT.contract_id` garantiza que no se registren varios pagos para una misma contratación.
- El modelo contempla un único pago por contratación, sin pagos parciales ni fraccionamiento.

### 5.5. Relación entre MEMBER y CONTRACT

- Un socio puede tener varias contrataciones a lo largo del tiempo, siempre que sus periodos de vigencia no se solapen.
- Cada contratación pertenece a un único socio.
- Cada contratación conserva su propia relación con el plan contratado y la sede en la que se formaliza.
- La restricción se aplica a las contrataciones formalizadas de un mismo socio. Una contratación cancelada no bloquea la formalización de otra.
- Los periodos se interpretan como intervalos semiabiertos `[start_date, end_date)`: el inicio se incluye y el final se excluye. Por tanto, una contratación puede comenzar exactamente cuando termina la anterior.

### 5.6. Relaciones con VENUE

La entidad `VENUE` permite identificar la sede a la que corresponden diferentes registros del sistema:

- Cada socio queda asociado a una sede.
- Cada empleado queda asociado a una sede.
- Cada contratación identifica la sede en la que se formaliza.
- Cada registro de control de acceso identifica la sede en la que se produce.

Estas relaciones permiten mantener la trazabilidad de la actividad de cada sede dentro de la organización.

### 5.7. Relaciones de futuras iteraciones

Las relaciones que involucran a `TRAINER`, `TRAINING_SESSION` y `BOOKING` se mantienen representadas en el modelo conceptual, aunque su implementación no forma parte del alcance de la primera entrega.

Su incorporación deberá revisarse cuando se desarrollen las funcionalidades correspondientes a entrenadores, sesiones de entrenamiento y reservas.

### 5.8. Relación entre DJANGO_USER, PERSON, MEMBER y ACCESS_CONTROL

- Cada registro de `PERSON` puede estar asociado a cero o una cuenta de `DJANGO_USER` mediante `PERSON.user_id`, que es única cuando existe.
- Una persona con perfil `MEMBER` debe tener obligatoriamente `PERSON.user_id`; esta condición se valida en la lógica de la aplicación al crear el perfil y al modificar la vinculación.
- Una persona con perfil exclusivamente `EMPLOYEE` puede no tener cuenta si no necesita operar la aplicación. Si tiene perfil `MEMBER` y `EMPLOYEE`, la cuenta es obligatoria por su condición de socio.
- Una cuenta administrativa o técnica de `DJANGO_USER` puede existir sin un registro `PERSON`.
- Una misma persona puede tener simultáneamente los perfiles `MEMBER` y `EMPLOYEE`, compartiendo una sola cuenta cuando exista.
- En la propuesta de `ACCESS_CONTROL`, `member_id` identifica directamente el perfil `MEMBER` cuyo acceso se comprueba; no se utiliza `PERSON.user_id` para identificar al socio.
- `registered_by_id` sigue apuntando a `DJANGO_USER` y representa la cuenta autenticada del empleado que realiza el registro. La aplicación debe comprobar que dispone del perfil `EMPLOYEE` y de los permisos necesarios.
- No se incorpora una relación directa entre `ACCESS_CONTROL` y `PERSON`: el perfil `MEMBER` ya permite llegar a la persona y a su DNI/NIE.
- `member_id` es obligatorio (`NOT NULL`). Los intentos con DNI/NIE que no permita localizar un perfil `MEMBER` no se registran en `ACCESS_CONTROL`.

---
## 6. Reglas de negocio reflejadas en el modelo

El modelo de datos incorpora restricciones y reglas de negocio que permiten mantener la integridad y coherencia de la información. Algunas se garantizan mediante claves primarias, claves foráneas y restricciones de unicidad; otras se representan mediante atributos y valores controlados.

### 6.1. Identificación y unicidad

- Cada registro de las entidades dispone de un identificador único (`id`), definido como clave primaria (`PK`).
- El identificador fiscal de la empresa (`COMPANY.tax_id`) debe ser único.
- El documento de identidad de la persona (`PERSON.dni_nie`) debe ser único.
- El nombre del plan (`INSTALMENT_PLAN.name`) debe ser único.

### 6.2. Perfiles de persona

- Los datos personales se almacenan en `PERSON` para evitar su duplicación en las entidades que representan perfiles.
- `PERSON.user_id` es una FK opcional y única hacia `DJANGO_USER`; cuando está informada, una cuenta no puede asociarse a más de una persona.
- Todo `PERSON` con perfil `MEMBER` debe tener `user_id` informado. La regla se valida en la lógica de la aplicación porque la relación entre `MEMBER` y `PERSON` no puede expresar esta condición mediante una FK simple.
- Un `PERSON` sin perfil `MEMBER` puede no tener cuenta si no necesita operar la aplicación; una cuenta administrativa o técnica también puede existir sin `PERSON`.
- La propuesta de código protege la cuenta vinculada mediante `on_delete=PROTECT`. La desvinculación de `PERSON.user` también se valida cuando ya existe un perfil `MEMBER`.
- Una persona puede tener como máximo un perfil de socio (`MEMBER`).
- Una persona puede tener como máximo un perfil de empleado (`EMPLOYEE`).
- Una misma persona puede tener ambos perfiles simultáneamente.
- La unicidad de `MEMBER.person_id` y `EMPLOYEE.person_id` permite garantizar que no existan varios perfiles del mismo tipo asociados a una persona.

### 6.3. Organización y sedes

- Cada sede (`VENUE`) pertenece a una única empresa (`COMPANY`).
- Los socios y empleados quedan asociados a una sede.
- Cada contratación identifica la sede en la que se formaliza.
- Cada registro de control de acceso identifica la sede en la que se produce.

### 6.4. Planes y contrataciones

- `INSTALMENT_PLAN.status` indica si el plan puede utilizarse para crear nuevas contrataciones; no determina la validez de las contrataciones existentes.
- Desactivar un plan no altera el estado, el pago, las fechas ni el acceso asociado a las contrataciones ya registradas.
- Una vez que un plan tiene contrataciones asociadas, sus condiciones comerciales (`name`, `duration` y `price`) se conservan sin cambios. Para ofrecer nuevas condiciones o una promoción se crea otro registro de `INSTALMENT_PLAN`.
- Cada contratación (`CONTRACT`) corresponde a un único socio.
- Cada contratación utiliza un único plan (`INSTALMENT_PLAN`).
- Cada contratación se formaliza en una única sede.
- Una misma persona no puede tener dos contrataciones formalizadas cuyos periodos de vigencia se solapen. La validación se realiza a través de su perfil `MEMBER`; una contratación cancelada no bloquea una nueva contratación. Los periodos se interpretan como intervalos semiabiertos `[start_date, end_date)`, por lo que el instante de finalización no forma parte de la vigencia y una nueva contratación puede comenzar en ese mismo instante. La comprobación corresponde a la lógica de negocio y se realiza antes de confirmar la formalización.
- La duración del plan se expresa en meses.
- La fecha de inicio y la fecha de finalización de la contratación permiten representar su periodo de vigencia.
- La fecha de formalización de una contratación se obtiene de `PAYMENT.payment_date` cuando el pago se confirma.
- `pending_payment` se utiliza como estado inicial transitorio dentro de la transacción de formalización y puede conservarse como primer evento del historial de una contratación confirmada. Si el pago no se confirma o se abandona la operación, la transacción se revierte y no queda persistida una contratación, un pago, un historial ni un borrador. Al confirmarse el pago, se registra el estado formalizado que corresponda; el abandono no se registra como `cancelled`.
- Solo una contratación en estado `active` pasa a `expired` al alcanzar `end_date`. Una contratación `cancelled` conserva ese estado y no se transforma en `expired`.
- `CONTRACT.end_date` se calcula sumando a `CONTRACT.start_date` la duración en meses de `INSTALMENT_PLAN.duration`. Si el mes de destino no contiene el mismo día, se utiliza su último día. `end_date` representa el límite exclusivo de vigencia: la contratación deja de estar vigente al llegar ese instante.
- El estado de la contratación se limita a los siguientes valores:

  - `pending_payment`
  - `pending_start`
  - `active`
  - `expired`
  - `cancelled`

### 6.5. Pagos

- Cada contratación puede tener como máximo un pago asociado.
- La relación permite cero o un pago. Durante la formalización, `pending_payment` es un estado transitorio y el pago se registra en ese mismo proceso; no se contempla un periodo de espera para completar el pago.
- Cada pago pertenece a una única contratación.
- No se contemplan pagos parciales ni múltiples pagos para una misma contratación.
- La restricción de unicidad sobre `PAYMENT.contract_id` permite garantizar que una contratación no tenga más de un registro de pago.

### 6.6. Control de acceso

- La propuesta relaciona cada registro de `ACCESS_CONTROL` directamente con el perfil `MEMBER` mediante `member_id`, además de identificar la cuenta autenticada del empleado mediante `registered_by_id` y la sede mediante `venue_id`.
- El método de acceso contemplado en la primera entrega es `manual`; el registro lo realiza un empleado.
- El resultado del control de acceso se limita a `allowed` y `denied`.
- La aplicación debe comprobar el estado del perfil `MEMBER`, de su `PERSON`, de la sede y la existencia de una contratación activa y vigente conforme a CT-06.
- `registered_by_id` debe obtenerse de la cuenta autenticada y validarse contra un perfil `EMPLOYEE` con permisos suficientes; el cliente no puede elegirlo.
- No se añade una relación directa con `PERSON` ni se utiliza la cuenta del socio como referencia del intento.
- `member_id` es obligatorio y solo se conserva en `ACCESS_CONTROL` el intento asociado a un perfil `MEMBER` identificado. No se persiste el DNI/NIE de una persona sin perfil de socio mediante esta entidad.

### 6.7. Moneda de la organización

- La moneda de referencia de la empresa (`COMPANY.currency`) se representa mediante un campo de tipo `STRING`.
- En la primera entrega se contempla exclusivamente el euro (`EUR`) como moneda admitida.
- El valor inicial establecido es `EUR`.


---

## 7. Decisiones de diseño

En esta sección se documentan las principales decisiones adoptadas durante el diseño del modelo de datos, junto con su justificación. Estas decisiones buscan mantener la coherencia de la información, evitar duplicidades y facilitar la evolución del sistema.

### 7.1. Separación de PERSON y sus perfiles

Se utiliza una entidad común `PERSON` para almacenar los datos personales, separándolos de los perfiles específicos de socio (`MEMBER`) y empleado (`EMPLOYEE`). `PERSON.user_id` es opcional y único: permite que un empleado sin necesidad de acceso exista sin cuenta. La cuenta es obligatoria cuando `PERSON` tiene perfil `MEMBER`; una persona que sea socio y empleado comparte la misma cuenta. Las cuentas administrativas o técnicas también pueden existir sin persona asociada.

Esta estructura permite:

- Evitar la duplicación de datos personales.
- Mantener una única referencia a la identidad de cada persona y a su cuenta de autenticación.
- Permitir que una misma persona tenga un perfil de socio y otro de empleado.
- Incorporar otros perfiles en futuras iteraciones sin duplicar la información personal.

### 7.2. Relación entre CONTRACT y PAYMENT

Se establece una relación de uno a cero o uno entre `CONTRACT` y `PAYMENT`.

Se ha decidido contemplar un único pago por contratación, sin pagos parciales ni múltiples pagos asociados a una misma contratación.

Esta simplificación permite:

- Mantener una relación directa entre contratación y pago.
- Evitar la gestión de fraccionamientos y pagos parciales.
- Simplificar la consulta del estado económico de una contratación.

La restricción de unicidad sobre `PAYMENT.contract_id` permite garantizar esta relación.

### 7.3. Eliminación de payment_frequency en INSTALMENT_PLAN

Se ha decidido no incluir el atributo `payment_frequency` en `INSTALMENT_PLAN`.

La primera entrega contempla un único pago por contratación, por lo que no se requiere definir una frecuencia de cobro ni gestionar mensualidades.

La duración del plan se conserva en meses mediante el atributo `duration`.

### 7.4. Representación de la moneda

El atributo `COMPANY.currency` se define como `STRING` en lugar de utilizar un tipo `ENUM`.

Aunque en la primera entrega únicamente se contempla el euro (`EUR`), esta decisión facilita la incorporación de otras monedas en futuras versiones sin tener que modificar la estructura del tipo de dato.

El valor inicial establecido es `EUR` y será la única moneda admitida inicialmente.

### 7.5. Gestión de los estados de `CONTRACT_STATUS_HISTORY`

El atributo `CONTRACT_STATUS_HISTORY.status` se define mediante un conjunto de valores controlados (`ENUM`). `CONTRACT` no almacena un campo de estado; el estado actual se obtiene del registro más reciente de su historial.

Los estados contemplados son:

- `pending_payment`
- `pending_start`
- `active`
- `expired`
- `cancelled`

El estado `pending_payment` se utiliza como estado inicial transitorio dentro de la transacción de formalización y puede conservarse como primer evento del historial de una contratación confirmada; no se persiste como borrador independiente ni permanece como estado actual después de completar la operación. La contratación, el registro inicial del historial, el pago y el primer estado formalizado se confirman dentro de una única transacción. Si el pago no se confirma o la persona que registra abandona el proceso, la transacción se revierte y no queda persistida una contratación, un pago, un historial ni un borrador. La fecha de formalización se obtiene de `PAYMENT.payment_date` cuando el pago se confirma. Al confirmarse el pago, la contratación pasará a `pending_start` si `start_date` es futura o a `active` si la vigencia ya comenzó. Al llegar `start_date`, una contratación pagada en `pending_start` pasará a `active`. Solo una contratación en estado `active` pasará a `expired` al alcanzar `end_date`. Una contratación `cancelled` conserva ese estado y no pasa a `expired`. La cancelación podrá registrarse únicamente desde los estados permitidos por el contrato CT-05.

### 7.6. Registro de control de acceso

`ACCESS_CONTROL` conserva el historial de los intentos de acceso manual de los socios identificados.

Cada registro se relaciona directamente con un perfil `MEMBER` mediante `member_id`, FK obligatoria (`NOT NULL`). Se conserva `registered_by_id` como referencia a la cuenta Django autenticada del empleado que realiza el registro. No se añade una FK directa a `PERSON` ni se utiliza la cuenta Django del socio como referencia del acceso.

El método de acceso de la primera entrega es `manual`, mediante `access_method`. El resultado se representa mediante `result`, con los valores `allowed` y `denied`.

La identificación se realiza mediante DNI/NIE → `PERSON` → `MEMBER`. Si el DNI/NIE no permite localizar un perfil `MEMBER`, no se genera un registro en `ACCESS_CONTROL`. Cuando el socio sí está identificado, se conserva el intento tanto si el resultado es `allowed` como si es `denied`. La elegibilidad se determina conforme a CT-06.

Esta versión 0.6 incorpora los ajustes del control de acceso manual y constituye la referencia estructural vigente conforme a DEC-013.

### 7.7. Entidades y funcionalidades previstas para futuras iteraciones

Se mantienen contempladas en el modelo algunas entidades y funcionalidades cuya implementación queda fuera del alcance de la primera entrega.

Entre ellas se encuentran:

- `TRAINER`: perfil específico de los empleados que desempeñan funciones de entrenador.
- `TRAINING_SESSION`: sesiones de entrenamiento dirigidas por los entrenadores.
- `BOOKING`: reservas realizadas por los socios para las sesiones de entrenamiento.
- Tarjetas o pulseras de acceso: mecanismos de identificación que permitirán registrar y gestionar los accesos de los socios mediante dispositivos físicos.

Estas funcionalidades podrán incorporarse en futuras iteraciones, una vez que se definan sus requisitos y se priorice su desarrollo.

### 7.8. Alcance organizativo y evolución multisede

El alcance funcional de la primera entrega contempla una empresa y una sede operativa. La relación `COMPANY`–`VENUE` permite incorporar varias sedes de una misma empresa en una evolución posterior.

El modelo contiene la entidad `COMPANY`, pero eso no demuestra que exista soporte multi-tenant completo. La operación con varias empresas independientes requeriría evaluar cómo se limita cada consulta y operación a la empresa correspondiente, cómo se aplican los permisos y cómo se evita el acceso cruzado a los datos. La afirmación de que podría resolverse mediante configuración queda como orientación técnica pendiente de comprobación, no como capacidad implementada ni requisito actual.

### 7.9. Normalización del modelo de datos

Se ha revisado la estructura del modelo tomando como referencia las tres primeras formas normales (1FN, 2FN y 3FN), con el objetivo de reducir la duplicidad de información y mantener la integridad de los datos.

**Primera forma normal (1FN)**

Las entidades utilizan atributos de valores atómicos. No se identifican grupos de atributos repetidos ni listas de valores almacenadas dentro de un mismo registro.

**Segunda forma normal (2FN)**

Las entidades utilizan claves primarias simples, por lo que no se identifican dependencias parciales respecto de claves primarias compuestas.

**Tercera forma normal (3FN)**

La separación entre `PERSON` y sus perfiles `MEMBER` y `EMPLOYEE`, así como entre `INSTALMENT_PLAN`, `CONTRACT` y `PAYMENT`, permite mantener diferenciada la información correspondiente a cada entidad y evitar duplicidades innecesarias.

Durante la revisión se han valorado los siguientes aspectos:

- **Conservación del precio de la contratación:** no se propone añadir un atributo adicional a `CONTRACT`, ya que `PAYMENT.amount` conserva el importe efectivamente abonado. Dado que cada contratación contempla un único pago inicial, las modificaciones posteriores del precio del plan no generan nuevos cargos sobre contrataciones existentes.
- **Conservación de la duración de la contratación:** no se propone duplicar la duración del plan en `CONTRACT`, ya que `INSTALMENT_PLAN.duration` define su duración y `CONTRACT.start_date` y `CONTRACT.end_date` conservan el periodo de vigencia de cada contratación. La fecha de finalización debe quedar establecida al formalizar la contratación y no recalcularse a partir de modificaciones posteriores del plan.
- **Sede del entrenador:** se mantiene la estructura actual de `TRAINER` y `EMPLOYEE`, sin modificar sus atributos ni relaciones. Esta cuestión podrá revisarse cuando se definan las reglas funcionales de entrenadores, funcionalidad prevista para futuras iteraciones.

Como resultado de esta revisión, no se consideran necesarios cambios estructurales en el modelo de datos por motivos de normalización.

El análisis constituye una evaluación estructural del modelo propuesto. Su validación definitiva deberá realizarse junto con las reglas de negocio y las dependencias funcionales de las entidades.

---

## 8. Pendientes y mejoras futuras

Esta sección recoge las ampliaciones funcionales y los aspectos técnicos que requieren desarrollo o definición adicional en futuras iteraciones.

### 8.1. Incorporación de tarjetas o pulseras de acceso

Se contempla incorporar una entidad específica para gestionar las tarjetas o pulseras físicas utilizadas por los socios como mecanismo de identificación y control de acceso.

Su incorporación requerirá definir:

- Los atributos necesarios para identificar cada tarjeta o pulsera.
- La relación con el socio al que se encuentra asociada.
- La gestión de asignaciones, sustituciones y bajas de dispositivos.
- Su integración con el sistema de control de acceso existente.

Esta funcionalidad queda fuera del alcance de la primera entrega.

### 8.2. Comportamiento referencial de las claves foráneas

Se deberá completar la revisión de las acciones referenciales asociadas a las claves foráneas del modelo de datos.

**ON DELETE**

Se mantendrá el criterio de evitar eliminaciones que provoquen la pérdida de información histórica o de registros relacionados.

Como criterio ya documentado, una sede no podrá eliminarse mientras tenga socios asociados. Para esta relación se contempla `ON DELETE RESTRICT`.

El comportamiento de eliminación del resto de las relaciones deberá revisarse de acuerdo con las reglas de conservación de información de cada entidad.

**ON UPDATE**

Se propone utilizar `ON UPDATE RESTRICT` para las relaciones entre entidades, manteniendo estables los identificadores internos utilizados como claves primarias y foráneas.

Esta propuesta deberá contrastarse con el equipo antes de incorporarla como decisión definitiva.



---

## Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 10/12/2026 | Creación de la página **Modelo de datos**. Incorporación del diagrama entidad-relación, definición de entidades y atributos, relaciones, cardinalidades, reglas de negocio y decisiones de diseño. |
| 0.2 | 11/12/2026 | Revisión y reorganización del modelo de datos. Actualización de entidades, atributos y restricciones de obligatoriedad; aclaración de relaciones y cardinalidades; documentación de decisiones de diseño y separación de las entidades previstas para futuras iteraciones. Incorporación de los pendientes relativos a tarjetas o pulseras de acceso y comportamiento referencial. Análisis de normalización del modelo de datos, sin cambios estructurales adicionales. |
| 0.3 | 11/12/2026 | Incorporación de la entidad `CONTRACT_STATUS_HISTORY` para registrar el historial de cambios de estado de las contrataciones. Se elimina el atributo `status` de `CONTRACT` y se establece la relación 1:N entre ambas entidades. Actualización del diccionario de entidades, el diagrama entidad-relación y la tabla de relaciones y cardinalidades. |
| 0.4 | 12/12/2026 | Actualización del diagrama ER y de las secciones descriptivas para alinear la relación obligatoria 1:1 entre `DJANGO_USER` y `PERSON`, la identificación de socio y empleado en `ACCESS_CONTROL`, y sus relaciones y reglas correspondientes. |
| 0.5 | 14/12/2026 | Revisión del ciclo de estados de `CONTRACT_STATUS_HISTORY` y eliminación de la suspensión por impago; precisión de `INSTALMENT_PLAN.status` como disponibilidad para nuevas contrataciones; formalización mediante un pago único realizado en el mismo proceso de contratación; definición del cálculo de `CONTRACT.end_date`; vencimiento únicamente desde `active` y conservación terminal de `cancelled`; corrección de la sección 7.5; aclaración de la relación opcional entre cuenta administrativa/técnica y `PERSON`; delimitación del alcance multisede y de la posible evaluación futura de multi-tenant; incorporación de la regla de no solapamiento de contrataciones de una misma persona; formalización transaccional sin persistencia de borradores; confirmación del perfil `EMPLOYEE` para personal con acceso, con recepción como primer caso; precisión visual y textual de la restricción de no solapamiento entre contrataciones. |
| 0.6 | 14/12/2026 | Revisión del control de acceso manual: `ACCESS_CONTROL.member_id` obligatorio y relacionado directamente con `MEMBER`; identificación mediante `DNI/NIE → PERSON → MEMBER`; atribución de `registered_by_id` a la cuenta autenticada del empleado; conservación de intentos identificados permitidos y denegados conforme a CT-06. Versión adoptada como referencia estructural vigente mediante DEC-013. |
| Propuesta sobre 0.6 (candidata 0.7) | 16/12/2026 | Alineación propuesta con la PR #50 de `gymnasio_crud`: traslado de la relación Django desde `MEMBER` a `PERSON`; cuenta opcional y única en `PERSON`, obligatoria para personas con perfil `MEMBER`; ausencia de `MEMBER.user_id`; precisión de cardinalidades, reglas de integridad, protección de la cuenta y secuencia de registro previo de la cuenta del socio por recepción. En ese corte la candidata 0.7 aún no estaba integrada y se mantenía la versión base 0.6 durante la revisión; la versión publicada 0.6 no se sustituye hasta completar el proceso de publicación. |
| Propuesta sobre 0.6 | 16/12/2026 | US-07: incorporación del fragmento de modelo físico y diccionario de `CONTRACT_IDEMPOTENCY`, con relaciones y restricciones propuestas; modelo funcional anterior íntegro. Desarrollo local y validación del equipo pendientes. |
| Propuesta sobre 0.6 | 17/12/2026 | US-07: sustitución candidata de `idempotency_key VARCHAR(255)` por `idempotency_key_hash VARCHAR(64)` y ajuste de unicidad compuesta tras divergencia de colación SQLite/MySQL; se mantiene `request_fingerprint` independiente y el resto del modelo. Pruebas estructurales anteriores superadas según reporte; nuevo mecanismo y concurrencia pendientes. |
| Propuesta sobre 0.6 | 17/12/2026 | US-07: opción 1B implementada y validada localmente según reporte; aplicación de migraciones desde cero en ambos motores y pruebas concurrentes superadas en el corte local. Pendiente de revisión, sincronización e integración; sin aprobación del equipo. |
| 0.7 | 17/12/2026 | Cierre de la revisión documental interna de la PR #36: consolidación de DEC-016, reglas de integridad de PERSON/MEMBER y modelo físico auxiliar de idempotencia US-07 (opción 1B con hash de clave independiente). Se conservan el diagrama funcional y los estados de validación técnica y del equipo de los cortes anteriores. Pendiente de preflight de publicación y publicación autorizada en la Wiki. |


