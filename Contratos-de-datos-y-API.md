# Contratos de datos y API

> **Versión:** 1.2  
> **Fecha:** 14/12/2026  
> **Estado:** Versión de trabajo alineada con el modelo de datos [Diagrama ER](Diagrama‐ER).

## 1. Propósito y alcance

Este documento define los contratos de datos y el comportamiento esperado de las operaciones de la API relacionadas con sedes, socios, planes de cuotas, contrataciones, pagos y cancelaciones.

Su finalidad es que las historias relacionadas puedan desarrollarse de forma coordinada, utilizando las mismas entidades, identificadores, relaciones, validaciones y reglas de comportamiento.

La estructura de datos descrita aquí se alinea con **[Diagrama ER](Diagrama‐ER)**, que sustituye como referencia estructural a ER v0.5, previamente publicada en el repositorio principal. DEC-013 identifica [Diagrama ER](Diagrama‐ER) como modelo de referencia vigente. El alcance funcional de la primera entrega se rige por DEC-012. Las reglas de negocio se contrastan con el Contexto de negocio y reglas funcionales.

Este documento no sustituye esas fuentes ni define la arquitectura interna de Django. La organización de aplicaciones, servicios, transacciones y mecanismos técnicos corresponde a Diseño técnico.

### 1.1. Criterios generales

- Los nombres técnicos de entidades y atributos deben coincidir con [Diagrama ER](Diagrama‐ER), que constituye la referencia estructural vigente.
- Las relaciones entre entidades utilizarán identificadores internos, no datos personales o nombres comerciales.
- No se duplicarán atributos que ya estén representados mediante relaciones o historiales.
- Las reglas de negocio deben conservarse sin introducir campos que no existan en el modelo de referencia.
- Cuando una regla funcional requiera información que el ER no contempla, se documentará la carencia y se elevará para su revisión; no se modificará el modelo por inferencia.
- Las operaciones deben validar tanto los datos recibidos como el estado actual de las entidades relacionadas.
- Las operaciones de escritura deben proteger la integridad de los datos ante errores, concurrencia y reintentos.
- Los cambios en un contrato compartido deben comunicarse a las personas responsables de las historias afectadas.

### 1.2. Idempotencia y reintentos de la API

La API debe evitar que repetir una misma solicitud produzca efectos duplicados o altere nuevamente un resultado que ya se confirmó.

- Las operaciones de consulta no deben modificar datos.
- Las operaciones que establecen un estado o valor concreto deben poder repetirse sin acumular efectos.
- Las operaciones de creación que puedan repetirse por un reintento deben reconocer la misma solicitud y devolver el resultado ya generado, en lugar de crear otro registro.
- Si una repetición intenta crear un resultado incompatible con el que ya existe, la API debe responder con un conflicto y conservar el registro original.
- Las restricciones de unicidad del ER —por ejemplo, `PERSON.user_id`, `PERSON.dni_nie`, `MEMBER.person_id`, `INSTALMENT_PLAN.name` y `PAYMENT.contract_id`— deben reforzar este comportamiento.
- La creación de una contratación y su primer estado, el registro de un pago y el registro de una cancelación deben ejecutarse como operaciones consistentes: no debe quedar guardada solo una parte del cambio.
- Para solicitudes de creación sin una restricción natural suficiente, la API deberá utilizar un mecanismo de idempotencia que permita reconocer los reintentos. La forma técnica de almacenar y validar esa clave se definirá en Diseño técnico; no se añade por ahora un atributo al ER.

**Comportamiento esperado ante un reintento:** si se repite una solicitud con la misma clave de idempotencia y el mismo contenido, se devuelve el resultado original sin crear nuevos registros. Si se reutiliza la clave con un contenido diferente, se responde con conflicto. Cuando una operación ya se haya completado y no exista una clave de idempotencia aplicable, las restricciones de unicidad y el estado actual deberán impedir duplicar el efecto.

## 2. Contrato CT-01 · Sede–Socio

### 2.1. Historias relacionadas

- **US-01:** Registrar y gestionar las sedes del gimnasio.
- **US-03:** Registrar nuevos socios.
- **US-07:** Utilizar el socio y la sede de formalización de una contratación.
- **US-22:** Dar de baja a un socio conservando su información histórica.

### 2.2. Propósito

Definir la relación entre la sede de referencia del socio y el perfil de socio, separando los datos personales de la persona y su cuenta de autenticación.

En el [Diagrama ER](Diagrama‐ER), los conceptos se representan mediante `VENUE`, `PERSON`, `MEMBER` y `DJANGO_USER`. No deben mantenerse las entidades paralelas `Sede` y `Socio` con los campos personales que ya están centralizados en `PERSON`.

### 2.3. Entidades y atributos

#### `VENUE`

Representa una sede o establecimiento de la empresa.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la sede. |
| `company_id` | BIGINT | FK | Sí | Empresa a la que pertenece la sede. |
| `name` | STRING | | Sí | Nombre de la sede. |
| `address` | STRING | | Sí | Dirección física. |
| `city` | STRING | | Sí | Ciudad. |
| `province` | STRING | | Sí | Provincia. |
| `zip_code` | STRING | | Sí | Código postal. |
| `email` | STRING | | Sí | Correo electrónico de contacto. |
| `phone` | STRING | | Sí | Teléfono de contacto. |
| `status` | BOOL | | Sí | Estado de la sede (Enabled/Disabled). |

`company_id` referencia a `COMPANY.id`. La primera entrega contempla una empresa y una sede operativa, conforme a DEC-006 y DEC-012. La ampliación a más sedes de esa misma empresa no implica un escenario multi-tenant.

#### `DJANGO_USER`

Representa el modelo de autenticación de Django que aparece en el ER para mostrar las relaciones de las cuentas con las personas. **No implica crear una clase de dominio ni una tabla paralela de usuarios del gimnasio.** Se utilizará el modelo de usuario de autenticación configurado en Django.

#### `PERSON`

Almacena los datos personales de una persona, independientemente de que tenga perfil de socio, de empleado o ambos.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la persona. |
| `user_id` | INT | FK, UK | Sí | Cuenta funcional asociada en `DJANGO_USER`; cada persona debe tener una cuenta única. Las cuentas administrativas o técnicas pueden existir sin persona asociada. |
| `dni_nie` | STRING | UK | Sí | Documento identificativo. |
| `first_name` | STRING | | Sí | Nombre. |
| `last_name` | STRING | | Sí | Apellidos. |
| `date_of_birth` | DATE | | Sí | Fecha de nacimiento. |
| `address` | STRING | | No | Dirección física. |
| `email` | STRING | | Sí* | Correo electrónico. |
| `phone` | STRING | | No | Teléfono de contacto. |
| `status` | BOOL | | Sí | Estado de la persona (Enabled/Disabled). |

*La obligatoriedad de `email` se mantiene para el registro de socios. Su aplicación a personas que únicamente tengan otros perfiles debe revisarse en el contrato que corresponda a empleados.*

#### `MEMBER`

Representa el perfil de socio de una persona dentro del gimnasio.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del perfil de socio. |
| `person_id` | BIGINT | FK, UK | Sí | Persona asociada al perfil. |
| `venue_id` | BIGINT | FK | Sí | Sede de referencia del socio. |
| `status` | BOOL | | Sí | Estado del perfil de socio (Enabled/Disabled). |

### 2.4. Relaciones y cardinalidades

- **COMPANY–VENUE:** una empresa puede estar relacionada con cero o muchas sedes; cada sede pertenece a una única empresa.
- **DJANGO_USER–PERSON:** cada persona debe tener una única cuenta de autenticación. Una cuenta administrativa o técnica puede existir sin persona asociada; las cuentas funcionales con acceso a operaciones del sistema deben estar vinculadas a una persona.
- **PERSON–MEMBER:** una persona puede tener cero o un perfil de socio; cada perfil de socio pertenece a una persona.
- **VENUE–MEMBER:** una sede puede estar asociada a muchos perfiles de socio; cada socio tiene una única sede de referencia.

La relación de autenticación se establece mediante `PERSON.user_id`. La relación del perfil se establece mediante `MEMBER.person_id`. La sede de referencia se establece mediante `MEMBER.venue_id`. **No se debe añadir `MEMBER.user_id`**, porque la cuenta ya se relaciona con la persona.

### 2.5. Reglas y validaciones

1. No se podrá crear una sede asociada a una empresa inexistente.
2. No se podrá crear una persona con una cuenta de autenticación inexistente.
3. `PERSON.user_id` debe ser único.
4. `PERSON.dni_nie` debe ser único.
5. No se podrá crear más de un perfil `MEMBER` para la misma persona.
6. Todo perfil de socio debe tener una sede de referencia existente.
7. Las relaciones internas utilizarán los identificadores del ER, no el DNI/NIE.
8. La modificación de los datos personales no debe cambiar los identificadores ni romper las relaciones.
9. La baja o desactivación de un socio no debe eliminar la persona, sus contrataciones, pagos ni registros históricos.
10. No se eliminará físicamente una sede o persona si existen relaciones históricas que deban conservarse.
11. Antes de validar la unicidad de `PERSON.dni_nie`, se propone normalizar espacios y formato para evitar duplicados que solo difieran por su presentación. La regla exacta de normalización deberá aplicarse de forma uniforme.

12. Las cuentas funcionales que acceden a operaciones del sistema deben estar vinculadas a una persona. Las cuentas administrativas o técnicas podrán existir sin perfil `PERSON`, según los permisos y el uso que se les asigne.

### 2.6. Comportamiento de API e idempotencia

- Un reintento de creación de persona con el mismo DNI/NIE o la misma cuenta no debe crear una segunda persona; la API debe identificar el conflicto o devolver el recurso previamente creado cuando pueda reconocer que se trata del mismo reintento.
- Un reintento de creación del perfil de socio no debe generar un segundo `MEMBER` para la misma persona.
- Las modificaciones deben establecer los valores solicitados sin producir cambios adicionales al repetirse.
- La desactivación repetida debe mantener el mismo estado y no eliminar información histórica.

### 2.7. Pruebas de aceptación del contrato

- Crear una sede vinculada a una empresa existente.
- Rechazar una sede cuya empresa no exista.
- Crear una persona con una cuenta de Django existente.
- Rechazar una cuenta o un DNI/NIE duplicado.
- Permitir una cuenta administrativa o técnica sin registro `PERSON`, según la configuración y los permisos definidos.
- Rechazar que una cuenta funcional opere sin una persona asociada.
- Crear un perfil de socio asociado a una persona y a una sede existentes.
- Rechazar un segundo perfil para la misma persona.
- Verificar que la baja del socio conserva las relaciones históricas.

## 3. Contrato CT-02 · Plan de cuotas

### 3.1. Historias relacionadas

- **US-02:** Crear y gestionar planes de cuotas.
- **US-07:** Asignar un plan de cuotas a un socio.

### 3.2. Propósito

Definir los datos y reglas de los planes comerciales disponibles para contratar los servicios del gimnasio.

Un plan establece la duración y el precio de referencia de una contratación. La duración se expresa en meses y no representa una frecuencia de pago.

### 3.3. Entidad `INSTALMENT_PLAN`

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del plan. |
| `name` | STRING | UK | Sí | Nombre del plan. |
| `duration` | INT | | Sí | Duración expresada en meses. |
| `price` | DECIMAL | | Sí | Precio total del plan. |
| `status` | BOOL | | Sí | Estado del plan (Enabled/Disabled). |

### 3.4. Reglas de negocio

1. Todo plan debe tener nombre, duración, precio y estado.
2. `name` será único y no podrá estar vacío.
3. `duration` debe ser un entero positivo expresado en meses.
4. `price` debe ser un importe positivo, con un máximo de dos posiciones decimales.
5. Se propone crear los planes con estado activo. El valor inicial debe confirmarse al validar el comportamiento de alta; el ER define el campo, pero no su valor por defecto.
6. Solo los planes activos podrán utilizarse en nuevas contrataciones.
7. Los planes inactivos permanecerán disponibles para consultar el histórico.
8. Los planes son comunes a las sedes de la empresa. El ER no establece una relación directa entre `INSTALMENT_PLAN` y `VENUE`.
9. Una vez que un `INSTALMENT_PLAN` tenga contrataciones asociadas, sus condiciones comerciales (`name`, `duration` y `price`) no se modificarán. Para ofrecer condiciones diferentes o una promoción se creará un nuevo plan; así se conserva el significado histórico del plan asociado a cada `CONTRACT`.
10. `INSTALMENT_PLAN.status` controla únicamente la disponibilidad para nuevas contrataciones. Desactivar un plan no invalida ni modifica las contrataciones existentes y no debe impedir el acceso de los socios que tengan una contratación vigente y válida.
11. Un plan referenciado por contrataciones no se eliminará físicamente. La desactivación se realiza actualizando `INSTALMENT_PLAN.status` a `Disabled`, conservando el registro y sus relaciones.

### 3.5. Relación con `CONTRACT`

Un plan puede estar asociado a ninguna, una o muchas contrataciones. Cada contratación debe referenciar exactamente un plan existente.

La relación se establece mediante `CONTRACT.instalment_plan_id`.

La duración y el precio del plan constituyen las condiciones de referencia de las contrataciones. Como el ER no incluye campos de copia histórica en `CONTRACT`, la conservación de esas condiciones se garantiza evitando modificar los datos comerciales de un plan que ya haya sido contratado.

### 3.6. Alcance de las modalidades de pago

El [Diagrama ER](Diagrama‐ER) mantiene la ausencia de un atributo de frecuencia de pago en `INSTALMENT_PLAN` ni en `CONTRACT`. Además, establece como máximo un pago por contratación mediante la unicidad de `PAYMENT.contract_id`.

Por tanto, para la primera entrega:

- No se utilizará `frecuencia_pago` ni `frecuencia_pago_contratada`.
- No se definirán planes con pagos mensuales recurrentes.
- La duración del plan seguirá expresándose en meses; por ejemplo, un plan de tres meses tiene una duración de tres meses, aunque se liquide mediante un único pago.
- No se incorporarán periodos económicos ni pagos parciales.

Las propuestas anteriores de cuotas mensuales, vencimientos periódicos y prorrateo del primer mes no quedan respaldadas por el modelo actual. Si el equipo desea incorporarlas, será necesario revisar primero el modelo y los contratos relacionados mediante el proceso de decisiones correspondiente.

### 3.7. Operaciones CRUD contempladas

CRUD significa **Create, Read, Update, Delete**: crear, consultar, actualizar y eliminar. En este proyecto, `Delete` no implica borrado físico cuando el registro forma parte del histórico.

| Operación CRUD | Comportamiento esperado |
|---|---|
| **CREATE · Crear** | Registrar un plan con nombre único, duración, precio y el valor inicial de `status` conforme a la regla de alta que valide el equipo. |
| **READ · Consultar** | Obtener un plan o listar el catálogo, pudiendo distinguir planes habilitados y deshabilitados. Los planes deshabilitados siguen disponibles para consultas históricas. |
| **UPDATE · Actualizar** | Modificar `name`, `duration` o `price` solo mientras el plan no tenga contrataciones asociadas. `status` puede actualizarse para habilitar o deshabilitar el plan, incluso cuando existan contrataciones históricas o vigentes. |
| **DELETE · Eliminar** | No se implementa como operación de API: no habrá endpoint `DELETE` ni borrado físico. La baja lógica se realiza mediante `UPDATE` de `INSTALMENT_PLAN.status` a `Disabled`, conservando el registro y sus relaciones. |

### 3.8. Comportamiento de API e idempotencia

- Repetir la creación de un plan con el mismo nombre no debe crear un segundo registro.
- Una modificación repetida con los mismos valores debe conservar el mismo resultado.
- Desactivar un plan varias veces debe mantenerlo inactivo sin alterar las contrataciones existentes.
- No se permitirá eliminar físicamente un plan que esté referenciado por una contratación.

### 3.9. Pruebas de aceptación del contrato

- Crear un plan con nombre único, duración y precio válidos.
- Rechazar un nombre duplicado, una duración no positiva o un precio no positivo.
- Impedir que un plan inactivo se utilice en una nueva contratación.
- Comprobar que la desactivación no altera contrataciones históricas.
- Comprobar que las condiciones comerciales de un plan utilizado no pueden modificarse.

## 4. Contrato CT-03 · Socio–Contratación

### 4.1. Historias relacionadas

- **US-07:** Iniciar y formalizar la contratación de un plan para un socio.
- **US-03:** Registrar nuevos socios.
- **US-02:** Crear y gestionar planes de cuotas.
- **US-08:** Registrar el pago único durante la formalización.
- **US-21:** Cancelar una contratación formalizada.

### 4.2. Propósito

Definir la estructura de una contratación, sus relaciones, sus fechas de vigencia y la gestión de sus estados.

Una contratación representa la asignación de un plan a un socio y registra la sede donde se formaliza. La contratación conserva su relación con el plan y el socio; no duplica los datos personales ni las condiciones comerciales del plan.

### 4.3. Entidad `CONTRACT`

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único de la contratación. |
| `member_id` | BIGINT | FK | Sí | Socio que realiza la contratación. |
| `instalment_plan_id` | BIGINT | FK | Sí | Plan contratado. |
| `venue_id` | BIGINT | FK | Sí | Sede donde se formaliza la contratación. |
| `start_date` | DATETIME | | Sí | Fecha y hora de inicio de la vigencia. |
| `end_date` | DATETIME | | Sí | Fecha y hora de finalización de la vigencia. |

El [Diagrama ER](Diagrama‐ER) mantiene la ausencia de `fecha_contratacion`, `nombre_plan_contratado`, `duracion_meses_contratada`, `precio_contratado`, `frecuencia_pago_contratada` ni un campo `status` en `CONTRACT`. No deben añadirse al contrato como atributos de esta entidad. La fecha de formalización se obtiene de `PAYMENT.payment_date` una vez confirmado el pago.

### 4.4. Relaciones y cardinalidades

- **MEMBER–CONTRACT:** un socio puede tener cero o muchas contrataciones; cada contratación pertenece a un único socio.
- **INSTALMENT_PLAN–CONTRACT:** un plan puede estar asociado a cero o muchas contrataciones; cada contratación utiliza un único plan.
- **VENUE–CONTRACT:** una sede puede formalizar cero o muchas contrataciones; cada contratación identifica una única sede de formalización.

La sede de formalización (`CONTRACT.venue_id`) es independiente de la sede de referencia del socio (`MEMBER.venue_id`). Pueden coincidir, pero no se debe asumir que siempre lo harán.

### 4.5. Fechas y vigencia

1. `start_date` y `end_date` son obligatorias.
2. La fecha de inicio debe ser anterior a la fecha de finalización.
3. La vigencia debe corresponder a la duración del plan asociado (`INSTALMENT_PLAN.duration`).
4. La fecha de inicio puede ser el día de formalización o una fecha futura.
5. `end_date` se calcula sumando a `start_date` la duración en meses de `INSTALMENT_PLAN.duration`. Si el mes de destino no contiene el mismo día, se utiliza su último día. Por ejemplo, tres meses desde el 31 de enero alcanzan el 30 de abril.
6. `end_date` es el límite exclusivo de vigencia: la contratación deja de estar vigente al llegar ese instante. Por ejemplo, si `end_date` es el 20 de abril a las 00:00, el último día completo de vigencia es el 19 de abril.
7. El pago se realiza en el momento de la contratación como parte del proceso de formalización. `pending_payment` es el estado inicial transitorio dentro de la transacción; puede quedar registrado en el historial de una contratación que se formaliza correctamente, pero no se conserva como borrador independiente. La creación de `CONTRACT`, el registro inicial de `CONTRACT_STATUS_HISTORY`, `PAYMENT` y la transición al estado final correspondiente se confirman en una única transacción. Si el pago no se confirma o la persona que registra abandona el proceso, la transacción se revierte y no queda persistida una contratación, un pago ni un borrador. La fecha y hora de formalización se obtienen de `PAYMENT.payment_date` al confirmarse el pago.
8. La modificación del estado de `INSTALMENT_PLAN` no altera la vigencia ni la validez de una contratación existente. Las condiciones comerciales de un plan utilizado se conservan sin cambios conforme a CT-02.
9. Una misma persona no puede tener dos contrataciones formalizadas cuyos periodos de vigencia se solapen. Antes de formalizar una nueva contratación se comprobará que no exista otra contratación no cancelada con un periodo coincidente. Los intervalos se consideran solapados cuando `new.start_date < existing.end_date` y `existing.start_date < new.end_date`. Una contratación cancelada no bloquea una nueva contratación.

### 4.6. Flujo de contratación

El siguiente flujo resume la formalización y el ciclo de vida de una contratación. `pending_payment` solo representa el proceso transitorio; abandonar una formalización incompleta no equivale a cancelar una contratación formalizada. El estado se conserva en `CONTRACT_STATUS_HISTORY`, no como atributo de `CONTRACT`.

```mermaid
flowchart TD
    A[Iniciar formalización] --> B[Validar datos y comprobar solapamientos]
    B --> C[Iniciar transacción; pending_payment transitorio]
    C --> D[Registrar estado inicial pending_payment dentro de la transacción]
    D --> E{¿Pago confirmado?}
    E -- Sí --> F{¿start_date es futura?}
    F -- Sí --> G[Guardar PAYMENT y transición a pending_start]
    F -- No --> H[Guardar PAYMENT y transición a active]
    G --> I[Confirmar transacción]
    H --> I
    E -- No / abandono --> J[Revertir transacción; no persistir contratación, pago ni historial]
    I --> K{¿La contratación quedó en pending_start?}
    K -- Sí --> L{¿Llega start_date?}
    L -- Sí --> M[active]
    K -- No --> M
    M --> N{¿Se alcanza end_date?}
    N -- Sí --> O[expired]
    L -. Cancelación permitida .-> P[cancelled]
    M -. Cancelación permitida .-> P
```

La confirmación del pago y la transición correspondiente deben registrarse de forma consistente. La cancelación de una contratación formalizada conserva su motivo en `CONTRACT_STATUS_HISTORY.observation`.

### 4.7. Historial de estados

El estado de una contratación no se almacena directamente en `CONTRACT`. Se registra en `CONTRACT_STATUS_HISTORY`, que conserva cada transición.

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador del registro de historial. |
| `contract_id` | BIGINT | FK | Sí | Contratación a la que corresponde el cambio. |
| `status` | ENUM | | Sí | Nuevo estado de la contratación. |
| `changed_at` | DATETIME | | Sí | Fecha y hora del cambio. |
| `observation` | TEXT | | Condicional | Observación; obligatoria cuando el estado sea `cancelled`. |

Valores permitidos para `status`:

- `pending_payment`
- `pending_start`
- `active`
- `expired`
- `cancelled`

Reglas:

1. `pending_payment` se utiliza como estado inicial transitorio dentro de la transacción de formalización. En una contratación confirmada puede conservarse como primer evento del historial; no se mantiene como borrador independiente ni como estado actual después de completar la operación.
2. Cada transición formalizada generará un nuevo registro en el historial; los registros anteriores no se modificarán ni eliminarán.
3. El estado actual será el correspondiente al registro más reciente del historial.
4. La creación de `CONTRACT`, el registro inicial de `CONTRACT_STATUS_HISTORY`, `PAYMENT` y la transición a `pending_start` o `active` deberán confirmarse dentro de una única transacción. Si el pago no se confirma, la transacción se revierte y no queda persistida una contratación, un pago, un historial ni un borrador.
5. Si la persona que registra abandona el proceso antes de confirmar el pago, la transacción se revierte y no queda una contratación ni una cancelación persistida. Si desea continuar, inicia o reintenta la formalización conforme al mecanismo de idempotencia que se defina técnicamente.
6. Cuando el pago único se confirme, si la fecha de inicio es futura el estado persistido será `pending_start`; si la vigencia ya comenzó, será `active`.
7. Cuando llegue la fecha de inicio, una contratación pagada en estado `pending_start` pasará a `active`.
8. Cuando una contratación en estado `active` alcance `end_date`, pasará a `expired`.
9. Una contratación en estado `cancelled` conservará ese estado y no pasará a `expired`, aunque alcance `end_date`.
10. Una contratación `expired` o `cancelled` no podrá reactivarse mediante un nuevo pago.

### 4.8. Reglas de negocio y validaciones

- La contratación debe referenciar un socio, un plan y una sede existentes.
- `INSTALMENT_PLAN.status` debe estar habilitado al crear una nueva contratación.
- Una vez creada la contratación, la desactivación posterior del plan no invalida la contratación ni condiciona el acceso del socio.
- Las fechas deben ser coherentes con la duración del plan.
- La baja o desactivación posterior del socio, del plan o de la sede no debe eliminar la contratación.
- Las contrataciones vencidas y canceladas deben conservarse para consulta.
- La contratación no debe duplicar los datos personales del socio ni los datos comerciales del plan.
- Una misma persona no puede tener dos contrataciones formalizadas con periodos de vigencia solapados. La regla se valida al formalizar la contratación; una contratación cancelada no bloquea otra. El ER no representa esta condición mediante una restricción de unicidad simple, por lo que su cumplimiento corresponde a la lógica de negocio y debe probarse con escenarios de fechas coincidentes y no coincidentes.
- La versión anterior proponía no cambiar libremente el socio, el plan o la sede de una contratación una vez formalizada. Se conserva como criterio propuesto pendiente de validación, porque el ER no define un mecanismo específico para registrar esas correcciones.

### 4.9. Comportamiento de API e idempotencia

- Repetir una solicitud de creación con la misma clave de idempotencia debe devolver la misma contratación y no crear otra.
- Si se intenta crear una contratación diferente reutilizando una clave ya utilizada, la API debe responder con conflicto.
- Las transiciones de estado deben comprobar el estado actual antes de registrar un nuevo evento.
- Repetir una solicitud que ya produjo una transición no debe insertar otra fila idéntica en el historial.
- Las transiciones incompatibles con el estado actual deben rechazarse sin alterar el historial.

### 4.10. Pruebas de aceptación del contrato

- Crear una contratación con socio, plan activo y sede existentes.
- Rechazar referencias inexistentes o un plan inactivo.
- Comprobar que `pending_payment` se registra como estado inicial transitorio dentro de la transacción de formalización y que, al completarse, el estado actual pasa a `pending_start` o `active`.
- Verificar que el pago se realiza dentro del mismo proceso de contratación y que la formalización solo concluye cuando se confirma.
- Si el pago no se confirma, comprobar que la transacción se revierte y que no queda persistida una contratación, un pago ni un borrador.
- Abandonar una formalización antes de confirmar el pago y comprobar que la transacción se revierte y no queda persistida una contratación, un pago, un historial, un borrador ni un estado `cancelled`.
- Confirmar que el pago cambia el estado a `pending_start` o `active` según la fecha de inicio, como parte del flujo coordinado por US-07.
- Rechazar una nueva contratación cuando sus fechas se solapen con las de otra contratación no cancelada de la misma persona.
- Permitir una nueva contratación cuando no exista solapamiento o cuando la contratación anterior esté cancelada.
- Comprobar el paso a `active` cuando llegue la fecha de inicio.
- Comprobar que únicamente una contratación `active` pasa a `expired` al alcanzar `end_date`.
- Comprobar que una contratación `cancelled` conserva ese estado aunque alcance `end_date`.
- Verificar que cada transición se conserva en el historial y que un reintento no genera eventos duplicados.

## 5. Contrato CT-04 · Contratación–Pago

### 5.1. Historias relacionadas

- **US-08:** Registrar el pago único durante la formalización.
- **US-07:** Iniciar y formalizar la contratación de un plan para un socio.
- **CT-03:** Define la contratación, el plan asociado y sus estados.

### 5.2. Propósito

Definir el registro de un pago y su relación con una contratación.

Para la primera entrega, el [Diagrama ER](Diagrama‐ER) establece que cada contratación puede tener como máximo un pago. El pago liquida el precio total del plan asociado a esa contratación.

### 5.3. Entidad `PAYMENT`

| Atributo | Tipo | Clave | Obligatorio | Descripción |
|---|---|---|---|---|
| `id` | BIGINT | PK | Sí | Identificador único del pago. |
| `contract_id` | BIGINT | FK, UK | Sí | Contratación a la que corresponde el pago. |
| `amount` | DECIMAL | | Sí | Importe abonado. |
| `payment_date` | DATETIME | | Sí | Fecha y hora del pago. |

La restricción de unicidad de `PAYMENT.contract_id` permite asociar como máximo un pago a cada contratación.

### 5.4. Relación y cardinalidad

- Una contratación puede tener cero o un pago.
- Cada pago pertenece obligatoriamente a una única contratación.

La relación se establece mediante `PAYMENT.contract_id`. El socio se obtiene mediante la relación entre `CONTRACT` y `MEMBER`; no se almacenará un identificador de socio duplicado en `PAYMENT`.

### 5.5. Reglas de negocio

1. El pago debe corresponder a una contratación existente.
2. El importe debe ser positivo y tener como máximo dos posiciones decimales.
3. La fecha y hora del pago son obligatorias.
4. El importe debe coincidir con el precio total del plan asociado a la contratación.
5. No se admiten pagos parciales ni varios pagos para una misma contratación.
6. No se registrarán periodos económicos en el pago.
7. El pago solo podrá registrarse como parte de la formalización iniciada en US-07, mientras el proceso se encuentre en el estado transitorio `pending_payment` y todavía no exista un pago asociado.
8. Una contratación `expired` o `cancelled` no admitirá un nuevo pago.
9. Una contratación con un pago ya registrado no admitirá otro pago.
10. `payment_date` no podrá ser posterior al momento actual.
11. Los pagos confirmados no se modificarán ni eliminarán como parte de las operaciones ordinarias.
12. La creación de la contratación, el registro del pago y la transición de estado correspondiente forman parte de una única operación consistente dentro de la formalización iniciada en US-07. Si el pago no se confirma y se abandona el proceso, no quedará una contratación formalizada sin pago.
13. US-08 devuelve el resultado del pago a US-07. El flujo de formalización de US-07 aplica la transición a `pending_start` o `active` según las fechas definidas en CT-03; US-08 no decide ni ejecuta por separado esa transición.

### 5.6. Reglas que no forman parte del contrato actual

La propuesta anterior contemplaba pagos mensuales, periodos económicos, fechas de vencimiento entre los días 1 y 5, suspensión a partir del día 6 y prorrateo del primer periodo. Estas reglas requieren múltiples obligaciones o pagos por contratación y no son compatibles con la cardinalidad 0..1 de `PAYMENT` definida en ER v0.5 e incorporada en [Diagrama ER](Diagrama‐ER).

Por tanto, no se aplicarán en la primera entrega:

- Frecuencia de pago mensual.
- Pagos parciales o varios pagos por contratación.
- Atributos `periodo_inicio` y `periodo_fin`.
- Cálculo de importes pendientes por periodo.
- Vencimientos mensuales del día 1 al 5 ni suspensión automática desde el día 6.
- Prorrateo de un primer periodo mensual.

Si el equipo decide incorporar pagos periódicos, deberá revisar primero el modelo de datos y registrar la decisión correspondiente. No se resolverá añadiendo campos aislados al contrato actual.

### 5.7. Comportamiento de API e idempotencia

- Un reintento de la misma solicitud de pago no debe crear otro pago ni otro evento de estado.
- Si ya existe un pago para la contratación y la solicitud repetida corresponde al mismo resultado, la API devolverá el pago existente.
- Si ya existe un pago y se intenta registrar un importe o contenido diferente, la API responderá con conflicto y conservará el pago original.
- La restricción única de `PAYMENT.contract_id` debe actuar como protección adicional ante solicitudes concurrentes.
- El registro del pago y la transición de estado coordinada por el flujo de formalización deben confirmarse juntos o revertirse juntos si ocurre un error.

### 5.8. Pruebas de aceptación del contrato

- Registrar un pago por el importe total del plan asociado.
- Rechazar un importe cero, negativo o distinto del precio debido.
- Rechazar una segunda operación de pago para la misma contratación.
- Rechazar pagos asociados a contrataciones inexistentes, vencidas o canceladas.
- Comprobar que el pago y el cambio de estado se guardan de forma atómica.
- Repetir la misma solicitud y verificar que no se duplica el pago ni el historial.
- Enviar una solicitud incompatible con un pago ya registrado y comprobar que responde con conflicto.

## 6. Contrato CT-05 · Contratación–Cancelación

### 6.1. Historias relacionadas

- **US-21:** Cancelar una contratación formalizada.
- **US-07:** Iniciar y formalizar la contratación de un plan para un socio.
- **US-08:** Registrar el pago único durante la formalización.
- **US-22:** Dar de baja a un socio; es una operación distinta de cancelar una contratación.

### 6.2. Propósito

Definir cómo se cancela una contratación y cómo se conserva la información de esa transición.

La cancelación se registra en el historial de estados de la contratación. El [Diagrama ER](Diagrama‐ER) no contempla campos independientes de fecha, motivo o detalle de cancelación dentro de `CONTRACT`.

### 6.3. Registro de la cancelación

La cancelación se representa mediante un nuevo registro en `CONTRACT_STATUS_HISTORY` con:

- `contract_id`: contratación afectada.
- `status`: valor `cancelled`.
- `changed_at`: fecha y hora en que se registra la transición.
- `observation`: motivo de la cancelación; obligatorio cuando el estado sea `cancelled`.

No se añadirán a `CONTRACT` los campos `fecha_cancelacion`, `motivo_cancelacion` ni `detalle_cancelacion`, porque el historial ya registra el momento y la observación asociados al cambio de estado.

La observación debe describir el motivo de forma comprensible. Como orientación, puede incluir motivos como solicitud del socio, error administrativo, contratación duplicada, cambio de plan u otro motivo. Son ejemplos para redactar `observation`, no un catálogo cerrado ni valores ENUM; el ER no define un atributo independiente para clasificarlos.

### 6.4. Estados desde los que se permite cancelar

| Estado actual | ¿Se permite cancelar? | Resultado |
|---|---|---|
| `pending_payment` | No | No es una contratación formalizada; si se confirma el abandono, se descarta el proceso incompleto conforme a CT-03. |
| `pending_start` | Sí | `cancelled` |
| `active` | Sí | `cancelled` |
| `expired` | No | Se conserva `expired`. |
| `cancelled` | No | Se conserva `cancelled`. |

La cancelación afecta exclusivamente a la contratación identificada. No elimina al socio, no modifica sus datos personales y no cancela automáticamente otras contrataciones.

### 6.5. Reglas de negocio y conservación histórica

1. La contratación debe existir.
2. Solo se permitirá cancelar una contratación formalizada cuyo estado actual sea `pending_start` o `active`. `pending_payment` es transitorio y no admite cancelación mediante CT-05; el abandono de una formalización incompleta se resuelve conforme a CT-03.
3. La observación será obligatoria y describirá el motivo de la cancelación.
4. La transición a `cancelled` se registrará en `CONTRACT_STATUS_HISTORY`.
5. No se modificarán las fechas originales de inicio y fin de la contratación.
6. No se eliminará físicamente la contratación.
7. Los pagos existentes permanecerán asociados y conservarán sus importes y fechas.
8. No se permitirán nuevos pagos después de la cancelación.
9. La cancelación no implica automáticamente una devolución o reembolso. Esa operación queda fuera del alcance actual.
10. La cancelación no equivale a la baja del socio.
11. Una contratación `cancelled` conserva ese estado de forma terminal y no pasa a `expired` aunque alcance `end_date`.

### 6.6. Comportamiento de API e idempotencia

- El cambio a `cancelled` y la creación del registro de historial deben ejecutarse en una única transacción.
- Repetir la misma solicitud de cancelación no debe insertar otra transición ni cambiar la observación original.
- Si la contratación ya está cancelada, la API devolverá el estado ya registrado cuando pueda reconocer el mismo reintento; una solicitud incompatible deberá responder con conflicto.
- Una contratación vencida no podrá cancelarse retroactivamente.
- Si falla el registro del historial, la contratación no debe quedar parcialmente cancelada.

### 6.7. Información para informes de cancelación

La información necesaria para un informe de cancelaciones puede obtenerse mediante las relaciones de `CONTRACT`, `MEMBER`, `INSTALMENT_PLAN` y `CONTRACT_STATUS_HISTORY`. Como mínimo, se podrá consultar el identificador de la contratación, el socio, el plan, las fechas de vigencia, la fecha del cambio a `cancelled` y la observación registrada.

El ER no define un esquema CSV específico. Los campos, filtros y formato de exportación deberán concretarse en la especificación de la operación de informes correspondiente, sin duplicar datos dentro de la cancelación.

### 6.8. Pruebas de aceptación del contrato

- Cancelar una contratación formalizada en cada uno de los estados permitidos (`pending_start` y `active`).
- Rechazar la cancelación de una contratación inexistente, en `pending_payment`, vencida o ya cancelada.
- Comprobar que confirmar el abandono de una formalización incompleta no genera una contratación persistente ni un estado `cancelled`.
- Rechazar una cancelación sin observación.
- Comprobar que se registra `cancelled` con `changed_at` y `observation`.
- Verificar que se conservan la contratación y sus pagos.
- Verificar que no se admiten nuevos pagos.
- Repetir la misma solicitud y comprobar que no se crea una segunda transición.
- Comprobar que una falla no deja una cancelación parcial.

## 7. Contrato CT-06 · Control de acceso manual

### 7.1. Historias relacionadas

- **US-12:** comprobar la elegibilidad de acceso antes de registrar una entrada.
- **US-14:** identificar al socio por DNI/NIE y registrar manualmente el intento desde recepción.
- **US-16:** consultar el historial de accesos del socio.

### 7.2. Propósito y alcance

Definir la información y las reglas necesarias para identificar a un socio, comprobar si puede acceder y conservar el registro del intento en una sede. La primera entrega contempla el registro manual desde recepción; no incluye tarjetas, pulseras ni lectores físicos.

Este contrato se prepara como propuesta de trabajo para revisión del equipo. La relación directa `MEMBER`–`ACCESS_CONTROL` utiliza `member_id` obligatorio; los intentos sin un perfil `MEMBER` identificado no se persisten en `ACCESS_CONTROL`.

### 7.3. Identificación del socio

El socio proporciona en recepción el DNI/NIE con el que solicita acceder. El empleado que atiende la solicitud introduce ese documento en la operación de consulta o registro.

El servidor utiliza el DNI/NIE para localizar el perfil correspondiente:

1. Normaliza el DNI/NIE (elimina espacios exteriores y unifica mayúsculas).
2. Localiza a la persona en `PERSON` mediante `PERSON.dni_nie`.
3. Obtiene el perfil de socio asociado mediante `MEMBER.person_id`.
4. Utiliza el identificador de ese perfil como `ACCESS_CONTROL.member_id`.

El registro de acceso queda relacionado directamente con `MEMBER` mediante `member_id`; no se crea una relación directa entre `ACCESS_CONTROL` y `PERSON`. La consulta de `PERSON` es únicamente el paso necesario para encontrar el perfil `MEMBER` a partir del DNI/NIE, ya que el documento identificativo se almacena en `PERSON`. La aplicación que consume la API no proporciona ni decide el `member_id`: el servidor lo obtiene del perfil localizado.

### 7.4. Identificación y autorización del empleado

- El empleado debe iniciar sesión en el sistema antes de realizar la consulta o registrar el acceso.
- El servidor identifica al empleado a partir de la cuenta autenticada y utiliza automáticamente su identificador como `registered_by_id`.
- La cuenta autenticada debe corresponder a una persona con perfil `EMPLOYEE` activo y permisos para registrar accesos.
- La autenticación de Django identifica qué empleado está utilizando el sistema; el perfil `EMPLOYEE` y sus permisos determinan si puede realizar esta operación.
- Si no existe una autenticación válida, la operación no se ejecuta. Si la cuenta autenticada no tiene el perfil o los permisos necesarios, se deniega la operación.

### 7.5. Comprobación de elegibilidad

La comprobación considera, como mínimo:

- El perfil `MEMBER` debe estar activo.
- La persona asociada (`PERSON`) debe estar activa.
- La sede (`VENUE`) debe estar activa.
- El socio debe tener una contratación cuyo estado vigente sea `active` y cuyo periodo incluya el momento del intento: `start_date <= access_date < end_date`.
- Las contrataciones pendientes, vencidas o canceladas no habilitan el acceso.

La respuesta debe distinguir entre acceso permitido y denegado. Los motivos concretos que se devolverán al cliente deberán alinearse con los códigos HTTP y los mensajes de error generales de la API; no se deben exponer datos personales innecesarios.

### 7.6. Entidad `ACCESS_CONTROL`

| Campo | Tipo lógico | Clave | Obligatorio |
|---|---|---|---|
| `id` | BIGINT | PK | Sí |
| `member_id` | BIGINT | FK a `MEMBER` | Sí (`NOT NULL`) |
| `registered_by_id` | INT | FK a `DJANGO_USER` | Sí |
| `venue_id` | BIGINT | FK a `VENUE` | Sí |
| `access_method` | ENUM (`manual`) | | Sí |
| `access_date` | DATETIME | | Sí |
| `result` | ENUM (`allowed`, `denied`) | | Sí |

`member_id` identifica al perfil del socio. `registered_by_id` identifica la cuenta Django del empleado que realiza la operación; son referencias con responsabilidades distintas. No se almacena una FK directa a `PERSON`.

### 7.7. Identificación y persistencia de intentos

`ACCESS_CONTROL.member_id` es obligatorio (`NOT NULL`) y referencia a un perfil `MEMBER` identificado mediante el flujo `DNI/NIE → PERSON → MEMBER`.

- Si el DNI/NIE no existe en `PERSON`, no se crea un registro en `ACCESS_CONTROL`.
- Si existe `PERSON` pero no tiene perfil `MEMBER`, no se crea un registro en `ACCESS_CONTROL`.
- Si existe un perfil `MEMBER`, se comprueban las condiciones de elegibilidad y se determina el resultado.
- La entidad conserva el intento asociado a ese `member_id`; el resultado se representa mediante `allowed` o `denied`.

Los intentos de socios identificados se conservan tanto si el acceso es permitido como si es denegado. No se registran en esta entidad DNI/NIE desconocidos ni intentos de personas que no tengan perfil de socio.

### 7.8. Operaciones e historial

- **US-12:** comprobar la elegibilidad del `MEMBER` identificado y devolver el resultado sin crear por sí sola un registro de entrada.
- **US-14:** el socio proporciona su DNI/NIE en recepción; el empleado autenticado lo utiliza para localizar el perfil `MEMBER`, comprobar la elegibilidad y registrar el intento manual. Se conserva el intento de los socios identificados tanto si el acceso es permitido como si es denegado.
- **US-16:** consultar los registros asociados directamente a `member_id`, con filtros por intervalo de fechas y sede y paginación de 10 registros por página por defecto. La exportación CSV se coordina con la Issue global #38.

La consulta del historial no debe depender de `DJANGO_USER` para identificar al socio; `registered_by_id` se conserva exclusivamente como trazabilidad del empleado que realizó el registro.

### 7.9. Comportamiento de API e idempotencia

La ruta de registro y los esquemas JSON finales son propuestas que deben alinearse con la implementación de US-14 y el diseño técnico. La petición no debe aceptar `member_id`, `registered_by_id`, `access_method`, `access_date` ni `result` como valores controlados libremente por el cliente; el servidor resuelve esos datos. `member_id` se obtiene de la identificación y es obligatorio en todo registro persistido.

Los reintentos técnicos de una misma petición no deben crear registros duplicados. Se aplicará la política general de idempotencia del apartado 1.2 cuando corresponda, sin confundir un reintento de la misma solicitud con un nuevo intento de acceso realizado en otro momento.

### 7.10. Pruebas de aceptación del contrato

- Identificar un socio por DNI/NIE normalizado siguiendo `PERSON → MEMBER`.
- Rechazar DNI/NIE inexistente o persona sin perfil `MEMBER`, sin crear ningún registro de `ACCESS_CONTROL`.
- Comprobar que todo registro persistido tiene `member_id` no nulo y una FK válida a `MEMBER`.
- Rechazar un perfil `MEMBER`, una persona o una sede inactivos.
- Permitir el acceso solo cuando exista una contratación activa y vigente.
- Denegar contrataciones pendientes, vencidas o canceladas.
- Rechazar peticiones sin autenticación o con una cuenta sin perfil/permisos `EMPLOYEE`.
- Comprobar que `registered_by_id` corresponde al empleado autenticado que realizó la consulta o el registro.
- Comprobar que `member_id` y `venue_id` se relacionan con registros existentes.
- Verificar que los intentos de socios identificados se conservan con el resultado `allowed` o `denied`, y que no se crean registros cuando el DNI/NIE no permite localizar un perfil `MEMBER`.
- Consultar el historial por socio, fechas y sede, con paginación y exportación CSV conforme al alcance validado.
- Repetir una misma solicitud con la misma clave de idempotencia y comprobar que no se genera un segundo registro.

## 8. Coherencia transversal de los contratos

| Contrato | Entidades principales | Referencia estructural |
|---|---|---|
| CT-01 | `VENUE`, `PERSON`, `MEMBER`, `DJANGO_USER` | [Diagrama ER](Diagrama‐ER), secciones de autenticación, persona, socio y sede. |
| CT-02 | `INSTALMENT_PLAN` | [Diagrama ER](Diagrama‐ER), entidad `INSTALMENT_PLAN`. |
| CT-03 | `CONTRACT`, `CONTRACT_STATUS_HISTORY` | [Diagrama ER](Diagrama‐ER), entidades de contratación e historial de estados. |
| CT-04 | `PAYMENT` | [Diagrama ER](Diagrama‐ER), entidad `PAYMENT` y unicidad de `contract_id`. |
| CT-05 | `CONTRACT_STATUS_HISTORY` | [Diagrama ER](Diagrama‐ER), campo `observation` obligatorio para `cancelled`. |
| CT-06 | `ACCESS_CONTROL`, `MEMBER`, `PERSON`, `DJANGO_USER`, `VENUE`, `CONTRACT`, `CONTRACT_STATUS_HISTORY` | [Diagrama ER](Diagrama‐ER), relación directa obligatoria `ACCESS_CONTROL.member_id → MEMBER.id`; `registered_by_id → DJANGO_USER.id`. |

Criterios comunes:

- [Diagrama ER](Diagrama‐ER) es la referencia estructural vigente para nombres, atributos, relaciones y cardinalidades.
- DEC-012 delimita el alcance de la primera entrega; DEC-013 identifica el modelo de referencia.
- Los estados técnicos se escriben con los valores definidos en `CONTRACT_STATUS_HISTORY.status` en el ER: `pending_payment`, `pending_start`, `active`, `expired` y `cancelled`.
- Los nombres explicativos en español pueden utilizarse en la prosa, pero no deben sustituir los identificadores técnicos.
- La baja de un socio, la desactivación de un plan y la cancelación de una contratación son operaciones diferentes.
- La API debe ser idempotente en las operaciones donde corresponda y proteger las operaciones de escritura ante reintentos y concurrencia.
- No se incorporarán requisitos multi-tenant. El escenario vigente es una empresa con una sede operativa inicial y posibilidad futura de ampliación multisede.
- Los contratos no deben incorporar como atributos campos que no existan en el ER sin una decisión que actualice primero el modelo.

## 9. Aspectos que requieren seguimiento o definición técnica

Los siguientes puntos se mantienen abiertos; no deben confundirse con reglas funcionales que ya están acordadas:

1. **Mecanismo técnico de idempotencia:** la API debe evitar efectos duplicados ante reintentos. Sigue pendiente elegir e implementar el mecanismo para identificar solicitudes repetidas, conservar el resultado original y responder con conflicto cuando se reutilice una clave con contenido diferente. Esta definición corresponde a Diseño técnico y no requiere añadir ahora un atributo al ER.
2. **Cuentas y permisos de Django:** la relación funcional está definida: cada `PERSON` tiene una cuenta única de Django; una persona puede tener perfil `MEMBER`, `EMPLOYEE` o ambos; las cuentas administrativas o técnicas pueden existir sin `PERSON`. El perfil `EMPLOYEE` se contempla para el personal que opera el sistema, con recepción como primer caso. Queda pendiente concretar técnicamente el alta de cuentas, la vinculación transaccional con `PERSON` y los grupos/permisos de Django. No es una decisión pendiente sobre la existencia del perfil ni bloquea la creación de los modelos de dominio.
3. **Control de acceso / CT-06:** se incorpora una propuesta de contrato para US-12, US-14 y US-16. `member_id` se define como obligatorio; los intentos sin perfil `MEMBER` identificado no se persisten en `ACCESS_CONTROL`. La persistencia de denegaciones de socios identificados se define mediante `result=denied`. La validación del equipo podrá motivar ajustes posteriores.
4. **Esquemas finales de petición y respuesta:** la matriz de la sección 9 contiene una propuesta inicial de rutas, métodos y datos principales por historia. La revisión de los esquemas JSON completos, permisos concretos y ejemplos de respuesta deberá realizarse junto con Diseño técnico y CT-06, sin convertir las rutas propuestas en acuerdos aprobados por anticipado.
5. **Contexto de negocio:** su actualización se mantiene pendiente y fuera de esta ronda. No se modifica en este PR; deberá revisarse en su documento responsable cuando se retome la actualización funcional.
6. **Informes CSV de negocio:** la Issue #38 de `gymnasio_crud` incluye exportación de contrataciones activas, cancelaciones, historial de accesos/asistencia y pagos, además de importación CSV. CT-05, sección 6.7, describe la información mínima del informe de cancelaciones; esto no demuestra que los cuatro informes estén implementados ni probados. Su validación corresponde a la Issue #38 y al QA integrado.

La regla de no solapamiento de contrataciones, la relación `PERSON`–`DJANGO_USER`, la existencia del perfil `EMPLOYEE` para recepción y el abandono sin persistencia de borradores se documentan como criterios funcionales acordados en CT-01 y CT-03; no permanecen como decisiones pendientes.

## 10. Propuesta inicial de interfaz de API

Esta sección propone rutas y métodos para que las historias puedan desarrollarse con una interfaz coherente. **Las rutas y los ejemplos son una propuesta de trabajo para revisión; no constituyen una aprobación de endpoints ni sustituyen la definición técnica final.** Se omite el prefijo común de la API (por ejemplo, `/api/v1`) porque debe mantenerse conforme a la configuración del proyecto.

### 10.1. Criterios generales

- Las rutas utilizan nombres de recursos en plural y los identificadores internos del ER.
- Las consultas se realizan con `GET`; las altas con `POST`; las modificaciones parciales con `PATCH`.
- No se propone borrado físico de entidades que deban conservar historial.
- Las operaciones protegidas requieren autenticación. La matriz exacta de grupos y permisos se concretará en Diseño técnico.
- `PERSON.user_id` y `ACCESS_CONTROL.registered_by_id` son relaciones controladas por el servidor: no se aceptarán como identificadores de usuario elegidos libremente por el cliente. `ACCESS_CONTROL.member_id` también se resuelve en el servidor a partir del DNI/NIE y no se recibe del cliente.
- El alta de una persona y su cuenta de Django debe seguir el flujo controlado que se defina técnicamente. La petición pública no debe poder vincular una persona a una cuenta arbitraria.
- La formalización de una contratación y el registro de su pago se coordinan en una única operación transaccional. No se propone un endpoint público independiente para crear el pago de una contratación ya formalizada.
- Los listados deberán admitir filtros y paginación conforme al alcance del proyecto.

### 10.2. Matriz inicial de endpoints por historia

| Historia | Operación | Método y ruta propuestos | Datos principales / comportamiento |
|---|---|---|---|
| US-01 | Listar sedes | `GET /venues` | Filtros y paginación; devuelve identificador, nombre, dirección, ciudad y estado. |
| US-01 | Crear sede | `POST /venues` | Recibe `company_id`, `name`, `address`, `city`, `province`, `zip_code`, `email`, `phone` y `status`. |
| US-01 | Consultar sede | `GET /venues/{venue_id}` | Devuelve la sede identificada. |
| US-01 | Modificar sede | `PATCH /venues/{venue_id}` | Recibe únicamente los campos modificables. |
| US-02 | Listar planes | `GET /instalment-plans` | Permite filtrar por `status`; incluye paginación. |
| US-02 | Crear plan | `POST /instalment-plans` | Recibe `name`, `duration`, `price` y `status`. |
| US-02 | Consultar plan | `GET /instalment-plans/{plan_id}` | Devuelve los datos del plan y su disponibilidad. |
| US-02 | Modificar plan | `PATCH /instalment-plans/{plan_id}` | Respeta CT-02: no modifica condiciones comerciales cuando ya existen contrataciones asociadas; permite cambiar `status`. |
| US-03 | Registrar socio | `POST /members` | Recibe los datos personales de `PERSON` (`dni_nie`, `first_name`, `last_name`, `date_of_birth`, `email`, `address`, `phone`) y `venue_id`. La cuenta de Django se crea/vincula mediante el flujo controlado pendiente de Diseño técnico. |
| US-04 | Buscar socio | `GET /members?dni_nie={dni_nie}` | Busca por DNI/NIE y devuelve la ficha y las relaciones permitidas. |
| US-04 | Consultar ficha | `GET /members/{member_id}` | Devuelve datos de `PERSON`, perfil `MEMBER`, sede y resumen de contrataciones. |
| US-05 | Modificar socio | `PATCH /members/{member_id}` | Recibe campos personales modificables y, si procede, `venue_id`; conserva `member_id` y las relaciones históricas. |
| US-06 | Listar y filtrar socios | `GET /members` | Filtros propuestos: `dni_nie`, `name`, `last_name`, `venue_id` y estado de perfil/contratación; incluye paginación. |
| US-07 | Formalizar contratación | `POST /contracts` | Recibe `member_id`, `instalment_plan_id`, `venue_id`, `start_date` y el importe del pago en `payment.amount`. El servidor calcula `end_date`, valida el no solapamiento y coordina el pago. `payment_date` se registra al confirmar la operación. |
| US-07 | Consultar contratación | `GET /contracts/{contract_id}` | Devuelve datos de contratación y el estado actual derivado de `CONTRACT_STATUS_HISTORY`. |
| US-08 | Registrar pago de formalización | Operación interna coordinada por `POST /contracts` | Valida el importe total del plan, registra un único `PAYMENT` y devuelve el resultado a US-07. No se expone un segundo alta independiente que pueda dejar pago y contratación inconsistentes. |
| US-09 | Consultar contrataciones del socio | `GET /members/{member_id}/contracts` | Devuelve plan, fechas de vigencia y estado actual de cada contratación. |
| US-10 | Consultar pagos del socio | `GET /members/{member_id}/payments` | Devuelve `payment_id`, `contract_id`, `amount` y `payment_date`. |
| US-12 | Comprobar elegibilidad de acceso | `GET /members/{member_id}/access-eligibility` | Comprueba el estado del perfil y de la sede, además de la contratación activa y vigente, conforme a CT-06. |
| US-14 | Registrar acceso manual | `POST /entries/` (ruta utilizada en la PR #44; propuesta pendiente de revisión) | Recibe `dni_nie` y `venue_id`. El servidor resuelve `PERSON → MEMBER`, obtiene `registered_by_id` de la cuenta autenticada del empleado y fija método, fecha y resultado. Todo registro persistido lleva `member_id` obligatorio; los intentos sin socio identificado no se registran. |
| US-16 | Consultar historial de accesos | `GET /members/{member_id}/entries/` (propuesta) | Consulta registros asociados directamente a `member_id`, con filtros de fecha y sede y paginación. |
| US-21 | Cancelar contratación | `POST /contracts/{contract_id}/cancellations` | Recibe `observation`; solo permite estados `pending_start` o `active`, conforme a CT-05. |
| US-22 | Dar de baja a socio | `PATCH /members/{member_id}` | Actualiza el estado del perfil `MEMBER` sin borrar `PERSON` ni el historial. El efecto sobre contrataciones vigentes debe respetar la regla funcional que valide el equipo. |

Las historias de tarjetas/pulseras, entrenadores, clases, reservas y ampliación multisede no se incorporan a esta matriz como endpoints de primera entrega; se mantienen según el alcance y las prioridades documentadas.

### 10.3. Esquemas de petición y respuesta: ejemplos de trabajo

Los siguientes ejemplos muestran los campos principales de las operaciones. Son orientativos y deben revisarse con los modelos y la implementación antes de considerarse contratos JSON definitivos.

**Alta de socio — `POST /members`**

```json
{
  "person": {
    "dni_nie": "12345678X",
    "first_name": "Nombre",
    "last_name": "Apellidos",
    "date_of_birth": "1990-01-15",
    "email": "persona@example.com",
    "address": "Calle de ejemplo",
    "phone": "600000000"
  },
  "venue_id": 1
}
```

La respuesta propuesta devolverá `member_id`, los datos de la persona y la sede asignada. No recibirá `user_id` del cliente; la vinculación con la cuenta Django se resolverá mediante el flujo de alta autenticada.

**Formalización — `POST /contracts`**

```json
{
  "member_id": 10,
  "instalment_plan_id": 2,
  "venue_id": 1,
  "start_date": "2026-12-15T00:00:00",
  "payment": {
    "amount": 60.00
  }
}
```

El servidor obtiene el precio del plan, valida que `payment.amount` coincida con el importe total y registra `PAYMENT.payment_date` al confirmar la operación. El pago único se guarda dentro de la misma transacción que la contratación y el historial de estados. La respuesta propuesta devolverá los datos de `CONTRACT`, el pago generado y el estado actual derivado del historial. Si no se confirma el pago, la operación no deja registros persistentes.

**Registro de acceso manual — `POST /entries/` (ruta usada en la PR #44; propuesta sujeta a revisión)**

```json
{
  "dni_nie": "12345678X",
  "venue_id": 1
}
```

El servidor identifica al socio siguiendo `DNI/NIE → PERSON → MEMBER`, obtiene la cuenta del empleado desde la autenticación y comprueba la elegibilidad. El cliente no envía `member_id` ni `registered_by_id`; el método, la fecha y el resultado los determina el servidor. Todo registro persistido tiene `member_id` obligatorio; los intentos de DNI/NIE sin socio identificado no se registran. Las denegaciones de socios identificados se conservan con `result=denied`.

### 10.4. Códigos HTTP propuestos

| Código | Uso propuesto |
|---|---|
| `200 OK` | Consulta o modificación completada con respuesta. |
| `201 Created` | Recurso creado correctamente. |
| `204 No Content` | Operación completada sin cuerpo de respuesta, cuando corresponda. |
| `400 Bad Request` | Datos de entrada inválidos o incompletos. |
| `401 Unauthorized` | No existe autenticación válida. |
| `403 Forbidden` | La cuenta autenticada no tiene permiso para realizar la operación. |
| `404 Not Found` | No existe el recurso solicitado. |
| `409 Conflict` | Duplicidad, contratación solapada, conflicto con el estado actual o reutilización incompatible de una clave de idempotencia. |

Los códigos y sus esquemas de error se deben confirmar con la configuración de Django Ninja y las convenciones del proyecto. La idempotencia funcional está definida en el apartado 1.2; el mecanismo técnico sigue pendiente de Diseño técnico.

## 11. Documentos relacionados

- [Diagrama ER](Diagrama‐ER)
- [Contexto de negocio y reglas funcionales](Contexto-de-negocio-y-reglas-funcionales)
- [Propuesta funcional](Propuesta-funcional)
- [Registro de decisiones del proyecto](Registro-de-decisiones-del-proyecto)
- [Historias de usuario](Historias-de-usuario)

---

## 12. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 09/12/2026 | Creación de la página **Contratos de datos y API**. Incorporación de las primeras propuestas de contratos CT-01 a CT-05. |
| 1.1 | 14/12/2026 | Revisión y alineación de CT-01 a CT-05 con la propuesta ER v0.5: separación entre persona, perfil y autenticación; plan sin frecuencia de cobro; contratación con historial de estados; pago único; cancelación mediante historial; criterios transversales de idempotencia; formalización coordinada por US-07 y registro del pago por US-08; no solapamiento de contrataciones de una misma persona; abandono sin persistencia de borradores; perfil EMPLOYEE para recepción; matriz inicial de endpoints, ejemplos de petición y códigos HTTP. Se mantiene la versión 1.1 durante la revisión; el incremento de versión se realizará cuando el cambio esté listo para integrarse. |
| 1.2 | 14/12/2026 | Incorporación de CT-06 para el control de acceso manual; identificación del socio mediante `DNI/NIE → PERSON → MEMBER`; relación obligatoria `ACCESS_CONTROL.member_id → MEMBER.id`; asignación de `registered_by_id` desde la cuenta autenticada del empleado; comprobación de elegibilidad y persistencia de intentos identificados con resultado `allowed` o `denied`. Alineación estructural con [Diagrama ER](Diagrama‐ER). |

