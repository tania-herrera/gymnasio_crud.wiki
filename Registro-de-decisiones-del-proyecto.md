# Registro de decisiones del proyecto

> **Estado:** documento de referencia para el seguimiento de requisitos, acuerdos y decisiones pendientes del equipo.
>
> **Versión 1.3 · 2026-12-14**

## 1. Propósito

Este documento registra los requisitos oficiales, las decisiones y acuerdos del equipo, las propuestas relevantes que requieren validación y la trazabilidad de los cambios de criterio del proyecto **Gymnasio CRUD**.

**Qué contiene:**
- Requisitos oficiales y su fuente.
- Decisiones definidas, con su justificación y referencias cuando son necesarias.
- Propuestas y asuntos pendientes de validación.
- Historial de cambios y trazabilidad de las decisiones.

**Qué no contiene:**
- La definición detallada de entidades, atributos, relaciones y cardinalidades, que corresponde al [modelo de datos y diagrama ER](Diagrama‐ER).
- La especificación de operaciones, endpoints y comportamiento de la API, que corresponde a [Contratos de datos y API](Contratos-de-datos-y-API).
- La distribución operativa de historias, los sprints y el calendario, que corresponden a la [Planificación de sprints y coordinación del desarrollo](Planificación-de-sprints-y-coordinación-del-desarrollo).
- El estado de implementación en tiempo real, que debe comprobarse en el código, las Issues, los Pull Requests y GitHub Projects.

El Registro conserva la decisión y su trazabilidad; los documentos especializados desarrollan el detalle que les corresponde. Una decisión definida no implica necesariamente que esté implementada o publicada.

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
| DEC-003 | Responsabilidad sobre historias de usuario | Definido | Cada integrante es responsable de sus historias de usuario de principio a fin. La distribución base se establece en DEC-014; su detalle operativo y seguimiento se mantienen en la planificación y en GitHub Projects. |
| DEC-004 | Estructura de ramas de Git | Definido | Se utilizarán `main` como rama principal y `develop` como rama de integración. Cada historia se desarrollará en su propia rama, siguiendo la convención de nombres establecida por el equipo. |
| DEC-005 | Flujo de Pull Requests | Definido | Los cambios se integrarán mediante Pull Requests hacia `develop`, con revisión de otro integrante. La integración final en `main` seguirá el procedimiento de revisión establecido. |
| DEC-006 | Alcance inicial: una sede | Definido | La primera versión contempla una empresa (`COMPANY`) con una única sede operativa (`VENUE`). La posibilidad de incorporar más sedes de la misma empresa queda como evolución futura y no forma parte automáticamente de la primera entrega. La estructura técnica y las relaciones se consultan en el [Diagrama ER](Diagrama‐ER). |
| DEC-007 | Centralización de la documentación en GitHub Wiki | Definido | La documentación se centralizará en la Wiki del repositorio. El trabajo contempla trasladar los documentos existentes, actualizar sus contenidos cuando sea necesario, organizar las páginas, mantener enlaces internos y evitar duplicidades. La migración no supone modificar por sí misma los requisitos ni aprobar nuevos acuerdos. |
| DEC-008 | Fechas e hitos del proyecto | Definido | El cierre interno del desarrollo se establece para el 16/12/2026. La entrega oficial y la presentación del proyecto tendrán lugar el 17/12/2026. |
| DEC-009 | Sistema gestor de base de datos | Definido | MySQL es el motor elegido para el entorno integrado y la validación común. La configuración de Django utiliza el ORM y variables de entorno: con `DB_HOST` configurado se conecta al motor indicado (MySQL en Docker Compose); sin esa variable utiliza SQLite para el trabajo local. La elección de MySQL no obliga a utilizar Docker. |
| DEC-010 | Uso de Docker | Definido | Docker Compose es una alternativa de conveniencia para levantar MySQL, phpMyAdmin y la API de forma integrada; no es requisito para desarrollar ni para ejecutar comprobaciones locales. La aplicación se configura mediante Django ORM y variables de entorno, sin acoplar la lógica funcional a Docker. |
| DEC-011 | Nivel de alcance del proyecto | Definido | El equipo validó el nivel Medio frente a los criterios oficiales: base de datos con cinco o más tablas relacionadas, documentación interactiva Swagger, manejo avanzado de errores con códigos HTTP apropiados, exportación CSV y filtros y paginación en endpoints GET. Se mantienen además los requisitos comunes del proyecto: API REST, base de datos, documentación, pruebas unitarias y de integración, Git/GitHub y trabajo ágil. Los entregables oficiales incluyen diagrama ER, repositorio con código, documentación interactiva, suite de tests completa y pasando, retrospectiva y tablero Kanban. |
| DEC-012 | Alcance funcional de la primera entrega | Definido | El alcance de la primera entrega queda delimitado por el modelo [Diagrama ER](Diagrama‐ER) y las historias priorizadas: una sede operativa, personas y perfiles de socio/empleado, planes de cuotas, contrataciones, pagos y control de acceso manual desde recepción. La lectura con tarjetas/pulseras y dispositivos físicos, las reservas anticipadas y las entidades `TRAINER`, `TRAINING_SESSION` y `BOOKING` se mantienen como ampliaciones futuras según el ER. |
| DEC-013 | Modelo de datos | Definido | El modelo de referencia es [Diagrama ER](Diagrama‐ER), adoptado el 14/12/2026. Incorpora los ajustes de entidades, relaciones y cardinalidades, incluida la relación obligatoria directa `ACCESS_CONTROL.member_id → MEMBER.id`. Sustituye como referencia estructural a ER v0.5, versión publicada previamente en el repositorio principal. |
| DEC-014 | Asignación de historias de usuario | Definido | El equipo confirmó una distribución base de historias por integrante. El detalle de la asignación se mantiene en el apartado 4.1 de la [Planificación de sprints y coordinación del desarrollo](Planificación-de-sprints-y-coordinación-del-desarrollo). Los ajustes operativos se reflejan allí y en GitHub Projects; no modifican la distribución base salvo acuerdo expreso. |
| DEC-015 | Estructura técnica base del proyecto | Definido | La base técnica está implementada y documentada: Django + Django Ninja, aplicación `api`, ORM de Django, configuración de base de datos por variables de entorno, dependencias y procedimientos de instalación y migraciones. MySQL se utiliza en el entorno integrado con Docker Compose; SQLite queda disponible como backend local cuando no se configura `DB_HOST`. |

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

La primera entrega contempla una única sede operativa. La relación entre la empresa y sus sedes, así como las relaciones de la sede con las demás entidades, se consulta en el [Diagrama ER](Diagrama‐ER). Este Registro conserva el alcance acordado, pero no replica los nombres de campos ni el detalle estructural del modelo.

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

## 4. Seguimiento de decisiones y validaciones

Las decisiones DEC-009 a DEC-015 están definidas conforme a los acuerdos y documentos vigentes. Su estado de decisión no significa que todas las tareas de implementación, documentación, integración o publicación estén terminadas.

A la fecha de esta versión, las acciones abiertas se gestionan como tareas de seguimiento, no como decisiones pendientes:

- La revisión semántica de CT-01 a CT-05 respecto de ER v0.5 se completó el 14/12/2026 en la rama del PR interno #14. El PR #14 se fusionó en `main` el 14/12/2026 mediante el commit `77c0b4e7619c51aa56fbc4838dd1b01e4ffbcb2d`; por tanto, la alineación de CT-02 con el pago único y la retirada de `frecuencia_pago` quedó integrada. ER v0.5 fue la versión publicada previamente en el repositorio principal y se conserva como antecedente de [Diagrama ER](Diagrama‐ER). El workflow 49292850457 fue una comprobación estructural de un commit anterior; no sustituye la revisión semántica ni la validación del equipo.
- La regla funcional de no solapamiento está definida: una misma persona no puede tener dos contrataciones formalizadas con periodos de vigencia coincidentes. Se aplica a través de su perfil `MEMBER`; una contratación cancelada no bloquea una nueva. La regla no requiere una restricción de unicidad simple en el ER, pero sí validación en la lógica de negocio.
- El abandono de una formalización incompleta se resuelve sin persistir borradores independientes: `pending_payment` es el estado inicial transitorio dentro de la transacción y puede conservarse como primer evento del historial de una contratación confirmada. La contratación, el historial inicial, el pago y el estado final se confirman juntos; si no se confirma el pago o se abandona el proceso, la transacción se revierte y no queda una contratación, un pago ni un historial persistido.
- La relación funcional `PERSON`–`DJANGO_USER` está definida: cada persona tiene una cuenta única; puede tener perfil `MEMBER`, `EMPLOYEE` o ambos, compartiendo la misma cuenta. Las cuentas administrativas o técnicas pueden existir sin `PERSON`.
- El perfil `EMPLOYEE` está contemplado para el personal que necesita operar el sistema, con recepción como primer caso. No se crea una entidad `RECEPTIONIST`. Queda pendiente en Diseño técnico concretar el alta de cuentas, la vinculación controlada con `PERSON` y la configuración de grupos/permisos de Django. Esta tarea no bloquea la creación de los modelos de dominio de las historias.
- Mantener pendiente el mecanismo técnico de idempotencia: definir cómo reconocer reintentos, devolver el resultado original y resolver conflictos por reutilización incompatible de una clave, sin añadir campos al ER por inferencia.
- Mantener el seguimiento de CT-06 para el control de acceso manual, cuya propuesta documental se incorpora al PR #20: identificación `DNI/NIE → PERSON → MEMBER`, comprobación de elegibilidad y atribución del registro a la cuenta autenticada del empleado. `ACCESS_CONTROL.member_id` es obligatorio (`NOT NULL`) y apunta directamente a `MEMBER`; los intentos identificados se conservan con `result=allowed` o `result=denied`, mientras que los documentos sin persona o perfil `MEMBER` asociado no generan registro. La auditoría estructural del run [49374636995](https://github.com/tania-herrera/gymnasio-wiki-sync/actions/runs/49374636995) analizó exactamente el HEAD `ff8cb75cc4da8383eadb6588a7d044ecd796811b`, confirmado por el manifiesto del artefacto; sus evidencias no sustituyen la revisión semántica ni la validación del equipo. Los ajustes documentales posteriores requerirán una nueva ejecución sobre el siguiente HEAD. DEC-013 queda actualizado para identificar [Diagrama ER](Diagrama‐ER) como referencia estructural vigente.
- Actualizar la planificación de sprints una vez alineados los contratos y ajustar el trabajo al tiempo disponible.
- Reflejar en GitHub Projects y en las Issues los cambios de planificación y las asignaciones operativas.
- Completar la validación de QA del incremento, actualizar el checklist con el estado real de pruebas y ejecutar las comprobaciones pertinentes.
- ER v0.5 fue la versión publicada previamente en el repositorio principal y quedó integrada en `main` de `gymnasio-wiki-sync` mediante el PR #14. [Diagrama ER](Diagrama‐ER) incorpora el ajuste de `ACCESS_CONTROL.member_id` obligatorio y su relación directa con `MEMBER`; tras integrarse mediante el PR #20, se adopta como referencia estructural vigente en DEC-013.
- Mantener la evaluación de multi-tenant fuera del alcance actual. Si aparece una necesidad real de varias empresas independientes, evaluar el aislamiento de datos, los permisos y la arquitectura antes de tomar una decisión.
- Mantener pendiente la actualización del Contexto de negocio y reglas funcionales. No se modifica en esta ronda; sus referencias antiguas a pagos y nomenclatura se revisarán en el documento responsable cuando se retome su actualización.
- Revisar progresivamente los documentos de la Wiki para incorporar al inicio un apartado breve de **Propósito y alcance**, que explique la finalidad de cada documento, qué contenido cubre y cuáles son sus límites. La aplicación de este criterio se guiará por la skill de redacción documental.

La distribución base de historias se mantiene conforme a DEC-014. El detalle operativo y cualquier ajuste se consultan en la planificación y en GitHub Projects.

### 4.1. Aclaración terminológica: multisede y multi-tenant

En algunos documentos funcionales se utiliza «multi-tenant» para describir la posibilidad de incorporar más sedes. Los conceptos no son equivalentes:

- **Multisede:** una misma empresa gestiona varias ubicaciones. [Diagrama ER](Diagrama‐ER) representa esta estructura mediante `COMPANY` y `VENUE`.
- **Multi-tenant:** una plataforma atiende a varias empresas independientes y debe separar sus datos y permisos.

El escenario documentado para el proyecto es una empresa con una sede operativa en la primera entrega y la posibilidad futura de incorporar otras sedes de esa misma empresa. No se ha establecido como requisito que varias empresas independientes compartan la plataforma.

**Aclaración para el alcance actual:** la primera entrega contempla una empresa y una sede operativa inicial. Se prevé como evolución funcional la posibilidad de incorporar otras sedes de esa misma empresa. Esta ampliación corresponde a un escenario **multisede**, no multi-tenant.

El compañero consultado señala que multi-tenant podría abordarse como una cuestión de configuración y no como un cambio en la lógica del código. Esta apreciación se registra como orientación técnica pendiente de evaluación, no como una capacidad ya comprobada ni como requisito aprobado. La operación con varias empresas independientes queda fuera del alcance de la primera entrega. Si surge esa necesidad, deberán evaluarse el aislamiento de datos, los permisos, la configuración y las implicaciones de arquitectura antes de incorporarla.

[Diagrama ER](Diagrama‐ER) queda establecida como referencia estructural vigente conforme a DEC-013. ER v0.5, previamente publicada en el repositorio principal e integrada en `main` del repositorio interno mediante el PR #14, se conserva como antecedente histórico.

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
| 1.1 | 30/11/2026 | Actualización del alcance inicial de una sede y precisión de los criterios relacionados con la entidad `Sede`. Ampliación de las decisiones pendientes sobre el alcance funcional y el modelo de datos, incorporando las propuestas de control de acceso manual, gestión de entrenadores y clases y modalidades de cuotas. |
| 1.2 | 14/12/2026 | Consolidación del alcance de la primera entrega y del modelo ER v0.5 como referencia publicada en el repositorio principal; aclaración terminológica entre multisede y multi-tenant; delimitación del propósito y los límites del Registro; alineación de DEC-006 con la nomenclatura del modelo vigente en ese momento; referencia a la planificación en DEC-014; actualización del seguimiento de CT-01 a CT-05. La revisión complementaria de 14/12/2026 confirma la regla de no solapamiento, la formalización sin borradores persistidos y el perfil EMPLOYEE para recepción; mantiene como tareas técnicas la idempotencia y la configuración de cuentas/permisos, y conserva pendiente la actualización del Contexto de negocio. |
| 1.3 | 14/12/2026 | Actualización de DEC-013 para establecer [Diagrama ER](Diagrama‐ER) como referencia estructural vigente, reconociendo ER v0.5 como versión previamente publicada en el repositorio principal; incorporación del control de acceso manual CT-06, con `ACCESS_CONTROL.member_id` obligatorio y referencia directa a `MEMBER`; actualización del seguimiento de la integración del PR #20. |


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

1. Cada decisión tendrá una clave única con el formato `DEC-NNN`, asignada de forma correlativa.
2. Las propuestas individuales no se registrarán como decisiones definidas hasta que exista un acuerdo del equipo.
3. El estado indicará si la decisión está definida, pendiente de validación, descartada o sustituida.
4. Cuando una decisión pendiente se confirme, conservará su clave original.
5. Cuando una decisión se sustituya o descarte, se conservará su trazabilidad y se documentará el motivo.
6. Los cambios relevantes se anotarán en el historial acumulativo, sin eliminar ni sobrescribir las versiones anteriores.
7. Se distinguirá entre decisión acordada, implementación realizada e información publicada en la Wiki.


### Reglas de mantenimiento documental

- Los documentos relacionados deberán actualizarse cuando una decisión o acuerdo les afecte.
- Se evitará duplicar información que ya tenga un documento específico; se remitirá a la fuente documental responsable.
- La Wiki será el espacio centralizado de consulta de la documentación compartida del proyecto.
- Se mantendrá la coherencia entre las decisiones, las historias de usuario, el modelo de datos, los contratos, la guía de desarrollo y la planificación.
- Se distinguirá entre una decisión acordada, una implementación realizada y el contenido publicado en la Wiki.

---

## 8. Documentación relacionada

- [Home](Home)
- [Propuesta funcional](Propuesta-funcional)
- [Contexto de negocio y reglas funcionales](Contexto-de-negocio-y-reglas-funcionales)
- [Contratos de datos y API](Contratos-de-datos-y-API)
- [Modelo de datos y diagrama ER](Diagrama‐ER)
- [Historias de usuario](Historias-de-usuario)
- [Planificación de sprints y coordinación del desarrollo](Planificación-de-sprints-y-coordinación-del-desarrollo)
