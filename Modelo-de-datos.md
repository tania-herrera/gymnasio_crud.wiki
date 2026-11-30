# Modelo de datos

> **Estado:** propuesta de modelo de datos pendiente de diseño y aprobación del equipo.
>
> **Versión 1.0 · 2026-11-30**

## 1. Para qué sirve

El modelo de datos describe qué información necesita guardar el gimnasio y cómo se relaciona. El **diagrama entidad-relación (ER)** representará esa organización antes de crear las tablas en el gestor de base de datos que finalmente acuerde el equipo.

## 2. Entidades que probablemente necesitaremos

Como punto de partida para debatir:

- **Sede:** identificación de la ubicación del gimnasio mediante nombre, dirección, ciudad y datos de contacto. Se incluirá desde la primera versión, aunque inicialmente solo se registrará y gestionará una sede operativa.
- **Socio:** datos personales y de contacto de las personas registradas en el gimnasio.
- **Plan de cuotas:** modalidad ofrecida por el gimnasio, con nombre, duración y precio. Como propuesta inicial, se contemplan modalidades mensual, trimestral y anual, pendientes de validación.
- **Contratación:** asignación concreta de un plan de cuotas a un socio, con fechas, estado y sede donde se formaliza.
- **Pago:** pago asociado a una contratación.
- **Entrada:** registro de acceso de un socio, con fecha, hora y sede donde se produce. Se propone que el registro inicial sea manual desde recepción, pendiente de votación del equipo.
- **Entrenador:** datos personales y profesionales del personal del gimnasio, asociado inicialmente a una única sede.
- **Clase:** actividad organizada por el gimnasio, con horario, duración, aforo, entrenador asignado y sede donde se imparte.

Estas entidades se derivan de las funcionalidades propuestas. Sus atributos definitivos, claves, relaciones y cardinalidades deberán acordarse en equipo.

La gestión de tarjetas o pulseras, las reservas anticipadas de clases y la gestión de varias sedes se consideran posibles ampliaciones posteriores. No se plantea incorporar sus tablas en el modelo inicial sin haber definido y validado previamente sus reglas funcionales.

## 3. Diferencias importantes

## 3. Diferencias importantes

- **Sede:** ubicación operativa del gimnasio. En la primera versión se gestionará una única sede.
- **Socio:** persona que utiliza los servicios del gimnasio.
- **Plan de cuotas:** modalidad que ofrece el gimnasio, con una duración y un precio determinados.
- **Contratación:** asignación concreta de un plan de cuotas a un socio, con sus propias fechas y estado.
- **Pago:** movimiento económico asociado a una contratación.
- **Entrada:** registro de acceso de un socio al gimnasio, asociado a la sede donde se produce.
- **Entrenador:** persona responsable de impartir una o varias clases.
- **Clase:** actividad del gimnasio asociada a un entrenador y a la sede donde se imparte.

Un plan no es lo mismo que una contratación. Varios socios pueden contratar el mismo plan, pero cada contratación corresponde a un socio concreto.

Un pago tampoco es lo mismo que una contratación: cada pago queda asociado a la contratación a la que corresponde.
Un plan no es lo mismo que una membresía. Varios socios pueden contratar el mismo plan, pero cada contratación pertenece a un socio.

## 4. Evolución posterior

El modelo de datos deberá permitir estudiar futuras ampliaciones del sistema, entre ellas:

- Gestión de varias sedes.
- Acceso de los socios a distintas sedes.
- Incorporación de tarjetas o pulseras identificativas para el control de acceso.
- Integración con lectores físicos de tarjetas o pulseras.
- Reservas anticipadas de clases.
- Reservas de máquinas y equipamiento.
- Otras funcionalidades de gestión y control del gimnasio.

Estas ampliaciones no forman parte automáticamente del modelo inicial ni implican que deban crearse todas sus tablas por adelantado.

El diseño deberá permitir valorar su incorporación posteriormente sin generar duplicidades ni comprometer la integridad de los datos existentes.

## 5. Próximo paso

1. Revisar y validar las entidades propuestas.
2. Identificar los atributos que necesita guardar cada entidad.
3. Definir los identificadores internos de las entidades.
4. Establecer las relaciones y cardinalidades entre ellas.
5. Elaborar el diagrama entidad-relación (ER).
6. Revisar y validar el modelo antes de crear las tablas en el gestor de base de datos acordado por el equipo.

## 6. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-11-30 | Revisión de la propuesta inicial de entidades y conceptos del modelo de datos. Se incorporan las entidades `Sede`, `Entrada`, `Entrenador` y `Clase`, y se homologan los términos con las historias de usuario y las decisiones del proyecto. Se mantienen pendientes la definición de atributos, claves, relaciones y cardinalidades. |
