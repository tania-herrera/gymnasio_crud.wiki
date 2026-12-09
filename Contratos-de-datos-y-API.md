# Contratos de datos y API

> **Versión:** 1.1  
> **Fecha:** 09/12/2026  
> **Estado:** Propuesta de trabajo abierta a comentarios del equipo.

## 1. Objetivo

Este documento recoge los contratos compartidos entre las funcionalidades del sistema Gymnasio CRUD.

Su objetivo es establecer acuerdos comunes sobre las entidades, los datos, las relaciones y las interfaces utilizadas por las distintas historias de usuario, permitiendo que los integrantes puedan desarrollar en paralelo sin implementar estructuras incompatibles.

Los contratos se elaboran a partir de las historias de usuario vigentes, el contexto funcional, las reglas de negocio y el diseño del sistema.

Cuando sea necesario concretar aspectos que no estén especificados, se incluirá una propuesta razonada para que el equipo pueda revisarla y aportar comentarios.

### 1.1. Criterios generales

- Los identificadores internos serán la referencia para establecer las relaciones entre entidades.
- Las entidades relacionadas no duplicarán información que ya esté almacenada en otra entidad.
- Los contratos deberán ser coherentes con las historias de usuario y las reglas de negocio.
- Los datos de prueba utilizados durante el desarrollo deberán respetar los contratos acordados.
- Los cambios en un contrato compartido deberán comunicarse a los integrantes cuyas historias estén afectadas.
- Los contratos se mantendrán centralizados en esta página de la Wiki. Las Issues enlazarán los contratos que necesite cada historia.

## Visión general: ciclo de vida de una contratación

El siguiente esquema representa las principales etapas por las que puede pasar una contratación desde su registro hasta su finalización o cancelación.

Su objetivo es facilitar la comprensión de las reglas de negocio relacionadas con los contratos, los pagos y las cancelaciones.


<img width="1404" height="1336" alt="flujo_gym" src="https://github.com/user-attachments/assets/4ff8ba48-309e-4529-ab87-a8bb94b2477e" />

**Nota**: Este esquema es una representación simplificada del flujo. Las condiciones y reglas concretas de cada transición se detallan en los contratos correspondientes.

## 2. Contrato CT-01 · Sede–Socio

### 2.1. Historias relacionadas

- **US-01:** Registrar y gestionar las sedes del gimnasio.
- **US-03:** Registrar nuevos socios.

### 2.2. Objetivo del contrato

Establecer la estructura de datos y la relación entre la entidad `Sede` y la entidad `Socio`.

Cada socio tendrá una única sede de referencia en la primera versión del sistema. La sede se identificará mediante su identificador interno `sede_id`.

La primera versión contempla una única sede operativa, aunque el modelo de datos permitirá incorporar otras sedes en una futura ampliación.

### 2.3. Entidad `Sede`

| Campo | Descripción | Tipo propuesto | Obligatorio |
|---|---|---|---|
| `sede_id` | Identificador interno de la sede. | Entero autogenerado | Sí |
| `nombre` | Nombre de la sede. | Texto | Sí |
| `direccion` | Dirección física de la sede. | Texto | Sí |
| `ciudad` | Ciudad donde se encuentra. | Texto | Sí |
| `correo de contacto` | email. | Texto | Sí |
| `teléfono` | Teléfono. | Texto | Sí |

**Propuesta de concreción:** los datos de contacto podrían separarse en `telefono` y `correo_electronico`, en lugar de almacenarse en un único campo genérico. Esto facilitaría su validación y utilización.

### 2.4. Entidad `Socio`

| Campo | Descripción | Tipo propuesto | Obligatorio |
|---|---|---|---|
| `socio_id` | Identificador interno del socio. | Entero autogenerado | Sí |
| `nombre` | Nombre del socio. | Texto | Sí |
| `apellidos` | Apellidos del socio. | Texto | Sí |
| `nif_nie` | Documento identificativo del socio. | Texto | Sí |
| `fecha_nacimiento` | Fecha de nacimiento. | Fecha | Sí |
| `telefono` | Teléfono de contacto. | Texto | No |
| `correo_electronico` | Correo electrónico. | Texto / Email | Sí |
| `direccion` | Dirección del socio. | Texto | Según propuesta |
| `sede_id` | Identificador de la sede de referencia. | Clave foránea | Sí |

**Reglas propuestas:**

- `socio_id` será el identificador interno del socio.
- `nif_nie` será único y podrá utilizarse para localizar al socio.
- Las relaciones con otras entidades utilizarán `socio_id`, no el NIF/NIE.
- La modificación de los datos personales no cambiará `socio_id`.
- La sede de referencia se almacenará mediante `sede_id`.

**Justificación del identificador interno**

Se utilizará `socio_id` como identificador interno y clave primaria de la entidad `Socio`, en lugar de utilizar el NIF/NIE como identificador principal.

Esta decisión permite:

- **Desacoplar la identificación interna de los datos personales:** el funcionamiento del sistema no depende de un documento identificativo.
- **Mantener una referencia estable:** si se corrige o modifica el NIF/NIE, las relaciones con otras entidades no necesitan actualizarse.
- **Evitar exponer datos personales:** las relaciones y referencias internas no necesitan utilizar el NIF/NIE.
- **Facilitar futuras ampliaciones:** el sistema puede mantener su estructura interna aunque cambien los criterios de identificación de los socios.

El NIF/NIE seguirá siendo un dato obligatorio y único, y podrá utilizarse para localizar al socio, pero no sustituirá a `socio_id` en las relaciones entre entidades.

### 2.5. Relación entre las entidades

**Cardinalidad propuesta: 1:N**

- Una sede puede tener asociados varios socios.
- Cada socio estará asociado a una única sede en la primera versión.
- La relación se establecerá mediante `Socio.sede_id`, que referencia a `Sede.sede_id`.

La relación se implementará mediante una clave foránea en la entidad `Socio`.

### 2.6. Reglas de integridad

1. No se podrá registrar un socio asociado a una sede inexistente.
2. No se podrá registrar más de un socio con el mismo NIF/NIE.
3. No se utilizará el NIF/NIE como clave primaria ni como referencia de otras entidades.
4. La eliminación de una sede no deberá provocar la pérdida de los socios ni de su información histórica.
5. La modificación de la información de una sede no deberá alterar los identificadores de los socios asociados.

**Propuesta para la eliminación de sedes:** utilizar eliminación protegida cuando existan socios relacionados. La sede no podrá eliminarse mientras tenga registros dependientes. Esta regla evita perder referencias históricas.

### 2.7. Consideraciones para el desarrollo paralelo

US-01 y US-03 pueden desarrollarse en ramas independientes.

Para ello:

- Ambas historias utilizarán los identificadores y campos definidos en este contrato.
- US-03 podrá utilizar datos de prueba de una sede que respeten la estructura acordada.
- La implementación de US-03 no tendrá que esperar a que US-01 esté terminada para comenzar.
- La integración de la clave foránea real requerirá que el modelo `Sede` esté disponible en `develop`.
- Las migraciones deberán coordinarse para que la tabla de sedes exista antes de aplicar la migración que establece la relación desde socios.

**Condición de integración:** disponer del modelo y la migración de `Sede` integrados en `develop`.

**Condición de validación:** comprobar el registro de un socio asociado a una sede existente y los casos de referencia inexistente y NIF/NIE duplicado.

### 2.8. Aspectos técnicos que se proponen concretar

- Utilizar los tipos de Django adecuados para identificadores, fechas, textos y correo electrónico.
- Utilizar una restricción de unicidad para `nif_nie`.
- Definir límites de longitud razonables para los campos de texto.
- Normalizar los espacios y el formato del NIF/NIE antes de comprobar duplicados.
- Utilizar una clave foránea obligatoria desde `Socio` hacia `Sede`.
- Evitar la eliminación en cascada de sedes con socios relacionados.

### 2.9. Aspectos abiertos a comentarios

Las siguientes propuestas se dejan expresamente abiertas a observaciones del equipo:

1. Considerar obligatorios nombre, apellidos, NIF/NIE, fecha de nacimiento y correo del socio.
2. Considerar teléfono y dirección como datos opcionales, salvo que los criterios funcionales indiquen lo contrario.
3. Utilizar identificadores enteros autogenerados.
4. Aplicar eliminación protegida para sedes con socios relacionados.
5. Concretar los límites de longitud y validaciones de los campos.

### 2.10. Historias que utilizan este contrato

| Historia | Utilización |
|---|---|
| US-01 | Crear, consultar y modificar sedes. |
| US-03 | Registrar socios y asociarlos a una sede. |
| US-07 | Utilizar el socio y la sede de formalización de una contratación. |
| US-22 | Conservar la relación del socio con su sede al darlo de baja. |

Las historias US-07 y US-22 utilizan indirectamente las estructuras definidas en este contrato a través de sus relaciones con `Socio`.

---

# 3. Contrato CT-02 · Plan de cuotas


## 3.1. Historias relacionadas

- **US-02** Crear y gestionar planes de cuotas. 
- **US-07** Asignar un plan de cuotas a un socio.


## 3.2 Objetivo del contrato

Definir la información, las reglas de negocio y las relaciones necesarias para gestionar los planes de cuotas que ofrece el gimnasio.

Un plan de cuotas representa una modalidad comercial que el gimnasio pone a disposición de sus socios. Establece unas condiciones generales de contratación, principalmente su duración y precio.

El plan es independiente de cada contratación concreta: un mismo plan puede ser utilizado por distintos socios, pero cada contratación tendrá sus propias fechas, estado y condiciones económicas registradas.

### 3.3. Entidad Plan_Cuota

La entidad `Plan_Cuota` almacenará las modalidades comerciales disponibles para contratar los servicios del gimnasio.

Cada plan tendrá un identificador interno que permitirá relacionarlo con las contrataciones sin depender de su nombre o de sus condiciones comerciales.

#### Atributos propuestos

| Campo | Tipo lógico | Obligatorio | Descripción |
|---|---|---|---|
| `plan_cuota_id` | Entero autogenerado | Sí | Identificador único del plan. Clave primaria. |
| `nombre` | Texto | Sí | Nombre comercial del plan. |
| `duracion_meses` | Entero | Sí | Duración del servicio contratado, expresada en meses. |
| `precio` | Decimal (10, 2) | Sí | Precio final correspondiente a la modalidad de pago del plan, expresado en euros. |
| `frecuencia_pago` | Texto / elección controlada | Sí | Indica si el importe se abona mensualmente o mediante un único pago. |
| `activo` | Booleano | Sí | Indica si el plan está disponible para nuevas contrataciones. |


#### Criterios para los atributos

- **`plan_cuota_id`:** será un identificador interno, independiente del nombre comercial. Se utilizará como referencia desde las contrataciones.
- **`nombre`:** permitirá identificar fácilmente la modalidad ofrecida. Se propone que no existan dos planes con el mismo nombre.
- **`duracion_meses`:** se almacenará como un número entero de meses, evitando guardar expresiones de texto como «mensual» o «trimestral» como duración.
- **`frecuencia_pago`:** permitirá distinguir los planes cuyo importe se abona mediante pagos mensuales de aquellos cuyo importe se satisface en un único pago. Esta condición formará parte de la modalidad comercial ofrecida.
- **`precio`:** representará el precio final de la modalidad de pago seleccionada. Por tanto, podrán existir planes con la misma duración, pero con distinta frecuencia de pago y diferente precio final.
- **`activo`:** permitirá retirar un plan de la oferta comercial sin eliminarlo de la base de datos ni romper las contrataciones históricas que lo utilicen.

### 3.4. Modalidades de cuotas

Como propuesta inicial, se establecen tres modalidades:

| Nombre comercial | `duracion_meses` |
|---|---:|
| Mensual | 1 |
| Trimestral | 3 |
| Anual | 12 |

Estas modalidades representan la duración total del servicio contratado y no necesariamente la frecuencia con la que se realizan los pagos.

La duración contratada se mantendrá independiente del calendario de pagos. Por ejemplo, una contratación trimestral tendrá una vigencia de tres meses desde su fecha de inicio, aunque el importe se abone mediante pagos mensuales.

La duración se almacenará en meses para facilitar los cálculos de vigencia de las contrataciones y permitir incorporar otras duraciones en el futuro sin modificar la estructura de la entidad.

Para una misma duración podrán ofrecerse distintas modalidades comerciales según la frecuencia de pago:

- **Pago mensual:** el importe se abonará mediante pagos correspondientes a los periodos mensuales establecidos.
- **Pago único:** el importe total de la modalidad contratada se abonará en una sola operación.

Cada combinación de duración y frecuencia de pago se registrará como un plan diferenciado, con su propio precio final.

La definición de las obligaciones, los periodos y las condiciones de registro de los pagos se desarrollará en CT-04 · Contratación–Pago.

### 3.5. Reglas de negocio

#### 3.5.1. Creación de planes

- El sistema permitirá crear nuevos planes de cuotas.
- Todo plan deberá tener nombre, duración, precio y frecuencia de pago.
- La duración deberá ser un número entero positivo.
- El precio deberá ser un importe positivo, con un máximo de dos posiciones decimales.
- El plan se creará inicialmente como activo.
- El nombre del plan no podrá estar duplicado.

#### 3.5.2. Disponibilidad de los planes

- Solo los planes activos podrán seleccionarse para realizar nuevas contrataciones.
- Los planes inactivos permanecerán almacenados para conservar la trazabilidad de las contrataciones anteriores.
- La desactivación de un plan no modificará ni cancelará las contrataciones que ya estén asociadas a él.
- Las contrataciones anteriores seguirán pudiendo consultarse aunque su plan esté inactivo.

#### 3.5.3. Modificación de planes

Se propone distinguir entre modificaciones de información y cambios en las condiciones comerciales.

- Un plan podrá modificarse mientras no haya sido utilizado en ninguna contratación.
- Una vez que el plan tenga contrataciones asociadas, no se modificarán sus condiciones comerciales originales (duración y precio).
- Si el gimnasio desea ofrecer un precio o una duración diferente, se creará un nuevo plan y, cuando corresponda, se desactivará el anterior.
- La modificación del nombre o la desactivación de un plan ya utilizado deberá preservar la información histórica de las contrataciones.

Este criterio evita que una modificación posterior de la oferta comercial altere las condiciones bajo las que un socio contrató anteriormente.

#### 3.5.4. Eliminación de planes

Se propone aplicar las siguientes reglas:

- Un plan que todavía no haya sido utilizado en ninguna contratación podrá eliminarse si no existen referencias asociadas.
- Un plan que tenga contrataciones relacionadas no se eliminará físicamente.
- En ese caso, se utilizará la desactivación para impedir nuevas contrataciones, conservando el registro y sus relaciones históricas.

La desactivación será, por tanto, el mecanismo habitual para retirar planes de la oferta comercial.

### 3.6. Relación con otras entidades

#### 3.6.1. Plan_Cuota – Contratación

Un plan podrá estar asociado a muchas contrataciones, pero cada contratación corresponderá a un único plan.

**Cardinalidad propuesta:**

- `Plan_Cuota`: 1
- `Contratacion`: 0..N

La relación se establecerá mediante `plan_cuota_id`, que actuará como clave foránea en la entidad `Contratacion`.

La contratación utilizará el identificador interno del plan, sin duplicar la información general de la entidad.

**Interpretación de la cardinalidad**

La relación se define como `Plan_Cuota (1) — (0..N) Contratación`, teniendo en cuenta la participación de cada entidad:

- **Desde PlanCuota hacia Contratación (0..N):** un plan puede no estar asociado todavía a ninguna contratación, por ejemplo, cuando acaba de crearse y aún no ha sido seleccionado por ningún socio. También puede estar asociado a una o varias contrataciones.
- **Desde Contratación hacia Plan_Cuota (1):** cada contratación debe estar asociada obligatoriamente a un único plan existente, ya que sus condiciones comerciales determinan la duración y el precio de referencia de la contratación.

Por tanto, la participación es opcional para `Plan_Cuota` y obligatoria para `Contratación`. Esto permite crear y mantener planes disponibles antes de que sean contratados, sin permitir contrataciones que no tengan un plan asociado.


#### 3.6.2. Conservación de las condiciones contratadas

Para preservar la información histórica, se propone que la contratación conserve una referencia al plan original y registre también las condiciones económicas aplicables en el momento de formalizarla.

En particular, deberá conservarse el precio acordado en esa contratación, de manera que:

- Un cambio posterior en la oferta comercial no modifique el importe histórico.
- Una modificación o desactivación del plan no altere las contrataciones existentes.
- Sea posible consultar las condiciones económicas de una contratación anterior.

La definición concreta de estos atributos corresponderá al contrato **CT-03 · Socio–Contratación**, donde se establecerán los datos propios de la contratación.

### 3.7. Relación con las sedes

Los planes de cuotas serán comunes a todas las sedes.

Por tanto:

- `Plan_Cuota` no tendrá una relación directa con `Sede`.
- No se incorporará el atributo `sede_id` a esta entidad.
- Una misma modalidad podrá contratarse desde cualquiera de las sedes.
- La sede donde se formalice cada contratación se registrará en la propia entidad `Contratacion`, mediante `sede_contratacion_id`.

Este criterio mantiene una oferta comercial común y evita duplicar planes por cada sede.

### 3.8. Operaciones funcionales

La historia US-02 contempla las siguientes operaciones:

| Operación | Descripción |
|---|---|
| Crear | Registrar un nuevo plan de cuotas. |
| Consultar | Obtener la información de un plan. |
| Listar | Consultar los planes disponibles, pudiendo distinguir los activos de los inactivos. |
| Modificar | Actualizar la información de un plan respetando las reglas de conservación histórica. |
| Activar / desactivar | Controlar la disponibilidad del plan para nuevas contrataciones. |

La eliminación física únicamente se permitirá cuando el plan no tenga contrataciones asociadas ni otras referencias que impidan su eliminación.

### 3.9. Validaciones y restricciones

Se proponen las siguientes validaciones:

| Campo o condición | Validación |
|---|---|
| `nombre` | Obligatorio, no vacío y único. |
| `duracion_meses` | Obligatorio, entero y mayor que cero. |
| `precio` | Obligatorio, decimal y mayor que cero, con dos posiciones decimales como máximo. |
| `frecuencia_pago` | Obligatoria y limitada a las modalidades de pago definidas. |
| `activo` | Obligatorio, valor booleano. |
| `plan_cuota_id` | Único, autogenerado y no modificable manualmente. |
| Contrataciones asociadas | No permitir la eliminación física de un plan referenciado. |
| Contratación de un plan | No permitir seleccionar un plan inactivo para una nueva contratación. |

Las restricciones deberán aplicarse en la lógica de negocio y, cuando corresponda, reforzarse mediante las restricciones del modelo y de la base de datos.

### 3.10. Criterios de integridad e histórico

- Cada contratación deberá referenciar un plan existente.
- No se permitirá contratar un plan que esté inactivo.
- La desactivación de un plan no eliminará sus contrataciones.
- La modificación de las condiciones comerciales no deberá alterar las condiciones económicas históricas.
- La eliminación física de un plan estará condicionada a que no existan contrataciones relacionadas.
- Los planes serán independientes de las sedes.

### 3.11. Coordinación y desarrollo

La historia US-02 puede desarrollarse de forma independiente y en paralelo con US-01 y US-03.

Para ello:

- Se utilizará el contrato CT-02 como referencia común de los atributos y reglas de `Plan_Cuota`.
- Se podrán utilizar datos de prueba para desarrollar y probar la entidad sin esperar a que otras historias estén integradas.
- La integración con US-07 requerirá que la entidad `Plan_Cuota` esté disponible en `develop` y que la contratación pueda referenciar un plan existente.
- La validación conjunta deberá comprobar que solo se puedan contratar planes activos y que las condiciones históricas se conserven.

### 3.12. Aspectos que deben mantenerse coherentes con otros contratos

- **CT-03 · Socio–Contratación:** deberá definir cómo se registra el precio acordado en cada contratación y cómo se conserva la referencia al plan original.
- **CT-04 · Contratación–Pago:** deberá utilizar las condiciones económicas registradas en la contratación como referencia para los pagos.
- **CT-05 · Contratación–Cancelación:** deberá conservar la información del plan y las condiciones originales aunque se cancele una contratación.



---
## 4. CT-03 · Socio–Contratación

### 4.1. Historias relacionadas

- **US-03 · Registrar nuevos socios:** proporciona la entidad `socio` a la que se asociarán las contrataciones.
- **US-07 · Asignar un plan de cuotas a un socio:** permite registrar una contratación vinculando un socio con un plan de cuotas y estableciendo sus condiciones y periodo de vigencia.
- **US-02 · Crear y gestionar planes de cuotas:** proporciona la entidad `plan_cuota` y sus condiciones comerciales.

### 4.2. Objetivo del contrato

Definir la información, las relaciones y las reglas de negocio necesarias para registrar las contrataciones de los socios del gimnasio.

Una contratación representa el acuerdo mediante el cual un socio adquiere una modalidad de servicio del gimnasio durante un periodo determinado y bajo unas condiciones económicas concretas.

Cada contratación debe identificar:

- El socio que adquiere el servicio.
- El plan de cuotas seleccionado.
- La sede donde se formaliza la contratación.
- Las fechas que determinan su periodo de vigencia.
- Las condiciones comerciales aplicables en el momento de contratar.
- El estado en el que se encuentra la contratación.

La contratación constituye un registro independiente del socio y del plan. Esto permite conservar el historial de contrataciones de cada socio y mantener las condiciones originales de cada operación.

### 4.3. Entidad `contratacion`

La entidad `contratacion` almacenará cada operación mediante la que un socio adquiere un plan de cuotas.

#### Atributos propuestos

| Campo | Tipo lógico | Obligatorio | Descripción |
|---|---|---|---|
| `contratacion_id` | Entero autogenerado | Sí | Identificador único de la contratación. Clave primaria. |
| `socio_id` | Entero | Sí | Identificador del socio que realiza la contratación. Clave foránea. |
| `plan_cuota_id` | Entero | Sí | Identificador del plan seleccionado. Clave foránea. |
| `sede_contratacion_id` | Entero | Sí | Identificador de la sede donde se formaliza la contratación. Clave foránea. |
| `fecha_contratacion` | Fecha | Sí | Fecha en la que se formaliza la contratación. |
| `fecha_inicio` | Fecha | Sí | Fecha a partir de la cual comienza la vigencia del servicio. |
| `fecha_fin` | Fecha | Sí | Fecha en la que finaliza la vigencia del servicio. |
| `nombre_plan_contratado` | Texto | Sí | Nombre comercial del plan en el momento de la contratación. |
| `duracion_meses_contratada` | Entero | Sí | Duración del plan en el momento de la contratación. |
| `precio_contratado` | Decimal (10, 2) | Sí | Precio acordado para esa contratación, expresado en euros. |
| `frecuencia_pago_contratada` | Texto / elección controlada | Sí | Frecuencia de pago acordada en el momento de la contratación. |
| `estado` | Texto / elección controlada | Sí | Situación actual de la contratación. |

#### Criterios para los atributos

- **`contratacion_id`:** será un identificador interno, autogenerado y único. Permitirá identificar cada contratación sin depender del socio, del plan o de sus fechas.
- **`socio_id`:** identificará al socio titular de la contratación. Se utilizará su identificador interno, no el NIF/NIE ni otros datos personales.
- **`plan_cuota_id`:** identificará el plan seleccionado. La contratación conservará la referencia al plan original.
- **`sede_contratacion_id`:** identificará la sede donde se formaliza la operación. No debe confundirse con la sede habitual asociada al socio mediante `sede_id`.
- **`fecha_contratacion`:** registrará cuándo se formalizó el acuerdo, independientemente de cuándo comience a disfrutarse el servicio.
- **`fecha_inicio` y `fecha_fin`:** delimitarán el periodo durante el que el socio tiene derecho a utilizar los servicios incluidos en la contratación.
- **`nombre_plan_contratado`, `duracion_meses_contratada` y `precio_contratado`:** conservarán una copia de las condiciones comerciales del plan en el momento de contratar. Estos datos históricos no se modificarán si posteriormente cambia la oferta comercial.
- **`frecuencia_pago_contratada`:** conservará la frecuencia de pago seleccionada al formalizar la contratación. Este dato permitirá mantener las condiciones originales aunque posteriormente se modifique o desactive el plan de cuotas.
- **`estado`:** permitirá conocer la situación de la contratación y controlar las operaciones que pueden realizarse sobre ella.

### 4.4. Conservación de las condiciones de contratación

La contratación debe conservar las condiciones comerciales que el socio aceptó en el momento de formalizarla.

Por este motivo, aunque se mantenga la relación con `plan_cuota` mediante `plan_cuota_id`, también se registrarán en `contratacion` los siguientes datos:

- `nombre_plan_contratado`
- `duracion_meses_contratada`
- `precio_contratado`
- `frecuencia_pago_contratada`

Estos atributos constituyen una fotografía de las condiciones del plan en el momento de la operación.

Se aplicarán las siguientes reglas:

- Los datos históricos de la contratación no se actualizarán cuando se modifique el catálogo de planes.
- Si se modifica el precio de un plan para futuras contrataciones, las anteriores conservarán su `precio_contratado`.
- Si se cambia el nombre comercial de un plan, las contrataciones anteriores conservarán `nombre_plan_contratado`.
- La duración registrada en la contratación será la que se utilizará para determinar su periodo de vigencia.
- La frecuencia de pago registrada en la contratación no se modificará cuando cambien las condiciones comerciales del plan original.
- La desactivación de un plan no afectará a las contrataciones que ya estén asociadas a él.

La información original del plan seguirá disponible mediante su relación, mientras que los atributos de la contratación permitirán consultar las condiciones concretas de cada operación.

### 4.5. Relaciones con otras entidades

#### 4.5.1. Socio – Contratación

Un socio puede tener distintas contrataciones a lo largo del tiempo. Cada contratación pertenece obligatoriamente a un único socio.

**Cardinalidad propuesta:**

- Desde `socio` hacia `contratacion`: `1 a 0..N`.
- Desde `contratacion` hacia `socio`: `0..N a 1`.

**Interpretación:**

- Un socio puede estar registrado aunque todavía no haya contratado ningún plan.
- Un socio puede acumular varias contrataciones a lo largo de su relación con el gimnasio.
- Cada contratación debe estar asociada a un único socio existente.

La relación se establecerá mediante `socio_id`, que actuará como clave foránea en `contratacion`.

#### 4.5.2. Plan_Cuota – Contratación

Un plan puede utilizarse en distintas contrataciones. Cada contratación debe corresponder a un único plan.

**Cardinalidad propuesta:**

- Desde `plan_cuota` hacia `contratacion`: `1 a 0..N`.
- Desde `contratacion` hacia `plan_cuota`: `0..N a 1`.

**Interpretación:**

- Un plan puede existir sin que ningún socio lo haya contratado todavía.
- Un mismo plan puede ser utilizado por muchos socios.
- Cada contratación debe referenciar un único plan existente.

La relación se establecerá mediante `plan_cuota_id`, que actuará como clave foránea en `contratacion`.

#### 4.5.3. Sede – Contratación

Una sede puede formalizar muchas contrataciones. Cada contratación debe registrar una única sede donde se realizó la operación.

**Cardinalidad propuesta:**

- Desde `sede` hacia `contratacion`: `1 a 0..N`.
- Desde `contratacion` hacia `sede`: `0..N a 1`.

**Interpretación:**

- Una sede puede existir aunque todavía no haya formalizado contrataciones.
- Una sede puede registrar numerosas contrataciones.
- Cada contratación debe identificar la sede donde se formalizó.

La relación se establecerá mediante `sede_contratacion_id`, que actuará como clave foránea en `contratacion`.

Esta relación es independiente de `socio.sede_id`, que identifica la sede a la que está asociado el socio. Ambas sedes pueden coincidir, pero no se debe asumir que siempre será así.

### 4.6. Fechas y periodo de vigencia

Se diferenciarán tres fechas para representar correctamente el ciclo de una contratación:

- **`fecha_contratacion`:** día en que se formaliza el acuerdo.
- **`fecha_inicio`:** día en que comienza el periodo de vigencia.
- **`fecha_fin`:** último día incluido en el periodo de vigencia.

Se establecen los siguientes criterios:

- La fecha de contratación no podrá ser posterior a la fecha de inicio.
- La fecha de inicio podrá ser la misma fecha de formalización o una fecha futura elegida para comenzar el servicio.
- La duración de la contratación deberá corresponder con `duracion_meses_contratada`.
- El periodo de vigencia se calculará tomando como referencia la fecha de inicio y la duración contratada.
- La fecha de fin se conservará en el registro para facilitar las consultas y validaciones posteriores.

---
La fecha de inicio podrá coincidir con la fecha de formalización o ser una fecha futura elegida para comenzar el servicio.

Cuando la fecha de inicio sea posterior a la fecha de contratación, la contratación permanecerá en estado `pendiente_inicio` una vez satisfecha la obligación económica inicial correspondiente.

La duración de la contratación se calculará siempre a partir de `fecha_inicio` y `duracion_meses_contratada`, independientemente de la frecuencia de pago seleccionada.

El cálculo de los periodos económicos y de los posibles importes proporcionales se desarrollará en CT-04 · Contratación–Pago.

La suspensión temporal del acceso por impago no interrumpirá ni ampliará el periodo de vigencia de la contratación. La fecha de fin original se mantendrá aunque la contratación haya permanecido en estado `suspendida`.


### 4.7. Estados de la contratación

Se propone utilizar los siguientes estados para representar el ciclo de vida de una contratación:

| Estado | Descripción |
|---|---|
| `pendiente_pago` | Contratación registrada, pero todavía sin un pago confirmado. |
| `pendiente_inicio` | El pago ha sido confirmado, pero la fecha de inicio todavía no ha llegado. |
| `activa` | La contratación está pagada y se encuentra dentro de su periodo de vigencia. |
| `suspendida` | La contratación sigue dentro de su periodo de vigencia, pero el socio no puede acceder al gimnasio por tener un pago pendiente fuera del plazo establecido. |
| `vencida` | El periodo de vigencia ha finalizado. |
| `cancelada` | La contratación ha sido cancelada y no puede utilizarse para acceder a los servicios. |

#### Transiciones propuestas

1. Al crear una contratación, su estado inicial será `pendiente_pago`.

2. Cuando se confirme el pago inicial:
   - Si la fecha de inicio todavía no ha llegado, pasará a `pendiente_inicio`.
   - Si la fecha de inicio ya ha llegado y la contratación está dentro de su periodo de vigencia, pasará a `activa`.

3. Cuando llegue la fecha de inicio de una contratación que haya satisfecho la obligación económica inicial y esté pendiente de inicio, pasará a `activa`.

4. Durante la vigencia de la contratación, el estado dependerá también del cumplimiento de las obligaciones de pago:
   - Si el socio está al corriente de pago, la contratación podrá permanecer en `activa`.
   - Si existe una obligación de pago pendiente, se aplicará el plazo establecido en CT-04.
   - Si finaliza dicho plazo sin que se haya satisfecho la obligación correspondiente, la contratación pasará a `suspendida`.
   - Cuando se regularice el pago pendiente, podrá recuperar el estado `activa`, siempre que continúe dentro de su periodo de vigencia.

5. Cuando finalice el periodo de vigencia, la contratación pasará a `vencida`, independientemente de que anteriormente haya estado activa o suspendida.

6. Si se cancela la contratación, pasará a `cancelada`, de acuerdo con las condiciones establecidas en CT-05.

La gestión de las obligaciones económicas y de las transiciones relacionadas con los pagos se desarrollará en CT-04 · Contratación–Pago.


### 4.8. Reglas de negocio

#### 4.8.1. Registro de una contratación

- Toda contratación deberá estar asociada a un socio existente.
- Toda contratación deberá referenciar un plan existente.
- Toda contratación deberá identificar la sede donde se formaliza.
- No se permitirá registrar una contratación con un plan inactivo.
- El estado inicial será `pendiente_pago`.
- Las condiciones comerciales del plan se copiarán al registro de contratación para conservar el histórico.

#### 4.8.2. Contrataciones de un mismo socio

- Un socio podrá tener varias contrataciones a lo largo del tiempo.
- Se conservará el histórico de todas sus contrataciones.
- No se permitirá que un mismo socio tenga dos contrataciones no canceladas con periodos de vigencia que se solapen.
- Se permitirá registrar una nueva contratación con una fecha de inicio posterior a la finalización de la anterior.
- La existencia de una contratación anterior no impedirá que el socio contrate otro plan en el futuro.

Esta regla evita duplicidades y periodos de cobertura simultáneos no previstos en el funcionamiento ordinario del gimnasio.

#### 4.8.3. Modificación de una contratación

- Las condiciones comerciales registradas en una contratación no se modificarán por cambios posteriores en el plan.
- Una vez formalizada, no se permitirá cambiar libremente el socio, el plan o la sede de contratación.
- Las correcciones justificadas de datos administrativos deberán conservar la integridad del histórico.
- Las modificaciones que afecten a la vigencia o al estado deberán respetar las reglas de negocio y las operaciones específicas de pago y cancelación.

#### 4.8.4. Conservación histórica

- Las contrataciones no se eliminarán físicamente como parte de las operaciones ordinarias.
- Las contrataciones vencidas y canceladas permanecerán disponibles para consulta.
- Los pagos asociados a una contratación deberán conservar su relación histórica.
- La baja de un socio no eliminará sus contrataciones ni sus registros relacionados.

#### 4.8.5. Suspensión y recuperación del acceso

- La suspensión no finalizará ni cancelará la contratación.
- La contratación conservará sus fechas originales de inicio y fin.
- La suspensión se aplicará cuando exista un pago pendiente una vez finalizado el plazo establecido para realizarlo.
- Mientras la contratación esté suspendida, el socio no podrá utilizar los servicios del gimnasio.
- Cuando se complete el pago pendiente, se podrá recuperar el estado `activa`, siempre que la fecha actual esté dentro del periodo de vigencia y la contratación no esté cancelada.
- La suspensión no ampliará el periodo de vigencia ni generará días adicionales de servicio.
- Si se alcanza la fecha de fin durante una suspensión, la contratación pasará a `vencida`.

### 4.9. Validaciones y restricciones

| Campo o condición | Validación |
|---|---|
| `contratacion_id` | Único, autogenerado y no modificable manualmente. |
| `socio_id` | Obligatorio y debe corresponder a un socio existente. |
| `plan_cuota_id` | Obligatorio y debe corresponder a un plan existente y activo en el momento de contratar. |
| `sede_contratacion_id` | Obligatorio y debe corresponder a una sede existente. |
| `fecha_contratacion` | Obligatoria y no posterior a `fecha_inicio`. |
| `fecha_inicio` | Obligatoria y anterior a `fecha_fin`. |
| `fecha_fin` | Obligatoria y coherente con la duración contratada. |
| `nombre_plan_contratado` | Obligatorio; conserva el nombre comercial del plan en el momento de la contratación. |
| `duracion_meses_contratada` | Obligatoria y mayor que cero. |
| `precio_contratado` | Obligatorio, decimal positivo y con un máximo de dos posiciones decimales. |
| `estado` | Obligatorio y limitado a `pendiente_pago`, `pendiente_inicio`, `activa`, `suspendida`, `vencida` o `cancelada`. |
| `frecuencia_pago_contratada` | Obligatoria y coherente con la modalidad seleccionada en el momento de la contratación. |
| Estado `suspendida` | Solo podrá aplicarse durante la vigencia de la contratación cuando exista una obligación de pago vencida sin satisfacer. |
| Solapamiento de vigencias | No se permitirá que un mismo socio tenga dos contrataciones con periodos de vigencia coincidentes. Antes de registrar una nueva contratación, el sistema deberá comprobar que su periodo, comprendido entre `fecha_inicio` y `fecha_fin`, no se solape con el de otra contratación del mismo socio que no haya sido cancelada. Se permitirá formalizar una nueva contratación antes de que finalice la anterior, siempre que su fecha de inicio sea posterior a la fecha de fin de la contratación vigente. |

### 4.10. Integridad y conservación de relaciones

- Una contratación no podrá existir sin un socio asociado.
- Una contratación no podrá existir sin un plan de cuotas asociado.
- Una contratación no podrá existir sin una sede de formalización.
- No se permitirá eliminar físicamente un socio, plan o sede si existen contrataciones relacionadas que deban conservarse.
- Las relaciones se mantendrán mediante identificadores internos, sin duplicar los datos personales del socio ni la información completa del plan o de la sede.
- La baja de un socio, la desactivación de un plan o la retirada de una sede no deberán destruir el histórico de contrataciones.

### 4.11. Coordinación y desarrollo

La historia US-07 puede desarrollarse en paralelo con US-01, US-02 y US-03 si se han definido previamente los contratos de datos necesarios.

Para ello:

- Se utilizará CT-01 para conocer la estructura de `socio` y `sede`.
- Se utilizará CT-02 para conocer la estructura de `plan_cuota` y sus condiciones comerciales.
- Se utilizará CT-03 para implementar la entidad `contratacion` y sus relaciones.
- Se podrán utilizar datos de prueba para desarrollar y probar la contratación sin esperar a que todas las historias estén integradas.
- La integración requerirá que las entidades relacionadas estén disponibles en `develop`.
- Las pruebas conjuntas deberán comprobar la asociación correcta del socio, el plan y la sede, así como la conservación de las condiciones comerciales y las transiciones de estado.

### 4.12. Contratos relacionados

- **CT-01 · Sede–Socio:** define la información del socio y su relación con la sede habitual.
- **CT-02 · Plan_Cuota:** define las condiciones comerciales del plan que se seleccionará en la contratación.
- **CT-04 · Contratación–Pago:** definirá cómo se registran los pagos y cómo afectan al estado de la contratación.
- **CT-05 · Contratación–Cancelación:** definirá las condiciones y el registro de las cancelaciones.
- **CT-06 · Socio–Baja:** definirá cómo afecta la baja de un socio a sus contrataciones y al resto de su información histórica.

---
## 5. CT-04 · Contratación–Pago

### 5.1. Historias relacionadas

- **US-08 · Registrar el pago de una cuota:** permite registrar los pagos realizados por los socios y actualizar el estado de la contratación cuando se cumplan las condiciones correspondientes.
- **US-07 · Asignar un plan de cuotas a un socio:** proporciona la entidad `contratacion` sobre la que se registrarán los pagos.
- **CT-03 · Socio–Contratación:** define la información de la contratación, su importe acordado y sus estados.

### 5.2. Objetivo del contrato

Definir la información, las relaciones y las reglas de negocio necesarias para registrar los pagos asociados a las contrataciones de los socios.

Un pago representa una cantidad de dinero abonada para satisfacer una obligación económica correspondiente a una contratación concreta.

Cada pago deberá estar asociado a una contratación existente. El socio se identificará indirectamente a través de dicha contratación, evitando duplicar su información personal en el registro del pago.

El sistema deberá conservar el historial de los pagos realizados y permitir identificar qué periodo de la contratación cubre cada operación.

La frecuencia de pago dependerá de las condiciones comerciales registradas en la contratación. Por tanto, una contratación podrá generar una única obligación económica o varias obligaciones correspondientes a distintos periodos.

La duración de la contratación y la frecuencia de pago serán independientes. El sistema deberá controlar los pagos sin modificar las fechas originales de vigencia del servicio.

La confirmación de los pagos podrá modificar el estado de la contratación, teniendo en cuenta tanto el importe abonado como las fechas de vigencia definidas en CT-03.

El registro de pagos deberá permitir comprobar el cumplimiento de las obligaciones económicas correspondientes a los periodos de pago de una contratación.


### 5.3. Entidad `pago`

La entidad `pago` almacenará cada operación de pago registrada para una contratación.

#### Atributos propuestos

| Campo | Tipo lógico | Obligatorio | Descripción |
|---|---|---|---|
| `pago_id` | Entero autogenerado | Sí | Identificador único del pago. Clave primaria. |
| `contratacion_id` | Entero | Sí | Identificador de la contratación a la que corresponde el pago. Clave foránea. |
| `importe_abonado` | Decimal (10, 2) | Sí | Cantidad abonada en esa operación, expresada en euros. |
| `fecha_pago` | Fecha | Sí | Fecha en la que se realizó el pago. |
| `periodo_inicio` | Fecha | Sí | Fecha inicial del periodo económico al que se aplica el pago. |
| `periodo_fin` | Fecha | Sí | Fecha final del periodo económico al que se aplica el pago. |

#### Criterios para los atributos

- **`pago_id`:** será un identificador interno, autogenerado y único.
- **`contratacion_id`:** permitirá identificar la contratación a la que corresponde el pago. No se almacenará directamente `socio_id`, ya que el socio puede obtenerse mediante la relación con `contratacion`.
- **`importe_abonado`:** registrará la cantidad correspondiente a esa operación concreta. Se utilizará un tipo decimal para evitar problemas de precisión con los importes económicos.
- **`fecha_pago`:** registrará cuándo se realizó el pago.
- **`periodo_inicio`:** identificará el primer día del periodo económico al que se aplica el pago.
- **`periodo_fin`:** identificará el último día del periodo económico al que se aplica el pago.

Cada registro representará un pago confirmado. Los intentos fallidos o las operaciones que no hayan llegado a confirmarse no se considerarán pagos registrados en el historial.

Cada registro representará un pago confirmado. Los intentos fallidos o las operaciones que no hayan llegado a confirmarse no se considerarán pagos registrados en el historial.

### 5.4. Relación con `contratacion`

Una contratación puede tener asociados distintos pagos, mientras que cada pago corresponde obligatoriamente a una única contratación.

**Cardinalidad propuesta:**

- Desde `contratacion` hacia `pago`: `1 a 0..N`.
- Desde `pago` hacia `contratacion`: `0..N a 1`.

**Interpretación:**

- Una contratación puede existir sin pagos asociados, por ejemplo, cuando acaba de formalizarse y todavía está pendiente de pago.
- Una contratación puede tener uno o varios pagos, si el importe se abona mediante distintas operaciones.
- Cada pago debe estar asociado a una única contratación existente.

La relación se establecerá mediante `contratacion_id`, que actuará como clave foránea en `pago`.

El socio asociado a cada pago se obtendrá a través de la contratación, sin duplicar su identificador ni sus datos personales.


### 5.5. Importe y liquidación de las obligaciones económicas

Las obligaciones económicas se determinarán de acuerdo con las condiciones comerciales registradas en la contratación y su frecuencia de pago.

Una contratación podrá tener una única obligación económica, cuando se haya seleccionado la modalidad de pago único, o varias obligaciones, cuando se haya seleccionado la modalidad de pago mensual.

Cada obligación corresponderá a un periodo económico concreto.

El sistema deberá determinar el importe que corresponde satisfacer en cada periodo y calcular cuánto se ha abonado mediante los pagos asociados a ese mismo periodo.

**Cálculo propuesto:**

`importe_pendiente_periodo = importe_obligacion - suma(importe_abonado del mismo periodo)`

Se aplicarán las siguientes reglas:

- Cada pago deberá tener un importe positivo.
- La suma de los pagos aplicados a una misma obligación no podrá superar el importe que corresponda satisfacer.
- Cuando el importe abonado alcance el importe de la obligación, esta se considerará satisfecha.
- Una obligación satisfecha no admitirá nuevos pagos, salvo que exista otra obligación pendiente correspondiente a un periodo diferente.
- Los pagos de periodos distintos deberán poder identificarse y calcularse de forma independiente.

El importe de referencia será el correspondiente a las condiciones económicas conservadas en la contratación, no el precio que tenga el plan en el momento de realizar el pago.


### 5.6. Estados de la contratación relacionados con el pago

El pago influirá en el estado de la contratación, pero no será el único factor que determine si está activa.

Se utilizarán los estados definidos en CT-03:

| Estado | Situación económica y temporal |
|---|---|
| `pendiente_pago` | La obligación económica inicial de la contratación todavía no se ha satisfecho. |
| `pendiente_inicio` | La obligación económica inicial está satisfecha, pero la fecha de inicio todavía no ha llegado. |
| `activa` | La contratación está vigente y al corriente de pago. |
| `suspendida` | La contratación sigue vigente, pero existe un pago pendiente fuera del plazo establecido. |
| `vencida` | El periodo de vigencia ha finalizado, independientemente de su situación económica anterior. |
| `cancelada` | La contratación ha sido cancelada. |

#### Reglas de actualización

1. Al registrar una contratación, su estado inicial será `pendiente_pago`.

2. Cuando se confirme la satisfacción de la obligación económica inicial:
   - Si la fecha de inicio todavía no ha llegado, la contratación pasará a `pendiente_inicio`.
   - Si la fecha de inicio ya ha llegado y la contratación continúa dentro de su periodo de vigencia, pasará a `activa`.

3. Cuando llegue la fecha de inicio de una contratación que haya satisfecho la obligación económica inicial y esté pendiente de inicio, pasará a `activa`.

4. Durante la vigencia de la contratación:
   - Si el socio está al corriente de pago, la contratación podrá permanecer en `activa`.
   - Si existe una obligación de pago pendiente, se aplicará el plazo establecido en las reglas de negocio.
   - Si finaliza el plazo sin que se haya satisfecho la obligación, la contratación pasará a `suspendida`.
   - Cuando se regularice el pago pendiente, podrá recuperar el estado `activa`, siempre que continúe dentro de su periodo de vigencia.

5. Cuando finalice el periodo de vigencia, la contratación pasará a `vencida`, incluso si anteriormente estaba suspendida.

6. Una contratación cancelada o vencida no podrá reactivarse mediante el registro de un nuevo pago.

El cambio de estado por el transcurso de las fechas deberá poder gestionarse mediante la lógica de negocio correspondiente, sin depender exclusivamente de que se registre un pago.


### 5.7. Reglas de negocio

#### 5.7.1. Registro de pagos

- Todo pago deberá estar asociado a una contratación existente.
- No se permitirá registrar pagos sin una contratación asociada.
- El importe abonado deberá ser mayor que cero.
- La fecha de pago será obligatoria.
- Cada operación confirmada generará un registro independiente.
- No se permitirá modificar el identificador de la contratación asociada una vez registrado el pago.

### 5.7.2. Modalidades de pago

El sistema contemplará dos modalidades de pago, definidas en el momento de formalizar la contratación:

- **Pago único:** el socio deberá abonar el importe total de la contratación en una única operación.
- **Pago mensual:** el socio deberá abonar una cuota por cada periodo mensual correspondiente a la vigencia de la contratación.

La modalidad seleccionada quedará registrada en la contratación mediante `frecuencia_pago_contratada` y determinará las obligaciones económicas que deberá satisfacer el socio.

Cada obligación económica deberá quedar satisfecha mediante un único pago. No se contemplará la división de una misma obligación en varios pagos parciales.


#### 5.7.3. Contrataciones y condiciones para registrar pagos

Se aplicarán las siguientes reglas:

- Una contratación `pendiente_pago` podrá recibir pagos correspondientes a su obligación económica inicial.
- Una contratación `pendiente_inicio` podrá recibir pagos correspondientes a las obligaciones pendientes según su modalidad de pago.
- Una contratación `activa` podrá recibir pagos cuando exista una obligación económica pendiente correspondiente a un periodo de la contratación.
- Una contratación `suspendida` podrá recibir pagos para regularizar las obligaciones pendientes.
- Una contratación `vencida` no permitirá registrar nuevos pagos.
- Una contratación `cancelada` no permitirá registrar nuevos pagos.

La satisfacción de una obligación económica no impedirá registrar pagos correspondientes a obligaciones posteriores, siempre que la contratación continúe vigente y no esté cancelada.

#### 5.7.4. Periodicidad y vencimiento de las obligaciones

Para las contrataciones con modalidad de pago mensual, se propone establecer las siguientes condiciones:

- Las obligaciones económicas correspondientes a los periodos mensuales completos tendrán como plazo ordinario de pago los días 1 a 5 de cada mes.
- Si una obligación no se ha satisfecho al finalizar el día 5, la contratación pasará a `suspendida` a partir del día 6.
- Cuando se registre el pago pendiente, la contratación podrá recuperar el estado `activa`, siempre que continúe dentro de su periodo de vigencia.
- La suspensión no modificará ni ampliará las fechas originales de vigencia de la contratación.
- Cuando finalice la vigencia, la contratación pasará a `vencida`, aunque existan obligaciones económicas pendientes.

#### 5.7.5. Cálculo de periodos proporcionales

Cuando la fecha de inicio de una contratación no coincida con el primer día de un mes natural, el primer periodo económico se calculará proporcionalmente desde la fecha de inicio hasta el último día de ese mes.

Los periodos intermedios corresponderán a meses naturales completos.

Si la fecha de finalización de la contratación no coincide con el último día de un mes natural, el último periodo también se calculará proporcionalmente hasta la fecha de fin de la contratación, ambos días incluidos.

El cálculo del importe proporcional tendrá en cuenta los días naturales del periodo y el importe mensual de referencia.

Los importes resultantes se redondearán a dos posiciones decimales.

La contratación mantendrá siempre las fechas y la duración de vigencia establecidas en CT-03. El prorrateo únicamente afectará al importe de las obligaciones económicas.

#### 5.7.6. Conservación del histórico

- Los pagos confirmados no se eliminarán físicamente como parte de las operaciones ordinarias.
- Cada pago conservará su fecha e importe originales.
- La cancelación de una contratación no eliminará los pagos asociados.
- Los pagos históricos no se modificarán cuando cambie el precio de un plan de cuotas.
- La consulta del historial deberá permitir identificar la contratación a la que corresponde cada pago.

#### 5.7.5. Plazos de pago y suspensión

- Los pagos correspondientes a los periodos mensuales deberán realizarse entre los días 1 y 5 del mes correspondiente.
- Si el pago no se ha completado al finalizar el día 5, la contratación pasará a `suspendida` a partir del día 6.
- Mientras la contratación esté suspendida, el socio no podrá acceder a los servicios del gimnasio.
- Cuando se registre el pago pendiente, la contratación podrá recuperar el estado `activa`, siempre que continúe vigente.
- La suspensión no modificará la fecha de fin de la contratación.
- Si la fecha de fin llega durante la suspensión, la contratación pasará a `vencida`.

#### 5.7.6. Primer periodo de pago

Cuando una contratación comience en una fecha distinta del primer día del mes, el primer pago se calculará proporcionalmente a los días de servicio incluidos desde la fecha de inicio hasta el último día de ese mes.

Los siguientes periodos de pago corresponderán a mensualidades completas, de acuerdo con las condiciones económicas del plan.

El cálculo proporcional deberá tener en cuenta el número real de días del mes correspondiente y el importe se expresará con dos posiciones decimales.

### 5.8. Validaciones y restricciones

| Campo o condición | Validación |
|---|---|
| `pago_id` | Único, autogenerado y no modificable manualmente. |
| `contratacion_id` | Obligatorio y debe corresponder a una contratación existente. |
| `importe_abonado` | Obligatorio, decimal positivo y con un máximo de dos posiciones decimales. |
| `fecha_pago` | Obligatoria y no podrá ser posterior a la fecha actual. |
| `periodo_inicio` | Obligatorio y deberá corresponder a un periodo de la contratación. |
| `periodo_fin` | Obligatorio y deberá ser igual o posterior a `periodo_inicio`, sin superar la vigencia de la contratación. |
| Contratación existente | Todo pago deberá estar asociado a una contratación existente. |
| Importe positivo | El importe abonado deberá ser mayor que cero. |
| Obligación económica | El pago deberá corresponder a una obligación económica generada por la contratación, según la modalidad de pago seleccionada. |
| Pago único por obligación | No se permitirá registrar más de un pago para una misma obligación económica. |
| Importe exacto | El importe abonado deberá coincidir con el importe total de la obligación económica correspondiente. No se admitirán pagos parciales ni importes superiores o inferiores. |
| Periodo de pago | `periodo_inicio` y `periodo_fin` deberán identificar correctamente el periodo cubierto por la obligación y estar comprendidos dentro de la vigencia de la contratación. |
| Estado de la contratación | Solo se permitirán pagos correspondientes a obligaciones pendientes de contrataciones que no estén canceladas ni vencidas. |
| Historial de pagos | Los pagos confirmados no podrán eliminarse ni modificarse, garantizando la conservación del historial económico. |

Las validaciones deberán realizarse en la lógica de negocio y reforzarse mediante las restricciones del modelo y de la base de datos cuando corresponda.

El cálculo de los importes satisfechos y pendientes deberá realizarse de forma consistente para evitar que dos operaciones simultáneas provoquen que se supere el importe de una misma obligación económica.

### 5.9. Integridad y conservación de relaciones

- Un pago no podrá existir sin una contratación asociada.
- La eliminación física de una contratación no deberá provocar la pérdida de los pagos históricos.
- La baja de un socio no eliminará los pagos asociados a sus contrataciones.
- La cancelación de una contratación conservará todos sus pagos.
- El historial económico deberá poder consultarse aunque el plan original esté inactivo o el socio haya sido dado de baja.

### 5.10. Coordinación y desarrollo

La historia US-08 puede desarrollarse en paralelo con US-07 si se ha definido previamente el contrato de datos de `contratacion`.

Para ello:

- Se utilizará CT-03 para conocer la estructura de `contratacion`, el importe contratado y sus estados.
- Se utilizará CT-04 para implementar la entidad `pago`, la identificación de los periodos económicos y las reglas de control de las obligaciones de pago.
- Se podrán utilizar contrataciones de prueba para desarrollar y probar los pagos sin esperar a la integración definitiva de US-07.
- La integración requerirá que `contratacion` esté disponible en `develop`.
- Las pruebas conjuntas deberán comprobar los pagos por periodo, la satisfacción de las obligaciones económicas, las transiciones de estado y la conservación del historial.

### 5.11. Contratos relacionados

- **CT-03 · Socio–Contratación:** define el importe contratado, las fechas de vigencia y los estados de la contratación.
- **CT-05 · Contratación–Cancelación:** define cómo se cancela una contratación y cómo se conservan los pagos asociados.
- **CT-06 · Socio–Baja:** define la conservación de los registros económicos cuando un socio causa baja.

---
## 6. CT-05 · Contratación–Cancelación

### 6.1. Historias relacionadas

- **US-21 · Cancelar una cuota:** permite cancelar una contratación concreta, registrar la fecha y el motivo de la cancelación y conservar el historial de la contratación y sus pagos.
- **US-07 · Asignar un plan de cuotas a un socio:** proporciona la entidad `contratacion` que será objeto de la cancelación.
- **US-08 · Registrar el pago de una cuota:** proporciona los pagos asociados a la contratación, que deberán conservarse después de cancelarla.
- **US-22 · Dar de baja a un socio:** define una operación diferente de la cancelación de una contratación. La baja de un socio no cancelará automáticamente sus contrataciones.

### 6.2. Objetivo del contrato

Definir la información y las reglas de negocio necesarias para cancelar una contratación concreta, conservando su información original y todos los registros económicos relacionados.

La cancelación representa la finalización anticipada de una contratación por una causa determinada, antes de que termine su periodo de vigencia o, cuando corresponda, antes de que llegue a comenzar.

La operación deberá:

- Identificar la contratación que se desea cancelar.
- Registrar la fecha en que se realiza la cancelación.
- Registrar el motivo por el que se cancela.
- Actualizar el estado de la contratación a `cancelada`.
- Conservar la contratación y los pagos que tenga asociados.
- Permitir consultar posteriormente la información de la cancelación.

La cancelación afectará exclusivamente a la contratación indicada. No implicará eliminar al socio, modificar su información personal ni cancelar automáticamente otras contrataciones que pueda tener.

### 6.3. Información de la cancelación

Se propone almacenar los datos de cancelación directamente en la entidad `contratacion`, ya que cada contratación solo podrá cancelarse una vez.

#### Atributos adicionales de `contratacion`

| Campo | Tipo lógico | Obligatorio | Descripción |
|---|---|---|---|
| `fecha_cancelacion` | Fecha | No | Fecha en la que se realiza la cancelación. |
| `motivo_cancelacion` | Texto / elección controlada | No | Motivo por el que se cancela la contratación. |
| `detalle_cancelacion` | Texto | No | Información adicional para explicar el motivo, cuando sea necesario. |

#### Criterios para los atributos

- **`fecha_cancelacion`:** se registrará cuando se realice la operación. Permanecerá vacía mientras la contratación no esté cancelada.
- **`motivo_cancelacion`:** permitirá clasificar las cancelaciones mediante categorías homogéneas.
- **`detalle_cancelacion`:** permitirá añadir información complementaria cuando la categoría seleccionada no sea suficiente para explicar el caso.

Los tres atributos estarán vinculados al estado de la contratación: solo deberán contener información cuando esta se encuentre en estado `cancelada`.

### 6.4. Motivos de cancelación

Para evitar que cada usuario registre los motivos de manera diferente, se propone utilizar un conjunto de categorías predefinidas.

| Código propuesto | Motivo | Descripción |
|---|---|---|
| `solicitud_socio` | Solicitud del socio | El socio solicita finalizar anticipadamente su contratación. |
| `error_administrativo` | Error administrativo | La contratación se registró por error o contiene una incidencia administrativa que requiere cancelarla. |
| `contratacion_duplicada` | Contratación duplicada | Se registró una contratación que duplica otra existente. |
| `cambio_plan` | Cambio de plan | Se cancela la contratación para registrar otra modalidad o unas condiciones diferentes. |
| `otro` | Otro motivo | Cualquier causa que no encaje en las categorías anteriores. |

#### Reglas para los motivos

- Cada cancelación deberá tener un motivo.
- El motivo se seleccionará entre las categorías disponibles.
- Cuando se seleccione `otro`, será obligatorio indicar `detalle_cancelacion`.
- El detalle podrá utilizarse también para ampliar información sobre las demás categorías, cuando sea necesario.
- El motivo y el detalle se conservarán como parte del histórico de la contratación.

Esta clasificación permitirá generar informes de cancelaciones sin depender de textos libres difíciles de agrupar.

### 6.5. Relación con `contratacion`

La cancelación se realizará sobre una contratación existente.

Se propone mantener la información de cancelación dentro de la propia entidad `contratacion`, sin crear una entidad independiente, ya que el alcance actual contempla una única cancelación por contratación.

La relación es, por tanto, directa: una contratación podrá estar cancelada o no estarlo.

**Interpretación:**

- Una contratación no cancelada no tendrá fecha ni motivo de cancelación.
- Una contratación cancelada tendrá una fecha y un motivo registrados.
- No se permitirá cancelar una misma contratación más de una vez.
- La cancelación no creará una nueva contratación ni modificará el identificador original.

### 6.6. Estados en los que se permite cancelar

De acuerdo con el ciclo de vida definido en CT-03, se propone permitir la cancelación de contrataciones que se encuentren en los siguientes estados:

| Estado actual | ¿Se permite cancelar? | Resultado |
|---|---|---|
| `pendiente_pago` | Sí | `cancelada` |
| `pendiente_inicio` | Sí | `cancelada` |
| `activa` | Sí | `cancelada` |
| `suspendida` | Sí | `cancelada` |
| `vencida` | No | Se conserva `vencida`. |
| `cancelada` | No | Se conserva `cancelada`. |

#### Interpretación

- Se podrá cancelar una contratación aunque todavía no se haya pagado.
- Se podrá cancelar una contratación pagada cuyo periodo de vigencia todavía no haya comenzado.
- Se podrá cancelar una contratación activa antes de que finalice su vigencia.
- Se podrá cancelar una contratación suspendida por incumplimiento de una obligación de pago, conservando el historial de la contratación y de los pagos realizados.
- No tendrá sentido cancelar una contratación que ya ha vencido, porque su periodo de servicio ha finalizado.
- Una contratación ya cancelada no podrá volver a cancelarse.

La cancelación de una contratación activa tendrá efecto desde el momento en que se registre la operación, dejando de estar disponible para el uso de los servicios del gimnasio.

### 6.7. Reglas de negocio

#### 6.7.1. Registro de la cancelación

- La cancelación deberá identificar una contratación existente mediante `contratacion_id`.
- Solo se permitirá cancelar contrataciones que estén en estados compatibles con la operación.
- La fecha de cancelación será obligatoria.
- El motivo de cancelación será obligatorio.
- El estado de la contratación pasará a `cancelada`.
- Se conservará la fecha de inicio y la fecha de fin originales de la contratación.
- No se modificará el socio, el plan ni la sede de formalización asociados a la contratación.

#### 6.7.2. Conservación de los pagos

La cancelación no supondrá la eliminación de los pagos registrados.

Se aplicarán las siguientes reglas:

- Los pagos anteriores a la cancelación permanecerán asociados a la contratación.
- Se conservarán los importes y fechas originales de cada pago.
- No se modificarán los pagos históricos como consecuencia de la cancelación.
- No se permitirá registrar nuevos pagos para una contratación cancelada.
- El importe pagado y la información económica histórica seguirán disponibles para consulta.

La cancelación de una contratación no implica automáticamente la devolución del dinero abonado.

La gestión de posibles devoluciones, reembolsos o ajustes económicos queda fuera del alcance definido para US-21 y deberá tratarse como una operación independiente si se incorpora en el futuro.

#### 6.7.3. Relación con el socio

- La cancelación afectará exclusivamente a la contratación identificada.
- El socio continuará registrado en el sistema.
- No se modificarán sus datos personales ni su situación como socio.
- Otras contrataciones del mismo socio no se cancelarán automáticamente.
- La cancelación no se considerará equivalente a una baja del socio.

#### 6.7.4. Conservación histórica

- No se eliminará físicamente la contratación cancelada.
- Se conservarán los datos originales de la contratación.
- Se conservarán sus pagos y relaciones.
- La fecha y el motivo de cancelación permanecerán disponibles para consultas e informes.
- Una contratación cancelada no podrá reactivarse mediante el registro de un nuevo pago.

### 6.8. Validaciones y restricciones

| Campo o condición | Validación |
|---|---|
| `contratacion_id` | Obligatorio y debe corresponder a una contratación existente. |
| Estado actual | Solo se permitirá cancelar contrataciones `pendiente_pago`, `pendiente_inicio`, `activa` o `suspendida`. |
| `fecha_cancelacion` | Obligatoria y no podrá ser anterior a la fecha de contratación ni posterior a la fecha actual. |
| `motivo_cancelacion` | Obligatorio y limitado a las categorías definidas. |
| `detalle_cancelacion` | Obligatorio cuando el motivo sea `otro`. |
| Estado resultante | Deberá actualizarse a `cancelada`. |
| Contratación ya cancelada | No permitirá repetir la operación. |
| Contratación vencida | No permitirá realizar la cancelación. |
| Pagos asociados | Deberán conservarse sin modificaciones ni eliminaciones. |
| Nuevos pagos | No se permitirán después de la cancelación. |

La actualización del estado y el registro de los datos de cancelación deberán realizarse como una única operación consistente. Si alguna parte falla, no deberá quedar una contratación parcialmente cancelada.

### 6.9. Información para el informe de cancelaciones

La historia US-21 está relacionada con el informe CSV de cancelaciones mencionado en la Issue global #38.

La información registrada deberá permitir identificar cada cancelación y consultar, al menos:

- Identificador de la contratación.
- Identificador del socio.
- Identificador del plan contratado.
- Fecha de contratación.
- Fecha de cancelación.
- Motivo de cancelación.
- Detalle adicional, cuando exista.
- Estado de la contratación.

El informe podrá obtener la información del socio y del plan mediante las relaciones existentes, sin duplicar esos datos dentro de la información de cancelación.

La estructura y los criterios completos de generación del CSV se concretarán al revisar la Issue global #38 y los requisitos de informes correspondientes.

### 6.10. Integridad y conservación de relaciones

- La contratación cancelada seguirá asociada al socio original.
- La contratación cancelada seguirá asociada al plan original.
- La contratación cancelada seguirá asociada a la sede donde se formalizó.
- Los pagos conservarán su relación con la contratación.
- La baja posterior del socio no eliminará la información de cancelación.
- La desactivación del plan no afectará a las cancelaciones históricas.
- La cancelación no deberá provocar la eliminación de registros relacionados.

### 6.11. Coordinación y desarrollo

La historia US-21 puede desarrollarse en paralelo con US-07 y US-08 si se han definido previamente los contratos de datos necesarios.

Para ello:

- Se utilizará CT-03 para conocer la estructura de `contratacion` y sus estados.
- Se utilizará CT-04 para conocer la relación entre las contrataciones y sus pagos.
- Se utilizará CT-05 para implementar la operación de cancelación y conservar sus datos históricos.
- Se podrán utilizar contrataciones y pagos de prueba para desarrollar y probar la cancelación sin esperar a que las historias relacionadas estén integradas.
- La integración requerirá que `contratacion` esté disponible en `develop`.
- Las pruebas conjuntas deberán comprobar la cancelación en los distintos estados permitidos, la conservación de los pagos y la imposibilidad de registrar nuevos pagos después de cancelar.

### 6.12. Contratos relacionados

- **CT-03 · Socio–Contratación:** define la contratación, sus fechas y sus estados.
- **CT-04 · Contratación–Pago:** define los pagos asociados y las reglas de conservación del histórico económico.
- **CT-06 · Socio–Baja:** diferencia la baja del socio de la cancelación de una contratación.

---
## x. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 09/12/2026 | Creación de la página **Contratos de datos y API**. Incorporación de las primeras propuestas de contratos de datos y reglas de negocio: **CT-01 · Sede–Socio**, **CT-02 · Plan_Cuota**, **CT-03 · Socio–Contratación**, **CT-04 · Contratación–Pago** y **CT-05 · Contratación–Cancelación**. Se establecen las estructuras de datos, relaciones, cardinalidades, reglas de negocio, validaciones y criterios de integridad necesarios para coordinar el desarrollo de las historias relacionadas. |
| 1.1 | 09/12/2026 | Ajuste de las reglas de registro y validación de pagos. Se establece que cada obligación económica deberá satisfacerse mediante un único pago, eliminando la posibilidad de realizar pagos parciales. Se homogeneizan los criterios de los apartados 5.3, 5.5, 5.6, 5.8 y 5.10 para mantener la coherencia del contrato. |