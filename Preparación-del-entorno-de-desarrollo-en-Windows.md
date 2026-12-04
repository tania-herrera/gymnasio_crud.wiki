# Preparación del entorno de desarrollo en Windows

> **Versión:** 0.1 · 2026-12-04
> **Estado:** Propuesta de actualización pendiente de revisión y aprobación del equipo.

Esta propuesta desarrolla las instrucciones específicas para preparar Windows y trabajar con Gymnasio CRUD utilizando Ubuntu mediante WSL2. Complementa la guía común de instalación y puesta en marcha del proyecto.

**Herramientas ya instaladas:** Visual Studio Code y Docker Desktop ya están instalados en los equipos utilizados. Aquí no se explica cómo instalarlos; solo se configura su integración con Ubuntu.

---

## 1. Flujo de trabajo en Windows

El flujo acordado es:

1. PowerShell se utiliza únicamente para preparar Windows y WSL2.
2. Ubuntu (WSL2) se utiliza como entorno principal de desarrollo.
3. Visual Studio Code se conecta a Ubuntu mediante la extensión **WSL**.
4. Los comandos habituales se ejecutan desde la terminal integrada de VS Code conectada a Ubuntu.
5. Docker Desktop para Windows proporciona Docker y Docker Compose, con integración habilitada para la distribución Ubuntu utilizada.

**No utilices Git Bash como terminal habitual del proyecto.** Tampoco ejecutes los comandos locales de Python desde PowerShell: instalar una herramienta en Windows no la instala automáticamente dentro de Ubuntu.

## 2. Comprobar Windows antes de instalar WSL2

### 2.1. Comprobar la versión de Windows

**Contexto:** PowerShell de Windows (usa una sesión como administrador cuando Windows lo solicite).

Consulta la versión de Windows escribiendo `winver` desde el menú Inicio o desde el cuadro Ejecutar.

Comprueba el estado y la versión de WSL:

```powershell
wsl --status
wsl --version
```

Si alguno de esos comandos no está disponible porque WSL todavía no está instalado o actualizado, continúa con la sección 3.

### 2.2. Comprobar la virtualización

Abre el Administrador de tareas de Windows → **Rendimiento → CPU** y comprueba que la virtualización aparece habilitada. Si está deshabilitada, puede ser necesario habilitarla en la configuración UEFI/BIOS del equipo antes de continuar. No cambies opciones de firmware sin conocer el procedimiento correspondiente a tu equipo.

## 3. Instalar o actualizar WSL2

**Contexto:** PowerShell de Windows como administrador.

Si WSL todavía no está instalado, ejecuta:

```powershell
wsl --install
```

Este comando habilita los componentes necesarios e instala la distribución predeterminada que ofrece el proceso. Si prefieres solicitar Ubuntu explícitamente, utiliza esta variante en lugar del comando anterior:

```powershell
wsl --install -d Ubuntu
```

**Importante:** elige uno de los dos comandos de instalación; no necesitas ejecutar ambos consecutivamente.

Si Windows solicita reiniciar, reinicia el equipo y vuelve a abrir Ubuntu desde el menú Inicio.

Actualiza WSL:

```powershell
wsl --update
```

Establece WSL2 como versión predeterminada para nuevas distribuciones:

```powershell
wsl --set-default-version 2
```

Comprueba las distribuciones instaladas y la versión de WSL que utiliza cada una:

```powershell
wsl --list --verbose
```

En la columna `VERSION`, la distribución Ubuntu que utilizarás debe mostrar `2`. Si aparece `1`, conviértela indicando el nombre exacto que muestra el listado. Por ejemplo, si aparece `Ubuntu`:

```powershell
wsl --set-version Ubuntu 2
```

Vuelve a comprobarlo:

```powershell
wsl --list --verbose
```

Si WSL y Ubuntu ya estaban instalados y la distribución ya muestra versión `2`, no repitas la instalación: basta con comprobar el estado y continuar.

## 4. Primera configuración de Ubuntu

**Contexto:** Terminal de Ubuntu (abierta desde el menú Inicio de Windows, no en PowerShell).

En el primer inicio, Ubuntu puede tardar unos minutos en completar la instalación y solicitará crear:

- Un nombre de usuario Linux.
- Una contraseña para ese usuario.

Estos datos pertenecen a Ubuntu y no tienen que coincidir con el usuario o contraseña de Windows. Al escribir la contraseña, la terminal no muestra caracteres; es el comportamiento normal.

Una vez dentro de Ubuntu, actualiza los paquetes del sistema:

```bash
sudo apt update
sudo apt upgrade -y
```

## 5. Instalar y comprobar Git en Ubuntu

**Contexto:** Terminal de Ubuntu.

Comprueba si Git está disponible:

```bash
git --version
```

Si Ubuntu indica que no encuentra el comando, instálalo:

```bash
sudo apt install git -y
```

Comprueba de nuevo:

```bash
git --version
```

La identidad de Git (nombre y correo para los commits) se configura cuando corresponda al flujo de trabajo del equipo. No inventes ni utilices datos de otra persona.

## 6. Conectar Visual Studio Code con Ubuntu

Visual Studio Code ya está instalado. En este paso no se instala el editor: se comprueba su integración con WSL.

### 6.1. Comprobar la extensión WSL

**Contexto:** Visual Studio Code en Windows.

Abre Visual Studio Code y entra en **Extensiones**. Busca la extensión **WSL** de Microsoft. Si ya está instalada, no necesitas hacer nada más en este punto. Si no está instalada, instala únicamente esa extensión.

### 6.2. Abrir una ventana conectada a Ubuntu

**Contexto:** Terminal de Ubuntu · Directorio personal (`~`).

Sitúate en tu directorio personal y ábrelo en Visual Studio Code:

```bash
cd ~
pwd
code .
```

VS Code debe abrir una ventana conectada a WSL. Comprueba que la esquina inferior izquierda indica **WSL: Ubuntu** (el nombre puede variar si tu distribución tiene otro nombre).

Si `code` no se reconoce o la ventana no indica WSL, no continúes ejecutando comandos del proyecto desde una ventana local de Windows. Comprueba que la extensión WSL está instalada y vuelve a abrir la carpeta desde la terminal de Ubuntu con `code .`.

### 6.3. Comprobar la terminal integrada

**Contexto:** Visual Studio Code conectado a WSL: Ubuntu · Terminal integrada (**Terminal → New Terminal**).

Comprueba el entorno:

```bash
pwd
uname -a
whoami
```

`uname -a` debe identificar un entorno Linux y `whoami` debe mostrar el usuario Linux que configuraste en Ubuntu. Esta es la terminal desde la que ejecutarás los comandos habituales del proyecto.

Cuando clones el repositorio siguiendo el documento principal, podrás abrir su carpeta desde Ubuntu con `code .` y trabajar en ella desde esta misma ventana conectada a WSL.

## 7. Comprobar la integración de Docker Desktop con Ubuntu

Docker Desktop ya está instalado en Windows. No vuelvas a instalarlo como parte de esta guía.

**Contexto:** Docker Desktop en Windows.

1. Abre Docker Desktop y espera a que el motor esté en ejecución.
2. Entra en **Settings → Resources → WSL Integration**.
3. Activa la integración con la distribución Ubuntu que utilizas. Si aparece la opción **Enable integration with my default WSL distro**, actívala cuando corresponda.
4. Selecciona explícitamente Ubuntu en la lista de distribuciones disponibles.
5. Aplica los cambios si Docker Desktop lo solicita.

**Contexto:** Terminal de Ubuntu o terminal integrada de VS Code conectada a Ubuntu.

Comprueba que el cliente Docker está disponible y se comunica con el motor:

```bash
docker --version
docker compose version
docker info
```

`docker info` debe responder sin errores de conexión. No instales Docker Engine dentro de Ubuntu como solución automática: el flujo acordado utiliza Docker Desktop para Windows con integración WSL2.

## 8. Instalar y comprobar `uv` dentro de Ubuntu

**Contexto:** Terminal de Ubuntu o terminal integrada de VS Code conectada a Ubuntu.

`uv` debe instalarse dentro de Ubuntu, no solamente en PowerShell. Comprueba primero que `curl` está disponible:

```bash
curl --version
```

Si Ubuntu no encuentra `curl`, instálalo:

```bash
sudo apt install curl -y
```

Comprueba si `uv` ya está instalado:

```bash
uv --version
```

Si no está instalado, utiliza el instalador oficial:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Abre una terminal nueva si fuera necesario y comprueba:

```bash
uv --version
```

## 9. Comprobar Python 3.13 desde Ubuntu

**Contexto:** Terminal de Ubuntu o terminal integrada de VS Code conectada a Ubuntu.

Comprueba el Python global de Ubuntu y si `uv` localiza Python 3.13:

```bash
python3 --version
which python3
uv python find 3.13
```

La versión global de Ubuntu puede ser distinta de la que requiere el proyecto (por ejemplo, Python 3.14). No necesitas cambiarla ni desinstalarla: el proyecto fija Python 3.13 en `gym/.python-version` y `uv` seleccionará esa versión automáticamente.

Si `uv python find 3.13` devuelve la ubicación de un intérprete compatible, continúa. Si no encuentra ninguno, instala Python 3.13 dentro de Ubuntu:

```bash
uv python install 3.13
```

## 10. Resolución de problemas específicos de Windows y WSL2

### 10.1. `uv` o Python 3.13 existen en Windows, pero no aparecen en Ubuntu

1. **Síntoma:** `uv` o Python 3.13 funcionan en PowerShell o Git Bash, pero Ubuntu no los reconoce.
2. **Qué comprobar:** ejecuta `uv --version` y `uv python find 3.13` dentro de Ubuntu (o la terminal integrada de VS Code conectada a WSL: Ubuntu).
3. **Posible causa:** Windows y Ubuntu/WSL2 son entornos independientes; instalar `uv` o Python en Windows no los deja disponibles dentro de Ubuntu.
4. **Acción conocida:** instala `uv` dentro de Ubuntu (sección 8) y, si falta el intérprete, ejecuta `uv python install 3.13` dentro de Ubuntu (sección 9).

### 10.2. `docker info` devuelve un error de conexión desde Ubuntu

1. **Síntoma:** los comandos de Docker fallan al comunicarse con el motor desde Ubuntu.
2. **Qué comprobar:** verifica que Docker Desktop esté abierto y en ejecución en Windows, y revisa **Settings → Resources → WSL Integration**.
3. **Posible causa:** el motor de Docker Desktop no ha terminado de iniciar o la integración con tu distribución Ubuntu no está activada.
4. **Acción conocida:** inicia Docker Desktop, habilita explícitamente la integración con la distribución Ubuntu correcta y aplica los cambios. No instales Docker Engine dentro de Ubuntu.

### 10.3. `code .` no abre VS Code conectado a WSL

1. **Síntoma:** `code` no se reconoce desde Ubuntu o la ventana de VS Code no muestra **WSL: Ubuntu** en la esquina inferior izquierda.
2. **Qué comprobar:** verifica en VS Code (**Extensiones**) que la extensión **WSL** de Microsoft está instalada.
3. **Posible causa:** falta la extensión WSL o se abrió el editor directamente desde Windows en lugar de conectarlo a Ubuntu.
4. **Acción conocida:** instala la extensión **WSL** en VS Code y vuelve a lanzar `code .` desde la terminal de Ubuntu. No ejecutes los comandos del proyecto desde una ventana local de Windows ni desde Git Bash.

## 11. Comprobación final del entorno Windows

Antes de pasar al documento principal, verifica:

- [ ] WSL está actualizado y la distribución Ubuntu utiliza WSL2.
- [ ] Ubuntu inicia y tienes configurado tu usuario Linux.
- [ ] Git responde desde Ubuntu.
- [ ] VS Code abre una ventana conectada a **WSL: Ubuntu**.
- [ ] La terminal integrada de VS Code ejecuta comandos en Ubuntu.
- [ ] Docker Desktop está iniciado y la integración con esa distribución Ubuntu está activada.
- [ ] `docker --version`, `docker compose version` y `docker info` funcionan desde Ubuntu.
- [ ] `uv --version` funciona desde Ubuntu.
- [ ] `uv python find 3.13` localiza Python 3.13 o se instaló mediante `uv python install 3.13`.

Cuando completes esta lista, continúa en la **sección 2** de [Instalación y puesta en marcha de Gymnasio CRUD](Instalación-y-puesta-en-marcha-de-Gymnasio-CRUD). El clonado, la sincronización de dependencias, `.env` y Docker Compose están centralizados en ese documento. El clonado, la sincronización de dependencias, `.env` y Docker Compose están centralizados en ese documento.


## 12. Historial de cambios

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 2026-12-04 | Primera propuesta de actualización de la guía de preparación del entorno Windows. Se adapta a la estructura común de documentación del proyecto y se ajustan las instrucciones para trabajar con Ubuntu mediante WSL2. Pendiente de revisión y aprobación del equipo. |