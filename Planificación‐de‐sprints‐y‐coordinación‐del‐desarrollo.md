# Planificación de sprints y coordinación del desarrollo

> **Versión:** 1.0 (primera versión formal del documento; todavía no publicada en la Wiki).  
> **Estado del documento:** propuesta de trabajo para revisión y validación del equipo y de las profesoras.  
> **Fecha de elaboración:** 9 de diciembre de 2026.  
> **Fecha prevista de presentación:** 17 de diciembre de 2026.  
> **Último día objetivo de desarrollo:** 14 de diciembre de 2026.  
> **Día reservado para cierre y validación:** 16 de diciembre de 2026.

---

## 1. Objetivo

Organizar el trabajo restante del proyecto Gymnasio_CRUD para llegar a la presentación con un incremento funcional, integrado y probado, manteniendo la responsabilidad individual sobre las historias de usuario y evitando integrar código que no haya sido probado y revisado.


Las historias y sus prioridades deben consultarse en [GitHub Projects – Control_avance](https://github.com/users/tania-herrera/projects/2/views/1). La Wiki sigue siendo la referencia documental para reglas, decisiones y diseño. Este documento organiza el trabajo y la coordinación; no crea requisitos funcionales nuevos.


**Distribución de las historias por prioridad:**

| Prioridad registrada | Historias | Total |
|---|---|---:|
| Must | US-01, US-02, US-03, US-04, US-05, US-07, US-08, US-09, US-12, US-14, US-21, US-22 | 12 |
| Should | US-06, US-10 | 2 |
| Could | US-11, US-13, US-15, US-16, US-17, US-18 | 6 |
| Won't | US-19, US-20 | 2 |
| **Total** | **US-01 a US-22** | **22** |

**Distribución de las historias por fase registrada:**

| Fase | Historias | Total |
|---|---|---:|
| Phase 1 – Configuración y socios | US-01, US-02, US-03, US-04, US-05, US-06 | 6 |
| Phase 2 – Cuotas y pagos | US-07, US-08, US-09, US-10, US-21, US-22 | 6 |
| Phase 3 – Control de acceso y asistencia | US-11, US-12, US-13, US-14, US-15, US-16 | 6 |
| Phase 4 – Entrenadores, clases y reservas | US-17, US-18, US-19 | 3 |
| Phase 5 – Gestión de varias sedes | US-20 | 1 |
| **Total** | **US-01 a US-22** | **22** |

Estos valores deben volver a consultarse en GitHub Projects si el tablero cambia. La prioridad MoSCoW no equivale por sí sola a un compromiso de entrega: la selección de trabajo también depende de las dependencias, la capacidad del equipo y el estado real de `develop`.

## 2. Criterios de planificación

La planificación se basa en los siguientes criterios:

1. Cada integrante es responsable de sus historias de principio a fin: comprenderlas, implementarlas, probarlas y poder explicar su funcionamiento.
2. El trabajo en pareja está permitido para aprender o desbloquearse. La persona responsable de la historia conserva la responsabilidad y escribe el código de su historia.
3. No es necesario terminar una fase completa para empezar otra. Se puede trabajar en paralelo cuando se acuerdan previamente los datos y las interfaces necesarias.
4. Se distingue entre:
   - **Poder empezar:** contar con información suficiente para desarrollar y probar de forma aislada.
   - **Poder integrar:** disponer de las dependencias reales necesarias para incorporar el cambio a `develop`.
   - **Poder validar el flujo completo:** comprobar el comportamiento conjunto de las historias relacionadas.
5. No se considera terminada una historia solo porque el código esté escrito. Debe contar con pruebas, revisión e integración aprobada.
6. La planificación es una previsión ajustable a la capacidad real del equipo. No se debe comprometer una historia si no hay tiempo suficiente para implementarla, probarla y revisarla.


## 3. Propuesta de organización en sprints

Se propone trabajar con tres sprints, como organización excepcional del periodo disponible. La duración no es uniforme porque el calendario de entrega es limitado. 

| Sprint | Fechas | Objetivo propuesto |
|---|---|---|
| Sprint 1 | 30 de noviembre – 4 de diciembre | Establecer los fundamentos del proyecto: configuración inicial, repositorio, estructura, entorno y acuerdos de trabajo. |
| Sprint 2 | 9 – 11 de diciembre | Construir la base funcional inicial y dejar preparadas las primeras integraciones mediante pruebas y Pull Requests. |
| Sprint 3 | 14 – 16 de diciembre | Completar, integrar y validar el incremento priorizado; corregir errores críticos y preparar la presentación. |
| Presentación | 17 de diciembre | Presentar el incremento y explicar el funcionamiento, las decisiones y las limitaciones conocidas. |

**Consideraciones del calendario:**

- El martes 15 de diciembre no se contempla como día de trabajo del equipo.
- El lunes 14 es el último día objetivo para terminar desarrollo funcional y solicitar las integraciones pendientes.
- El miércoles 16 se reserva principalmente para integración final, regresión, correcciones críticas, revisión del incremento y preparación de la presentación.
- El Sprint 3 tiene pocos días efectivos. Su objetivo debe limitarse a trabajo realmente asumible; no debe convertirse en una promesa de terminar todas las historias pendientes.
- Cada sprint debe tener objetivo, planificación, seguimiento, revisión y retrospectiva. La duración corta no elimina estos eventos; su formato puede adaptarse al tiempo disponible sin omitir su propósito.

### 3.1. Sprint 1 · Fundamentos y configuración

**Fechas:** 30 de noviembre – 4 de diciembre de 2026.

**Objetivo:** establecer los fundamentos técnicos y organizativos del proyecto para permitir el desarrollo coordinado de las funcionalidades del gimnasio.

#### Trabajo realizado y resultados

| Ámbito | Trabajo realizado | Resultado |
|---|---|---|
| Entorno y contenedores | Configuración y puesta en marcha de Docker Compose con los servicios de API, MySQL y phpMyAdmin. | Se comprobó el funcionamiento de los contenedores, con MySQL en estado `healthy` y la API disponible en el puerto 8000. |
| Conexión con la base de datos | Configuración y comprobación de la conexión entre Django y MySQL. | Se verificó la conexión mediante `SELECT 1`, identificando el backend `django.db.backends.mysql` y el host `db`. |
| Django y API | Preparación del entorno Django y configuración de la API. | Se comprobó el funcionamiento de las migraciones y Swagger en el entorno Docker. |
| Pruebas | Ejecución de las primeras pruebas automatizadas. | La ejecución de `uv run --project gym pytest -q gym/tests/test_hello.py` finalizó con 2 pruebas aprobadas. |
| Backlog | Creación de las Issues correspondientes a las 22 historias de usuario (US-01 a US-22). | Las historias quedaron trasladadas a GitHub Issues, con sus checklists de seguimiento. |
| Validación global | Creación de la Issue #38 para recoger los criterios generales de validación de la entrega. | Se estableció un punto común de seguimiento de los requisitos de calidad del proyecto. |
| Dependencias | Incorporación de referencias textuales a las dependencias entre historias en las Issues. | Se dispone de referencias para identificar relaciones y necesidades de desarrollo entre historias. |
| Organización del tablero | Configuración y organización de GitHub Projects mediante campos y vistas de seguimiento. | Se dispone de una organización por fases y prioridades MoSCoW. |
| Configuración técnica | Trabajo de preparación y ajustes relacionados con el Pull Request #15. | Se avanzó en la configuración del proyecto y los contenedores. |

#### Resultado del Sprint 1

El equipo estableció una primera base técnica funcional para el proyecto, con Docker, Django, API y MySQL preparados y comprobados. Se validaron las migraciones, Swagger y las primeras pruebas automatizadas.

En paralelo, se trasladaron las 22 historias de usuario a GitHub Issues, se preparó el seguimiento global de la entrega y se avanzó en la organización del tablero por fases y prioridades.

Estos resultados proporcionan la base técnica y organizativa sobre la que continúa el desarrollo funcional en los siguientes sprints.

El objetivo del Sprint 1 se considera alcanzado en cuanto a la preparación de los fundamentos técnicos y organizativos. Esta base permite iniciar el desarrollo funcional en los siguientes sprints, donde se abordarán las integraciones y funcionalidades pendientes.

### 3.2. Sprint 2 · Construcción de la base funcional

**Fechas:** 9 – 11 de diciembre.

**Objetivo propuesto:** avanzar en las entidades y operaciones fundamentales del gimnasio y preparar las primeras integraciones mediante pruebas y Pull Requests.

Además de las historias funcionales que se seleccionen para este sprint, se tendrán en cuenta las siguientes tareas de continuidad del Sprint 1:

- Completar, si se considera necesario, las relaciones formales de bloqueo (`Blocked by`) entre las Issues.
- Configurar el campo Sprint en GitHub Projects y registrar las asignaciones acordadas por el equipo.
- Definir y acordar los contratos mínimos y las dependencias necesarias para desarrollar e integrar las historias seleccionadas.
- Incorporar los ajustes técnicos que se identifiquen al contrastar el entorno y la implementación existente.



Historias y líneas de trabajo prioritarias propuestas:

| Historia | Alcance de trabajo propuesto | Consideraciones |
|---|---|---|
| US-01 | Configuración y gestión básica de la sede. | Mantener el alcance acordado para una única sede operativa en esta primera versión. |
| US-02 | Crear y gestionar planes de cuotas. | Los planes son comunes a todas las sedes, según la definición funcional vigente. |
| US-03 | Registrar socios. | Requiere acordar los campos y la relación con la sede. |
| US-08 | Registrar pagos. | Puede avanzarse con datos ficticios y un contrato mínimo acordado para Contratación; la validación completa requiere US-07. |


**Resultado esperado al cierre del sprint:**

- Modelo funcional y contratos mínimos revisados para las historias que se desarrollen en paralelo.
- Historias implementadas con pruebas propias.
- Pull Requests abiertos y revisados cuando estén listos.
- Integraciones aprobadas en `develop` y pruebas de integración posteriores cuando las dependencias estén disponibles.
- Bloqueos y trabajo pendiente identificados para el Sprint 3.

### 3.3. Sprint 3 · Integración, validación y cierre

**Fechas:** 14 – 16 de diciembre.

**Objetivo propuesto:** completar e integrar el flujo funcional prioritario que el equipo confirme como viable, y verificar la calidad del incremento que se presentará.


Como continuidad de los sprints anteriores, se contemplan las siguientes tareas, si siguen pendientes:

- Completar las integraciones aprobadas en `develop`.
- Ejecutar pruebas de integración y regresión sobre los flujos funcionales implementados.
- Resolver los bloqueos técnicos o funcionales que impidan validar el incremento.
- Comprobar la coherencia entre el modelo ER, los modelos de Django y la base de datos.
- Completar las relaciones de seguimiento y dependencias del tablero que sigan pendientes.
- Revisar y actualizar la documentación del proyecto en la Wiki, una vez validado el contenido por el equipo.
- Incorporar los aprendizajes y acciones de mejora identificados durante el trabajo de los sprints.
- Preparar la revisión final del incremento y la presentación.

Historias que podrían analizarse para el alcance, sujetas a la versión vigente del tablero, dependencias, capacidad y estado real de `develop`:

| Historia | Condición o dependencia relevante |
|---|---|
| US-04 | Consulta de socio; requiere US-03. Para mostrar contrataciones y estado de cuotas necesita también los datos de US-07 y US-08. |
| US-05 | Modificación de socio; requiere US-03. |
| US-06 | Listado y filtros de socios; requiere US-03. La información de cuotas se completa al integrar las historias de contratación y pagos. |
| US-07 | Asignación de plan y creación de contratación; requiere US-01, US-02 y US-03. |
| US-09 | Consulta del estado de cuotas; requiere US-07 y US-08. |
| US-10 | Historial de pagos; requiere US-07 y US-08. |
| US-21 | Cancelación de una contratación conservando el historial; requiere US-07. |
| US-22 | Baja lógica del socio conservando su historial; requiere US-03. |
| US-12 | Comprobación de vigencia para el acceso (que dependerán de las reglas acordadas para la contratación y el pago); requiere socio, contratación y pago, según las reglas funcionales propuestas; sus condiciones exactas siguen pendientes de validación. |
| US-14 | Registro manual de entrada; requiere US-01, US-03 y US-12. La propuesta funcional plantea el registro manual desde recepción, pendiente de validación. |

La tabla no implica que todas estas historias deban completarse. El equipo debe seleccionar el alcance realista a partir del estado de `develop`, las dependencias, las prioridades confirmadas y el tiempo que quede para pruebas y revisión.

**Prioridades y selección del alcance**

La prioridad registrada en GitHub Projects se utiliza como criterio para ordenar la conversación sobre el alcance, no como garantía automática de entrega. Las historias `Won't` quedan fuera de la entrega prevista salvo que el equipo acuerde expresamente revisar esa decisión. Las historias `Could` solo deberían incorporarse si las funcionalidades prioritarias están suficientemente avanzadas y existe capacidad.

Antes de cerrar la planificación:
- Volver a consultar en GitHub Projects las prioridades y el estado, porque la tabla de esta versión es una fotografía del 09/12/2026.
- Configurar el campo Sprint en GitHub Projects y acordar sus valores antes de asignar historias.
- Revisar y registrar las personas responsables de cada historia.
- Contrastar los bloqueos del tablero con las dependencias documentadas y con la implementación de `develop`.
- No considerar una historia comprometida por aparecer en una lista de candidatas de este documento.

**Resultado esperado al cierre del sprint:**

- Incremento integrado en `develop`.
- Pruebas de integración y regresión ejecutadas.
- Errores críticos corregidos o limitaciones conocidas documentadas.
- Swagger/OpenAPI revisado.
- Requisitos técnicos del nivel de entrega comprobados.
- Revisión del incremento, retrospectiva y material de presentación preparados.

## 4. Distribución diaria propuesta

La siguiente distribución es una propuesta de coordinación basada en el punto de partida conocido el 9 de diciembre. Debe ajustarse a los avances reales y confirmarse con cada integrante.

| Fecha | Tania | Karen | Daniel | Leonardo |
|---|---|---|---|---|
| **Mié. 9 dic.** | Revisar el modelo ER y las reglas de negocio de contratación, pagos y cancelaciones. Preparar escenarios de prueba para US-08, US-09, US-10 y US-21. | Finalizar la configuración del entorno, ejecutar pruebas y contrastar el modelo ER con la base de datos. Preparar US-03. | Finalizar instalación y configuración, familiarizarse con el proyecto y ejecutar pruebas guiadas. Preparar US-02. | Revisar la arquitectura y los modelos existentes en `develop`. Analizar US-01 y sus dependencias. |
| **Jue. 10 dic.** | Iniciar US-08: registro de pagos. Acordar el contrato mínimo con Contratación (US-07). | Iniciar US-03: registro de socios. | Iniciar US-02: gestión de planes de cuotas. | Iniciar US-01: configuración y gestión básica de la sede. Preparar la integración con US-07. |
| **Vie. 11 dic.** | Continuar US-08, completar pruebas iniciales y preparar el PR. Analizar las dependencias de US-09, US-10 y US-21. | Continuar US-03 y preparar las siguientes historias: US-04, US-05 y US-06. | Continuar US-02 y preparar US-22 y US-14, revisando sus dependencias. | Continuar US-01 y preparar US-07: asignación de plan y creación de contratación. Revisar US-12. |
| **Lun. 14 dic.** | Avanzar en US-09, US-10 y US-21, si las dependencias de US-07 y US-08 están disponibles. Completar pruebas y PR de las historias viables. | Avanzar en US-04, US-05 y US-06, según el estado de US-03. Completar pruebas y PR. | Avanzar en US-22 y US-14, según las dependencias disponibles. Completar pruebas y PR. | Completar US-07 y avanzar en US-12. Apoyar la resolución de bloqueos técnicos y revisar los PR del equipo. |
| **Mar. 15 dic.** | No se planifica trabajo del equipo. | No se planifica trabajo del equipo. | No se planifica trabajo del equipo. | No se planifica trabajo del equipo. |
| **Mié. 16 dic.** | Validar los flujos de pagos, consulta de cuotas, historial y cancelación. Corregir incidencias y participar en la revisión final. | Validar los flujos de gestión y consulta de socios. Revisar incidencias y participar en la integración. | Validar los flujos de socios y registro manual de entrada que estén implementados. Corregir incidencias y participar en la revisión final. | Coordinar la validación técnica, revisar la integración en `develop`, apoyar las pruebas de regresión y preparar el incremento para la presentación. |


#### 4.1. Distribución de historias por responsable

| Integrante | Historias propuestas | Foco principal |
|---|---|---|
| Tania | **US-08, US-09, US-10 y US-21** | Pagos, consulta de cuotas, historial y cancelaciones. |
| Karen | **US-03, US-04, US-05 y US-06** | Registro, modificación y consulta de socios. |
| Daniel | **US-02, US-14 y US-22** | Planes, registro manual de entradas y baja lógica de socios. |
| Leonardo | **US-01, US-07 y US-12** | Sede, contratación y comprobación de vigencia para el acceso. |

#### 4.2. Historias adicionales sujetas a capacidad

- **US-17:** registro de entrenadores.
- **US-18:** gestión de clases y actividades.

Ambas historias tienen prioridad `Could` en la exportación consultada. Se mantienen fuera del compromiso inicial y solo se valorarían si el equipo dispone de capacidad después de avanzar en las historias prioritarias.

#### 4.3. Criterios de organización y seguimiento

- La persona responsable de cada historia debe realizar su implementación y pruebas, preparar el Pull Request y explicar los cambios realizados.
- Cada Pull Request debe contar con revisión de otro integrante antes de integrarse en `develop`.
- El apoyo técnico y la programación en pareja están permitidos, pero no sustituyen la responsabilidad de quien tiene asignada la historia.
- Las historias dependientes no deben considerarse integradas hasta que estén disponibles los módulos o contratos necesarios.
- Las tareas del 16 de diciembre deben priorizar la integración, las pruebas y la corrección de errores críticos, evitando incorporar funcionalidades nuevas que pongan en riesgo la entrega.
- La distribución definitiva debe validarse con el equipo y reflejarse en GitHub Projects.

La planificación diaria es orientativa y no implica que todas las historias deban terminarse en la fecha indicada. En particular, US-09, US-10 y US-21 dependen de la disponibilidad de contratación y


## 5. Responsabilidad y colaboración

### 5.1. Responsabilidad individual

La persona asignada a una historia debe:

1. Comprender la historia y sus criterios de aceptación.
2. Identificar dependencias y aclarar los datos que necesita.
3. Acordar los contratos mínimos con las personas responsables de funcionalidades relacionadas.
4. Implementar los cambios en su propia rama.
5. Escribir y ejecutar las pruebas de su historia.
6. Abrir el Pull Request cuando el trabajo esté probado.
7. Atender los comentarios de revisión.
8. Poder explicar la solución y sus decisiones técnicas.

### 5.2. Apoyo técnico y pair programming

- Cualquier integrante puede solicitar una sesión de trabajo en pareja para aprender, revisar un enfoque o resolver un bloqueo.
- En pair programming, la persona titular de la historia escribe el código de su funcionalidad y la otra persona acompaña.
- Leonardo puede apoyar en arquitectura, patrones, revisión técnica y desbloqueos, pero no debe convertirse en responsable de implementar las historias de las demás personas.
- Las revisiones deben repartirse entre el equipo para que no dependan de una sola persona.

## 6. Contratos de datos y API

Los contratos son acuerdos técnicos que permiten desarrollar funcionalidades relacionadas sin tener que esperar a que todas estén implementadas.

No son historias de usuario ni sustituyen al modelo de datos. Se derivan de:

- Las historias de usuario y sus criterios de aceptación.
- La propuesta funcional y las reglas de negocio.
- El modelo de datos y el diagrama ER.
- El código que exista realmente en `develop`: modelos, esquemas, endpoints y validaciones.

### 6.1. Qué debe aclarar un contrato

Según el tipo de operación, el contrato debe especificar:

- Entidades y campos que intervienen.
- Identificadores y relaciones que se utilizarán.
- Tipos de datos, obligatoriedad y valores nulos.
- Operación o endpoint, método HTTP y parámetros.
- Esquema de petición y respuesta.
- Estados y reglas de negocio relevantes.
- Errores esperados y códigos HTTP.
- Comportamiento ante solicitudes repetidas y condiciones de idempotencia.
- Casos de prueba que permitan verificar el acuerdo.

No es necesario definir todos los contratos de toda la API desde el primer día. Se deben acordar primero los contratos mínimos que necesitan las historias que van a desarrollarse en paralelo o que tienen dependencias próximas.

### 6.2. Contratos mínimos que conviene revisar primero

| Relación o ámbito | Qué hace falta aclarar | Historias relacionadas | Estado |
|---|---|---|---|
| Sede – Socio | Identificador de sede, relación con socio y campos necesarios para registrar y consultar la sede de referencia. | US-01, US-03, US-04, US-05 | Pendiente de contraste con el modelo y el código. |
| Plan – Contratación | Identificador del plan, datos que necesita la contratación y cómo se conserva la referencia al plan contratado. | US-02, US-07 | Pendiente de acuerdo. |
| Socio – Contratación | Identificador del socio, relación con sus contrataciones y datos necesarios para crear y consultar una contratación. | US-03, US-07, US-04 | Pendiente de acuerdo. |
| Contratación – Pago | Identificador de contratación, información necesaria para registrar un pago y reglas que determinan el estado de la contratación. | US-07, US-08, US-09, US-10 | Prioritario antes de desarrollar e integrar US-08. |
| Contratación – Cancelación | Identificación de la contratación, transición de estado y conservación de pagos e historial. | US-07, US-21 | Pendiente para la implementación de US-21. |
| Socio – Baja | Cómo se representa la baja y qué relaciones históricas se conservan. | US-03, US-22 | Pendiente para la implementación de US-22. |
| Socio/Contratación – Acceso | Datos y reglas necesarios para determinar si un socio puede acceder. | US-03, US-07, US-08, US-12, US-14 | Pendiente; no debe bloquear las historias de base que no lo necesiten. |

Los nombres de campos, tipos y reglas concretas no deben darse por definitivos solo por aparecer en ejemplos o en código preliminar. Se deben contrastar con las historias, el modelo ER y la implementación vigente.

### 6.3. Secuencia recomendada

1. Revisar el diagrama ER y las reglas funcionales.
2. Contrastar el modelo con los modelos y migraciones existentes en `develop`.
3. Registrar diferencias y resolverlas con el equipo.
4. Acordar los contratos mínimos que necesitan las historias en curso.
5. Desarrollar cada historia de manera aislada con datos ficticios cuando corresponda.
6. Comprobar que la implementación respeta el contrato.
7. Integrar mediante PR cuando las dependencias reales estén disponibles.
8. Ejecutar pruebas de integración después de la fusión.

Si hay contradicción entre una regla funcional aprobada y el código existente, no se debe modificar el modelo para ajustarlo automáticamente al código: la diferencia debe revisarse y resolverse explícitamente.

## 7. Flujo de ramas, Pull Requests e integración

Se aplica el flujo general registrado en las decisiones DEC-004 y DEC-005 del [Registro de decisiones del proyecto](https://github.com/tania-herrera/gymnasio_crud/wiki/Registro-de-decisiones-del-proyecto). La página específica «Guía de desarrollo» aparece enlazada desde Home, pero no estaba incluida en la exportación revisada; por tanto, no se afirma haber contrastado sus instrucciones detalladas.

1. Actualizar la rama `develop`.
2. Crear una rama independiente para la historia.
3. Implementar y probar la historia en esa rama.
4. Abrir un Pull Request hacia `develop` cuando las pruebas propias hayan pasado.
5. Solicitar revisión de otra persona.
6. Atender los comentarios y obtener la aprobación requerida.
7. Fusionar el PR cuando esté aprobado.
8. Ejecutar pruebas de integración después de la fusión.

**No se debe:**

- Fusionar una historia sin pruebas propias para desbloquear a otra persona.
- Aprobar el propio Pull Request.
- Mezclar en una misma rama cambios de historias distintas si pueden mantenerse separados.
- Mantener dependencias permanentes entre ramas de diferentes integrantes.
- Dar por integrada una funcionalidad porque exista en una rama local o en un PR abierto.

Cuando una historia necesite código que todavía no está integrado, se debe acordar un contrato y utilizar datos ficticios, fixtures o dobles de prueba. Si excepcionalmente se requiere una dependencia temporal entre ramas, debe quedar documentada y tener un plan claro para eliminarla al integrar.

## 8. Criterios de cierre de una historia

Una historia podrá considerarse terminada cuando:

- [ ] Su alcance y criterios de aceptación estén claros.
- [ ] Se hayan identificado y resuelto los contratos necesarios.
- [ ] La implementación esté en la rama correspondiente.
- [ ] Las pruebas propias estén ejecutadas y pasen.
- [ ] Se hayan contemplado los casos válidos y los errores relevantes.
- [ ] El comportamiento HTTP y sus códigos de respuesta sean apropiados.
- [ ] Se haya revisado el comportamiento ante solicitudes repetidas cuando corresponda.
- [ ] El Pull Request esté abierto hacia `develop`.
- [ ] Otra persona haya revisado y aprobado el Pull Request.
- [ ] Los comentarios de revisión estén atendidos.
- [ ] La integración en `develop` se haya realizado.
- [ ] Se hayan ejecutado las pruebas de integración pertinentes.
- [ ] El tablero refleje el estado real de la historia.

La persona responsable debe poder explicar qué hace su historia, cómo funciona y cómo la probó.

## 9. Checklist global de calidad del incremento

La revisión final debe comprobar los requisitos del nivel de entrega acordado y los criterios transversales del proyecto.

### 9.1. Funcionalidad y datos

- [ ] Las entidades y relaciones implementadas son coherentes con el diagrama ER aprobado.
- [ ] La base de datos tiene al menos cinco tablas relacionadas para el nivel medio, si ese es el nivel finalmente validado.
- [ ] Las claves primarias y foráneas mantienen la integridad referencial.
- [ ] Las reglas de negocio de socios, planes, contrataciones y pagos se cumplen.
- [ ] Los registros históricos que deben conservarse no se eliminan por una baja o cancelación.

### 9.2. API REST

- [ ] Los endpoints principales funcionan con los métodos HTTP previstos.
- [ ] Las respuestas utilizan códigos HTTP apropiados.
- [ ] Los errores y validaciones se gestionan de forma consistente.
- [ ] La documentación OpenAPI/Swagger refleja los endpoints y esquemas implementados.
- [ ] Los endpoints GET que entren en el alcance permiten los filtros y la paginación previstos.
- [ ] La exportación a CSV funciona para los datos incluidos en el alcance.
- [ ] **La API debe ser idempotente cuando la semántica de la operación lo requiera.** Hay que revisar especialmente que repetir una misma solicitud no genere efectos duplicados no deseados, por ejemplo, pagos o registros duplicados. Para cada operación se debe definir qué significa repetir la petición y cómo se garantiza el comportamiento esperado; no se debe asumir que todas las operaciones POST son idempotentes por defecto.

### 9.3. Pruebas e integración

- [ ] Existen pruebas unitarias para la lógica relevante.
- [ ] Existen pruebas de los endpoints principales.
- [ ] Se han ejecutado pruebas de integración sobre los flujos que estén implementados.
- [ ] Se han probado casos válidos, datos inválidos y registros inexistentes.
- [ ] Se ha realizado una prueba de regresión después de las últimas fusiones.
- [ ] La aplicación y la base de datos pueden arrancar siguiendo las instrucciones documentadas.
- [ ] Las variables sensibles se gestionan mediante configuración de entorno y no se publican en el repositorio.

### 9.4. Documentación y presentación

- [ ] El README explica qué hace el proyecto, cómo instalarlo y cómo arrancarlo.
- [ ] El diagrama ER corresponde a la estructura implementada.
- [ ] La documentación de la API está disponible.
- [ ] El tablero refleja responsables, prioridades, estados y, una vez configurado, la asignación real a sprints.
- [ ] Se conocen y explican las funcionalidades que quedaron fuera del alcance.
- [ ] Cada integrante puede explicar sus propias historias.
- [ ] La retrospectiva y el material de presentación están preparados.

## 10. Cierre del proyecto y presentación

**Lunes 14 de diciembre**

- Cerrar el desarrollo comprometido.
- Terminar pruebas propias.
- Abrir y revisar los PR pendientes.
- Integrar únicamente cambios aprobados.
- Identificar bloqueos que no puedan resolverse antes del cierre.

**Miércoles 16 de diciembre**

- Ejecutar pruebas de integración y regresión.
- Revisar los flujos principales de extremo a extremo.
- Corregir errores críticos.
- Comprobar Swagger/OpenAPI, códigos HTTP, filtros, paginación, CSV e idempotencia.
- Revisar arranque y configuración del proyecto.
- Realizar la revisión del incremento y la retrospectiva.
- Preparar la presentación y acordar quién explica cada parte.

**Jueves 17 de diciembre**

- Presentar el incremento implementado.
- Explicar las funcionalidades terminadas y probadas.
- Identificar de forma transparente las funcionalidades pendientes o fuera del alcance.

## 11. Decisiones y validaciones pendientes

Antes de considerar esta planificación como acuerdo oficial, el equipo debe validar:

1. La organización en tres sprints y sus objetivos.
2. La configuración del campo Sprint en GitHub Projects y la asignación de historias a cada sprint.
3. El alcance realista de cada sprint, especialmente del Sprint 3.
4. El reparto de historias y la disponibilidad de cada integrante.
5. Los contratos mínimos necesarios para el desarrollo en paralelo.
6. La correspondencia entre el modelo ER, los modelos reales de Django y las migraciones.
7. Los criterios de idempotencia que se comprobarán en cada operación relevante.
8. La actualización coherente de la Wiki, las historias y el tablero, manteniendo la Wiki como referencia documental central.
9. La consulta de las páginas de Dependencias entre historias y Guía de desarrollo, enlazadas desde Home pero ausentes de la exportación recibida.

Una vez validados, los acuerdos deberán reflejarse en las fuentes de verdad correspondientes. Este documento no modifica por sí mismo el tablero, las historias, el modelo de datos ni el código.

---

## 12. Historial de cambios

| Fecha | Versión | Cambio |
|---|---|---|
| 09/12/2026 | 1.0 | Primera versión formal para revisión del equipo. Incorpora la jerarquía de fuentes, la fotografía de prioridades y fases de GitHub Projects, deja constancia de que el campo Sprint está pendiente de configuración y mantiene la planificación, distribución y criterios de calidad como propuestas sujetas a validación. |

