# Propuesta funcional

> **Versión 1.2 · 2026-11-27**
>
> **Estado:** propuesta pendiente de revisión y aprobación del equipo.

**Cambios 1.1:** revisión del alcance funcional, actualización de las fases de desarrollo, alineación con las historias de usuario y las decisiones definidas por el equipo. Se identifican las discrepancias y los aspectos que todavía requieren validación.
>
> Este documento describe el objetivo, el alcance funcional y la evolución prevista del sistema. Las funcionalidades, prioridades y reglas de negocio aquí recogidas deberán validarse antes de considerarse requisitos definitivos.

## 1. Objetivo

Desarrollar un sistema de gestión para un gimnasio mediante una API REST y una base de datos relacional.

El sistema permitirá gestionar la información básica del gimnasio, sus socios, los planes de cuotas, las contrataciones y los pagos. Progresivamente, podrá incorporar funcionalidades de control de acceso, asistencia, entrenadores, clases y reservas.

El objetivo es construir una solución que cubra las necesidades principales de gestión del gimnasio y que permita ampliar sus funcionalidades conforme avance el proyecto.

## 2. Alcance inicial

La primera versión se desarrollará para un único gimnasio con una sola sede operativa.

El modelo de datos incluirá una entidad `Sede` y su correspondiente tabla, aunque inicialmente solo se registrará y gestionará una sede. La estructura permitirá contemplar una futura ampliación a varias sedes, sin que la gestión [multi-tenant](https://es.wikipedia.org/wiki/Tenencia_m%C3%BAltiple) forme parte del alcance inicial.

El alcance funcional contempla:

- Gestión de los datos básicos del gimnasio y configuración de la sede.
- Creación y gestión de planes de cuotas.
- Registro, consulta y modificación de socios.
- Gestión de contrataciones y pagos.
- Consulta del estado de las cuotas y del historial de pagos.
- Registro manual de entradas desde recepción.
- Gestión de entrenadores y clases, con sus horarios, aforo y sede correspondiente.

Las reservas anticipadas de clases, la integración con lectores físicos de tarjetas o pulseras y la gestión de varias sedes se consideran posibles ampliaciones posteriores.

## 3. Funcionalidades por fases

Las funcionalidades se organizan en fases para facilitar su planificación y desarrollo progresivo. Esta organización es orientativa y no representa por sí misma una planificación definitiva ni una aprobación del alcance de cada entrega.

1. **Configuración y gestión básica**
   - Configuración de los datos del gimnasio y su sede.
   - Creación y gestión de planes de cuotas.
   - Registro, consulta, modificación y listado de socios.

2. **Contrataciones y pagos**
   - Asignación de planes de cuotas a los socios.
   - Registro de las contrataciones y sus periodos de vigencia.
   - Registro de pagos.
   - Consulta del estado de las cuotas y del historial de pagos.
   - Cancelación de contrataciones y baja de socios, conservando sus registros históricos.

3. **Control de acceso y asistencia**
   - Búsqueda manual de socios desde recepción mediante NIF/NIE.
   - Comprobación de las condiciones de acceso según el estado y la vigencia de sus cuotas.
   - Registro de entradas y consulta del historial de accesos.

   La integración con dispositivos físicos de lectura de tarjetas o pulseras podrá valorarse como una mejora posterior, en función del alcance y del tiempo disponible.

4. **Entrenadores y clases**
   - Registro y gestión de entrenadores.
   - Creación y organización de clases y actividades.
   - Asignación de entrenadores y horarios.
   - Definición del aforo y asociación de las clases con su sede.

5. **Posibles ampliaciones futuras**
   - Gestión de diferentes sedes del gimnasio.
   - Posibilidad de acceso de los socios a distintas sedes.
   - Gestión de reservas anticipadas de clases.
   - Reservas de máquinas y equipamiento.

El detalle, las prioridades y los criterios de cada funcionalidad se encuentran en [Historias de usuario](historias_usuario.md).
## 4. Qué se propone construir primero

Se propone comenzar por la configuración básica del gimnasio, los planes de cuotas y la gestión de socios.

Como referencia inicial de trabajo se consideran las historias US-01 a US-05, todas clasificadas actualmente como Must en el documento de historias de usuario.

La US-01 requiere una aclaración previa: su descripción contempla gestionar una o varias sedes, mientras que el alcance inicial definido para el proyecto contempla una única sede. El equipo deberá resolver esta diferencia antes de cerrar el alcance funcional de esa historia.

La US-05 también deberá contemplarse en la planificación inicial, ya que está clasificada como Must y permite mantener actualizada la información de los socios.

La selección definitiva de funcionalidades para la primera entrega dependerá de la revisión de las historias, sus dependencias y el tiempo disponible.

## 5. Fuera del alcance inicial

La primera versión no contempla desarrollar todas las posibles funcionalidades del gimnasio.

Quedan fuera del alcance inicial:

- Gestión [multi-tenant](https://es.wikipedia.org/wiki/Tenencia_m%C3%BAltiple) (multi sedes).
- Reservas anticipadas de clases.
- Reservas de máquinas o equipamiento.
- Gestión de turnos para utilizar máquinas o equipos.
- Integración con lectores físicos de tarjetas o pulseras para automatizar el acceso.

Estas funcionalidades podrán valorarse como ampliaciones posteriores, en función del tiempo disponible y de las necesidades del proyecto.

## 6. Aspectos pendientes de validación

Antes de cerrar la propuesta funcional, el equipo deberá revisar y acordar:

- El alcance funcional definitivo de la primera entrega.
- La coherencia entre el alcance de una única sede y la descripción de US-01.
- Las historias de usuario que formarán parte de la primera entrega y sus prioridades.
- Las reglas de negocio relativas a contrataciones, pagos, vigencia y cancelaciones.
- Las condiciones de baja de socios y sus efectos sobre las contrataciones y reservas.
- El alcance del control de acceso y del registro manual de entradas.
- Las funcionalidades que pueden desarrollarse dentro del tiempo disponible.

Las decisiones técnicas y organizativas se documentan en el [Registro de decisiones del proyecto](Registro-de-decisiones-del-proyecto), que constituye la referencia central para consultar los acuerdos y las decisiones pendientes.

---
## 7. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026-11-24 | Primera versión de la propuesta funcional incorporada a la documentación del repositorio. |
| 1.1 | 2026-11-27 | Revisión del objetivo y alcance, reorganización de funcionalidades por fases, actualización de la primera tanda de trabajo y revisión de decisiones pendientes. Se identifican aspectos que requieren validación del equipo. |
| 1.2 | 2026-11-27 | Se ajustan el alcance inicial y la organización de funcionalidades por fases. Se aclaran la gestión de una única sede operativa, el acceso manual desde recepción y la inclusión de entrenadores y clases. Se delimitan las reservas y la integración con lectores físicos como posibles ampliaciones futuras. Se incorpora la propuesta de modalidades de cuotas mensual, trimestral y anual, pendiente de validación. |

---
**Documentos relacionados**

- [Historias de usuario](historias_usuario.md)
- [Dependencias entre historias](dependencias.md)
- [Modelo de datos](modelo_datos.md)
- [Guía de desarrollo](guia_desarrollo.md)