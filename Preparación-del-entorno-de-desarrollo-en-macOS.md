# Preparación del entorno de desarrollo en macOS

> **Versión:** 0.1 · 2026-12-04  
> **Estado:** Propuesta de actualización pendiente de revisión y aprobación del equipo.

Esta propuesta desarrolla las instrucciones específicas para preparar el entorno de macOS y trabajar con Gymnasio CRUD. Complementa la guía común de [Instalación y puesta en marcha de Gymnasio CRUD](01_instalacion_puesta_en_marcha_gymnasio_crud.md).

> **Herramientas ya instaladas:** Visual Studio Code y Docker Desktop para Mac ya están instalados en los equipos utilizados. Aquí no se explica cómo instalarlos.

---

## 1. Flujo de trabajo en macOS

En macOS se trabaja directamente desde el propio sistema operativo:

1. No se utiliza WSL2 ni Ubuntu.
2. Visual Studio Code es el editor obligatorio.
3. Los comandos se ejecutan desde la terminal integrada de VS Code, utilizando la shell de macOS.
4. Docker Desktop para Mac proporciona Docker y Docker Compose.
5. Git, `uv` y Python se comprueban o preparan directamente en macOS.

## 2. Comprobar macOS y abrir Visual Studio Code

**Contexto:** Terminal de macOS o terminal integrada de Visual Studio Code.

Comprueba el sistema y la arquitectura del equipo:

```bash
uname -s
uname -m
sw_vers
```

`uname -s` debe indicar `Darwin` y `uname -m` identifica la arquitectura del equipo (por ejemplo, `x86_64` o `arm64`).

**Contexto:** Visual Studio Code · Terminal integrada (**Terminal → New Terminal**).

Abre Visual Studio Code y abre una terminal integrada. Debe iniciarse una shell de macOS (habitualmente `zsh`, salvo que el equipo tenga otra configuración). Comprueba:

```bash
echo "$SHELL"
pwd
uname -s
```

La salida de `uname -s` debe seguir siendo `Darwin`. A partir de aquí, utiliza la terminal integrada de VS Code para los comandos habituales del proyecto.

## 3. Comprobar Git

**Contexto:** Visual Studio Code · Terminal integrada (shell de macOS).

Comprueba si Git está disponible:

```bash
git --version
```

Si el comando no está disponible, macOS puede ofrecer instalar las herramientas de línea de comandos de Xcode. Sigue el aviso del sistema y, cuando termine, vuelve a comprobar `git --version`.

## 4. Comprobar Docker Desktop y Docker Compose

**Contexto:** Docker Desktop para Mac y terminal integrada de Visual Studio Code (shell de macOS).

Abre Docker Desktop para Mac y espera a que el motor indique que está en ejecución. Mantén Docker Desktop abierto mientras trabajas con los servicios.

Desde la terminal integrada de VS Code, comprueba las herramientas:

```bash
docker --version
docker compose version
docker info
```

`docker info` debe poder comunicarse con el motor de Docker Desktop. Si aparece un error de conexión, comprueba primero que Docker Desktop está abierto y que el motor ha terminado de iniciar.

## 5. Instalar y comprobar `uv` en macOS

**Contexto:** Visual Studio Code · Terminal integrada (shell de macOS).

Comprueba primero si `uv` está disponible:

```bash
uv --version
```

Si no está instalado, utiliza el instalador oficial:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Si la terminal no reconoce `uv` al terminar, cierra y vuelve a abrir la terminal integrada para que cargue la configuración de la shell, y comprueba de nuevo:

```bash
uv --version
```

## 6. Comprobar Python 3.13 desde macOS

**Contexto:** Visual Studio Code · Terminal integrada (shell de macOS).

Comprueba el intérprete global disponible y la búsqueda de `uv`:

```bash
python3 --version
command -v python3
uv python find 3.13
```

Si `uv python find 3.13` devuelve la ubicación de un intérprete compatible, continúa. Si no encuentra ninguno, instala Python 3.13 mediante `uv`:

```bash
uv python install 3.13
```

No es necesario que la versión global de Python de macOS coincida con la versión del proyecto. El proyecto fija Python 3.13 en `gym/.python-version` y `uv` seleccionará esa versión automáticamente. No desinstales ni cambies la versión global para hacerla coincidir.

## 7. Comprobación final del entorno macOS

Antes de pasar al documento principal, verifica:

- [ ] El sistema identificado es macOS (`Darwin`).
- [ ] Visual Studio Code está abierto y su terminal integrada utiliza la shell de macOS.
- [ ] Git responde desde la terminal integrada.
- [ ] Docker Desktop para Mac está iniciado.
- [ ] `docker --version`, `docker compose version` y `docker info` funcionan.
- [ ] `uv --version` funciona desde la terminal integrada.
- [ ] `uv python find 3.13` localiza Python 3.13 o se instaló mediante `uv python install 3.13`.

Cuando completes esta lista, continúa en la **sección 2** de [01. Instalación y puesta en marcha de Gymnasio CRUD](01_instalacion_puesta_en_marcha_gymnasio_crud.md). El clonado, la sincronización de dependencias, `.env` y Docker Compose están centralizados en ese documento.


## 8. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 2026-12-04 | Primera propuesta de actualización de la guía de preparación del entorno macOS. Se adapta a la estructura común de documentación del proyecto y se corrige el comando de instalación de `uv`. Pendiente de revisión y aprobación del equipo. |