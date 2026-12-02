## Instalar uv

Para el sistema operativo MacOS / Linux:

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Para el sistema operativo Windows:

```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Comprobar la instalación de `uv`:

```
uv --version
```

De esta forma, tienes instalada la herramienta `uv`.

---

## Instalar Python 3.13

Instalar el intérprete de Python versión `3.13` para la ejecución del proyecto:

```
uv python install 3.13
```

De esta forma, tienes instalada la versión `3.13` del intérprete de Python.

---

## Crear entorno virtual

Luego de instalar el intérprete de Python versión `3.13` debes crear un entorno virtual para la ejecución del proyecto:

```
uv venv --python 3.13
```

De esta forma, tienes creado un entorno virtual para la ejecución del proyecto.

---

## Instalar git hooks

Instalar hooks `pre-commit` para el repositorio `git`:

```
uv run pre-commit install
```

Ejecutar hooks `pre-commit` para el repositorio `git`:

```
uv run pre-commit run --all-files
```

De esta forma, tienes instalados los hooks `pre-commit` para el repositorio `git`.

---

## Crear archivo .env

Crear el archivo `.env` en base al archivo `.env.example` del proyecto:

```
cp .env.example .env
```

Abra y edite el archivo `.env`, al menos tres variables que a continuación describo:

La *Secret Key* del setting de Django

```
SECRET_KEY=your-secret-key-here
```

Usuario de conexión de la API al motor de base de datos:

```
DB_PASSWORD=my-user-password
```

Usuario administrador del motor de base de datos:

```
DB_ROOT_PASSWORD=my-root-password
```

Para generar contraseñas difíciles para los tres valores anteriores, ejecute el siguiente comando:

```
uv run python3 -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Ejecute al menos 3 veces para generar tres (03) contraseñas difíciles para cada valor.

**IMPORTANTE:** Para usar con Docker: si la clave contiene '$', escápalo como '$$' en este fichero.

De esta forma, has creado el archivo `.env` utilizado tanto para la ejecución del proyecto como para la ejecución en `Docker`.

---

## Crear base de datos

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

De esta forma, creaste la base de datos con la estructura de tablas por defecto.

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

De esta forma, creaste el usuario administrador de Django y actualizaste su contraseña.

---

## Ejecutar aplicación

Ejecutar comprobaciones de configuración del proyecto Django:

```
uv run python manage.py check
```

Ejecutar el proyecto Django:

```
uv run python manage.py runserver
```

De esta forma, tienes ejecutándose al mismo tiempo dos aplicaciones:

- Interfaz administrativa de Django http://localhost:8000/admin
- Aplicación GYM REST API http://localhost:8000/api/docs
- Especificación OpenAPI de GYM REST API http://localhost:8000/api/openapi.json

---

## Ejecutar pruebas

Ejecutar todas las pruebas con `pytest` del proyecto:

```
uv run pytest gym/tests/ -q
```

Ejecutar una prueba `pytest` de la configuración del proyecto:

```
uv run pytest tests/test_config.py
```

Ejecutar una prueba `pytest` del endpoint `/hello` del proyecto:

```
uv run pytest tests/test_hello.py
```

De esta forma, ejecutaste los tests unitarios de `pytest` del proyecto de Django.

---

## Despliegue del stack

Opcionalmente, para desplegar toda la instalación en un entorno de desarrollo, se usa la tecnología de contenedores Docker:

```
cd .. && docker compose up -d
```

Este desplegará tres contenedores:

- Servidor MySQL 8, utilizado como motor de base de datos.
- Aplicación web phpMyAdmin, utilizada como el cliente del motor de base de datos.
  - Interfaz de phpMyAdmin http://localhost:8080/phpmyadmin
- Aplicación API REST, nuestra aplicación API.
  - Interfaz administrativa de Django http://localhost:8080/admin
  - Aplicación GYM REST API http://localhost:8000/api/docs
  - Especificación OpenAPI de GYM REST API http://localhost:8000/api/openapi.json

De esta forma, desplegaste los contenedores de Docker necesarios para probar el proyecto de Django.

---

## Exportar OpenAPI Schema

Opcionalmente, puedes exportar **OpenAPI Schema**, sin necesidad de tener un servidor en funcionamiento:

```
uv run python manage.py export_openapi_schema --api config.urls.api --output schema.json --indent 2
```

De esta forma, se genera el archivo `schema.json` con el **OpenAPI Schema**.
