Tutorial de creación del proyecto

## Instaar uv

Para el sistema operativo MacOS / Linux:

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Para el sistema operativo Windows:

```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Inicializar el proyecto Python con `uv`:
```
uv init --no-package --python 3.13 gym
```

Acceder al directorio del proyecto `gym`:

```
cd gym/
```

---

Añadir la librería `django`:
```
uv add django==6.1.3
```

Sincronizar versiones:
```
uv sync
```

Crear projecto Django:
```
uv run django-admin startproject config .
```

Crear scripts de migraciones de las clases modelos de Django:
```
uv run python manage.py makemigrations
```

Ejecutar scripts de migraciones de las clases modelos de Django:
```
uv run python manage.py migrate
```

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

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar proyecto Django:
```
uv run python manage.py runserver
```



Crear aplicación de proyecto Django:
```
uv run python manage.py startapp api
```

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Sincronizar versiones:
```
uv sync
```

Crear scripts de migraciones de las clases modelo de Django:
```
uv run python manage.py makemigrations
```

Ejecutar scripts de migraciones de las clases modelo de Django:
```
uv run python manage.py migrate
```

Ejecutar la ayuda del django admin por línea de comando:
```
uv run python manage.py --help
```

---

Añadir la librería `django-ninja`:
```
uv add django-ninja==1.8.0
```

Sincronizar versiones:
```
uv sync
```

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar projecto Django:
```
uv run python manage.py runserver
```

---

Añadir la libreria `python-dotenv`:
```
uv add python-dotenv==1.2.4
```

Sincronizar versiones:
```
uv sync
```

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar proyecto Django:
```
uv run python manage.py runserver
```

---

Añadir la librería `django-debug-toolbar`:
```
uv add --group dev django-debug-toolbar==8.0.0
```

Sincronizar versiones:
```
uv sync
```

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar proyecto Django:
```
uv run python manage.py runserver
```

---

Añadir la librería `django-localflavor`:
```
uv add django-localflavor==5.1
```

Sincronizar versiones:
```
uv sync
```

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar proyecto Django:
```
uv run python manage.py runserver
```

---

Añadir la librería `pre-commit`:
```
uv add --group dev pre-commit==4.7.0
```

Instalar hooks pre-commit para git:
```
uv run pre-commit install
```

Ejecutar hooks pre-commit para git:
```
uv run pre-commit run --all-files
```

---

Añadir la librería `pytest`:
```
uv add --dev "pytest==9.2.0"
```

Añadir la librería `pytest-django`:
```
uv add --dev "pytest-django==4.14.0"
```

Sincronizar versiones:
```
uv sync
```

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar proyecto Django:
```
uv run python manage.py runserver
```

Ejecutar pruebas con `pytest`:
```
uv run pytest tests/test_config.py
```

---

Añadir la librería `django-ninja-auth`:
```
uv add --dev "django-ninja-auth==0.1.7"
```

Sincronizar versiones:
```
uv sync
```

Ejecutar comprobaciones de configuraciones del proyecto Django:
```
uv run python manage.py check
```

Ejecutar proyecto Django:
```
uv run python manage.py runserver
```

---

Añadir la librería `pymysql`:

```
uv add pymysql==1.2.4 --group mysql
```

Sincronizar versiones:
```
uv sync
```

Ejecutar proyecto Django:
```
uv run python manage.py runserver
```

---

Generar contraseñas difíciles:

```
uv run --project gym python3 -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```
