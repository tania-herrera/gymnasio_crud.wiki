
# Contexto de negocio y reglas funcionales

> **Versión:** 1.2 · 2026-11-30  
> **Estado:** Propuesta pendiente de revisión y aprobación del equipo.

## 1. Contexto del negocio

El proyecto consiste en desarrollar un sistema de gestión para un gimnasio mediante una API REST y una base de datos relacional.

El sistema permitirá administrar la información del gimnasio, sus sedes, socios, planes de cuotas, contrataciones, pagos, entrenadores, clases y el control de acceso mediante registro manual desde recepción. La integración con dispositivos físicos y otras funcionalidades podrán valorarse como ampliaciones posteriores.

La primera versión se desarrollará considerando una única sede operativa. No obstante, el modelo de datos incluirá una entidad `Sede` para identificar la ubicación del gimnasio y establecer las relaciones correspondientes.

La posibilidad de incorporar más sedes se contempla como una ampliación futura, condicionada al alcance y al tiempo disponible.

## 2. Gimnasio y sedes

### 2.1. Organización inicial

- El sistema incluirá una entidad `Sede` y su correspondiente tabla en la base de datos.
- Inicialmente se registrará y gestionará una única sede operativa.
- Los socios, entrenadores, contrataciones, clases y registros de entrada podrán relacionarse con una sede mediante su identificador interno (`sede_id`).
- La estructura deberá permitir contemplar la incorporación de otras sedes en el futuro, sin que ello implique desarrollar la gestión multisede en la primera versión.

### 2.2. Relación de los socios con las sedes

- Cada socio tendrá una única sede de referencia en la primera versión.
- La sede de referencia identificará la sede a la que está asociado el socio.
- En una futura ampliación, se podrá permitir que un socio acceda a otras sedes sin necesidad de modificar su sede de referencia.

### 2.3. Relación de los entrenadores con las sedes

- Cada entrenador estará asociado a una única sede en la primera versión.
- Las clases estarán vinculadas a la sede en la que se imparten.
- La relación entre entrenadores y sedes se mantendrá mediante `sede_id`.

### 2.4. Otras relaciones con las sedes

- Las contrataciones registrarán la sede donde se formalizan.
- Los registros de entrada identificarán la sede donde se produce cada acceso.
- Los planes de cuotas serán comunes a todas las sedes y no tendrán una relación directa con `sede_id`.

## 3. Gestión de socios

El sistema permitirá registrar, consultar, modificar y gestionar la información de los socios.

Cada socio tendrá un identificador interno (`socio_id`) que permitirá relacionarlo con sus contrataciones, pagos y demás registros.

Reglas funcionales:

- El NIF/NIE será único y podrá utilizarse para localizar al socio.
- Cada socio tendrá una sede de referencia.
- La modificación de sus datos no cambiará su identificador interno.
- Se conservarán las relaciones con sus contrataciones, pagos, tarjetas, entradas y otros registros.
- La baja de un socio no supondrá eliminar su información ni su historial.

Los campos personales y de contacto se definirán conforme a las historias de usuario y al modelo de datos.

## 4. Planes de cuotas y contrataciones

### 4.1. Planes de cuotas

El gimnasio ofrecerá diferentes modalidades de cuotas.

Como propuesta inicial, se contemplan las siguientes duraciones:

- Mensual.
- Trimestral.
- Anual.

Cada plan tendrá un identificador interno (`plan_cuota_id`), un nombre, una duración y un precio.

Los planes serán comunes a todas las sedes.

La definición definitiva de las modalidades y sus precios queda pendiente de validación.

### 4.2. Contrataciones

Una contratación representa la asignación de un plan de cuotas a un socio.

Cada contratación tendrá su propio identificador (`contratacion_id`) y estará relacionada con:

- Un socio existente.
- Un plan de cuotas existente.
- La sede donde se formaliza la contratación.

Se registrarán la fecha de contratación, el inicio y el fin del periodo de vigencia y el estado de la contratación.

La contratación tendrá inicialmente el estado pendiente de pago.

La contratación y el plan son conceptos diferentes: un mismo plan podrá ser contratado por distintos socios, mientras que cada contratación corresponderá a un socio concreto.

## 5. Pagos y estado de las cuotas

Los pagos estarán asociados a una contratación existente mediante `contratacion_id`.

De cada pago se registrará, como mínimo:

- Identificador del pago (`pago_id`).
- Contratación a la que corresponde.
- Importe abonado.
- Fecha del pago.

Reglas funcionales:

- Una contratación pendiente de pago no se considerará activa.
- El pago deberá estar confirmado para que la contratación pueda activarse, siempre que también se cumplan las condiciones de vigencia.
- El sistema permitirá consultar el estado de las cuotas del socio.
- Se contemplan los estados pendiente de pago, activa, vencida y cancelada.
- Se conservará el historial de pagos y contrataciones.
- La cancelación afectará a una contratación concreta y no eliminará sus registros históricos.

Queda pendiente definir las reglas exactas de transición entre estados, así como el tratamiento de pagos parciales, varios pagos para una misma contratación y devoluciones.

## 6. Control de acceso y asistencia

Como propuesta para la primera versión, se plantea que el registro de acceso se realice exclusivamente de forma manual desde recepción.

El procedimiento propuesto consistirá en:

1. Buscar al socio en el sistema mediante su NIF/NIE.
2. Comprobar que tiene una contratación activa y vigente.
3. Registrar su entrada si cumple las condiciones de acceso.

Cada registro de entrada conservará:

- Identificador de la entrada (`entrada_id`).
- Socio asociado (`socio_id`).
- Fecha y hora.
- Sede donde se produce el acceso (`sede_id`).

El sistema conservará el historial de entradas para permitir consultar la asistencia de los socios.

> **Nota:** La incorporación de tarjetas o pulseras identificativas y de lectores físicos se considera una posible ampliación posterior. La propuesta de utilizar exclusivamente el registro manual en la primera versión queda pendiente de validación y votación por parte del equipo.


## 7. Entrenadores y clases

La propuesta para la primera versión contempla la gestión de entrenadores y clases, cuya inclusión en el alcance inicial queda pendiente de validación por parte del equipo.

### 7.1. Entrenadores

El sistema permitirá registrar entrenadores con sus datos personales y profesionales.

Cada entrenador tendrá un identificador interno (`entrenador_id`) y estará asociado a una única sede mediante `sede_id`.

### 7.2. Clases

El sistema permitirá crear y gestionar clases o actividades del gimnasio.

Cada clase tendrá, como mínimo:

- Identificador de la clase (`clase_id`).
- Nombre de la actividad.
- Fecha y hora.
- Duración.
- Aforo máximo.
- Entrenador asignado (`entrenador_id`).
- Sede donde se imparte (`sede_id`).

Cada clase estará asociada a un entrenador existente y a una sede.

La gestión de clases deberá contemplar el aforo disponible para organizar la asistencia de los socios.

### 7.3. Reservas de clases

Las reservas anticipadas no se incluirán en el alcance inicial.

La primera versión se centrará en la gestión de las clases, sus horarios, entrenadores y aforo, sin implementar un sistema de reservas.

La incorporación de reservas podrá estudiarse como una ampliación posterior. Para facilitarla, el diseño deberá mantener correctamente identificadas las entidades `Socio` y `Clase` y sus relaciones.

## 8. Máquinas y equipamiento

El uso de máquinas y equipamiento se realizará según su disponibilidad.

En el alcance inicial no se contempla:

- Reservar máquinas o equipamiento.
- Gestionar turnos de uso.
- Asignar horarios individuales para utilizar los equipos.

Estas funcionalidades podrán valorarse en futuras ampliaciones.

## 9. Posibles ampliaciones futuras

Se contemplan como posibles evoluciones del sistema:

- Gestión de varias sedes.
- Acceso de los socios a distintas sedes.
- Reservas anticipadas de clases.
- Reservas de máquinas y equipamiento.
- Avisos previos al cobro de cuotas.
- Integración con lectores físicos de tarjetas o pulseras.
- Otras funcionalidades de gestión y control del gimnasio.

Estas ampliaciones no forman parte automáticamente del alcance inicial.

## 10. Aspectos pendientes de validación

Los siguientes aspectos requieren revisión y acuerdo del equipo:

1. Confirmar las modalidades de cuotas mensual, trimestral y anual.
2. Definir las condiciones exactas de vigencia de las contrataciones.
3. Establecer las transiciones entre los estados de las cuotas.
4. Definir si se permitirán pagos parciales, varios pagos o devoluciones.
5. Determinar qué ocurre con las contrataciones activas cuando se da de baja a un socio.
6. Confirmar los campos obligatorios y opcionales de socios y entrenadores.
7. Validar los atributos y relaciones definitivos de la entidad `Sede`.
8. Confirmar los campos y reglas de las clases y el control de aforo.
9. Someter a votación la propuesta de utilizar exclusivamente el registro manual desde recepción en la primera versión, dejando las tarjetas, pulseras y lectores físicos para una posible ampliación posterior.
10. Validar la inclusión de la gestión de entrenadores y clases en el alcance inicial y confirmar las prioridades propuestas para sus historias de usuario.
11. Revisar la planificación de las funcionalidades según el tiempo disponible.

---
## 11. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-11-25 | Primera elaboración del contexto de negocio y las reglas funcionales. |
| 1.1 | 2026-11-27 | Se incorporan las modalidades de cuota mensual, trimestral y anual como propuesta; se aclara la inclusión de la entidad `Sede` con una única sede operativa inicial; se concretan las relaciones de socios, entrenadores, clases, contrataciones y entradas con la sede; se contempla la gestión de clases en la primera versión y se dejan las reservas como posible ampliación futura. |
| 1.2 | 2026-11-30 | Se ajusta la descripción del control de acceso para distinguir el registro manual desde recepción de la posible integración futura con tarjetas, pulseras y lectores físicos. Se aclara que la inclusión de entrenadores y clases en la primera versión es una propuesta pendiente de validación. Se actualizan los aspectos pendientes de validación del equipo. |




## 12. Documentación relacionada

- [Propuesta funcional](Propuesta-funcional)
- [Historias de usuario](Historias-de-usuario)
- [Dependencias entre historias](Dependencias-entre-historias)
- [Modelo de datos](Modelo-de-datos)
- [Registro de decisiones del proyecto](Registro-de-decisiones-del-proyecto)
- [Guía de desarrollo](Guia-de-desarrollo)
