# Pruebas y validación técnica

> **Fecha:** 2026-12-19  
> **Estado:** Versión preparada para publicación en la Wiki (sobre cortes verificados; pendiente de estabilización final y promoción de `develop` a `main`)  
> **Referencias:** `main` (`b8f1f81`) · `develop` (`b8ef399`) · rama candidata de autorización por titularidad (no integrada)  

## 1. Objetivo y estrategia de pruebas

Esta página documenta de forma autocontenida la estrategia de pruebas de **Gymnasio CRUD**, la cobertura funcional y los resultados verificados sobre los criterios de **Nivel Medio**, así como el procedimiento para reproducir las comprobaciones y las validaciones pendientes antes del cierre definitivo.

La verificación se organiza en **capas complementarias**:
- Pruebas unitarias puras y con dobles para reglas de negocio, cálculos de vigencia y transiciones de estado.
- Pruebas ORM y de integridad de base de datos (restricciones, claves únicas, `PROTECT` y ausencia de migraciones en conflicto).
- Validación de esquemas Pydantic de entrada y salida.
- Pruebas de API REST (`auth`, `company`, `venues`, `instalment-plans`, `members`, `entries`, `contracts`) y flujos integrados de extremo a extremo entre historias (`INT-01` a `INT-07`).
- Idempotencia y comportamiento de solo lectura como criterio transversal de calidad.

Para la instalación, el modelo de datos, los contratos de endpoints y los acuerdos del proyecto, consulta:
- [Instalación y puesta en marcha de Gymnasio CRUD](Instalación-y-puesta-en-marcha-de-Gymnasio-CRUD)
- [Contratos de datos y API](Contratos-de-datos-y-API)
- [Diagrama ER](Diagrama‐ER)
- [Registro de decisiones del proyecto](Registro-de-decisiones-del-proyecto)

## 2. Tipos de pruebas realizados

El repositorio mantiene dos suites automatizadas independientes (**sus recuentos no se suman entre sí**):

- **Suite de la aplicación (`pytest`, carpeta `gym/tests/`):**
  - En **`main` (`b8f1f81`):** `28` archivos `test_*.py` · **`287` funciones** · **`437` casos** expandidos.
  - En **`develop` (`b8ef399`, [PR #67](https://github.com/tania-herrera/gymnasio_crud/pull/67)):** `28` archivos `test_*.py` · **`289` funciones** · **`439` casos** expandidos (incorpora validación de grupos reales y ciclo completo US-07 → US-14 → US-21 → US-14).
  - En una **rama candidata de autorización por titularidad** *(sin PR abierto ni integrada todavía)*: pruebas específicas adicionales de autorización por objeto, pendientes de ejecución en `Django CI`, revisión e integración.
- **Suite del selector de pruebas (`unittest`, carpeta `scripts/tests/`):** `1` archivo · **`12` métodos** (`14` escenarios contando `subTest`) que verifican el descubrimiento automático de tests versionados en `pre-commit`.

## 3. Cobertura funcional, trazabilidad resumida e idempotencia transversal

### 3.1. Cobertura por bloque funcional

| Bloque / Historias | Alcance cubierto por pruebas | Referencia principal |
|---|---|---|
| **Auth / JWT** *(transversal)* | Registro con/sin `Person`, `409` por DNI existente, `link-person` con rollback y rechazo de tokens JWT inválidos, expirados o de cuentas inactivas/eliminadas | [PR #50](https://github.com/tania-herrera/gymnasio_crud/pull/50), [PR #63](https://github.com/tania-herrera/gymnasio_crud/pull/63) (`test_auth.py`) |
| **US-01** · Empresa y sede | CRUD de empresa con unicidad y baja lógica (`401`/`404`/`422`); CRUD básico de sedes | [PR #46](https://github.com/tania-herrera/gymnasio_crud/pull/46) (`test_company.py`, `test_venue.py`) |
| **US-02** · Planes de cuotas | CRUD, filtro `?status`, `409` duplicado, protección comercial con contratos, `405` `DELETE`, `422` e idempotencia en caché | [PR #40](https://github.com/tania-herrera/gymnasio_crud/pull/40) (`test_instalment_plans.py`) |
| **US-03..US-06, US-22** · Socios | Alta, consulta por ID y DNI/NIE, actualización transaccional (`PATCH`), listado básico y baja lógica conservando el historial | [PR #43](https://github.com/tania-herrera/gymnasio_crud/pull/43), [PR #47](https://github.com/tania-herrera/gymnasio_crud/pull/47), [PR #50](https://github.com/tania-herrera/gymnasio_crud/pull/50) (`test_members.py`) |
| **US-07 y US-08** · Contratación y pago único | Formalización atómica con rollback en 4 tablas, cálculo de vigencia/DST, no solapamiento, integridad de pago único e `Idempotency-Key` persistida | [PR #55](https://github.com/tania-herrera/gymnasio_crud/pull/55), [PR #56](https://github.com/tania-herrera/gymnasio_crud/pull/56), [PR #62](https://github.com/tania-herrera/gymnasio_crud/pull/62) |
| **US-09** · Contrataciones del socio | Esquemas, `422`/`404`, montaje real (`INT-01/02`), paginación máx. 10, solo lectura (`INT-03`) y conservación tras cancelar (`INT-07`) | [PR #54](https://github.com/tania-herrera/gymnasio_crud/pull/54), [PR #66](https://github.com/tania-herrera/gymnasio_crud/pull/66) (`test_member_contracts.py`) |
| **US-10** · Historial de pagos y **exportación CSV (Nivel Medio)** | `GET /api/members/{member_id}/payments` y **`payments.csv`**: paginación, orden descendente, presencia en OpenAPI, formato y encabezados CSV, correspondencia JSON/CSV, respuesta `500` segura y ausencia de escrituras | [PR #60](https://github.com/tania-herrera/gymnasio_crud/pull/60), [PR #66](https://github.com/tania-herrera/gymnasio_crud/pull/66) (`test_member_payments.py`, `INT-01/02/04/05/07`) |
| **US-12 y US-14** · Elegibilidad y acceso manual | Evaluación de vigencia, denegación por socio/persona/sede inactivos o sin contrato, registro `allowed`/`denied` e `Idempotency-Key`. En `develop` (`b8ef399`), autorizado con `api.add_accesscontrol` y probado con grupos reales `Empleados` y `Administrador` en ciclo completo US-07 → US-14 → US-21 → US-14 | [PR #44](https://github.com/tania-herrera/gymnasio_crud/pull/44), [PR #67](https://github.com/tania-herrera/gymnasio_crud/pull/67) (`test_entries.py`) |
| **US-21** · Cancelación de cuotas | Estados permitidos, motivo obligatorio, replay `200`, conflicto `409`, preservación de pago e historial (`INT-06/07`) y denegación posterior de acceso (en `develop`) | [PR #61](https://github.com/tania-herrera/gymnasio_crud/pull/61), [PR #66](https://github.com/tania-herrera/gymnasio_crud/pull/66) (`test_contract_cancellation*.py`) |

### 3.2. Idempotencia transversal

No toda la API emplea el mismo mecanismo; cada operación aplica la garantía acorde con sus efectos:

- **`Idempotency-Key` persistida en base de datos:** contrataciones (`POST /api/contracts`, US-07, tabla `ContractIdempotency` con SHA-256 por usuario y `fingerprint`) y accesos (`POST /api/entries/`, US-14, restricción única en `AccessControl`).
- **`Idempotency-Key` en caché:** creación de planes (`POST /api/instalment-plans/`, US-02, mediante `django.core.cache`).
- **Control por estado o recurso existente:** alta de socio (US-03), baja lógica (US-22), estado de planes (US-02) y cancelaciones (US-21, replay `200` con mismo motivo / `409` con motivo distinto y bloqueo `SELECT ... FOR UPDATE`).
- **Operaciones de solo lectura (`GET`):** consultas de US-07, US-09, US-10 y descarga CSV verificadas con cero escrituras.

## 4. Entornos de validación y procedimiento de ejecución

- **Integración continua (GitHub Actions):** runner `Ubuntu (ubuntu-latest)` con Python `3.13` y **SQLite**. Ejecuta `Django CI` (`pytest tests/ -q`) y `pre-commit`.
- **Entorno local (`uv`):** ejecución rápida con **SQLite** cuando `DB_HOST` está vacío o ausente.
- **Entorno integrado (Docker Compose):** servicios `db` (**MySQL `8.4`**), `phpmyadmin` y `api`. La validación rápida en SQLite **no sustituye** la comprobación sobre MySQL `8.4`.

Con el entorno local preparado según [Instalación y puesta en marcha de Gymnasio CRUD](Instalación-y-puesta-en-marcha-de-Gymnasio-CRUD), ejecuta desde la **raíz del repositorio (`gymnasio_crud/`)** en Ubuntu/WSL o macOS (Bash):

```bash
# Suite completa de la aplicación con SQLite local
SECRET_KEY=dev-test-only DEBUG=True DB_HOST= uv run --project gym pytest gym/tests -q

# Suite del selector automático de pruebas (unittest, independiente de pytest)
uv run --project gym python -m unittest discover -s scripts/tests

# Hooks de calidad (ruff, django-check y pytest-fast)
uv run --project gym pre-commit run --all-files

# Entorno integrado con MySQL 8.4 (detener con docker compose down sin -v para conservar datos)
docker compose up --build
```

## 5. Resultados verificados

| Rama / Referencia | Motor / Entorno | Suite ejecutada | Resultado | Evidencia verificada |
|---|---|---|---|---|
| **`main` (`b8f1f81`)** | SQLite · Ubuntu (`ubuntu-latest`) · Python 3.13 | `pytest` (`gym/tests/`) | **437 passed, 8 warnings** (61,30 s) | [Django CI #50043026363](https://github.com/tania-herrera/gymnasio_crud/actions/runs/50043026363) |
| **`main` (`b8f1f81`)** | SQLite · Ubuntu (`ubuntu-latest`) · Python 3.13 | `pre-commit` | **success** | [pre-commit #50043026497](https://github.com/tania-herrera/gymnasio_crud/actions/runs/50043026497) |
| **`develop` (`b8ef399`, PR #67)** | SQLite · Ubuntu (`ubuntu-latest`) · Python 3.13 | `pytest` (`gym/tests/`) | **439 passed, 8 warnings** (64,79 s) | [Django CI #50151874431](https://github.com/tania-herrera/gymnasio_crud/actions/runs/50151874431) |
| **`develop` (`b8ef399`, PR #67)** | SQLite · Ubuntu (`ubuntu-latest`) · Python 3.13 | `pre-commit` | **success** | [pre-commit #50151874561](https://github.com/tania-herrera/gymnasio_crud/actions/runs/50151874561) |
| Rama candidata de autorización por titularidad *(sin PR abierto ni integrada)* | GitHub Actions (`pre-commit`) | `pre-commit` *(sin `Django CI`)* | **Comprobación preliminar superada** *(no integrada)* | Pendiente de apertura de PR, `Django CI` y revisión |
| Validación local comunicada ([PR #66](https://github.com/tania-herrera/gymnasio_crud/pull/66)) | **MySQL 8.4.13** aislado | Suite + concurrencia | **437 passed, 8 warnings**; concurrencia OK | [PR #66](https://github.com/tania-herrera/gymnasio_crud/pull/66) *(log bruto no adjunto)* |
| Validación local comunicada ([PR #58](https://github.com/tania-herrera/gymnasio_crud/pull/58)) | Local | `unittest` (`scripts/tests/`) | **12 métodos / 14 escenarios** `subTest` | [PR #58](https://github.com/tania-herrera/gymnasio_crud/pull/58) |

> **Nota sobre las advertencias:** las 8 advertencias reportadas en `pytest` corresponden a `DeprecationWarning` de Django Ninja en `test_instalment_plans.py` y no afectan al resultado funcional. Los resultados de `develop` (`439`) y de la rama candidata no integrada no deben atribuirse a `main` (`437`).

## 6. Limitaciones y validaciones pendientes

**Pendientes antes del cierre definitivo:**
1. **Promoción a `main`:** integrar en `main` la mejora de autorización de recepción en US-14 ya validada en `develop` ([PR #67](https://github.com/tania-herrera/gymnasio_crud/pull/67)).
2. **Autorización por titularidad en pagos y contrataciones:** abrir PR para la rama candidata en preparación *(actualmente sin PR abierto ni `Django CI`)*, rebasar y revalidar sobre `develop` (`b8ef399`) e integrar tras revisión. El criterio funcional confirmado establece que los socios pueden consultar y exportar en CSV sus propios pagos, nunca los de otros socios, y el personal autorizado opera dentro de sus permisos *(pendiente de integración definitiva y ratificación formal del equipo)*. Las 437/439 pruebas actuales no acreditan todavía el aislamiento por objeto.
3. **Comprobación con la aplicación en marcha (MySQL + Swagger):** verificar `GET /api/docs`, `GET /api/openapi.json` y la descarga `GET /api/members/{id}/payments.csv` sobre Docker Compose con MySQL `8.4` en el commit final.

**Limitaciones conocidas y mejoras futuras (no bloqueantes para Nivel Medio):**
- GitHub Actions ejecuta SQLite y no incluye aún `scripts/tests` ni pruebas con `transaction=True` contra MySQL.
- Brechas puntuales de pruebas automatizadas: casos negativos en `venues`, filtros y paginación en `members`, pruebas ORM directas sobre `Payment` (US-08) y derivación automática del estado `expired` en consultas.
- **Posibles ampliaciones futuras:** visualización directa de la contratación vigente del socio al iniciar sesión y los informes/importación CSV adicionales contemplados inicialmente en [Issue #38](https://github.com/tania-herrera/gymnasio_crud/issues/38).

## 7. Referencias, evidencias y paquete complementario

- **Código y tests en el repositorio:** [`gym/tests/` (`main`)](https://github.com/tania-herrera/gymnasio_crud/tree/main/gym/tests) · [`scripts/tests/` (`main`)](https://github.com/tania-herrera/gymnasio_crud/tree/main/scripts/tests) · [Exportación CSV (`member_payments.py`)](https://github.com/tania-herrera/gymnasio_crud/blob/main/gym/api/routers/member_payments.py) · [Pruebas integradas (`test_integrated_contracts_payments.py`)](https://github.com/tania-herrera/gymnasio_crud/blob/main/gym/tests/test_integrated_contracts_payments.py).
- **Integración en GitHub:** [Issue #38](https://github.com/tania-herrera/gymnasio_crud/issues/38) · [PR #60](https://github.com/tania-herrera/gymnasio_crud/pull/60) (US-10) · [PR #62](https://github.com/tania-herrera/gymnasio_crud/pull/62) (US-07) · [PR #63](https://github.com/tania-herrera/gymnasio_crud/pull/63) (rechazo de JWT de usuarios inactivos) · [PR #64](https://github.com/tania-herrera/gymnasio_crud/pull/64) (`main`) · [PR #66](https://github.com/tania-herrera/gymnasio_crud/pull/66) (montaje integrado de US-09, US-10 y US-21) · [PR #67](https://github.com/tania-herrera/gymnasio_crud/pull/67) (autorización de recepción en US-14).
- **Requisitos oficiales:** [Bootcamp-P8-IA-Madrid/IA-Project-CRUD](https://github.com/Bootcamp-P8-IA-Madrid/IA-Project-CRUD).
- [Descargar el paquete de pruebas y evidencias v1.0 (ZIP)](https://github.com/tania-herrera/gymnasio_crud/releases/download/docs-pruebas-v1.0/pruebas-y-evidencias-gymnasio-crud-v1.0.zip). Incluye exclusivamente las versiones de distribución de `Matriz-de-trazabilidad.md` e `Inventario-de-pruebas-y-evidencias.md`. El código de las pruebas permanece en `gym/tests/`.
