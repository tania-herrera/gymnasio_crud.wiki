## Instaar uv

Para el sistema operativo MacOS / Linux:

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Para el sistema operativo Windows:

```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```
uv --version
```

---

## Crear base de datos proyecto Django

Acceder al directorio del proyecto `gym`:

```
cd gym/
```

Crear scripts de migraciones de las clases modelo de Django:
```
uv run python manage.py makemigrations
```

Ejecutar scripts de migraciones de las clases modelo de Django:
```
uv run python manage.py migrate
```

De esta forma creaste la base de datos con la estructura de tablas por defecto.

## Gestión de usuarios

Crear usuario administrador de Django:
```
uv run python manage.py createsuperuser \
    --username admin \
    --email admin@example.com \
    --noinput
```

Cambiar contraseña del usuario administrador de Django:
```
uv run python manage.py changepassword admin
```

---

## Ejecutar aplicación

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar el proyecto Django:
```
uv run python manage.py runserver
```

---

## Ejecutar pruebas

Ejecutar pruebas con `pytest`:
```
uv run pytest tests/test_config.py
```

---

## Utilidades

Generar contraseñas difíciles:

```
uv run --project gym python3 -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```
