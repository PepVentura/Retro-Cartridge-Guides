# Guía de instalación y uso: Return to Castle Wolfenstein (iortcw) en Bazzite

Esta guía recoge los pasos para preparar, configurar y desplegar **Return to Castle Wolfenstein** (2001) de forma nativa en **Bazzite OS** (Steam Game Mode y cartuchos USB externos) utilizando el *source port* **iortcw** ([`iortcw/iortcw`](https://github.com/iortcw/iortcw)). No incluye archivos del juego ni datos protegidos; debes aportar tu propia copia legal del título.

## 1. Requisitos previos y archivos del juego

* **Juego original:** Copia legal propia de *Return to Castle Wolfenstein* (edición de PC / Steam / GOG o instalador original).
* **Archivos de datos necesarios (`main/`):**
  * Para la campaña para un jugador: `pak0.pk3`, `sp_pak1.pk3`, `sp_pak2.pk3` y `sp_pak3.pk3` desde la carpeta `Main` de tu instalación original.
  * Para multijugador (si lo vas a usar): `pak0.pk3` y los archivos `mp_pak*.pk3` correspondientes.
* **Paquetes de iortcw:**
  * Binarios de Linux (`x86_64`) de la última *release* de [`iortcw/iortcw`](https://github.com/iortcw/iortcw/releases) (por ejemplo, `iortcw-1.51c-linux-x86_64.zip` o superior), que incluye el ejecutable de un jugador (`iowolfsp.x86_64`) y el de multijugador (`iowolfmp.x86_64`).
  * Paquete de datos/parche oficial del *release* (por ejemplo, `patch-data-141.zip` o equivalente), que se extrae sobre la carpeta de iortcw.

## 2. Paso 1: Preparar la carpeta del juego y los archivos de datos

1. Crea una carpeta de trabajo en Bazzite (o directamente en el cartucho USB formateado en `ext4` o `btrfs`), por ejemplo:

```bash
mkdir -p ~/juegos-nativos/rtcw-iortcw
```

2. Extrae el paquete de Linux de **iortcw** y el paquete `patch-data-*` dentro de `~/juegos-nativos/rtcw-iortcw/` (reemplazando archivos si el paquete de datos lo solicita).
3. Copia `pak0.pk3`, `sp_pak1.pk3`, `sp_pak2.pk3` y `sp_pak3.pk3` desde la carpeta `Main` de tu copia original hacia la subcarpeta `main/` de tu carpeta de **iortcw**.
4. Asegúrate de que los ejecutables tengan permisos de ejecución:

```bash
chmod +x ~/juegos-nativos/rtcw-iortcw/iowolfsp.x86_64 ~/juegos-nativos/rtcw-iortcw/iowolfmp.x86_64
```

*(Si necesitas compilarlo desde el código fuente en Bazzite, puedes hacerlo dentro de un contenedor **Distrobox** clonando `https://github.com/iortcw/iortcw.git` y siguiendo las instrucciones de compilación para Linux de su repositorio.)*

## 3. Paso 2: Prueba inicial y configuración

1. Ejecuta el modo un jugador desde su carpeta para comprobar que carga los archivos `pak` y abre la ventana correctamente:

```bash
cd ~/juegos-nativos/rtcw-iortcw
./iowolfsp.x86_64
```

2. Ajusta resolución, relación de aspecto y controles desde las opciones del juego. En motores basados en *id Tech 3* como **iortcw**, las configuraciones y partidas guardadas en Linux suelen ubicarse bajo el directorio de usuario del sistema (por ejemplo, `~/.wolf/`), salvo que fuerces rutas con parámetros como `+set fs_homepath` o `+set com_homepath`.

## 4. Paso 3: Integración en el Modo Juego de Bazzite (Steam)

1. Cambia al **Modo Escritorio** en Bazzite.
2. Abre **Steam** y selecciona **Añadir un producto que no es de Steam a mi biblioteca...**
3. Elige `./iowolfsp.x86_64` (o `./iowolfmp.x86_64` si prefieres un acceso directo para multijugador).
4. En **Propiedades** del acceso directo:
   * Comprueba que la **Carpeta de inicio** (*Start In*) apunte exactamente a la carpeta donde reside `iowolfsp.x86_64` y la subcarpeta `main/`.
   * Deja desactivada la capa de compatibilidad de Windows/Proton, ya que `iowolfsp.x86_64` es un binario nativo de Linux.
5. *(Opcional)* Añade carátula, fondo y logo con **SteamGridDB** desde Decky Loader.
6. Vuelve al **Modo Juego** y lanza el juego desde la biblioteca.

## 5. Paso 4: Copia de seguridad y empaquetado portátil (`.tar.zst`)

Una vez verificado que el juego arranca y carga la campaña sin errores, genera un respaldo comprimido en `.tar.zst`:

```bash
mkdir -p ~/juegos-nativos/respaldos
tar --zstd -cf ~/juegos-nativos/respaldos/rtcw-iortcw-bazzite.tar.zst -C ~/juegos-nativos rtcw-iortcw
```

Comprobar el contenido del archivo:

```bash
tar -tf ~/juegos-nativos/respaldos/rtcw-iortcw-bazzite.tar.zst
```

Restaurar en el futuro (por ejemplo, al preparar un nuevo cartucho USB):

```bash
tar --zstd -xf ~/juegos-nativos/respaldos/rtcw-iortcw-bazzite.tar.zst -C ~/juegos-nativos/
```