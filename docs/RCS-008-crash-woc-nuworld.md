# Guía de compilación, despliegue y cartucho: Crash Bandicoot: The Wrath of Cortex (NuWorld) en Bazzite

Esta guía reúne en un único flujo completo —desde la preparación del entorno en **Distrobox** hasta la instalación final en un **cartucho USB 3.2 `ext4`** y su lanzamiento en **Steam (Modo Juego)**— todo el proceso para desplegar el puerto nativo de *Crash Bandicoot: The Wrath of Cortex* (**NuWorld**) en **Bazzite OS** (Minisforum UM790 Pro) utilizando **SDL3** y **OpenGL 3.3+**.

---

## 1. Requisitos previos y datos del disco

El proyecto [`crashwoc-nuworld`](https://github.com/denzi-gh/crashwoc-nuworld) es un puerto nativo para PC basado en la decompilación de *Crash Bandicoot: The Wrath of Cortex* (PlayStation 2, 2001). Este repositorio no incluye archivos comerciales ni datos con derechos de autor: debes aportar tu propia imagen de disco legal.

| Parámetro | Valor / requisito |
| :--- | :--- |
| **Código de cartucho RCS** | `RCS-008` |
| **Formato de imagen de disco** | `.iso` o `.bin` / `.cue` |
| **Versiones de disco compatibles** | Copia propia (p. ej., PAL `SLES-50386` o NTSC-U `SLUS-20238`) |
| **Entorno de ejecución Linux** | Linux `x86_64`, `glibc` 2.35+ y soporte **OpenGL 3.3+** |
| **Importación inicial** | Verificación e importación de datos en el primer arranque del ejecutable |

> **Nota sobre la primera ejecución:** Al iniciar `./NuWorld` por primera vez, el programa solicitará la imagen de disco, verificará su integridad e importará los datos necesarios antes de arrancar el juego.

---

## 2. Paso 1: Preparar el entorno de compilación en Bazzite (Distrobox)

Dado que Bazzite es un sistema inmutable basado en Fedora Atomic, utiliza **Distrobox** para mantener las herramientas de compilación aisladas sin modificar el sistema base:

```bash
distrobox create -n nuworld-dev --image fedora:latest
distrobox enter nuworld-dev
```

Instala dentro del contenedor las herramientas (`Clang`, `CMake` 3.25+, `Ninja`, `Python` 3.11+) y las dependencias de desarrollo para **SDL3** y **OpenGL**:

```bash
sudo dnf install -y git clang cmake ninja-build python3 \
  libX11-devel libXext-devel libXrandr-devel libXcursor-devel libXi-devel \
  wayland-devel wayland-protocols-devel libxkbcommon-devel \
  pipewire-devel pulseaudio-libs-devel alsa-lib-devel mesa-libGL-devel
```

Verifica que las herramientas están disponibles:

```bash
clang --version
cmake --version
ninja --version
python3 --version
```

---

## 3. Paso 2: Clonar el código fuente y compilar (`release`)

Clona el repositorio de forma recursiva para descargar todos los submódulos necesarios y compila la configuración `release`:

```bash
mkdir -p ~/nuworld-port && cd ~/nuworld-port
git clone --recursive https://github.com/denzi-gh/crashwoc-nuworld.git
cd crashwoc-nuworld
cmake --preset release
cmake --build --preset release
```

> **Alternativa con release binaria:** Si utilizas un paquete binario ya compilado para Linux `x86_64` (`CrashWOC-NuWorld-v...-linux-x86_64.tar.gz`), extráelo en tu carpeta de trabajo y asegúrate de que `./NuWorld` tenga permisos de ejecución (`chmod +x ./NuWorld`).

---

## 4. Paso 3: Reunir la carpeta limpia y probar en Bazzite

Reúne en una carpeta de trabajo limpia el binario `./NuWorld` resultante y los archivos necesarios para su ejecución:

```bash
mkdir -p ~/juegos-nativos/crash-woc-nuworld
# Copia el binario NuWorld compilado/extraído y los archivos requeridos de su directorio de salida
# Sustituye la ruta de ejemplo por el directorio real de salida antes de ejecutar.
# cp -a /ruta/real/de/salida/. ~/juegos-nativos/crash-woc-nuworld/
chmod +x ~/juegos-nativos/crash-woc-nuworld/NuWorld
```

Ejecuta el juego desde su directorio en Bazzite y completa la importación de tu imagen de disco (`.iso` o `.bin`/`.cue`):

```bash
cd ~/juegos-nativos/crash-woc-nuworld
./NuWorld
```

Durante la prueba inicial, revisa y ajusta los siguientes puntos:

1. **Importación de disco:** Verifica que el asistente valide la imagen e importe los recursos sin errores.
2. **Menú y atajos en fase BETA:**
   * `F1`: abre el menú principal (ajustes, jugabilidad, ranuras de guardado, *N. Hanced Movement* y ayuda).
   * `F2`–`F10`: ajusta los perfiles de movimiento (Crash, Coco y vehículos).
   * `F11`: alterna pantalla completa.
   * `F12`: toma capturas de pantalla.
   * `Ctrl+V`: aplica un perfil de movimiento copiado.
3. **Gráficos, mando y guardado:** Comprueba 60 Hz, relación de aspecto libre, interpolación de fotogramas, escala de resolución, MSAA, distancia de dibujado (hasta el 400 %), mapeo y vibración del mando, autoguardado + 100 ranuras manuales e importación/exportación de tarjetas de memoria de PCSX2.
4. **Ruta de datos (`$XDG_DATA_HOME`):** Por defecto, los ajustes (`settings.toml`), partidas guardadas, capturas y `nuworld.log` se guardan en `~/.local/share/crashwoc-nuworld/` (`$XDG_DATA_HOME`).

---

## 5. Paso 4: Empaquetar en `.tar.zst` e instalar en el cartucho USB `ext4`

En los comandos siguientes, sustituye la ruta de montaje por la real (se usa `$USER` como ejemplo); comprueba que la unidad está montada antes de extraer. No ejecutes los ejemplos sin adaptar las rutas.

Una vez validado que el juego funciona y responde correctamente, genera el paquete comprimido `.tar.zst` y despliégalo en tu unidad USB 3.2 formateada en `ext4` (por ejemplo, con etiqueta `CART_CRASH_WOC`):

```bash
# 1. Crear el paquete .tar.zst a partir de la carpeta limpia del juego
tar --zstd -cf ~/juegos-nativos/RCS-008-crash-woc-nuworld-bazzite.tar.zst -C ~/juegos-nativos crash-woc-nuworld

# 2. Verificar el contenido del paquete generado
tar -tf ~/juegos-nativos/RCS-008-crash-woc-nuworld-bazzite.tar.zst

# 3. Extraer el paquete en el cartucho USB 3.2 (ext4)
tar --zstd -xf ~/juegos-nativos/RCS-008-crash-woc-nuworld-bazzite.tar.zst -C /run/media/$USER/CART_CRASH_WOC/

# 4. Asegurar permisos de ejecución en el binario dentro del cartucho
chmod +x /run/media/$USER/CART_CRASH_WOC/crash-woc-nuworld/NuWorld
```

---

## 6. Paso 5: Configurar en Steam (Modo Juego) y validar desde el cartucho

Con el cartucho `CART_CRASH_WOC` montado en Bazzite, añade el ejecutable a Steam y comprueba que arranca y funciona directamente desde la unidad `ext4`:

1. En el **Modo Escritorio**, abre Steam y selecciona **Productos > Añadir un producto que no es de Steam a mi biblioteca...**
2. Elige `/run/media/$USER/CART_CRASH_WOC/crash-woc-nuworld/NuWorld`.
3. Abre **Propiedades** de la entrada creada y configura:
   * **Destino:** `/run/media/$USER/CART_CRASH_WOC/crash-woc-nuworld/NuWorld`
   * **Carpeta de inicio (*Start In*):** `/run/media/$USER/CART_CRASH_WOC/crash-woc-nuworld`
   * **Opciones de lanzamiento (opcional):** si prefieres aislar `settings.toml`, partidas, capturas y `nuworld.log` dentro del propio cartucho en lugar de `~/.local/share/crashwoc-nuworld/`, añade:
     ```bash
     XDG_DATA_HOME=/run/media/$USER/CART_CRASH_WOC/crash-woc-nuworld/.xdg_data %command%
     ```
4. *(Opcional)* Configura las carátulas y artes en Steam con **SteamGridDB** (Decky Loader).
5. Pasa al **Modo Juego**, lanza el juego desde el cartucho y verifica que arranca limpio, mantiene el mapeo del mando y guarda sin incidencias.

---

## 7. Lista de comprobación final

* [ ] Entorno de compilación preparado en **Distrobox** sin alterar el sistema base de Bazzite.
* [ ] Compilación `release` (o release binaria Linux `x86_64`) lista y probada importando la imagen de disco.
* [ ] Paquete `.tar.zst` generado y verificado con `tar -tf`.
* [ ] Contenido extraído en el cartucho USB 3.2 **`ext4`** (`CART_CRASH_WOC`) con permisos de ejecución en `NuWorld`.
* [ ] Entrada añadida en **Steam** con **Carpeta de inicio (*Start In*)** apuntando a la carpeta del juego en el cartucho y probada en **Modo Juego**.