 Demo de contrataciones y pagos · Gymnasio CRUD

> **Fecha:** 17/12/2026  
> **Historias:** US-07, US-08, US-09, US-10 y US-21.  
> **Uso:** completar las secciones 01 a 03 antes de presentar; consultar la sección 04 durante la demo.
>
> Documento de trabajo reunido a partir de las cuatro guías. El flujo integrado requiere verificar la versión definitiva de US-07 y las rutas disponibles en OpenAPI. No sustituye a la documentación técnica de la Wiki.

## Índice

- [01 · Preparación del entorno](#01--preparación-del-entorno)
- [02 · Precarga de datos de demostración](#02--precarga-de-datos-de-demostración)
- [03 · Preparación de la sesión y ensayo](#03--preparación-de-la-sesión-y-ensayo)
- [04 · Flujo funcional · Demo en vivo](#04--flujo-funcional--demo-en-vivo)

**Accesos rápidos:** [2.2. Precarga automática](#22-precarga-automática) · [3.4. Casos de ensayo relevantes y evidencias](#34-casos-de-ensayo-relevantes-y-evidencias) · [3.6. Checklist final · Antes de empezar las pruebas en vivo](#36-checklist-final--antes-de-empezar-las-pruebas-en-vivo) · [4.1. Guion recomendado (1:30 de los cinco minutos del equipo)](#41-guion-recomendado-130-de-los-cinco-minutos-del-equipo) · [4.1.1. Swagger](#411-swagger--pasos-de-la-demo) · [4.1.2. Django Admin](#412-django-admin--qué-seleccionar) · [4.6. Comprobación de persistencia (opcional en directo)](#46-comprobación-de-persistencia-opcional-en-directo) · [4.7. Plan B · Si falla la formalización en vivo](#47-plan-b--si-falla-la-formalización-en-vivo).

---

## 01 · Preparación del entorno

> Gymnasio CRUD · 17/12/2026 · Antes de presentar.  
> Terminal integrada de VS Code (Ubuntu/WSL2) en la raíz del repositorio.  
> [Guía de instalación y puesta en marcha de la Wiki, v0.3](https://github.com/tania-herrera/gymnasio_crud/wiki/Instalaci%C3%B3n-y-puesta-en-marcha-de-Gymnasio-CRUD).

### 1.1. Comprobar la versión

```bash
git branch --show-current
git status -sb
git log -1 --oneline
uv --version
uv python find 3.13
docker compose version
```

Solo si vas a actualizar una copia limpia de la rama de entrega, **después de guardar tu trabajo de US-07 y de integrar las historias**:

```bash
git fetch origin --prune
git switch develop
git pull --ff-only origin develop
```

Si todavía no tienes el repositorio:

```bash
git clone --branch develop --single-branch https://github.com/tania-herrera/gymnasio_crud.git
cd gymnasio_crud
```

### 1.2. Instalar dependencias (solo si hace falta)

```bash
uv sync --project gym --group dev --group mysql
uv run --project gym python --version
uv run --project gym pre-commit install
```

Crear .env únicamente si no existe; no sobrescribir la configuración probada:

```bash
test -f .env || cp .env.example .env
```

Si necesitas generar una nueva SECRET_KEY:

```bash
uv run --project gym python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Revisar en el editor: DB_HOST=db descomentado, DB_NAME, DB_USER, contraseñas propias y PHPMYADMIN_PORT=8080. No cambiar las contraseñas de un volumen MySQL ya inicializado sin revisar su configuración.

### 1.3. Levantar Docker

Abrir Docker Desktop antes de ejecutar.

```bash
docker compose config --quiet
docker compose config --services
docker compose up -d --build
docker compose ps -a
```

Esperado: db healthy; api y phpmyadmin Up. Si la imagen ya está preparada y el código no cambió, basta docker compose up -d.

### 1.4. Validar Django, migraciones y MySQL

```bash
docker compose exec api uv run --no-sync python manage.py check
docker compose exec api uv run --no-sync python manage.py showmigrations
docker compose exec api uv run --no-sync python manage.py makemigrations --check --dry-run
```

Esperado: sin errores, migraciones [X] y sin cambios pendientes. Compose aplica las migraciones al arrancar.

```bash
docker compose exec api uv run --no-sync python manage.py shell -c "from django.db import connection; c=connection.cursor(); c.execute('SELECT 1'); print(connection.vendor, c.fetchone()); c.close()"
```

Esperado: mysql (1,).

Si falta el administrador local:

```bash
docker compose exec api uv run --no-sync python manage.py createsuperuser
```

### 1.5. Ejecutar pytest y preparar evidencia

En local, desde la raíz; DB_HOST= selecciona SQLite sin editar .env en la configuración revisada. No ejecutar las pruebas contra los datos de demostración.

```bash
DB_HOST= uv run --project gym python gym/manage.py shell -c "from django.db import connection; print(connection.vendor)"
```

Esperado: sqlite. Si muestra mysql, detenerse y revisar antes de pytest.

```bash
set -o pipefail
mkdir -p "$HOME/demo-gym/evidencias"
DB_HOST= uv run --project gym pytest -q | tee "$HOME/demo-gym/evidencias/pytest-completo.txt"
```

Pruebas específicas (ejecutar según necesidad):

**US-08 · Pago**

```bash
DB_HOST= uv run --project gym pytest gym/tests/test_payment_service.py gym/tests/test_payment_repository.py -q
```

**US-09 · Contrataciones**

```bash
DB_HOST= uv run --project gym pytest gym/tests/test_member_contracts.py -q
```

**US-10 · Pagos y CSV**

```bash
DB_HOST= uv run --project gym pytest gym/tests/test_member_payments.py -q
```

**US-21 · Cancelaciones**

```bash
DB_HOST= uv run --project gym pytest gym/tests/test_contract_cancellations.py gym/tests/test_contract_cancellation_service.py gym/tests/test_contract_cancellation_repository.py -q
```

**US-07 · Formalización** (rama que contiene tus pruebas nuevas)

```bash
DB_HOST= uv run --project gym pytest gym/tests/test_contract_formalization.py gym/tests/test_contract_idempotency.py gym/tests/test_contract_service.py gym/tests/test_contract_schemas.py gym/tests/test_contract_serialization.py -q
```

Guardar el resultado real y el commit. Para la demo no volver a ejecutar toda la suite.

### 1.6. Checklist del entorno

- [ ] Rama y commit correctos; trabajo local de US-07 preservado.
- [ ] Dependencias y .env correctos.
- [ ] Docker Desktop iniciado; tres servicios Up y db healthy.
- [ ] Django sin errores; migraciones aplicadas y sin cambios pendientes.
- [ ] Conexión MySQL comprobada desde Django.
- [ ] Administrador disponible.
- [ ] Pytest ejecutado; resultado y captura conservados.

Si falla el arranque:

```bash
docker compose ps -a
docker compose logs --tail=50 api
docker compose logs --tail=50 db
```

No usar docker compose down -v: elimina los datos persistidos.



Nota: develop consultado (491a2e9) aún no monta los routers de contratos, pagos y cancelaciones; la prueba integrada requiere terminar US-07. Las pruebas aisladas pueden ejecutarse antes.

**Siguiente:** [02 · Precarga de datos de demostración](#02--precarga-de-datos-de-demostración).

[Volver al índice](#índice)

---

## 02 · Precarga de datos de demostración

> Gymnasio CRUD · 17/12/2026 · Antes de presentar.  
> Exclusivamente en una base local de demostración con datos ficticios. Docker iniciado; terminal desde la raíz.

### 2.1. Qué se prepara

| Dato | Uso |
|---|---|
| Empresa y sede activas | Reutilizar las existentes de prueba o crear si faltan |
| Plan Demo trimestral | 3 meses · 120,00 € · activo |
| Socio A · Demo | Sin contrato: formalizar en vivo |
| Socio B · Reserva | Contratación activa y pago: plan B |
| Socio C · Futuro | Contratación con inicio futuro: pending_start |
| Socio D · Ensayo | Sin contrato: ensayar formalización, idempotencia y cancelación |
| Socio E · Vacío | Sin contrato: probar importe inválido y colección vacía |

### 2.2. Precarga automática

Django admite fixtures. Como no hay fixtures versionadas en develop, este bloque prepara la base mediante ORM sin borrar ni sobrescribir datos; usa el servicio de formalización de US-07 para B y C cuando esté disponible.

Usar una etiqueta distinta para un ensayo completo nuevo (por ejemplo ensayo2). Conservar presentacion para los datos definitivos. Repetir la misma etiqueta reutiliza los registros básicos; si A o D ya se han consumido, usar otra etiqueta.

```bash
DEMO_LABEL=presentacion
DEMO_DIR="$HOME/demo-gym/$DEMO_LABEL"
mkdir -p "$DEMO_DIR"
```

Copiar el bloque completo:

```bash
docker compose exec -T -e DEMO_LABEL="$DEMO_LABEL" api uv run --no-sync python manage.py shell <<'PY'
import os, re, hashlib
from datetime import date, timedelta
from decimal import Decimal
from pathlib import Path
from django.apps import apps
from django.contrib.auth import get_user_model
from django.contrib.auth.hashers import make_password
from django.core.serializers import serialize
from django.db import transaction, connection
from django.utils import timezone
from api.models import Company, Venue, InstalmentPlan, Member, Person

label = os.environ["DEMO_LABEL"]
assert re.fullmatch(r"[a-z0-9-]{1,16}", label), "Etiqueta inválida"
assert connection.vendor == "mysql", "Debe ser el MySQL de demo"
User = get_user_model()
ids, fixture = {}, []

with transaction.atomic():
    company = Company.objects.first()
    if company is None:
        company = Company.objects.create(
            name="Gimnasio Demo S.L.", tax_id="A12345674",
            city="Madrid", province="M", zip_code="28001")
    venue, _ = Venue.objects.get_or_create(
        company_id=company, defaults={"name":"Sede Demo",
        "city":"Madrid", "province":"M", "zip_code":"28001"})
    plan, _ = InstalmentPlan.objects.get_or_create(
        name="Demo trimestral",
        defaults={"duration":3, "price":Decimal("120.00"), "status":True})
    assert company.status and venue.status, "Empresa/sede no activa"
    assert plan.status and plan.duration == 3 and plan.price == Decimal("120.00"), "Plan incompatible"
    ids.update(VENUE=venue.pk, PLAN=plan.pk, PRICE="120.00")
    fixture.extend([company, venue, plan])
    for key, name in zip("ABCDE", ["Demo", "Reserva", "Futuro", "Ensayo", "Vacio"]):
        username = f"gymdemo-{label}-{key.lower()}"
        email = username + "@example.invalid"
        n = int(hashlib.sha256(username.encode()).hexdigest()[:8],16) % 100000000
        dni = f"{n:08d}" + "TRWAGMYFPDXBNJZSQVHLCKE"[n % 23]
        user, _ = User.objects.get_or_create(username=username,
            defaults={"email":email, "password":make_password(None)})
        assert user.email == email and not user.is_staff and not user.is_superuser and not user.has_usable_password(), "Cuenta no apta"
        person, _ = Person.objects.get_or_create(user=user,
            defaults={"dni_nie":dni, "first_name":name, "last_name":"Gym Demo",
            "date_of_birth":date(1990,1,1), "email":email})
        assert person.dni_nie == dni and person.email == email and person.status
        member, _ = Member.objects.get_or_create(person=person,
            defaults={"venue":venue, "status":True})
        assert member.venue_id == venue.pk and member.status
        ids[key] = member.pk
        fixture.extend([user, person, member])

# Reserva y contratación futura mediante el servicio de negocio de US-07.
try:
    Contract = apps.get_model("api", "Contract")
except LookupError:
    print("US-07 aún no integrada: solo se han creado los datos básicos.")
else:
    from api.models import ContractStatusHistory, Payment
    from api.services.contract_service import formalize_contract
    now = timezone.localtime()
    with transaction.atomic():
        for key, state, start in [
            ("B", "active", now),
            ("C", "pending_start", now + timedelta(days=2)),
        ]:
            existing = Contract.objects.filter(member_id=ids[key])
            if existing.exists():
                assert existing.count() == 1, "Usa una nueva etiqueta"
                contract = existing.get()
            else:
                contract = formalize_contract(member_id=ids[key],
                    instalment_plan_id=plan.pk, venue_id=venue.pk,
                    start_date=start, amount=plan.price, now=now)
            event = ContractStatusHistory.objects.filter(contract=contract).order_by("-changed_at","-pk").first()
            assert event and event.status == state and contract.end_date > now, "Reserva no válida; usa otra etiqueta"
            assert contract.instalment_plan_id == plan.pk and contract.venue_id == venue.pk
            assert Payment.objects.filter(contract=contract, amount=plan.price).count() == 1
            if key == "C":
                assert timezone.localtime(contract.start_date).date() > now.date(), "Fecha futura ya consumida; usa otra etiqueta"
            ids[key + "_CONTRACT"] = contract.pk
        for key in "ADE":
            if Contract.objects.filter(member_id=ids[key]).exists():
                print(f"ATENCIÓN: socio {key} ya tiene contratos; usa otra etiqueta si necesitas un socio vacío.")

Path("/tmp/gym-demo-ids.env").write_text(
    "".join(f"{key}={value}\n" for key,value in ids.items()), encoding="utf-8")
Path("/tmp/gym-demo-base.json").write_text(
    serialize("json", fixture, indent=2), encoding="utf-8")
print("IDs:", ids)
PY
```

Solo si el bloque anterior terminó sin errores, copiar los resultados fuera del repositorio:

```bash
docker compose cp api:/tmp/gym-demo-ids.env "$DEMO_DIR/ids.env"
docker compose cp api:/tmp/gym-demo-base.json "$DEMO_DIR/base-fixture.json"
cat "$DEMO_DIR/ids.env"
```

Esperado: VENUE, PLAN, PRICE, A, B, C, D, E y, tras integración, B_CONTRACT y C_CONTRACT.

**No son IDs fijos:** se recuperan automáticamente de MySQL. Si falta US-07, ejecutar de nuevo cuando se haya integrado; el bloque base no duplica datos.

### 2.3. Verificar los datos

```bash
docker compose exec api uv run --no-sync python manage.py shell -c "from api.models import Member, InstalmentPlan; print(list(Member.objects.filter(person__email__endswith='@example.invalid').values('id','person__first_name','venue_id','status'))); print(list(InstalmentPlan.objects.filter(name='Demo trimestral').values('id','duration','price','status')))"
```

También puedes ver miembros y planes en Django Admin y las tablas en phpMyAdmin.

### 2.4. Fixture reutilizable (opcional)

El archivo base-fixture.json generado es una **fixture de Django** que incluye la empresa/sede de prueba, el plan, los cinco socios y sus cuentas ficticias sin contraseña utilizable. No contiene contratos, pagos ni el usuario administrador.

Para reutilizarla en **otra instalación de prueba recién migrada, sin usuarios ni registros de negocio**, copiar y cargar desde la raíz. No cargarla sobre la base existente: contiene PK y podría sustituir registros.

```bash
docker compose cp "$DEMO_DIR/base-fixture.json" api:/tmp/gym-demo-base.json
docker compose exec api uv run --no-sync python manage.py loaddata /tmp/gym-demo-base.json
```

Después crear el administrador y ejecutar la precarga para obtener contratos B y C e IDs. No subir la fixture a GitHub ni compartirla si la empresa/sede no era ficticia.

Fuente: [Django · Initial data/fixtures](https://docs.djangoproject.com/en/6.1/howto/initial-data/).

### 2.5. Checklist de datos

- [ ] Base de datos local exclusiva para pruebas.
- [ ] Empresa, sede y plan correctos.
- [ ] A y D sin contratos, E vacío.
- [ ] B activa y pagada; C con inicio futuro.
- [ ] ids.env en la carpeta de demo.
- [ ] Reserva intacta y sin cancelar.

**Siguiente:** [03 · Preparación de la sesión y ensayo](#03--preparación-de-la-sesión-y-ensayo).

[Volver al índice](#índice)

---

## 03 · Preparación de la sesión y ensayo

> Gymnasio CRUD · 17/12/2026 · Antes de presentar.  
> Completar las secciones 01 y 02. Mantener esta terminal abierta para la sección 04.

### 3.1. Abrir aplicaciones e iniciar sesión

| Aplicación | Acceso |
|---|---|
| Docker Desktop | Containers |
| Swagger | http://localhost:8000/api/docs |
| Django Admin | http://localhost:8000/admin/ |
| phpMyAdmin | http://localhost:8080 |
| OpenAPI | http://localhost:8000/api/openapi.json |

En Swagger: POST /api/auth/login → usuario administrador y contraseña → copiar access_token → Authorize (pegar el token sin Bearer). Dejar phpMyAdmin y Django Admin autenticados. No mostrar credenciales en pantalla.

### 3.2. Preparar variables de la terminal

Usar la misma etiqueta de la sección 02.

```bash
DEMO_LABEL=presentacion
DEMO_DIR="$HOME/demo-gym/$DEMO_LABEL"
API=http://localhost:8000/api
source "$DEMO_DIR/ids.env"
read -rsp "Pega access_token (sin Bearer): " TOKEN; echo
```

Comprobar rutas disponibles:

```bash
curl -fsS "$API/openapi.json" -o "$DEMO_DIR/openapi.json"
uv run --project gym python -c 'import json,sys; p=json.load(open(sys.argv[1]))["paths"]; print("\n".join(f"{m.upper()} {r}" for r,ops in p.items() if any(x in r for x in ("contract","payment","cancellation")) for m in ops if m in ("get","post","patch","put","delete")))' "$DEMO_DIR/openapi.json"
```

Esperado tras integración: POST /api/contracts; GET /api/members/{member_id}/contracts, /payments, /payments.csv; POST /api/contracts/{contract_id}/cancellations. Si faltan rutas, no continuar con sus pruebas HTTP; recurrir a pytest y evidencia disponible.

### 3.3. Preparar comandos cortos para el ensayo y el directo

Copiar una sola vez. No habrá que volver a escribir headers ni JSON.

```bash
new_key() {
  uv run --project gym python -c 'import uuid; print(uuid.uuid4())'
}
api_get() {
  curl -sS -H "Authorization: Bearer $TOKEN" -w '\nHTTP %{http_code}\n' "$API$1"
}
contract_post() {
  local data
  data=$(printf '{"member_id":%s,"instalment_plan_id":%s,"venue_id":%s,"start_date":"%s","payment":{"amount":"%s"}}' "$1" "$PLAN" "$VENUE" "$2" "$3")
  curl -sS -w '\nHTTP %{http_code}\n' -X POST "$API/contracts" \
    -H "Authorization: Bearer $TOKEN" -H "Idempotency-Key: $4" \
    -H "Content-Type: application/json" -d "$data"
}
cancel_post() {
  local data
  data=$(printf '{"observation":"%s"}' "$2")
  curl -sS -w '\nHTTP %{http_code}\n' -X POST "$API/contracts/$1/cancellations" \
    -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d "$data"
}
payments_csv() {
  curl -fsS -H "Authorization: Bearer $TOKEN" "$API/members/$1/payments.csv" -o "$2" && head -n 6 "$2"
}
```

### 3.4. Casos de ensayo relevantes y evidencias

Ejecutar solo una vez con D recién creado; **no usar A ni cancelar B**. Guardar capturas si las quieres enseñar. Los archivos se guardan en la carpeta local de demo.

#### 3.4.1. US-07/08 · Formalización, idempotencia y rechazo de importe

```bash
ENSAYO_START=$(TZ=Europe/Madrid date -Iseconds)
ENSAYO_KEY=$(new_key)
contract_post "$D" "$ENSAYO_START" "$PRICE" "$ENSAYO_KEY" | tee "$DEMO_DIR/ensayo-alta.txt"
contract_post "$D" "$ENSAYO_START" "$PRICE" "$ENSAYO_KEY" | tee "$DEMO_DIR/ensayo-reintento.txt"
```

Esperado: 201 en ambas peticiones y mismo ID. Introducir el ID devuelto para continuar:

```bash
read -rp "ID contrato de ensayo D: " D_CONTRACT
```

Misma clave, fecha diferente (conflicto):

```bash
OTHER_START=$(TZ=Europe/Madrid date -d '+120 days' -Iseconds)
contract_post "$D" "$OTHER_START" "$PRICE" "$ENSAYO_KEY" | tee "$DEMO_DIR/ensayo-conflicto.txt"
```

Esperado: 409 según pruebas de US-07. Importe incorrecto, socio E:

```bash
contract_post "$E" "$ENSAYO_START" "1.00" "$(new_key)" | tee "$DEMO_DIR/ensayo-pago-invalido.txt"
api_get "/members/$E/contracts?limit=10&offset=0"
api_get "/members/$E/payments?limit=10&offset=0"
```

Esperado: rechazo del pago y colecciones vacías.

#### 3.4.2. US-09/10 · Estados, paginación y reserva

```bash
api_get "/members/$C/contracts?limit=10&offset=0" | tee "$DEMO_DIR/ensayo-futuro.txt"
api_get "/members/$B/contracts?limit=10&offset=0" | tee "$DEMO_DIR/reserva-activa.txt"
api_get "/members/$B/payments?limit=10&offset=0"
payments_csv "$B" "$DEMO_DIR/reserva-pagos.csv"
```

Esperado: pending_start para C, active y pago íntegro para B. CSV con datos. Para comprobar paginación real necesitas varios registros; los límites y otros casos quedan en pytest.

#### 3.4.3. US-21 · Cancelación idempotente y conservación

```bash
cancel_post "$D_CONTRACT" "Cancelacion de ensayo" | tee "$DEMO_DIR/ensayo-cancelacion.txt"
cancel_post "$D_CONTRACT" "Cancelacion de ensayo" | tee "$DEMO_DIR/ensayo-cancelacion-reintento.txt"
cancel_post "$D_CONTRACT" "Motivo incompatible" | tee "$DEMO_DIR/ensayo-cancelacion-conflicto.txt"
api_get "/members/$D/contracts?limit=10&offset=0" | tee "$DEMO_DIR/ensayo-cancelado.txt"
api_get "/members/$D/payments?limit=10&offset=0" | tee "$DEMO_DIR/ensayo-pago-conservado.txt"
payments_csv "$D" "$DEMO_DIR/ensayo-pagos.csv"
```

Esperado: 201 → 200 (mismo evento) → 409, contrato cancelled y pago conservado. La comprobación de persistencia de la sección 04 también se puede ensayar aquí usando D_CONTRACT.

Si D ya fue cancelado antes, conservar la evidencia previa; para un ensayo nuevo, generar otra etiqueta en 02.

### 3.5. Preparar la operación en vivo

Justo antes de presentar, no antes de ejecutar las pruebas D/E:

```bash
MEMBER_ID=$A
START=$(TZ=Europe/Madrid date -Iseconds)
KEY=$(new_key)
api_get "/members/$MEMBER_ID/contracts?limit=10&offset=0"
```

Esperado: colección vacía. Si no está vacía, preparar otra etiqueta en 02 y volver a cargar ids.env; no borrar registros. Si cambia el día antes de formalizar, regenerar START y KEY (solo antes de enviar la primera petición).

Si vas a presentar en Swagger, generar el JSON exacto y la clave para copiar y pegar previamente en el formulario (sin ejecutar):

```bash
printf 'Idempotency-Key: %s\n' "$KEY"
printf '{"member_id":%s,"instalment_plan_id":%s,"venue_id":%s,"start_date":"%s","payment":{"amount":"%s"}}\n' "$MEMBER_ID" "$PLAN" "$VENUE" "$START" "$PRICE"
```

En Swagger, dejar desplegadas las rutas de contratos, cancelación y pagos; activar **Try it out** en la formalización y pegar el JSON y la clave (sin pulsar **Execute**). Dejar abierta la ficha del socio A y el plan Demo trimestral en Django Admin. En phpMyAdmin, abrir la base gym-api (o DB_NAME configurado). Abrir las evidencias guardadas y el CSV de ensayo o reserva en Excel/VS Code.

### 3.6. Checklist final · Antes de empezar las pruebas en vivo

- [ ] Entorno y datos de las secciones 01/02 completados.
- [ ] API integrada; rutas presentes en OpenAPI y JWT válido.
- [ ] Pytest sin fallos pendientes; resultado real guardado.
- [ ] API: idempotencia comprobada en las operaciones que la requieren (formalización y cancelación); reintentar sin duplicar registros ni pagos.
- [ ] Importe incorrecto rechazado; sin registros nuevos.
- [ ] Consulta y cancelación idempotente ensayadas; pago conservado.
- [ ] CSV real descargado y abierto.
- [ ] A sin contratos; B activa y pagada, intacta como reserva.
- [ ] Variables, funciones y pestañas listas; Swagger autorizado, formulario preparado, Django Admin y phpMyAdmin autenticados; no credenciales visibles.
- [ ] Evidencias reales: Docker, pytest, consultas/cancelación y CSV; capturas de Swagger y Django Admin para el plan B.
- [ ] Plan B acordado: si Swagger falla, terminal; si la API falla, evidencia de un ensayo real.

**Siguiente:** [04 · Flujo funcional · Demo en vivo](#04--flujo-funcional--demo-en-vivo).

[Volver al índice](#índice)

---

## 04 · Flujo funcional · Demo en vivo

> Gymnasio CRUD · 17/12/2026 · US-07, 08, 09, 10 y 21.  
> Usar la terminal ya preparada en la sección 03. No instalar, precargar ni autenticar durante el directo.  
> Tras integrar US-07 y verificar las rutas en OpenAPI.

### 4.1. Guion recomendado (1:30 de los cinco minutos del equipo)

| Tiempo | Acción |
|---|---|
| Tiempo | Acción |
|---|---|
| 0:00–0:10 | Django Admin: mostrar socio A y plan preparado (si otro compañero no lo ha mostrado) |
| 0:10–0:35 | Swagger: formalizar + pago (US-07/08) |
| 0:35–0:50 | Swagger: consultar contrato (US-09) |
| 0:50–1:10 | Swagger: cancelar y verificar nuevo estado (US-21) |
| 1:10–1:30 | Swagger: descargar CSV y mostrar que conserva el pago (US-10) |

**Objetivo de entrega:** nivel medio. La [rúbrica oficial](https://github.com/Bootcamp-P8-IA-Madrid/IA-Project-CRUD) pide Swagger interactivo, CSV, filtrado/paginación, códigos HTTP y pruebas; no exige hacer todas las pruebas desde Swagger ni demostrar Django Admin. La terminal es válida para probar la API; usa Swagger en directo y reserva los comandos 4.2 a 4.7 como alternativa.

Si solo tienes 1 minuto: consultar el contrato de reserva B, cancelar, revisar estado y abrir el CSV; no formalizar otro contrato si no hay tiempo. Si te encargan los cinco minutos, añadir Docker, idempotencia y persistencia.

#### 4.1.1. Swagger · pasos de la demo

[Swagger](http://localhost:8000/api/docs) · Autorización y cuerpo preparados en **3.1 y 3.5**.

1. **US-07/08** · Buscar `POST /api/contracts` → **Try it out** → clave `Idempotency-Key` y JSON preparados → **Execute**. Comprobar `201`, estado `active` y pago. Anotar ID del contrato.
2. **US-09** · `GET /api/members/{member_id}/contracts` → **Try it out** → ID de A (o B si se utiliza la reserva), `limit=10`, `offset=0` → **Execute**. Ver `200`, vigencia y estado.
3. **US-21** · `POST /api/contracts/{contract_id}/cancellations` → **Try it out** → ID del contrato → cuerpo `{"observation":"Cancelacion demo"}` → **Execute**. Ver `201`; volver al GET de contratos y ejecutarlo de nuevo para comprobar `cancelled`.
4. **US-10** · `GET /api/members/{member_id}/payments.csv` → **Try it out** → mismo socio → **Execute** → descargar archivo (si aparece **Download file**). Abrirlo para ver el pago conservado. Si Swagger no ofrece descarga, usar sección 4.5.

> **Ensayo visual:** practicar con el socio D y seguir 3.4; no consumir A ni cancelar B antes de la demo. Si falta alguna ruta, consultar OpenAPI y usar las evidencias reales de ensayo. No improvisar rutas.

#### 4.1.2. Django Admin · qué seleccionar

[Django Admin](http://localhost:8000/admin/) · Iniciar sesión antes de presentar. **Solo consultar; no guardar ni editar.**

~~~mermaid
flowchart TD
    A["Inicio de Django Admin"] --> B["API → Socios / Members"]
    A --> C["API → Planes de Pago / Instalment plans"]
    B --> D["Buscar Demo Gym Demo y abrir el socio A"]
    C --> E["Buscar Demo trimestral"]
    D --> F["Ver persona, sede y estado"]
    E --> G["Ver duración, precio y estado"]
~~~

| Pantalla | Acción rápida |
|---|---|
| Inicio de Admin | Seleccionar **Socios** (Members) dentro de la aplicación API. |
| Socios | Buscar por nombre o DNI → clic en el socio A. Comprobar persona, sede y estado. Para identificar su ID, mirar el identificador de la URL de la ficha. |
| Planes de Pago | Volver al inicio → **Planes de Pago** (Instalment plans) → buscar «Demo trimestral». Mostrar 3 meses, 120 € y estado activo. |
| Contratos / Pagos | Solo si aparecen al integrar la rama final: abrir el registro correspondiente y consultar sus datos sin editar. |

**Importante:** en el `admin.py` de `develop` revisado el 17/12/2026 (`b855c34`) están registrados Socios, Personas, Sedes, Compañías, Planes de Pago y Controles de Acceso; **no** Contratos, Pagos ni Historial de estados. Si siguen sin aparecer, mostrar persistencia y tablas reales con phpMyAdmin (4.6), no buscar esas opciones en Django Admin. Admin no reemplaza las pruebas de la API ni debe usarse para aplicar directamente reglas de negocio.

**Ayuda visual en la Wiki:** el diagrama anterior se renderiza en GitHub Wiki. Cuando practiques, captura con `Win + Mayús + S` el menú de Admin y la ficha de Socios/Planes, guarda las imágenes e insértalas mediante **Edit → Insert Image** (icono de imagen) con la URL de cada PNG. Puedes sustituir la URL de ejemplo en Markdown:

~~~markdown
![Django Admin: menú Socios y Planes de Pago](URL_DE_LA_IMAGEN)
~~~

[Instrucciones de imágenes en Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content) · [Diagramas Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams). No publicar capturas con contraseñas, tokens ni datos personales reales. El esquema anterior es orientativo, no una captura del entorno ejecutado.

**A partir de aquí:** terminal de respaldo y comprobación técnica.

### 4.2. US-07 + US-08 · Formalización y pago

Swagger: POST /api/contracts; Idempotency-Key = KEY; payload con MEMBER_ID, PLAN, VENUE, START y PRICE. Usar la terminal si quieres evitar escribir los valores a mano.

```bash
contract_post "$MEMBER_ID" "$START" "$PRICE" "$KEY"
read -rp "ID contrato devuelto: " CONTRACT_ID
```

Esperado: 201, current_status active, payment.amount=120.00 y fechas de vigencia calculadas.

Si hay tiempo: repetir la misma petición para evidenciar idempotencia (mismo ID y pago).

```bash
contract_post "$MEMBER_ID" "$START" "$PRICE" "$KEY"
```

### 4.3. US-09 · Consultar contrato

Swagger: GET /api/members/{member_id}/contracts.

```bash
api_get "/members/$MEMBER_ID/contracts?limit=10&offset=0"
```

Esperado: 200, plan, vigencia, active y datos del pago asociado.

### 4.4. US-21 · Cancelar y consultar el nuevo estado

Swagger: POST /api/contracts/{contract_id}/cancellations, body con observation = "Cancelacion demo".

```bash
cancel_post "$CONTRACT_ID" "Cancelacion demo"
api_get "/members/$MEMBER_ID/contracts?limit=10&offset=0"
```

Esperado: 201, cancelled, motivo y fecha. Si se repite exactamente la cancelación: 200, mismo evento.

### 4.5. US-10 · Consultar y descargar pagos

Swagger: GET /api/members/{member_id}/payments y /payments.csv.

```bash
api_get "/members/$MEMBER_ID/payments?limit=10&offset=0"
payments_csv "$MEMBER_ID" "$DEMO_DIR/pagos-demo.csv"
```

Esperado: el pago original sigue registrado; CSV con payment_id, contract_id, amount, payment_date. Abrir el archivo en Excel o VS Code. El CSV no se limita a la página del JSON.

### 4.6. Comprobación de persistencia (opcional en directo)

**Qué comprueba:** la API no solo devuelve una respuesta: los cambios están realmente guardados en MySQL.

Consulta directa, de solo lectura, mediante Django ORM (después de cancelar):

```bash
docker compose exec api uv run --no-sync python manage.py shell -c "from django.db import connection; from api.models import Contract,Payment,ContractStatusHistory as H; cid=int('$CONTRACT_ID'); print('Motor:',connection.vendor); print('Tablas:',Contract._meta.db_table,Payment._meta.db_table,H._meta.db_table); print('Contratos:',Contract.objects.filter(pk=cid).count()); print('Pagos:',list(Payment.objects.filter(contract_id=cid).values('id','amount','payment_date'))); print('Historial:',list(H.objects.filter(contract_id=cid).order_by('changed_at','pk').values('status','changed_at','observation')))"
```

Esperado tras una formalización y una cancelación: mysql; 1 contratación; 1 pago; historial pending_payment → active → cancelled. Si repites la cancelación, no debe aparecer otro evento cancelled.

Alternativa visual: phpMyAdmin → base configurada (gym-api) → tablas impresas por el comando → filtrar por ID de contrato. No editar las filas. Django Admin: mostrar las entidades registradas; usar phpMyAdmin si contratos/pagos aún no aparecen en Admin.

### 4.7. Plan B · Si falla la formalización en vivo

No repetir con una clave nueva si no sabes si la primera petición se guardó. Consultar primero US-09. Si necesitas cambiar al contrato de reserva:

```bash
MEMBER_ID=$B
CONTRACT_ID=$B_CONTRACT
api_get "/members/$MEMBER_ID/contracts?limit=10&offset=0"
```

Reanudar en el apartado 4.4 (cancelación). Si la API está caída, mostrar las capturas reales de la sesión, pytest y el CSV de ensayo/reserva. No presentar como ejecutada una operación que no funcionó.

### 4.8. Frase de cierre

«La contratación y el pago se confirman juntos. Podemos consultar y cancelar sin perder el historial, comprobar que los cambios persisten en MySQL y exportar los pagos a CSV».

Si te preguntan por casos adicionales, enseñar las evidencias preparadas en 03 (rechazo de pago, futuro, idempotencia y conflictos), no ejecutarlos en directo.

Nota: las rutas y resultados se basan en develop 491a2e9 y en las pruebas locales recientes de US-07. En la revisión del 17/12/2026 (develop b855c34), los routers de contratos/pagos/cancelaciones aún no estaban montados y los modelos correspondientes no estaban registrados en Django Admin. Falta validar la ejecución integrada en vuestra rama final; revisar OpenAPI antes de ensayar. El CSV verificado en código es el historial de pagos; no presupone que los otros informes CSV estén implementados.

[Volver al índice](#índice)



