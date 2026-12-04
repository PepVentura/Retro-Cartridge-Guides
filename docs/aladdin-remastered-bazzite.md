# Guía de compilación e instalación: Aladdin Remastered en Bazzite

Esta guía proporciona instrucciones paso a paso para compilar e instalar el puerto nativo de *Disney's Aladdin* en **Bazzite OS** utilizando renderizado nativo por hardware (**Vulkan**), sin emulación convencional.

## 1. Requisitos previos y datos de la ROM

El proyecto [`aladdinsvhc`](https://github.com/jeff-strutb/aladdinsvhc) es una decompilación bit-exacta del clásico *Disney's Aladdin* (1993) lanzado originalmente para Super Nintendo (SNES, versión USA), ejecutado sobre el motor **NativeSHVC**.

| Parámetro | Valor requerido |
| :--- | :--- |
| **Nombre de archivo** | `Aladdin (USA).sfc` |
| **Formato** | Volcado limpio sin cabecera (*unheadered*) |
| **Tamaño exacto** | `1.310.720` bytes (1,25 MB) |
| **Hash SHA-1** | `bd5fea18ce7456cc0231a39473927d8ea9c6589b` |

> **Nota sobre archivos `.smc`:** Si tu archivo pesa `1.311.232` bytes, contiene una cabecera de 512 bytes que debe eliminarse con herramientas como `uCON64` o *SNES ROM Utility* antes de renombrarlo a `.sfc`. Si ya pesa exactamente `1.310.720` bytes, basta con cambiar la extensión a `.sfc`.

## 2. Paso 1: Preparar el entorno de compilación en Bazzite (Distrobox)

Dado que Bazzite es un sistema inmutable basado en Fedora Atomic, utiliza **Distrobox** para aislar las herramientas de compilación:

```bash
distrobox create -n aladdin-dev --image fedora:latest
distrobox enter aladdin-dev
```

Instala las dependencias necesarias dentro del contenedor:

```bash
sudo dnf install -y git python3 cmake ninja-build gcc gcc-c++ vulkan-loader-devel glslang spirv-cross
```

Verifica las herramientas:

```bash
cmake --version
ninja --version
glslangValidator --version
```

## 3. Paso 2: Descargar el código fuente y verificar la ROM

Clona tanto el repositorio del juego como el motor `nativeshvc` en la misma carpeta padre:

```bash
mkdir -p ~/aladdin-port && cd ~/aladdin-port
git clone https://github.com/jeff-strutb/aladdinsvhc.git
git clone https://github.com/jeff-strutb/nativeshvc.git
git -C nativeshvc checkout 8b5461e
cd aladdinsvhc
```

Coloca tu ROM en `reference/aladdin/Aladdin (USA).sfc` y comprueba su hash SHA-1:

```bash
mkdir -p reference/aladdin
sha1sum "reference/aladdin/Aladdin (USA).sfc"
```

El resultado debe coincidir exactamente con `bd5fea18ce7456cc0231a39473927d8ea9c6589b`.

## 4. Paso 3: Extraer los recursos (`cart.dat`) y compilar el ejecutable nativo

```bash
python3 native/aladdin/tools/extract_assets.py "reference/aladdin/Aladdin (USA).sfc" native/aladdin/assets

cmake -S native/aladdin -B build/aladdin/native/linux -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DNSHVC_ROOT="$PWD/../nativeshvc" \
  -DNSHVC_HOST=linux \
  -DNSHVC_RENDER=vulkan

cmake --build build/aladdin/native/linux -j$(nproc)
```

Asegúrate de que `cart.dat` esté junto al binario generado:

```bash
cp native/aladdin/assets/cart.dat build/aladdin/native/linux/
```

## 5. Paso 4: Ejecución e integración en el Modo Juego de Bazzite (Steam)

Prueba inicial desde terminal:

```bash
cd build/aladdin/native/linux
./aladdin
```

Para integrarlo en **Steam (Modo Juego)**:

1. En el **Modo Escritorio**, abre Steam y selecciona **Productos > Añadir un producto que no es de Steam a mi biblioteca...**
2. Selecciona el binario `~/aladdin-port/aladdinsvhc/build/aladdin/native/linux/aladdin` (o su ruta en el cartucho USB).
3. En **Propiedades**, comprueba que **Carpeta de inicio (*Start In*)** apunte al directorio donde están `aladdin` y `cart.dat`.
4. *(Opcional)* Personaliza las carátulas con **SteamGridDB** (Decky Loader).

## 6. Paso 5: Copia de seguridad y empaquetado portátil (`.tar.zst`)

Empaqueta únicamente los archivos finales de ejecución antes de empezar a jugar para conservar una copia limpia:

```bash
mkdir -p ~/juegos-nativos/aladdin-remastered
cp build/aladdin/native/linux/aladdin ~/juegos-nativos/aladdin-remastered/
cp build/aladdin/native/linux/cart.dat ~/juegos-nativos/aladdin-remastered/
tar --zstd -cf ~/juegos-nativos/aladdin-remastered-bazzite.tar.zst -C ~/juegos-nativos aladdin-remastered
```

Verificar y restaurar:

```bash
tar -tf ~/juegos-nativos/aladdin-remastered-bazzite.tar.zst
tar --zstd -xf aladdin-remastered-bazzite.tar.zst
```
