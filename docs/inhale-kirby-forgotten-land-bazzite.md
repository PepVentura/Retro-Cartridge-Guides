# Guía de instalación y uso: Inhale (Kirby and the Forgotten Land - Switch 2 Edition) en Bazzite

**Inhale** ([`mario-ttide/Inhale`](https://github.com/mario-ttide/Inhale)) permite ejecutar *Kirby and the Forgotten Land – Nintendo Switch 2 Edition + Star-Crossed World* de forma nativa en Linux mediante traducción de código y renderizado con **Vulkan**, sin emulación tradicional.

## 1. Requisitos previos y archivos del juego

* **Juego requerido:** *Kirby and the Forgotten Land – Nintendo Switch 2 Edition + Star-Crossed World* (copia legal propia).
* **Formatos aceptados:** Un archivo **`.nup`** o una carpeta que contenga las subcarpetas extraídas **`exefs/`** y **`aoc/`**.
* **Requisitos de hardware y sistema (Linux):**
  * Sistema Linux de 64 bits con `glibc` 2.35 o superior.
  * Procesador x86-64 con soporte **AVX2**.
  * Controlador gráfico con soporte **Vulkan 1.3** (Mesa RADV o ANV en AMD/Intel, o controlador NVIDIA).
  * Alrededor de **12 GB** de espacio libre para la carpeta del juego (y al menos 6,5 GB libres durante la preparación).
  * En gráficas **AMD e Intel**, se recomienda acceso a `/dev/udmabuf` para evitar avisos y mejorar el rendimiento de memoria GPU.

## 2. Paso 1: Obtener el AppImage de Linux

Descarga `Inhale-x86_64.AppImage` (o la versión equivalente) desde la sección *Releases* de `mario-ttide/Inhale`. El AppImage ya incorpora las herramientas necesarias para traducir y compilar el código del juego sin instalar compiladores en el sistema base de Bazzite.

## 3. Paso 2: Preparar el juego y compilar los shaders iniciales

1. Coloca el AppImage en tu carpeta de trabajo (o en el cartucho USB formateado en `ext4`/`btrfs`) y dale permisos de ejecución:

```bash
chmod +x ~/juegos-nativos/inhale-build/Inhale-x86_64.AppImage
```

*(Si falta FUSE 2 / `libfuse2`, ejecútalo añadiendo `--appimage-extract-and-run`.)*

2. Ejecuta la preparación apuntando a tu archivo `.nup` o a la carpeta que contiene `exefs/` y `aoc/`:

```bash
./Inhale-x86_64.AppImage --prepare /ruta/a/tu/juego_o_carpeta_exefs_aoc
```

* Los datos generados del juego se guardan por defecto en `~/Games/Inhale`.
* Los guardados y cachés de shaders en Linux residen en `~/.local/share/inhale` (`$XDG_DATA_HOME/inhale`).
* El primer arranque compila los shaders y pipelines gráficos antes de mostrar el menú principal (~30 segundos en equipos multinúcleo).

## 4. Paso 3: Integración en el Modo Juego de Bazzite (Steam)

1. Cambia al **Modo Escritorio** en Bazzite.
2. Abre **Steam**, selecciona **Añadir un producto que no es de Steam a mi biblioteca...** y elige `Inhale-x86_64.AppImage`.
3. En **Propiedades**, comprueba que **Carpeta de inicio (*Start In*)** apunte a la carpeta del AppImage.
4. *(Opcional)* Personaliza carátulas e iconos con **SteamGridDB** desde Decky Loader.
5. Vuelve al **Modo Juego**. Dentro del juego, pulsa la tecla **`Insert`** para abrir el menú interno de Inhale (resolución, relación de aspecto ultrawide, generación de fotogramas y controles).

## 5. Paso 4: Copia de seguridad y empaquetado portátil (`.tar.zst`)

Empaqueta tu carpeta de trabajo en un archivo `.tar.zst` para disponer de un respaldo ordenado:

```bash
mkdir -p ~/juegos-nativos/respaldos
tar --zstd -cf ~/juegos-nativos/respaldos/inhale-kirby-forgotten-land-bazzite.tar.zst -C ~/juegos-nativos inhale-build
```

Verificar y restaurar:

```bash
tar -tf ~/juegos-nativos/respaldos/inhale-kirby-forgotten-land-bazzite.tar.zst
tar --zstd -xf ~/juegos-nativos/respaldos/inhale-kirby-forgotten-land-bazzite.tar.zst -C ~/juegos-nativos/
```
