# Guía de pruebas con Swagger UI

Esta guía explica cómo probar manualmente la API del gimnasio usando la interfaz interactiva de Swagger UI integrada en Django Ninja.

## Acceso a Swagger UI

1. Arranca el servidor de desarrollo:
   ```bash
   cd gym
   uv run python manage.py runserver
   ```
2. Abre el navegador en: **http://localhost:8000/api/docs**

Verás el panel de Swagger UI con todos los endpoints agrupados por sección.

---

## Flujo de trabajo recomendado

Sigue este orden para probar el sistema desde cero:

```
1. Autenticación  →  2. Empresa  →  3. Sede  →  4. Plan de cuotas
→  5. Miembro  →  6. Contratos  →  7. Pagos del miembro
→  8. Control de acceso
```

---

## 1. Autenticación

### 1.1 Registrar una cuenta de administrador

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/auth/register` |
| Autenticación | No requerida |

**Pasos:**

1. Haz clic en `POST /api/auth/register` → **Try it out**
2. Pega el siguiente cuerpo en el campo **Request body**:

```json
{
  "username": "admin_gym",
  "email": "admin@gimnasio.es",
  "password": "Admin1234!"
}
```

3. Pulsa **Execute**
4. Copia el valor de `access_token` de la respuesta `200`

**Respuesta esperada (`200`):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer"
}
```

---

### 1.2 Iniciar sesión (login)

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/auth/login` |
| Autenticación | No requerida |

**Pasos:**

1. Haz clic en `POST /api/auth/login` → **Try it out**
2. Introduce:

```json
{
  "username": "admin_gym",
  "password": "Admin1234!"
}
```

3. Pulsa **Execute** y copia el `access_token`

---

### 1.3 Autorizar todas las peticiones

Una vez tengas el token:

1. Haz clic en el botón **Authorize** (esquina superior derecha, icono de candado)
2. En el campo **bearerAuth**, escribe:
   ```
   Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
   ```
   (pega el token completo que copiaste)
3. Pulsa **Authorize** → **Close**

A partir de aquí, todas las peticiones incluirán el token automáticamente.

---

## 2. Compañía (`/api/company`)

Solo puede existir **una única compañía** en el sistema.

### 2.1 Crear la compañía

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/company/` |
| Autenticación | Requerida |

**Cuerpo de ejemplo:**

```json
{
  "name": "Gimnasio Sol y Fuerza",
  "tax_id": "B12345678",
  "address": "Calle Mayor 10",
  "city": "Madrid",
  "province": "M",
  "zip_code": "28001",
  "phone": "+34910000001",
  "email": "info@solyuerza.es",
  "website": "https://solyuerza.es",
  "currency": "EUR",
  "status": true
}
```

**Respuesta esperada (`201`):** los datos de la compañía creada, incluyendo su `id`.

> Si ya existe una compañía, el endpoint devuelve `400 Bad Request`.

---

### 2.2 Listar compañías

`GET /api/company/` → **Try it out** → **Execute**

Devuelve la lista (normalmente un único elemento).

---

### 2.3 Obtener una compañía por ID

`GET /api/company/{company_id}` → introduce `1` en el campo `company_id` → **Execute**

---

### 2.4 Actualizar la compañía

`PUT /api/company/{company_id}` → introduce `1` y el cuerpo completo con los cambios deseados.

```json
{
  "name": "Gimnasio Sol - Fuerza",
  "tax_id": "B12345678",
  "address": "Calle Mayor 10",
  "city": "Madrid",
  "province": "M",
  "zip_code": "28001",
  "phone": "+34910000001",
  "email": "info@solyuerza.es",
  "website": "https://solyuerza.es",
  "currency": "EUR",
  "status": true
}
```

---

### 2.5 Desactivar la Compañía (soft delete)

`DELETE /api/company/{company_id}` → introduce `1` → **Execute**

Pone `status = false`. La compañía no se elimina de la base de datos.

```json
{
  "name": "Gimnasio Sol - Fuerza",
  "tax_id": "B12345678",
  "address": "Calle Mayor 10",
  "city": "Madrid",
  "province": "M",
  "zip_code": "28001",
  "phone": "+34910000001",
  "email": "info@solyuerza.es",
  "website": "https://solyuerza.es",
  "currency": "EUR",
  "status": false
}
```

**Respuesta esperada:** `204 No Content`

---

## 3. Sede (`/api/venues`)

Una empresa puede tener múltiples sedes.

### 3.1 Crear una sede

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/venues/` |
| Autenticación | Requerida |

**Cuerpo de ejemplo:**

```json
{
  "company_id": 1,
  "name": "Sede Centro",
  "address": "Gran Vía 45",
  "city": "Madrid",
  "province": "M",
  "zip_code": "28013",
  "email": "centro@solyuerza.es",
  "phone": "+34910000002",
  "status": true
}
```

Anota el `id` de la sede devuelta; lo necesitarás para miembros y contratos.

---

### 3.2 Listar sedes

`GET /api/venues/` → **Execute**

---

### 3.3 Obtener, actualizar y desactivar una sede

Igual que con la empresa: `GET`, `PUT` y `DELETE` sobre `/api/venues/{venue_id}`.

`DELETE` establece `status = false` sin borrar el registro.

---

## 4. Plan de cuotas (`/api/instalment-plans`)

### 4.1 Crear un plan

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/instalment-plans/` |
| Autenticación | Requerida |

**Cuerpo de ejemplo:**

```json
{
  "name": "Mensual Completo",
  "duration": 30,
  "price": "49.99",
  "status": true
}
```

- `duration`: días de vigencia del contrato
- `price`: precio en la moneda de la empresa

**Respuesta esperada (`201`):** el plan con su `id`.

**Cabecera opcional `Idempotency-Key`:** garantiza que reintentos con la misma clave devuelven el plan ya creado (`200`) en lugar de crear uno duplicado. Introduce un UUID en la sección **Parameters** antes de pulsar Execute.

> Si el nombre ya existe sin `Idempotency-Key`, el sistema devuelve `409`.

---

### 4.2 Listar planes

`GET /api/instalment-plans/` → opcionalmente filtra por `status=true` o `status=false`.

---

### 4.3 Obtener un plan por ID

`GET /api/instalment-plans/{plan_id}` → introduce el `id` del plan.

---

### 4.4 Actualizar un plan (PATCH parcial)

`PATCH /api/instalment-plans/{plan_id}` → envía solo los campos que quieras cambiar:

```json
{
  "price": "54.99"
}
```

---

### 4.5 Cambiar el estado de un plan

`PATCH /api/instalment-plans/{plan_id}/status`:

```json
{
  "status": false
}
```

Esta operación es idempotente: si el estado ya tiene el valor enviado, no hace nada.

---

## 5. Miembro (`/api/members`)

Un miembro vincula una persona (con cuenta de usuario) a una sede.

### 5.1 Registrar un nuevo miembro

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/members/` |
| Autenticación | Requerida |

**Caso A — persona nueva (todos los campos obligatorios):**

```json
{
  "dni_nie": "12345678Z",
  "venue_id": 1,
  "first_name": "Ana",
  "last_name": "García López",
  "date_of_birth": "1990-05-15",
  "address": "Calle Alcalá 50, Madrid",
  "email": "ana.garcia@email.es",
  "phone": "+34600111222"
}
```

**Respuesta esperada (`201`):** el miembro creado.

**Caso B — persona ya existe y tiene cuenta** (solo DNI + sede):

```json
{
  "dni_nie": "12345678Z",
  "venue_id": 1
}
```

**Respuesta (`200`):** el miembro existente (idempotente).

> Si la persona existe pero **no tiene cuenta de usuario**, el sistema devuelve `409`. Usa primero `POST /api/auth/link-person` para vincular una cuenta.

---

### 5.2 Buscar un miembro por DNI/NIE

`GET /api/members/by-dni/{dni}` → introduce el DNI en el campo `dni` (p. ej. `12345678Z`)

El sistema normaliza automáticamente el valor (elimina espacios, guiones, convierte a mayúsculas).

---

### 5.3 Obtener un miembro por ID

`GET /api/members/{member_id}` → introduce el `id` del miembro.

---

### 5.4 Actualizar datos de un miembro (PATCH parcial)

`PATCH /api/members/{member_id}` → envía solo los campos a cambiar:

```json
{
  "venue_id": 2,
  "address": "Paseo de la Castellana 100"
}
```

---

### 5.5 Desactivar un miembro

`PATCH /api/members/{member_id}/deactivate` → no requiere cuerpo.

Pone `status = false`. El miembro no se borra. La operación es idempotente.

---

### 5.6 Listar miembros

`GET /api/members/` → soporta paginación con `limit` y `offset`, y filtros opcionales:

| Parámetro | Descripción |
|---|---|
| `dni_nie` | Filtra por DNI/NIE (búsqueda parcial) |
| `first_name` | Filtra por nombre (búsqueda parcial) |
| `last_name` | Filtra por apellido (búsqueda parcial) |
| `venue_id` | Filtra por sede |

---

### 5.7 Consultar los contratos de un miembro

`GET /api/members/{member_id}/contracts`

Devuelve la lista paginada de contratos del miembro, ordenada por `id` ascendente. Tamaño máximo de página: 10.

| Parámetro | Descripción |
|---|---|
| `limit` | Número de resultados por página (máx. 10) |
| `offset` | Desplazamiento desde el inicio |

**Respuesta de ejemplo:**
```json
{
  "count": 2,
  "items": [
    {
      "id": 1,
      "plan": { "id": 1, "name": "Mensual Completo", "duration": 30, "price": "49.99" },
      "start_date": "2025-01-01T00:00:00Z",
      "end_date": "2025-01-31T00:00:00Z",
      "current_status": "active",
      "payment": { "payment_id": 1, "amount": "49.99", "payment_date": "2025-01-01T10:00:00Z" },
      "cancellation": null
    }
  ]
}
```

---

### 5.8 Consultar los pagos de un miembro

`GET /api/members/{member_id}/payments`

Devuelve los pagos del miembro ordenados por fecha descendente, incluyendo contratos cancelados.

| Parámetro | Descripción |
|---|---|
| `limit` | Número de resultados por página (máx. 10) |
| `offset` | Desplazamiento desde el inicio |

**Respuesta de ejemplo:**
```json
{
  "count": 1,
  "items": [
    {
      "payment_id": 1,
      "contract_id": 1,
      "amount": "49.99",
      "payment_date": "2025-01-01T10:00:00Z"
    }
  ]
}
```

---

### 5.9 Descargar pagos en CSV

`GET /api/members/{member_id}/payments.csv`

Descarga un archivo CSV con todos los pagos del miembro. Pulsa **Execute** y luego el enlace de descarga que aparece en la sección **Response body**.

---

## 6. Contratos (`/api/contracts`)

Formaliza la relación entre un miembro, una sede y un plan de cuotas, e incluye el pago.

### 6.1 Crear un contrato

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/contracts/` |
| Autenticación | Requerida |

**Cuerpo de ejemplo:**

```json
{
  "member_id": 1,
  "instalment_plan_id": 1,
  "venue_id": 1,
  "start_date": "2025-01-01T00:00:00Z",
  "payment": {
    "amount": "49.99"
  }
}
```

- `start_date` debe incluir zona horaria (sufijo `Z` o `+HH:MM`)
- `end_date` se calcula automáticamente sumando `duration` del plan a `start_date`
- `payment.amount` debe ser mayor que `0.00` y coincidir con el precio del plan

**Cabecera opcional `Idempotency-Key`:** introduce un UUID en **Parameters** para garantizar que reintentos de red no creen contratos duplicados.

**Respuesta esperada (`201`):**
```json
{
  "id": 1,
  "member_id": 1,
  "venue_id": 1,
  "plan": { "id": 1, "name": "Mensual Completo", "duration": 30, "price": "49.99" },
  "start_date": "2025-01-01T00:00:00Z",
  "end_date": "2025-01-31T00:00:00Z",
  "current_status": "pending_start",
  "payment": { "payment_id": 1, "amount": "49.99", "payment_date": "2025-01-01T10:00:00Z" },
  "cancellation": null
}
```

> El estado inicial del contrato es `pending_start` (antes de la fecha de inicio) o `active` (si `start_date` ya ha pasado). Si el miembro ya tiene un contrato activo, el sistema devuelve `409`.

---

### 6.2 Obtener un contrato por ID

`GET /api/contracts/{contract_id}` → introduce el `id` del contrato.

Devuelve el contrato con su estado actual derivado del historial.

---

### 6.3 Cancelar un contrato

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/contracts/{contract_id}/cancellations` |
| Autenticación | Requerida (staff o superusuario) |

```json
{
  "observation": "El socio solicita baja voluntaria."
}
```

- `observation` es obligatorio
- Solo se pueden cancelar contratos en estado `pending_start` o `active`
- La operación es idempotente: un segundo intento idéntico devuelve `200`

**Respuesta esperada (`201`):**
```json
{
  "id": 1,
  "contract_id": 1,
  "status": "cancelled",
  "changed_at": "2025-01-10T09:00:00Z",
  "observation": "El socio solicita baja voluntaria."
}
```

---

## 7. Control de acceso (`/api/entries`)

Registra cada intento de entrada de un miembro a una sede.

### 7.1 Registrar una entrada

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/entries/` |
| Autenticación | Requerida (operador de recepción) |

**Cuerpo de ejemplo:**

```json
{
  "dni_nie": "12345678Z",
  "venue_id": 1
}
```

**Cabecera opcional `Idempotency-Key`:**

En la sección **Parameters** del endpoint, introduce un UUID único para evitar registros duplicados por doble clic:

```
550e8400-e29b-41d4-a716-446655440000
```

**Respuestas posibles:**

| Código | Significado |
|---|---|
| `201` | Entrada permitida (`result: "allowed"`) — el miembro tiene contrato activo |
| `403` | Entrada denegada (`result: "denied"`) — sin contrato activo o expirado |
| `404` | Miembro o sede no encontrado |
| `409` | Petición duplicada (misma `Idempotency-Key`) |

---

## 8. Vinculación de cuenta existente (`/api/auth/link-person`)

Usado por operadores para dar cuenta de usuario a una persona que ya existe en el sistema pero no tiene acceso.

| Campo | Valor |
|---|---|
| Endpoint | `POST /api/auth/link-person` |
| Autenticación | Requerida (permiso `api.change_person`) |

**Cuerpo de ejemplo:**

```json
{
  "username": "carlos_rodrigo",
  "email": "carlos@email.es",
  "password": "Temporal123!",
  "person": {
    "dni_nie": "87654321X",
    "first_name": "Carlos",
    "last_name": "Rodríguez",
    "date_of_birth": "1985-03-20",
    "address": "Calle Serrano 10",
    "phone": "+34611222333"
  }
}
```

- El `email` debe coincidir exactamente con el registrado en la persona existente
- La persona identificada por `dni_nie` debe existir y no tener cuenta vinculada
- **Respuesta esperada:** `204 No Content` (sin cuerpo)

---

## Referencia rápida de códigos HTTP

| Código | Significado habitual |
|---|---|
| `200` | OK — recurso devuelto o petición idempotente resuelta |
| `201` | Creado — nuevo recurso generado |
| `204` | Sin contenido — operación completada sin respuesta |
| `400` | Solicitud incorrecta — datos inválidos o restricción de negocio |
| `401` | No autenticado — falta o es inválido el token |
| `403` | No autorizado — sin permisos suficientes |
| `404` | No encontrado — el recurso no existe |
| `409` | Conflicto — duplicado o estado incompatible |
| `422` | Error de validación — campos requeridos faltantes o con formato incorrecto |
| `500` | Error interno — fallo inesperado del servidor |

---

## Resumen de estados de contrato

| Estado | Descripción |
|---|---|
| `pending_start` | Contrato creado; la fecha de inicio aún no ha llegado |
| `active` | Contrato vigente dentro de su periodo |
| `expired` | Contrato que ha superado su `end_date` sin cancelarse |
| `cancelled` | Contrato cancelado explícitamente por un operador |

---

## Consejos de uso en Swagger UI

- **Autorizar una sola vez:** el candado superior derecha guarda el token para toda la sesión de navegador.
- **Orden de los campos:** Swagger UI muestra los campos en el orden en que aparecen en el schema; los marcados con `*` son obligatorios.
- **Respuestas de error:** expande el bloque `Responses` de cada endpoint para ver todos los códigos y sus schemas antes de probar.
- **Idempotency-Key:** disponible en `POST /api/instalment-plans/`, `POST /api/contracts/` y `POST /api/entries/`. Aparece en la sección **Parameters** como cabecera opcional; introduce un UUID v4 para reintentos seguros.
- **Paginación:** los endpoints de lista con paginación (`/members/`, `/members/{id}/contracts`, `/members/{id}/payments`) aceptan `limit` y `offset` como query params en **Parameters**.
- **CSV:** el endpoint `GET /members/{id}/payments.csv` devuelve `text/csv`; Swagger UI lo muestra como texto descargable en el bloque **Response body**.
- **Reiniciar el token:** si el servidor reinicia en modo desarrollo puede que el token caduque; vuelve a `/api/auth/login` y autoriza de nuevo.
