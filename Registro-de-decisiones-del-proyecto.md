# Registro de decisiones del proyecto

> **Estado:** documento de referencia para el seguimiento de requisitos, acuerdos y decisiones pendientes del equipo.
>
> **Versión 1.1 · 2026-11-30**

## 1. Propósito

Este documento centraliza los requisitos oficiales, las decisiones acordadas por el equipo y los asuntos pendientes de validación del proyecto **Gymnasio CRUD**.

Su objetivo es mantener la trazabilidad de los acuerdos y evitar contradicciones entre la documentación, la planificación y la implementación.

Se distinguen tres elementos:

- **Requisitos oficiales:** condiciones establecidas en las instrucciones del proyecto.
- **Decisiones definidas:** acuerdos que el equipo ya ha establecido.
- **Decisiones pendientes:** propuestas o aspectos que todavía requieren confirmación.

> El estado de una decisión no representa necesariamente el estado de su implementación. Una decisión puede estar definida y todavía no haberse implementado.

---

## 2. Requisitos oficiales del proyecto

Los siguientes requisitos proceden de las instrucciones oficiales de Factoría F5.

| Clave | Requisito | Descripción |
|---|---|---|
| REQ-001 | API REST | Desarrollar una API REST para gestionar la información del gimnasio. |
| REQ-002 | Base de datos | Utilizar una base de datos SQL o NoSQL. |
| REQ-003 | Documentación API | Documentar los endpoints y el funcionamiento de la API. |
| REQ-004 | Pruebas | Incorporar pruebas unitarias y de integración. |
| REQ-005 | Control de versiones | Utilizar Git y GitHub para gestionar el código. |
| REQ-006 | Metodología ágil | Aplicar Scrum siguiendo las indicaciones del bootcamp. |

**Fuente:** [Instrucciones oficiales del proyecto](https://github.com/Bootcamp-P8-IA-Madrid/IA-Project-CRUD).

---

## 3. Decisiones definidas

En esta tabla se registran los acuerdos que el equipo ya ha establecido.

| Clave | Decisión | Estado | Comentarios |
|---|---|---|---|
| DEC-001 | Framework de desarrollo | Definido | Se utilizará Django como framework base y Django Ninja para desarrollar la API REST. Esta elección sustituye la consideración inicial de FastAPI y Flask. |
| DEC-002 | Metodología de trabajo | Definido | Se trabajará utilizando Scrum, siguiendo las indicaciones de Factoría F5 y los acuerdos establecidos por el equipo. Se respetarán las responsabilidades y los procedimientos acordados, sin asumir roles o ceremonias que no hayan sido establecidos. |
| DEC-003 | Responsabilidad sobre historias de usuario | Definido | Cada integrante será responsable de sus historias de usuario de principio a fin. La asignación concreta de historias todavía está pendiente. |
| DEC-004 | Estructura de ramas de Git | Definido | Se utilizarán `main` como rama principal y `develop` como rama de integración. Cada historia se desarrollará en su propia rama, siguiendo la convención de nombres establecida por el equipo. |
| DEC-005 | Flujo de Pull Requests | Definido | Los cambios se integrarán mediante Pull Requests hacia `develop`, con revisión de otro integrante. La integración final en `main` seguirá el procedimiento de revisión establecido. |
| DEC-006 | Alcance inicial: una sede | Definido | La primera versión del sistema se desarrollará para un único gimnasio con una sola sede operativa. El modelo de datos incluirá una entidad y tabla `Sede`, aunque inicialmente solo se registrará y gestionará una sede. El diseño podrá contemplar una futura ampliación a varias sedes, pero esta funcionalidad no forma parte automáticamente de la primera entrega. |
| DEC-007 | Centralización de la documentación en GitHub Wiki | Definido | La documentación se centralizará en la Wiki del repositorio. El trabajo contempla trasladar los documentos existentes, actualizar sus contenidos cuando sea necesario, organizar las páginas, mantener enlaces internos y evitar duplicidades. La migración no supone modificar por sí misma los requisitos ni aprobar nuevos acuerdos. |
| DEC-008 | Fechas e hitos del proyecto | Definido | El cierre interno del desarrollo se establece para el 16/12/2026. La entrega oficial y la presentación del proyecto tendrán lugar el 17/12/2026. |

### Detalle de los acuerdos relacionados

**DEC-004 y DEC-005. Flujo de trabajo con GitHub**

El flujo de trabajo acordado contempla:

1. Desarrollar cada historia en su rama correspondiente.
2. Crear un Pull Request hacia `develop`.
3. Solicitar la revisión de otro integrante del equipo.
4. Integrar los cambios después de la revisión correspondiente.
5. Preparar la integración final en `main` mediante el procedimiento establecido.

Las reglas de protección configuradas en GitHub complementan este procedimiento.


**DEC-006. Alcance inicial de una sede**

- La primera versión contempla una única sede operativa.
- El modelo de datos incluirá una entidad y tabla `Sede`, aunque inicialmente solo se registrará y gestionará una sede.
- Cada socio tendrá una sede de referencia.
- Cada entrenador estará asociado a una única sede en la primera versión.
- Las contrataciones conservarán la sede en la que se formalizaron mediante `sede_contratacion_id`.
- Las clases estarán asociadas a la sede donde se imparten.
- Los registros de entrada conservarán la sede donde se produce cada acceso.
- Los planes de cuotas serán comunes a todas las sedes y no estarán asociados directamente a una sede.
- El diseño podrá contemplar una futura ampliación a varias sedes, pero esta funcionalidad no forma parte automáticamente de la primera entrega.


**DEC-007. Migración de documentación a la Wiki**

El trabajo de migración contempla dos actividades que deben quedar diferenciadas:

**Traslado:**
- Mover los documentos existentes a la Wiki.
- Organizar las páginas y sus enlaces.

**Actualización:**
- Revisar los contenidos.
- Incorporar los acuerdos y decisiones confirmados.
- Evitar duplicidades y contradicciones.


La migración debe preservar la trazabilidad y evitar que existan versiones contradictorias de un mismo documento.

Seguimiento: [Issue #13 - Mover la documentación del proyecto a Wiki](https://github.com/tania-herrera/gymnasio_crud/issues/13).

**DEC-008. Fechas del proyecto**

| Fecha | Hito | Descripción |
|---|---|---|
| 16/12/2026 | Cierre interno | Fecha acordada por el equipo para cerrar el desarrollo y disponer del proyecto preparado para la entrega. |
| 17/12/2026 | Entrega y presentación | Fecha oficial confirmada para entregar y presentar el proyecto. |

El 16 de diciembre es un hito interno del equipo. El 17 de diciembre es la fecha oficial de entrega y presentación.

---

## 4. Decisiones pendientes de validación

En esta tabla se registran las decisiones que todavía requieren confirmación.

Las claves se asignan desde su creación y se conservan aunque la decisión cambie de estado.

| Clave | Decisión | Estado | Comentarios |
|---|---|---|---|
| DEC-009 | Sistema gestor de base de datos | Pendiente de validación | Se ha propuesto MySQL porque está instalado y disponible para el equipo. Falta confirmar formalmente su adopción y establecer una configuración común de desarrollo. |
| DEC-010 | Uso de Docker | Pendiente de validación | Se ha probado Docker Desktop para trabajar con MySQL. Falta decidir si Docker formará parte del entorno común y establecer el procedimiento de configuración para todos los integrantes. |
| DEC-011 | Nivel de alcance del proyecto | Pendiente de validación | El nivel objetivo es Medio. Falta validar los criterios concretos de evaluación y los entregables necesarios para alcanzar ese nivel. |
| DEC-012 | Alcance funcional de la primera entrega | Pendiente de validación | Las historias de usuario se han revisado y se ha elaborado una propuesta de alcance para la primera versión. Se propone incluir la configuración y gestión de una sede, socios, planes de cuotas, contrataciones, pagos, control de acceso manual desde recepción y gestión de entrenadores y clases. Queda pendiente validar las prioridades y el alcance definitivo. También debe someterse a votación que el acceso inicial sea exclusivamente manual, dejando las tarjetas, pulseras y lectores físicos para una posible ampliación. Las reservas anticipadas de clases quedan fuera de la propuesta inicial. |
| DEC-013 | Modelo de datos definitivo | Pendiente de validación | El modelo está en revisión. Se deben validar las entidades, atributos, claves primarias y foráneas, relaciones y cardinalidades. La propuesta contempla la entidad `Sede` desde la primera versión, con una única sede operativa; las relaciones de socios, entrenadores, contrataciones, clases y entradas con sus respectivas sedes; y planes de cuotas comunes a todas las sedes. También deberá comprobarse la coherencia del modelo con el alcance funcional y las historias de usuario. |
| DEC-014 | Asignación de historias de usuario | Pendiente de validación | Las historias están documentadas, pero todavía falta distribuirlas entre los cuatro integrantes. La asignación deberá considerar prioridades, dependencias, complejidad y tiempo disponible, respetando la responsabilidad individual de principio a fin. |
| DEC-015 | Estructura técnica definitiva del proyecto | Pendiente de validación | Aunque Django + Django Ninja ya está definido, falta concretar la organización de aplicaciones y módulos, configuración de entornos, variables de entorno, dependencias, instalación y procedimiento de migraciones. |

### Consideraciones para resolver los pendientes

**DEC-009. Sistema gestor de base de datos**

Antes de cerrar esta decisión, conviene confirmar:

- Gestor de base de datos que utilizará el equipo.
- Versión que se utilizará.
- Configuración común de conexión.
- Procedimiento para que todos los integrantes puedan trabajar con la misma estructura.

**DEC-010. Uso de Docker**

La decisión deberá contemplar:

- Si Docker será obligatorio o solamente una alternativa.
- Qué servicios se ejecutarán mediante contenedores.
- Cómo se compartirá la configuración.
- Cómo se iniciará el entorno de desarrollo en cada equipo.

**DEC-011. Nivel de alcance**

Será necesario contrastar el nivel objetivo con:

- Los criterios de evaluación oficiales.
- Las funcionalidades exigidas.
- La documentación requerida.
- Las pruebas que deberán entregarse.
- El tiempo disponible para desarrollar y validar el proyecto.

**DEC-012. Alcance funcional de la primera entrega**

Para establecer el alcance será necesario:

- Validar las funcionalidades propuestas para la primera versión.
- Confirmar las prioridades de las historias de usuario.
- Someter a votación la propuesta de utilizar exclusivamente el registro manual desde recepción para el control de acceso inicial.
- Confirmar si las tarjetas, pulseras y lectores físicos quedan fuera de la primera versión.
- Validar la inclusión de la gestión de entrenadores y clases.
- Confirmar que las reservas anticipadas de clases quedan fuera del alcance inicial.
- Validar las modalidades de duración de los planes de cuotas propuestas: mensual, trimestral y anual.
- Revisar los criterios de aceptación y las dependencias entre historias.
- Ajustar el alcance al tiempo disponible.
- Confirmar qué funcionalidades quedan fuera de la primera versión.

**DEC-013. Modelo de datos definitivo**

La revisión deberá comprobar:

- Entidades definitivas.
- Atributos de cada entidad.
- Claves primarias y foráneas.
- Relaciones y cardinalidades.
- Inclusión de la entidad y tabla `Sede` desde la primera versión.
- Relación de los socios con su sede de referencia.
- Relación de los entrenadores con una única sede en la primera versión.
- Relación de las clases con el entrenador asignado y la sede donde se imparten.
- Registro de la sede de formalización de cada contratación.
- Registro de la sede donde se produce cada entrada.
- Planes de cuotas comunes a todas las sedes.
- Coherencia con las historias de usuario.
- Coherencia con el alcance inicial de una única sede operativa.
- Consistencia de la terminología utilizada.

La presencia de una entidad en una historia de usuario o en una propuesta de modelo no implica automáticamente que su implementación esté aprobada para la primera entrega.


**DEC-014. Asignación de historias de usuario**

La distribución deberá considerar:

- Prioridad de las historias.
- Dependencias entre ellas.
- Complejidad estimada.
- Tiempo disponible.
- Responsabilidad individual de principio a fin.

**DEC-015. Estructura técnica definitiva**

Queda por concretar:

- Organización de aplicaciones y módulos.
- Configuración de entornos de desarrollo.
- Gestión de variables de entorno.
- Dependencias e instalación del proyecto.
- Procedimiento de migraciones.
- Configuración compartida para los integrantes.

---

## 5. Decisiones descartadas o sustituidas

Por el momento no se registran decisiones formalmente descartadas.

Las alternativas técnicas que se consideraron inicialmente, pero que no llegaron a aprobarse, no deben interpretarse como decisiones descartadas.

Cuando una decisión definida sea sustituida:

- Se conservará su clave original.
- Se actualizará su estado a `Sustituida`.
- Se documentará el motivo del cambio.
- Se registrará la clave de la decisión que la sustituye, cuando corresponda.
- Se conservará la trazabilidad histórica.

No se reutilizarán claves de decisiones anteriores.

---

## 6. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 27/11/2026 | Creación del registro inicial de requisitos, decisiones y pendientes. |
| 1.1 | 2026-11-30 | Actualización del alcance inicial de una sede y precisión de los criterios relacionados con la entidad `Sede`. Ampliación de las decisiones pendientes sobre el alcance funcional de la primera entrega y el modelo de datos, incorporando las propuestas de control de acceso manual, gestión de entrenadores y clases y modalidades de cuotas. |


---

## 7. Mantenimiento del registro

Este documento deberá actualizarse cuando:

- Se apruebe una nueva decisión del equipo.
- Se modifique un acuerdo existente.
- Se descarte o sustituya una alternativa.
- Se confirme un aspecto que estaba pendiente.
- Se detecte una contradicción entre documentos.
- Se modifique un requisito o una condición oficial del proyecto.

### Reglas para registrar decisiones

1. Cada decisión tendrá una clave única con el formato `DEC-NNN`.
2. Las claves se asignarán de forma correlativa.
3. El estado indicará si la decisión está definida, pendiente de validación, descartada o sustituida.
4. Las propuestas individuales no se registrarán como decisiones definidas hasta que exista un acuerdo del equipo.
5. Se indicará el contexto y los comentarios necesarios para entender cada decisión.
6. Cuando una decisión pendiente se confirme, se trasladará a la tabla de decisiones definidas.
7. Al trasladarla, conservará su clave original. No se generará una clave nueva.
8. Cuando una decisión se sustituya, se conservará su registro histórico.
9. Los cambios relevantes se anotarán en el historial de cambios.

### Reglas de mantenimiento documental

- Los documentos relacionados deberán actualizarse cuando una decisión les afecte.
- Se evitará duplicar información que ya tenga un documento específico.
- La Wiki será el espacio centralizado de consulta de la documentación del proyecto.
- Se mantendrá la coherencia entre las decisiones, las historias de usuario, el modelo de datos, la guía de desarrollo y la planificación.
- Se distinguirá siempre entre una decisión acordada y una implementación realizada.

---

## 8. Documentación relacionada

- [Home](Home)
- [Definición del proyecto](Definición-del-proyecto)
- [Diseño técnico](Diseño-técnico)
- [Modelo de datos](Modelo-de-datos)
- [Historias de usuario](Historias-de-usuario)
- [Guía de desarrollo](Guía-de-desarrollo)
- [Gestión del proyecto](Gestión-del-proyecto)