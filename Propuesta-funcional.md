# Propuesta funcional

> **Versión 1.1 · 2026-11-27**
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

La primera versión se plantea para **un gimnasio con una única sede**.

El sistema deberá contemplar inicialmente:

- La configuración de los datos básicos del gimnasio y su sede.
- La creación y gestión de planes de cuotas.
- El registro, consulta y modificación de socios.
- La contratación de planes por parte de los socios.
- El registro de pagos y la consulta del estado de las contrataciones.

La gestión de varias sedes queda como una posible ampliación futura. El diseño deberá tener en cuenta esta posibilidad sin asumir que todas las funcionalidades relacionadas con múltiples sedes estarán disponibles en la primera versión.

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
   - Identificación de socios mediante tarjeta o pulsera.
   - Comprobación de las condiciones de acceso según el estado y la vigencia de sus cuotas.
   - Registro de entradas, incluyendo el registro manual desde recepción.
   - Consulta del historial de accesos.
   - Gestión del estado de las tarjetas o pulseras.

   La integración con dispositivos físicos de lectura podrá valorarse en función del alcance y del tiempo disponible.

4. **Entrenadores, clases y reservas**
   - Registro y gestión de entrenadores.
   - Creación y organización de clases y actividades.
   - Asignación de entrenadores y horarios.
   - Gestión de reservas de los socios.

5. **Expansión a varias sedes**
   - Gestión de diferentes sedes del gimnasio.
   - Asociación de socios, entrenadores, clases, contrataciones y entradas con las sedes correspondientes.
   - Posible ampliación del acceso de los socios entre distintas sedes.

El detalle, las prioridades y los criterios de cada funcionalidad se encuentran en [Historias de usuario](historias_usuario.md).

## 4. Qué se propone construir primero

Se propone comenzar por la configuración básica del gimnasio, los planes de cuotas y la gestión de socios.

Como referencia inicial de trabajo se consideran las historias US-01 a US-05, todas clasificadas actualmente como Must en el documento de historias de usuario.

La US-01 requiere una aclaración previa: su descripción contempla gestionar una o varias sedes, mientras que el alcance inicial definido para el proyecto contempla una única sede. El equipo deberá resolver esta diferencia antes de cerrar el alcance funcional de esa historia.

La US-05 también deberá contemplarse en la planificación inicial, ya que está clasificada como Must y permite mantener actualizada la información de los socios.

La selección definitiva de funcionalidades para la primera entrega dependerá de la revisión de las historias, sus dependencias y el tiempo disponible.

## 5. Fuera del alcance inicial

No se propone desarrollar todas las funcionalidades en una sola etapa.

La primera versión se centrará en construir la base de gestión del gimnasio y de sus socios. Las funcionalidades complementarias se incorporarán progresivamente, de acuerdo con las prioridades y el alcance que apruebe el equipo.

En particular:

- La gestión de varias sedes se considera una ampliación futura.
- Las funcionalidades de entrenadores, clases y reservas se abordarán en fases posteriores.
- La integración con lectores físicos de tarjetas o pulseras dependerá de la viabilidad y del tiempo disponible.
- Las funcionalidades de control de acceso y registro de entradas deberán concretarse según las historias de usuario y el alcance finalmente aprobado.

Estas consideraciones no implican descartar las funcionalidades descritas; establecen una propuesta de desarrollo progresivo.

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

---
**Documentos relacionados**

- [Historias de usuario](historias_usuario.md)
- [Dependencias entre historias](dependencias.md)
- [Modelo de datos](modelo_datos.md)
- [Guía de desarrollo](guia_desarrollo.md)