# Guía de Instalación y Despliegue: Mario Kart 64 (SpaghettiKart) en Bazzite

Esta guía detalla el proceso para preparar, compilar o desplegar el port nativo de **Mario Kart 64** (**SpaghettiKart**, desarrollado por Harbour Masters) en **Bazzite OS** y empaquetarlo en un cartucho USB portable (`RCS-006`) con soporte para alta resolución (1080p/4K), formato panorámico 16:9, 60 FPS y packs de texturas HD.

---

## 1. Requisitos previos

* **Sistema operativo:** Bazzite OS (con soporte para `distrobox` y Vulkan).
* **Copia legal del juego:** ROM original de *Mario Kart 64 (USA)* en formato sin cabecera (`.z64`, SHA-1 `579c48e211ae952530ffc8738709f078d5dd215e`) para extraer los recursos del juego en el archivo `mk64.o2r`.

---

## 2. Paso 1: Obtener los binarios o compilar en Distrobox

SpaghettiKart dispone de compilaciones nativas para Linux (`x86_64`) en sus lanzamientos oficiales (*Releases*) o puede compilarse desde el código fuente mediante Distrobox.

### Opción A: Usar la compilación oficial para Linux (recomendada)

1. Descarga la última versión para Linux (`SpaghettiKart-Linux.zip` o `.tar.gz`) desde la sección *Releases* de [`HarbourMasters/SpaghettiKart`](https://github.com/HarbourMasters/SpaghettiKart/releases).
2. Extrae el contenido en una carpeta temporal de trabajo:
   ```bash
   mkdir -p ~/juegos-nativos/spaghettikart
   unzip ~/Descargas/SpaghettiKart-*.zip -d ~/juegos-nativos/spaghettikart
   chmod +x ~/juegos-nativos/spaghettikart/SpaghettiKart
   ```

### Opción B: Compilar desde el código fuente en Fedora (Distrobox)

Si prefieres compilar la última revisión del repositorio en un contenedor aislado:

1. Crea y entra en el contenedor de compilación:
   ```bash
   distrobox create -n mk64-dev --image fedora:latest
   distrobox enter mk64-dev
   ```

2. Instala las dependencias de desarrollo en Fedora:
   ```bash
   sudo dnf install -y git cmake ninja-build gcc gcc-c++ SDL2-devel libpng-devel libzip-devel tinyxml2-devel spdlog-devel fmt-devel bzip2-devel zlib-devel mesa-libGL-devel vulkan-loader-devel
   ```

3. Clona el repositorio con sus submódulos y compila:
   ```bash
   mkdir -p ~/mk64-port && cd ~/mk64-port
   git clone --recursive https://github.com/HarbourMasters/SpaghettiKart.git
   cd SpaghettiKart

   cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
   cmake --build build -j$(nproc)
   ```

4. Copia los artefactos generados a `~/juegos-nativos/spaghettikart/` y sal del contenedor con `exit`.

---

## 3. Paso 2: Generar el archivo de recursos (`mk64.o2r`)

1. Coloca tu ROM legal `Mario Kart 64 (USA).z64` dentro de `~/juegos-nativos/spaghettikart/`.
2. Inicia el ejecutable una primera vez para que el extractor integrado genere el archivo `mk64.o2r`:
   ```bash
   cd ~/juegos-nativos/spaghettikart
   ./SpaghettiKart
   ```
3. Cuando el asistente detecte la ROM, confirma la extracción. Al finalizar, se habrá creado `mk64.o2r` en el mismo directorio y el juego arrancará.

---

## 4. Paso 3: Instalación y carga de packs de texturas en Alta Definición (`.o2r`)

SpaghettiKart utiliza la arquitectura *libultraship*, que permite reemplazar texturas, fuentes, sprites y modelos en tiempo de ejecución sin alterar el archivo base `mk64.o2r`.

### Aspectos clave del formato de mods
* **Formato contenedor `.o2r`:** A diferencia de emuladores tradicionales de Nintendo 64 (como Mupen64Plus o Project64, que usan carpetas con archivos `.png` sueltos), SpaghettiKart requiere paquetes compilados en formato `.o2r` (o `.otr`). Los packs `.png` antiguos deben convertirse previamente antes de poder usarse.
* **Orden de carga por prioridad:** Si utilizas varios paquetes simultáneamente, el motor los lee en orden alfabético. Puedes anteponer prefijos numéricos (`01_`, `02_`) para controlar qué pack tiene prioridad sobre otro.

### Estructura esperada en el directorio del juego

```text
spaghettikart/
├── SpaghettiKart          # Binario ejecutable (+x)
├── mk64.o2r               # Recursos base extraídos de la ROM US
├── spaghetti.otr          # Recursos del motor
├── spaghettikart.cfg.json # Configuración local
└── mods/
    ├── 01_MK64_HD_Textures.o2r
    └── 02_HD_UI_Fonts.o2r
```

### Pasos para instalar y activar un pack HD

1. Crea la carpeta `mods` junto al binario `SpaghettiKart` y copia dentro tus paquetes `.o2r`:
   ```bash
   mkdir -p ~/juegos-nativos/spaghettikart/mods
   cp ~/Descargas/01_MK64_HD_Textures.o2r ~/juegos-nativos/spaghettikart/mods/
   ```
2. Inicia el juego (`./SpaghettiKart`) y abre la barra de menú superior (pulsando `F1` o `Esc`).
3. Entra en **Enhancements > Graphics** (o **Mods**) y activa la opción **Use Alternate Assets** / **Enable Mods**.
4. Verifica que las texturas de los menús y circuitos cambian a alta definición (si estás dentro de una pista, recarga el circuito para aplicar todos los reemplazos).

---

## 5. Paso 4: Ajustes recomendados de alta resolución y modo portable

Para aprovechar al máximo la resolución de pantalla en Bazzite y evitar tirones al cargar texturas pesadas:

1. Abre el menú superior dentro del juego (`F1` o `Esc`) y ve a **Settings > Graphics**:
   * **Backend gráfico:** Selecciona **Vulkan** (recomendado en Bazzite/Linux con GPUs AMD para gestionar eficientemente la carga de texturas HD en VRAM).
   * **Relación de aspecto:** Activa **Widescreen (16:9)** para eliminar las bandas laterales sin deformar la geometría 3D.
   * **Resolución y tasa de refresco:** Configura la resolución nativa de tu pantalla (1080p, 1440p o 4K) y fija el límite en **60 FPS**.
   * **Filtrado de texturas:** Activa el **filtrado anisotrópico (16x)** para mantener nítido el asfalto y las señales a larga distancia.
2. Cierra el juego para que `spaghettikart.cfg.json` y la carpeta `Save/` queden guardados localmente dentro de `~/juegos-nativos/spaghettikart/`.

---

## 6. Paso 5: Empaquetado portátil (`.tar.zst`)

Dado que un pack de texturas HD completo puede ocupar entre 300 MB y 1,2 GB adicionales, es recomendable generar dos respaldos comprimidos (retirando antes la ROM original `.z64`):

* **Respaldo ligero (solo juego base):**
  ```bash
  tar --exclude='mods/*.o2r' --zstd -cf ~/juegos-nativos/spaghettikart-mk64-base-bazzite.tar.zst -C ~/juegos-nativos spaghettikart
  ```
* **Respaldo completo (con packs de texturas HD incluidos):**
  ```bash
  tar --zstd -cf ~/juegos-nativos/spaghettikart-mk64-hd-bazzite.tar.zst -C ~/juegos-nativos spaghettikart
  ```

---

## 7. Paso 6: Preparación del cartucho USB (`RCS-006`) y despliegue en Steam

### A. Formatear el pendrive en `ext4` (solo la primera vez)

> **Advertencia: el formateo elimina todos los datos de la partición seleccionada.** Haz una copia de seguridad, comprueba modelo, capacidad y ruta con `lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,LABEL,MOUNTPOINTS` y no continúes si tienes dudas. No formatees una unidad que ya esté preparada.

Identifica tu pendrive con `lsblk` (sustituye `/dev/sdX1` por su partición real), formatéalo con la etiqueta `CART_MK64` y asígnalo a tu usuario:

```bash
udisksctl unmount -b /dev/sdX1
sudo mkfs.ext4 -F -L "CART_MK64" /dev/sdX1
sudo mkdir -p /tmp/mnt_rcs && sudo mount /dev/sdX1 /tmp/mnt_rcs
sudo chown -R $USER:$USER /tmp/mnt_rcs
sudo umount /tmp/mnt_rcs && sudo rmdir /tmp/mnt_rcs
udisksctl mount -b /dev/sdX1
```

### B. Extraer el juego en el cartucho USB

```bash
mkdir -p "/run/media/$USER/CART_MK64/juegos-nativos"
tar --zstd -xf ~/juegos-nativos/spaghettikart-mk64-hd-bazzite.tar.zst -C "/run/media/$USER/CART_MK64/juegos-nativos"
chmod +x "/run/media/$USER/CART_MK64/juegos-nativos/spaghettikart/SpaghettiKart"
sync
```

### C. Integración en Steam (Modo Juego)

1. En el **Modo Escritorio**, abre Steam y selecciona **Productos > Añadir un producto que no es de Steam a mi biblioteca**.
2. Selecciona `/run/media/<usuario>/CART_MK64/juegos-nativos/spaghettikart/SpaghettiKart`.
3. En **Propiedades**, comprueba que **Carpeta de inicio (*Start In*)** apunta exactamente a `/run/media/<usuario>/CART_MK64/juegos-nativos/spaghettikart/`.
4. *(Opcional)* Personaliza las carátulas con **SteamGridDB** (Decky Loader) y verifica en la configuración de mando de Steam que están activos los mandos adicionales si vas a jugar a pantalla partida.