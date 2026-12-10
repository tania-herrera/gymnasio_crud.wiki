# Instalación y puesta en marcha de Gymnasio CRUD

> **Versión:** 0.3 · 2026-12-09
> **Estado:** Propuesta de actualización pendiente de revisión y aprobación del equipo.
>
> Este documento explica el procedimiento común para obtener, configurar, ejecutar y comprobar Gymnasio CRUD. **Antes de comenzar la sección 2, completa obligatoriamente la guía de preparación correspondiente a tu sistema operativo.**
>
> **Versión de referencia:** rama `develop` del repositorio del equipo. Esta guía presupone que los cambios necesarios ya están integrados en esa rama.
>
> **Criterio de ejecución:** los comandos habituales se ejecutan desde la terminal integrada de Visual Studio Code. En Windows, VS Code debe estar conectado a Ubuntu mediante WSL; en macOS, la terminal integrada utiliza la shell del propio sistema.
>
> **Ejecución Python:** utilizamos `uv` y `uv run`. No es necesario activar manualmente el entorno virtual.

---

## 1. Requisitos previos y elección de la guía


### 1.1. Herramientas necesarias para el desarrollo

| Herramienta | Finalidad | Estado y preparación |
|---|---|---|
| **Visual Studio Code** | Editor para trabajar con el código. | Ya instalado en los equipos del equipo. |
| **Git** | Clonar el repositorio y gestionar los cambios. | Se comprueba o instala en la guía específica de cada sistema operativo. |
| **`uv`** | Gestionar Python, las dependencias y la ejecución de comandos. | Se instala y comprueba en la guía específica de cada sistema operativo. |
| **Python 3.13** | Intérprete requerido por el proyecto. | `uv` lo localiza o instala dentro del entorno de trabajo. |

**Herramientas para el entorno integrado (instalación posterior):**

| Herramienta | Finalidad | Consideraciones |
|---|---|---|
| **Docker Desktop** | Ejecutar los servicios integrados mediante contenedores. | Se prepara en la sección correspondiente del entorno integrado. |
| **Docker Compose** | Gestionar MySQL, phpMyAdmin y la API como servicios coordinados. | Se utiliza a través de Docker Desktop.

### 1.2. Selecciona la guía de preparación según tu sistema operativo

Antes de continuar con la sección 2, prepara tu equipo siguiendo la guía que corresponda:

- **Windows:** [Preparación del entorno de desarrollo en Windows](preparacion_entorno_windows.md). El entorno principal de desarrollo será Ubuntu mediante WSL2.
- **macOS:** - **macOS:** [Preparación del entorno de desarrollo en macOS](Preparación-del-entorno-de-desarrollo-en-macOS). Se trabaja directamente desde macOS, sin WSL2 ni Ubuntu.

Cada guía específica incluye la configuración y comprobación de Docker Desktop correspondiente al sistema operativo:

- **Windows:** habilitar el motor basado en WSL2 y la integración con la distribución Ubuntu utilizada por Visual Studio Code.
- **macOS:** comprobar que Docker Desktop está iniciado y que sus comandos están disponibles desde la terminal de macOS.

Cada guía específica termina con una lista de verificación del sistema. Una vez completada, regresa a este documento y comienza en la **sección 2**; a partir de ahí, el procedimiento es común para ambos sistemas operativos.



### 1.3. Diferencia entre el entorno local y Docker

La preparación del entorno local y la preparación del entorno Docker son etapas diferenciadas.

El equipo puede comenzar con la preparación local del proyecto, la gestión de dependencias, el desarrollo y las comprobaciones que no requieran acceder a la base de datos integrada.

Docker Desktop se preparará posteriormente para ejecutar el entorno integrado y realizar las comprobaciones que requieren la conexión real entre Django y MySQL.

**Entorno local de desarrollo**

Se utiliza para trabajar con el código, gestionar Python y las dependencias, ejecutar comandos locales de Django, ejecutar `pytest` e instalar los hooks de `pre-commit`. En Windows, este entorno es Ubuntu/WSL2; en macOS, es el propio sistema.

**Entorno Docker**

Se utiliza para ejecutar MySQL, phpMyAdmin y la API Django como servicios integrados, aplicar las migraciones existentes durante el arranque y comprobar la conexión real entre Django y MySQL.

La imagen Docker incorpora Python y `uv`; los comandos ejecutados dentro de los contenedores utilizan las herramientas de esa imagen. Esto no sustituye la preparación local necesaria para desarrollar.


### 1.4. Qué terminal utilizar

| Tarea | Windows | macOS |
|---|---|---|
| Preparar WSL2 y Ubuntu | PowerShell (solo durante la guía 02) | No aplica |
| Configurar Docker Desktop | Docker Desktop: motor WSL2 e integración con Ubuntu | Docker Desktop: comprobar que el motor está iniciado |
| Procedimiento habitual del proyecto (secciones 2 a 7) | Terminal integrada de VS Code conectada a Ubuntu | Terminal integrada de VS Code con shell de macOS |
| Git, `uv`, Python, Django y `pytest` | Terminal integrada de VS Code conectada a Ubuntu | Terminal integrada de VS Code con shell de macOS |
| Docker Compose y comandos dentro de contenedores | Terminal integrada de VS Code conectada a Ubuntu | Terminal integrada de VS Code con shell de macOS |

Los comandos de Docker Compose son comunes para ambos sistemas operativos. La diferencia está en la preparación y conexión inicial de Docker Desktop con el entorno de trabajo.

---

## 2. Obtener el código del proyecto

A partir de este punto, el procedimiento es común para Windows (Ubuntu/WSL2) y macOS.

### 2.1. Abrir la terminal integrada correcta

**Contexto:** Visual Studio Code · Terminal integrada · Entorno local.

Abre Visual Studio Code conectado al entorno preparado en la guía de tu sistema operativo y abre una terminal integrada (**Terminal → New Terminal**).

Todos los comandos locales y de Docker Compose de esta guía se ejecutan desde esa terminal integrada.

### 2.2. Clonar el repositorio

**Contexto:** Visual Studio Code · Terminal integrada · Directorio personal (`~`) y luego `~/proyectos` · Entorno local.

Crea una carpeta de trabajo y sitúate en ella:

```bash
mkdir -p ~/proyectos
cd ~/proyectos
```

Clona el repositorio desde la rama `develop`:

```bash
git clone --branch develop --single-branch https://github.com/tania-herrera/gymnasio_crud.git
```

Accede a la carpeta del repositorio:

```bash
cd gymnasio_crud
```

Esta carpeta será la **raíz del repositorio**. Si todavía no la tienes abierta como espacio de trabajo en Visual Studio Code, ábrela en el editor para trabajar cómodamente con los archivos del proyecto.

### 2.3. Estructura relevante del repositorio

```text
gymnasio_crud/
├── .env.example
├── docker-compose.yml
├── Dockerfile
├── .pre-commit-config.yaml
└── gym/
    ├── .python-version
    ├── pyproject.toml
    ├── uv.lock
    ├── manage.py
    ├── config/
    └── tests/
```

### 2.4. Identificar la versión descargada

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno local.

```bash
git branch --show-current
git rev-parse HEAD
git log -1 --format="%H%n%cI%n%s"
git status --short
```

El comando `git rev-parse HEAD` permite identificar el commit sobre el que estás trabajando. `git status --short` permite comprobar si tienes cambios locales sin registrar.

La rama de trabajo esperada para esta guía es `develop`. Si necesitas registrar una prueba o comunicar una incidencia, anota también el hash del commit y si existían cambios locales sin commit.

---

### 2.5. Actualizar una copia local existente

Si ya tienes una copia local del repositorio y necesitas actualizarla para trabajar con la versión más reciente de `develop`, puedes seguir este procedimiento.

Pero si acabas de clonar el repositorio siguiendo el apartado 2.2, no necesitas realizar este procedimiento. La copia local ya se ha obtenido desde la rama `develop`, puedes pasar al siguiente apartado.

Este flujo también permite eliminar una rama local antigua que ya no se necesita, como `pull_15`.

**Contexto de ejecución**

- **Editor:** Visual Studio Code.
- **Terminal:** terminal integrada de VS Code.
- **Ubicación:** raíz del repositorio `gymnasio_crud/`.
- **Entorno:** copia local existente.

#### 2.5.1. Comprobar el estado del repositorio

Antes de actualizar el repositorio, comprueba en qué rama estás y si tienes cambios locales.

```bash
git branch --show-current
git status
````

Revisa el resultado antes de continuar.

**Importante:** este procedimiento está pensado para quienes no necesitan conservar los cambios ni los commits locales de la copia que van a actualizar. Si tienes trabajo pendiente que quieras conservar, no continúes con los siguientes pasos.

#### **2.5.2. Actualizar la información del repositorio remoto**

Descarga la información más reciente del repositorio remoto y elimina las referencias a ramas remotas que ya no existen.

```
git fetch origin --prune
```

Este comando actualiza las referencias locales del repositorio remoto `origin`, pero no modifica todavía los archivos de tu proyecto.

#### **2.5.3. Revisar y eliminar archivos no rastreados (opcional)**

Si tienes archivos o carpetas que no están registrados en Git y quieres eliminarlos, primero comprueba cuáles serían afectados:

```
git clean -nd
```

Si estás seguro de que no necesitas esos archivos, puedes eliminarlos con:

```
git clean -fd
```

**Precaución:** este comando elimina archivos y carpetas no rastreados por Git. Comprueba siempre el resultado del comando de revisión antes de ejecutarlo.

No utilices la opción `-x`, ya que también eliminaría archivos ignorados por Git, como determinados archivos de configuración o entornos locales.

#### **2.5.4. Cambiar a la rama develop**

Si ya tienes la rama `develop` en tu repositorio local, cambia a ella:

```
git switch develop
```

Si no existe una rama local `develop`, créala a partir de la rama remota:

```
git switch --track -c develop origin/develop
```

#### **2.5.5. Igualar la rama local con la versión remota**

Una vez situado en `develop`, ejecuta:

```
git reset --hard origin/develop
```

Este comando hace que tu rama local `develop` quede exactamente en el mismo commit que la rama remota `origin/develop`.

**Precaución:** `git reset --hard` descarta los cambios locales en archivos rastreados por Git y los commits locales de `develop` que no estén en la rama remota. Utilízalo únicamente si no necesitas conservar ese trabajo.

#### **2.5.6. Eliminar una rama local antigua (opcional)**

Si ya no necesitas una rama local antigua, puedes eliminarla.

Por ejemplo, para eliminar `pull_15`:

```
git branch -D pull_15
```

Este comando elimina únicamente la rama local. No elimina la rama del repositorio remoto ni modifica el trabajo de otros integrantes.

**Importante:** asegúrate de estar situado en `develop` antes de eliminar la rama antigua.

#### **2.5.7. Verificar la actualización**

Comprueba que estás en `develop` y que tu copia local está sincronizada con el repositorio remoto:

```
git branch
git status -sb
```

El resultado esperado en el estado del repositorio es:

```
## develop...origin/develop
```

Esto indica que la rama local `develop` está sincronizada con `origin/develop` y que no hay cambios pendientes.

A partir de este punto, puedes continuar con el flujo habitual de trabajo: crear una nueva rama para tu historia de usuario y desarrollar los cambios correspondientes.




---


## 3. Preparar el entorno local del proyecto

Esta sección continúa directamente tras completar la guía de tu sistema operativo y clonar el repositorio. Todas las instrucciones son válidas para Windows (Ubuntu/WSL2) y macOS.

### 3.1. Verificación rápida antes de sincronizar

Antes de sincronizar las dependencias, confirma que ya completaste la lista final de tu guía de sistema operativo:

- Visual Studio Code está abierto en el entorno correcto y la terminal integrada responde en ese entorno.
- Git, `uv` y Docker Compose están disponibles desde la terminal integrada.
- `uv python find 3.13` localiza un intérprete compatible (o ya instalaste Python 3.13 con `uv python install 3.13`).
- Docker Desktop está iniciado.

### 3.2. Confirmar la versión de Python del proyecto

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno local.

La versión del proyecto está definida en `gym/.python-version`, cuyo contenido esperado es `3.13`:

```bash
cat gym/.python-version
```

El archivo debe indicar `3.13`.

No es necesario que la versión global de Python del sistema operativo coincida con la del proyecto. La versión global pertenece al sistema operativo; la versión del proyecto está definida en `gym/.python-version` y `uv` selecciona automáticamente el intérprete correspondiente. No desinstales ni modifiques la versión global para hacerla coincidir.

### 3.3. Sincronizar las dependencias locales

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno local.

Ejecuta el procedimiento acordado por el equipo:

```bash
uv sync --project gym --group dev --group mysql
```

Este comando sincroniza el entorno con las dependencias principales, las herramientas del grupo `dev` y el controlador MySQL del grupo `mysql`.

Comprueba la versión de Python seleccionada y que PyMySQL está disponible:

```bash
uv run --project gym python --version
uv run --project gym python -c "import pymysql; print('PyMySQL disponible:', pymysql.__version__)"
```

No crees ni actives manualmente el entorno virtual. Utiliza `uv run` para ejecutar los comandos del proyecto.

### 3.4. Dónde se encuentra la configuración

La configuración de Python y dependencias se encuentra dentro de `gym/`:

- `gym/.python-version`: versión de Python seleccionada.
- `gym/pyproject.toml`: definición del proyecto y sus dependencias.
- `gym/uv.lock`: versiones concretas bloqueadas para reproducir el entorno.

---

## 4. Dependencias y herramientas de desarrollo

### 4.1. Comprender los grupos de dependencias

En `gym/pyproject.toml` las dependencias se organizan en:

- **Dependencias principales:** necesarias para ejecutar el proyecto Django y su API.
- **Grupo `dev`:** herramientas utilizadas para comprobaciones y tareas de desarrollo, entre ellas `pre-commit`, `pytest` y `pytest-django`.
- **Grupo `mysql`:** incluye `pymysql`, controlador utilizado para conectar Django con MySQL.

La separación permite instalar las herramientas necesarias según el entorno y la finalidad.

### 4.2. Dependencias incluidas en la sincronización

La sincronización local se realiza una sola vez, siguiendo el procedimiento de la sección 3.3 (`uv sync --project gym --group dev --group mysql`). Si ya completaste correctamente ese paso, no necesitas repetirlo para continuar con esta guía.

### 4.3. Comprobar las herramientas

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno local.

Comprueba que Django y `pytest` están disponibles a través del entorno gestionado por `uv`:

```bash
uv run --project gym python -m django --version
uv run --project gym pytest --version
```

### 4.4. Instalar los hooks de `pre-commit`

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno local.

El proyecto utiliza `pre-commit` (incluido en el grupo `dev`) para ejecutar comprobaciones automáticas antes de registrar cambios en Git. Su configuración se encuentra en `.pre-commit-config.yaml`.

Instala los hooks en tu clon local:

```bash
uv run --project gym pre-commit install
```

La instalación de los hooks deja preparado el repositorio para que Git los ejecute en los eventos configurados.

No es necesario ejecutar manualmente todos los hooks para instalar o levantar la aplicación. La ejecución manual completa es una comprobación adicional de validación.

Entre las comprobaciones configuradas se encuentran:

- Eliminación de espacios en blanco innecesarios.
- Corrección de finales de archivo.
- Validación de archivos YAML y TOML.
- Detección de conflictos de merge.
- Análisis y formato de código Python con Ruff.
- Comprobación de configuración de Django.
- Ejecución de pruebas rápidas con `pytest`.

Los hooks locales de Django y `pytest` utilizan también `uv run --project gym`, evitando depender de la activación manual del entorno virtual.

**Importante:** instalar los hooks no significa que todas las pruebas estén validadas. La ejecución manual de los hooks, la suite completa de `pytest` y la puesta en marcha de la aplicación son comprobaciones diferentes.

---

## 5. Configurar y ejecutar Docker Compose

> **Procedimiento común:** todas las instrucciones de esta sección son válidas por igual para Windows (Ubuntu/WSL2) y macOS, una vez completada la preparación de la guía correspondiente.

Docker Compose permite ejecutar la aplicación integrada con sus servicios (`db`, `phpmyadmin` y `api`).

### 5.1. Preparar el archivo `.env`

**Contexto:** Visual Studio Code · Terminal integrada (y editor de VS Code) · Raíz del repositorio (`gymnasio_crud/`) · Entorno local.

El archivo de ejemplo `.env.example` se encuentra en la raíz del repositorio. Crea tu archivo de configuración local:

```bash
cp .env.example .env
```

Abre `.env` en Visual Studio Code y sustituye los valores de ejemplo por valores propios.

Una configuración de referencia contiene estas variables:

```dotenv
SECRET_KEY=your-secret-key-here
MYSQL_VERSION=8.4
DB_ENGINE=django.db.backends.mysql
DB_NAME=gym-api
DB_USER=gimnasio
DB_PASSWORD='my-user-password'
DB_ROOT_PASSWORD='my-root-password'
DB_HOST=db
DB_PORT=3306
PHPMYADMIN_PORT=8080
```

Comprueba que `DB_HOST=db` esté definido y **no comentado**. El archivo `.env.example` de la rama revisada tiene esta variable comentada, por lo que es necesario descomentarla y verificarla al preparar tu `.env`.

### 5.2. Generar la `SECRET_KEY`

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno local.

Django necesita una clave secreta para sus funciones de seguridad. Una vez sincronizadas las dependencias locales, genera una clave con Django:

```bash
uv run --project gym python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

Copia el resultado en la variable `SECRET_KEY` de `.env`. Este comando utiliza Python y Django del entorno local gestionado por `uv` y no requiere que los contenedores estén iniciados.

No reutilices esta clave como contraseña de MySQL.

### 5.3. Configurar las contraseñas de MySQL

**Contexto:** Visual Studio Code · Editor de texto (archivo `.env` en la raíz del repositorio) · Entorno local.

Genera dos contraseñas aleatorias e independientes:

- `DB_PASSWORD`: contraseña del usuario de la aplicación.
- `DB_ROOT_PASSWORD`: contraseña del usuario administrador de MySQL.

Escríbelas entre comillas simples:

```dotenv
DB_PASSWORD='contraseña-generada-para-la-aplicación'
DB_ROOT_PASSWORD='contraseña-generada-para-root'
```

- No utilices la misma contraseña para ambas cuentas.
- Evita incluir una comilla simple dentro de las contraseñas.
- No compartas los valores reales de `.env` ni subas ese archivo al repositorio.

### 5.4. Tratamiento del carácter `$`

**Contexto:** Visual Studio Code · Editor de texto (archivo `.env` en la raíz del repositorio) · Entorno local.


- **Para `SECRET_KEY` (utilizar `$$`):** si la clave contiene `$`, duplica ese carácter al escribirla en `.env`. Por ejemplo, `abc$xyz` se escribe:

```dotenv
SECRET_KEY=abc$$xyz
```

- **Para `DB_PASSWORD` y `DB_ROOT_PASSWORD` (utilizar comillas simples):**

```dotenv
DB_PASSWORD='contraseña-generada'
DB_ROOT_PASSWORD='contraseña-generada'
```

No intercambies los procedimientos: `SECRET_KEY` utiliza `$$`; las contraseñas de MySQL utilizan comillas simples.

### 5.5. Comprender la configuración de variables

Docker Compose utiliza el `.env` de la raíz para resolver las variables de `docker-compose.yml` (por ejemplo, `image: mysql:${MYSQL_VERSION}`). Además, el servicio `api` declara `env_file: .env`, lo que incorpora las variables del archivo al entorno del contenedor.

Conviene distinguir entre:

- El `.env` que Compose usa para interpolar el archivo YAML.
- El `env_file` que introduce variables en el contenedor.
- Las variables definidas directamente en la terminal.
- Los valores declarados en `environment` dentro de `docker-compose.yml`.

Si un valor no coincide con el esperado, identifica primero de dónde procede sin imprimir ni compartir secretos.

**Diagnóstico opcional de variables no sensibles dentro de `api`**
**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Ejecución dentro del contenedor Docker `api`.

```bash
docker compose exec api sh -c 'printf "DB_HOST=%s\nDB_NAME=%s\nDB_USER=%s\n" "$DB_HOST" "$DB_NAME" "$DB_USER"'
```

No imprimas `DB_PASSWORD`, `DB_ROOT_PASSWORD` ni `SECRET_KEY`.

### 5.6. Validar la configuración de Compose

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno local (Docker Compose).

Comprueba los servicios declarados:

```bash
docker compose config --services
```

Los servicios esperados son:

```text
db
phpmyadmin
api
```

Valida la configuración sin imprimir el modelo completo:

```bash
docker compose config --quiet
```

Si aparecen advertencias sobre variables no definidas, revisa el archivo `.env`, los nombres de las variables y los valores utilizados en `docker-compose.yml`.

### 5.7. Construir y levantar los servicios

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno Docker (gestionado con Docker Compose).

```bash
docker compose up -d --build
```

Este comando construye las imágenes que corresponda y levanta los servicios en segundo plano:

1. **`db`:** servidor MySQL.
2. **`phpmyadmin`:** interfaz de administración de MySQL.
3. **`api`:** aplicación Django (espera a que `db` alcance el estado `healthy` antes de arrancar).

Comprueba el estado de los contenedores:

```bash
docker compose ps -a
```

Para consultar los logs de MySQL o de la API:

```bash
docker compose logs --tail=100 db
docker compose logs --tail=100 api
```

Si la API no inicia, consulta sus logs antes de modificar archivos o reconstruir configuraciones por tu cuenta.

---

## 6. Verificar la aplicación y la conexión con MySQL

> **Procedimiento común:** todas las instrucciones de esta sección son válidas por igual para Windows (Ubuntu/WSL2) y macOS, una vez iniciados los servicios de la sección 5.

### 6.1. Acceder a las aplicaciones

**Contexto:** Navegador web del equipo · Servicios publicados por Docker en `localhost`.

Una vez que los servicios estén activos, las direcciones configuradas son:

| Aplicación | Dirección |
|---|---|
| phpMyAdmin | `http://localhost:8080` |
| Django Admin | `http://localhost:8000/admin` |
| Swagger | `http://localhost:8000/api/docs` |
| OpenAPI | `http://localhost:8000/api/openapi.json` |

La disponibilidad de estas direcciones depende de que los servicios correspondientes estén iniciados y funcionando.

### 6.2. Comprobar la conexión Django–MySQL

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Ejecución dentro del contenedor Docker `api`.

Que Django arranque no garantiza por sí solo que la conexión con MySQL funcione correctamente.

Para comprobar la conexión real desde Django, ejecuta:

```bash
docker compose exec api uv run python manage.py shell -c "from django.db import connection; connection.ensure_connection(); cursor = connection.cursor(); cursor.execute('SELECT 1'); print('Motor:', connection.vendor); print('Consulta:', cursor.fetchone()); cursor.close()"
```

Si la conexión funciona, Django mostrará el motor de base de datos utilizado y el resultado de la consulta.

Si aparece un error:

1. Comprueba que `db` esté activo y `healthy` mediante `docker compose ps -a`.
2. Consulta los logs de MySQL (`docker compose logs --tail=100 db`).
3. Consulta los logs de la API (`docker compose logs --tail=100 api`).
4. Comprueba que el contenedor recibe `DB_HOST=db`.
5. Revisa las credenciales y la persistencia del volumen.
6. Si el problema continúa, conserva el mensaje de error y comunícalo al equipo.

### 6.3. Crear un usuario administrador

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Ejecución dentro del contenedor Docker `api`.

Para crear un usuario administrador en la aplicación integrada:

```bash
docker compose exec api uv run python manage.py createsuperuser
```

Este comando se ejecuta dentro del contenedor `api` y utiliza la base de datos configurada en Docker. No debe confundirse con crear un usuario desde el entorno local, ya que podría apuntar a otra base de datos.

---

## 7. Trabajar con Django y ejecutar pruebas

Esta sección distingue claramente entre los comandos del **entorno local** (`uv run ...`) y los comandos ejecutados **dentro de Docker** (`docker compose exec api ...`).

### 7.1. Convención para ejecutar comandos locales

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) o carpeta `gym/` · Entorno local.

Desde la raíz del repositorio (`gymnasio_crud/`), utiliza `--project gym`:

```bash
uv run --project gym ...
```

Por ejemplo:

```bash
uv run --project gym python gym/manage.py check
```

Si trabajas desde la carpeta `gym/`, puedes ejecutar:

```bash
uv run ...
```

Por ejemplo:

```bash
uv run python manage.py check
```

En ambos casos se utiliza `uv run`. No es necesario activar manualmente `.venv`.

### 7.2. Comprobación de Django en el entorno local

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) o `gym/` · Entorno local.

Desde la raíz del repositorio:

```bash
uv run --project gym python gym/manage.py check
```

Desde `gym/`:

```bash
uv run python manage.py check
```

Para evitar confusiones entre el entorno local y Docker, conviene distinguir tres operaciones diferentes dentro de este procedimiento:

Para evitar confusiones entre el entorno local y Docker, distingue estas tres operaciones:

- **Comprobación local con `manage.py check`:** ejecuta las comprobaciones del sistema de Django para detectar errores de configuración. No arranca un servidor, no aplica migraciones y no constituye una prueba de conexión real con MySQL.
- **Operaciones con la base de datos integrada (Docker):** `DB_HOST=db` configura la conexión de Django con MySQL a través del servicio `db` de Docker Compose. Las operaciones que requieren utilizar esta base de datos (migraciones, creación de superusuario o verificación de conexión) deben ejecutarse dentro del contenedor `api`, mediante `docker compose exec api ...`. Este procedimiento no contempla ni requiere una configuración local independiente de base de datos.
- **Pruebas locales con `pytest`:** consulta el apartado 7.5 para conocer el procedimiento de ejecución.


### 7.3. Migraciones: comprobaciones y ejecución en el entorno integrado Docker

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Ejecución dentro del contenedor Docker `api`.

Las migraciones mantienen la estructura de la base de datos sincronizada con los modelos de Django. Aunque escribas los comandos desde la terminal integrada de VS Code, `docker compose exec api` hace que se ejecuten dentro del contenedor `api`.

Es fundamental distinguir entre las tres operaciones siguientes y no utilizar una como sustituta de otra:

**1. Consultar el estado de las migraciones (`showmigrations`)**

```bash
docker compose exec api uv run python manage.py showmigrations
```

Muestra las migraciones disponibles para las aplicaciones de Django e indica cuáles están aplicadas con `[X]` y cuáles siguen pendientes (sin marca). Solo consulta el estado: no crea archivos ni aplica cambios.

**2. Detectar cambios en los modelos sin migración (`makemigrations --check --dry-run`)**

```bash
docker compose exec api uv run python manage.py makemigrations --check --dry-run
```

Comprueba si existen cambios en los modelos que requerirían generar nuevas migraciones, sin crear archivos:

- `--check`: comprueba si hay cambios pendientes de convertir en migraciones.
- `--dry-run`: realiza la comprobación sin escribir archivos de migración.

Si no hay cambios pendientes, Django muestra `No changes detected`. Este comando no crea archivos ni aplica migraciones en la base de datos.

**3. Aplicar las migraciones pendientes (`migrate`)**

```bash
docker compose exec api uv run python manage.py migrate
```

Aplica en la base de datos las migraciones pendientes. El servicio `api` también aplica las migraciones existentes durante su arranque, según la configuración del proyecto.

La generación efectiva de nuevos archivos de migración cuando se modifican modelos pertenece al flujo de desarrollo y debe seguir las instrucciones técnicas acordadas por el equipo. Estos comandos de comprobación no convierten las migraciones en un paso obligatorio de instalación.

### 7.4. Ejecutar la aplicación integrada

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno Docker (y navegador web para acceder).

Para levantar la aplicación de esta entrega, utiliza Docker Compose según la sección 5. No se presenta `runserver` como procedimiento local de ejecución porque no existe una configuración local de base de datos separada y probada que garantice qué base utilizará Django.

Con los servicios iniciados, Django se ejecuta dentro del contenedor `api` y se consulta desde el navegador mediante las direcciones de la sección 6.1.

Para consultar estado y logs:

```bash
docker compose ps -a
docker compose logs --tail=100 api
```

Recuerda la separación: `uv run --project gym ...` ejecuta comprobaciones en el **entorno local**; `docker compose exec api ...` ejecuta comandos **dentro del contenedor `api`**. No son intercambiables.

### 7.5. Ejecutar pruebas con `pytest`

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) o `gym/` · Entorno local.

Desde la raíz del repositorio:

```bash
uv run --project gym pytest -q
```

Desde `gym/`:

```bash
uv run pytest -q
```

Para ejecutar un archivo concreto desde la raíz:

```bash
uv run --project gym pytest gym/tests/test_config.py -q
```

Las dependencias de `pytest` pertenecen al grupo `dev`, por lo que requieren haber ejecutado la sincronización local de la sección 3.3.

**Importante sobre Docker:** el `Dockerfile` actual utiliza:

```dockerfile
RUN uv sync --frozen --no-dev --group mysql
```

La opción `--no-dev` excluye las dependencias de desarrollo. Por tanto, no debe asumirse que `pytest` está disponible dentro del contenedor `api`. Un procedimiento de pruebas dentro de Docker requeriría una configuración compatible y validada.

### 7.6. Hooks de `pre-commit`

La instalación de los hooks en el clon local se realiza una sola vez (sección 4.4) para que Git los ejecute en los eventos configurados. No es necesario ejecutar manualmente todos los hooks para iniciar Django o levantar Docker.

Cuando el equipo necesite lanzar una validación manual completa, puede ejecutar los hooks configurados en `.pre-commit-config.yaml`. Los hooks utilizan `uv run` para las comprobaciones locales de Django y `pytest`.

---

## 8. Solución de problemas habituales

### 8.1. `uv` no se reconoce como comando

1. **Síntoma:** la terminal indica que `uv` no se encuentra o no se reconoce.
2. **Qué comprobar:** ejecuta `uv --version` desde la terminal integrada de Visual Studio Code conectada al entorno de trabajo correspondiente (Ubuntu/WSL2 en Windows o shell de macOS).
3. **Posible causa:** `uv` no está instalado en ese entorno o la terminal no ha recargado la configuración de la shell tras instalarlo.
4. **Acción conocida:** abre una nueva terminal integrada y vuelve a comprobar `uv --version`. Si persiste, sigue los pasos de instalación de `uv` en la guía de tu sistema operativo (Documento 02 para Windows o Documento 03 para macOS).

### 8.2. `uv` no encuentra Python 3.13 o utiliza otra versión

1. **Síntoma:** `uv` no localiza Python 3.13 o `uv run --project gym python --version` muestra una versión distinta.
2. **Qué comprobar:** desde la raíz del repositorio, verifica `cat gym/.python-version` (debe mostrar `3.13`) y ejecuta `uv python find 3.13` en la terminal integrada correcta.
3. **Posible causa:** Python 3.13 no está instalado en el entorno desde el que trabajas.
4. **Acción conocida:** instala Python 3.13 mediante `uv python install 3.13` y verifica después con `uv run --project gym python --version`.

### 8.3. Faltan dependencias o no se encuentra `pytest`

1. **Síntoma:** fallan importaciones de dependencias (como `pymysql`) o `pytest` no está disponible en el entorno local.
2. **Qué comprobar:** verifica desde la raíz del repositorio que se sincronizaron los grupos correctos y comprueba `uv run --project gym pytest --version`.
3. **Posible causa:** la sincronización se ejecutó sin los grupos `dev` y `mysql`, o fuera de la raíz del repositorio sin indicar `--project gym`.
4. **Acción conocida:** desde la raíz del repositorio, ejecuta `uv sync --project gym --group dev --group mysql` y vuelve a comprobar `uv run --project gym pytest --version`. No intentes resolverlo activando manualmente otro entorno virtual.

### 8.4. Docker Compose muestra variables no definidas

1. **Síntoma:** `docker compose config --quiet` o `docker compose up` muestra advertencias sobre variables sin definir.
2. **Qué comprobar:**
   - Que `.env` existe en la raíz del repositorio.
   - Que todas las variables necesarias están definidas y sin valores de ejemplo.
   - Que `DB_HOST=db` está activo (sin comentar).
   - Que `DB_PASSWORD` y `DB_ROOT_PASSWORD` están entre comillas simples.
   - Que los signos `$` en `SECRET_KEY` están duplicados (`$$`).
3. **Posible causa:** archivo `.env` ausente, incompleto, con `DB_HOST` comentado o con caracteres `$` sin escapar.
4. **Acción conocida:** corrige `.env` y valida con `docker compose config --quiet`. No compartas el contenido real de `.env`.

### 8.5. MySQL no alcanza el estado `healthy`

1. **Síntoma:** `docker compose ps -a` muestra el servicio `db` iniciando continuamente, detenido o sin estado `healthy`, y `api` no arranca.
2. **Qué comprobar:** ejecuta `docker compose ps -a` y revisa `docker compose logs --tail=100 db`.
3. **Posible causa:** error de inicialización o configuración de MySQL reflejado en los logs.
4. **Acción conocida:** conserva la salida de los logs y comunica el error al equipo antes de modificar credenciales o eliminar volúmenes.

### 8.6. La API no resuelve el servicio MySQL

1. **Síntoma:** error de conexión o de resolución del host `db`.
2. **Qué comprobar:** verifica que estás ejecutando el comando dentro del contenedor `api` (`docker compose exec api ...`), que `db` está activo y `healthy` (`docker compose ps -a`), y revisa los logs de `db` y `api`.
3. **Posible causa:** el nombre `db` solo se resuelve dentro de la red de Docker Compose; ejecutar un comando local que dependa de MySQL no resolverá `db` desde la terminal del sistema.
4. **Acción conocida:** ejecuta los comandos que acceden a MySQL dentro del contenedor `api`. Si el error ocurre dentro de Docker, revisa los logs de `db` y `api` sin inventar configuraciones locales alternativas.

### 8.7. La API no inicia

1. **Síntoma:** el contenedor `api` se detiene o falla durante el arranque.
2. **Qué comprobar:** ejecuta `docker compose logs --tail=100 api`.
3. **Posible causa:** error de configuración, variables o arranque registrado en la salida del contenedor.
4. **Acción conocida:** conserva el mensaje completo de los logs y compártelo con el equipo para diagnosticar la causa. No modifiques el `Dockerfile` ni las dependencias sin una indicación técnica acordada.

### 8.8. No se puede acceder a Swagger o phpMyAdmin

1. **Síntoma:** el navegador no carga `http://localhost:8000/api/docs` o `http://localhost:8080`.
2. **Qué comprobar:** ejecuta `docker compose ps -a` para confirmar que `api` y `phpmyadmin` están activos, revisa sus logs si alguno falló y verifica exactamente las direcciones configuradas.
3. **Posible causa:** alguno de los servicios no está en ejecución o falló al arrancar.
4. **Acción conocida:** consulta los logs del servicio afectado (`docker compose logs --tail=100 api` o `phpmyadmin`) y actúa según el error mostrado.

### 8.9. `bash: !: event not found` al ejecutar una petición con `curl.exe`

1. **Síntoma:** al ejecutar una petición desde una shell Bash (por ejemplo, Git Bash sobre Windows), aparece el error `bash: !: event not found`.
2. **Qué comprobar:** revisa si el comando contiene el carácter `!`, por ejemplo, dentro de una contraseña ficticia incluida en el JSON de la petición.
3. **Posible causa:** Bash puede interpretar `!` como una referencia a la expansión del historial antes de ejecutar el comando. En ese caso, la petición no llega a enviarse a Django y el error no indica un fallo de la API.
4. **Acción conocida:** para las peticiones de prueba, utiliza un valor ficticio que no contenga `!`. Este problema pertenece a la interpretación del comando por Bash y no está relacionado con las comillas simples utilizadas en las variables de MySQL del archivo `.env`.

### 8.10. Las nuevas contraseñas de MySQL no funcionan

1. **Síntoma:** tras cambiar `DB_PASSWORD` o `DB_ROOT_PASSWORD` en `.env`, la conexión con MySQL falla por autenticación.
2. **Qué comprobar:** revisa los valores en `.env`, comprueba qué variables no sensibles recibe el contenedor (sección 5.5) y verifica si el volumen persistente de MySQL ya estaba inicializado anteriormente.
3. **Posible causa:** MySQL conserva sus datos en un volumen persistente (identificado en el entorno probado bajo el proyecto `gymnasio_crud`). Si el volumen ya fue inicializado, cambiar las contraseñas en `.env` no actualiza automáticamente las cuentas ya creadas.
4. **Acción conocida:** confirma primero el estado de `.env` y del volumen antes de tomar medidas. No elimines el volumen como primera solución.

### 8.11. Detener y reiniciar los servicios de Docker

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno Docker.

Para detener y eliminar contenedores y red conservando el volumen persistente de MySQL:

```bash
docker compose down
```

Para volver a iniciarlos:

```bash
docker compose up -d
```

**Precaución:** no utilices `docker compose down -v` como reinicio habitual. La opción `-v` elimina los volúmenes y borra los datos persistidos de MySQL; solo debe usarse si los datos pueden descartarse o existe respaldo y autorización expresa.


### 8.12. Reconstruir el entorno Docker desde cero

**Contexto:** Visual Studio Code · Terminal integrada · Raíz del repositorio (`gymnasio_crud/`) · Entorno Docker.

En determinadas situaciones puede ser necesario eliminar los contenedores existentes y reconstruir el entorno para volver a inicializar los servicios.

Este procedimiento es común para Windows (Ubuntu/WSL2) y macOS.

**Importante:** eliminar los volúmenes implica borrar los datos persistidos de MySQL. Antes de continuar, comprueba que los datos pueden descartarse o que existe un respaldo y autorización para hacerlo.

#### 8.12.1. Eliminar los contenedores y volúmenes anteriores

Desde la terminal integrada de Visual Studio Code, situada en la raíz del repositorio, ejecuta:

```bash
docker compose down -v
```

Este comando:

- Detiene los servicios.
- Elimina los contenedores.
- Elimina las redes creadas por Docker Compose.
- Elimina los volúmenes asociados al proyecto, incluidos los datos persistidos de MySQL.

#### 8.12.2. Reconstruir y levantar los servicios

Para iniciar primero MySQL y phpMyAdmin:

```bash
docker compose up -d --build db phpmyadmin
```

Comprueba que los servicios estén iniciados:

```bash
docker compose ps -a
```

Una vez que MySQL alcance el estado `healthy`, inicia la API:

```bash
docker compose up -d --build api
```

Comprueba nuevamente el estado:

```bash
docker compose ps -a
```

#### 8.12.3. Comprobar los registros de los servicios

Si alguno de los servicios no inicia correctamente, consulta sus registros:

```bash
docker compose logs --tail=100 db
docker compose logs --tail=100 api
```

Si los servicios funcionan correctamente, continúa con las comprobaciones de la sección 6 para verificar el acceso a la aplicación y la conexión real entre Django y MySQL.

**Alternativa:** si únicamente necesitas reconstruir las imágenes y recrear los contenedores sin borrar los datos de MySQL, utiliza:

```bash
docker compose down
docker compose up -d --build
```

Esta alternativa conserva los volúmenes persistentes.
---

## 9. Criterios para registrar nuevas validaciones

Cuando se realicen pruebas adicionales, conservar:

- Rama y hash completo del commit.
- Fecha y hora de ejecución.
- Sistema operativo, versión y terminal.
- Versiones de Python, `uv`, Docker y Docker Compose.
- Estado de los cambios locales.
- Entorno de ejecución: local, contenedor o cliente HTTP.
- Base de datos utilizada cuando corresponda.
- Comando o procedimiento ejecutado y resultado literal relevante.
- Alcance de la prueba y limitaciones.
- Incidencias y soluciones aplicadas.

**Criterio de cierre:** mantener esta guía como **Borrador pendiente de validación** hasta completar la revisión del procedimiento de instalación y puesta en marcha sobre la versión que quede integrada en `develop`. Las pruebas ya realizadas se conservan como evidencias con su entorno y alcance; no deben repetirse para reconocer sus resultados. La validación funcional general del proyecto continúa en su propio seguimiento y no condiciona por sí misma el procedimiento de instalación.



## 10. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 2026-12-04 | Propuesta de actualización de la «Guía de instalación del proyecto» de la Wiki. Se reorganiza el contenido en una guía común y guías específicas para Windows y macOS. Pendiente de revisión y aprobación del equipo. |
| 0.2 | 2026-12-09 | Se incorpora el apartado 2.5, «Actualizar una copia local existente», con el procedimiento para sincronizar la rama local `develop` con `origin/develop` y eliminar ramas locales antiguas que ya no se necesitan. |
| 0.3 | 2026-12-10 | Se amplían las indicaciones de preparación de Docker Desktop para Windows y macOS. Se incorpora el procedimiento de reconstrucción del entorno Docker desde cero, incluyendo la eliminación de contenedores y volúmenes, el levantamiento de los servicios y la alternativa de reconstrucción conservando los datos persistidos de MySQL. Pendiente de revisión y aprobación del equipo. |