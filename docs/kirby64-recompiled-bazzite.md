# Guía de compilación e instalación: Kirby 64 Recompiled en Bazzite

El proyecto [`Kirby64Recomp`](https://github.com/kirby64ret/kirby64recomp) es una recompilación estática basada en **N64Recomp** y **Zelda64Recomp** del clásico *Kirby 64: The Crystal Shards* (2000) de Nintendo 64, ejecutado de forma nativa en PC con soporte panorámico (*widescreen*) y altas tasas de refresco.

## 1. Requisitos previos y datos de la ROM

| Parámetro | Especificación requerida |
| :--- | :--- |
| **Nombre de archivo** | `NK4E.z64` |
| **Región / Versión** | EE. UU. (NTSC-U) |
| **Formato de bytes** | Big-endian nativo (`.z64`) |
| **Tamaño exacto** | `33.554.432` bytes (32 MB) |

> **Nota sobre formatos:** Si tu copia tiene extensión `.n64` (*little-endian*) o `.v64` (*byte-swapped*), conviértela primero a `.z64` (*big-endian*) con `uCON64` o *Tool64* y renómbrala exactamente a `NK4E.z64`.

## 2. Paso 1: Preparar el entorno de compilación en Bazzite (Distrobox)

El proyecto está probado con versiones recientes de **Clang** (Clang 21 o posterior), por lo que utilizaremos un contenedor con Fedora Rawhide:

```bash
distrobox create -n kirby64-dev --image fedora:rawhide
distrobox enter kirby64-dev
```

Instala la cadena de herramientas y dependencias:

```bash
sudo dnf install -y git clang lld llvm cmake make ninja-build pkg-config SDL2-devel vulkan-loader-devel libX11-devel libXrandr-devel libXinerama-devel libXcursor-devel libXi-devel mesa-libGL-devel gtk3-devel
```

Verifica las versiones instaladas:

```bash
clang --version
cmake --version
make --version
```

## 3. Paso 2: Clonar el repositorio y posicionar la ROM

Clona el repositorio de forma recursiva para incluir los submódulos `N64Recomp` y `Kirby64Syms` (~1,1 GB):

```bash
mkdir -p ~/kirby64-port && cd ~/kirby64-port
git clone --recursive https://github.com/kirby64ret/kirby64recomp.git
cd kirby64recomp
```

Coloca `NK4E.z64` en la raíz del repositorio y comprueba su tamaño:

```bash
ls -lh NK4E.z64
```

## 4. Paso 3: Compilar el proyecto

1. *(Si aplica)* Si tu contenedor tiene una versión distinta de Clang (ej. `clang-20` o `clang-22`), ajusta la variable del compilador en el `Makefile`.
2. Compila el binario y copia la ROM junto al ejecutable resultante:

```bash
make -j$(nproc)
cp NK4E.z64 build/
ls -lh build/Kirby64Recompiled build/NK4E.z64
```

## 5. Paso 4: Ejecución e integración en el Modo Juego de Bazzite (Steam)

Prueba local desde la carpeta `build/`:

```bash
cd build
./Kirby64Recompiled
```

Integración en **Steam (Modo Juego)**:

1. En **Modo Escritorio**, abre Steam y ve a **Productos > Añadir un producto que no es de Steam a mi biblioteca...**
2. Selecciona `~/kirby64-port/kirby64recomp/build/Kirby64Recompiled` (o la ruta en tu cartucho USB).
3. En **Propiedades**, configura **Carpeta de inicio (*Start In*)** apuntando exactamente a la carpeta donde residen `Kirby64Recompiled` y `NK4E.z64`.
4. *(Opcional)* Asigna carátulas con **SteamGridDB** desde Decky Loader.

## 6. Paso 5: Copia de seguridad y empaquetado portátil (`.tar.zst`)

Empaqueta los archivos finales limpios para liberar el espacio del repositorio fuente:

```bash
mkdir -p ~/juegos-nativos/kirby64-recompiled
cp build/Kirby64Recompiled ~/juegos-nativos/kirby64-recompiled/
cp build/NK4E.z64 ~/juegos-nativos/kirby64-recompiled/
tar --zstd -cf ~/juegos-nativos/kirby64-recompiled-bazzite.tar.zst -C ~/juegos-nativos kirby64-recompiled
```

Verificar y restaurar:

```bash
tar -tf ~/juegos-nativos/kirby64-recompiled-bazzite.tar.zst
tar --zstd -xf kirby64-recompiled-bazzite.tar.zst
```
