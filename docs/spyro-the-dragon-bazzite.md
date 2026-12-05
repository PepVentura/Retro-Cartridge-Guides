# Guía de Instalación y Despliegue: Spyro the Dragon (OpenPete) en Bazzite

Esta guía detalla el proceso para preparar y desplegar **OpenPete**, la recompilación estática nativa para PC de **Spyro the Dragon** (PlayStation), en **Bazzite OS** y empaquetarlo en un cartucho USB portable (`RCS-007`) con renderizado Vulkan, alta tasa de fotogramas, formato panorámico real y soporte para texturas personalizadas.

---

## 1. Requisitos previos

* **Sistema operativo:** Bazzite OS (con soporte para Vulkan y ejecución de `AppImage`).
* **Copia legal del juego:** Imagen de disco original de *Spyro the Dragon* en su edición **NTSC-U (`SCUS-94228`)**. No requiere archivo de BIOS de PlayStation.

---

## 2. Paso 1: Obtener OpenPete para Linux

1. Descarga la última versión oficial para Linux (`x86_64`, formato `AppImage`) desde los lanzamientos oficiales de **OpenPete**.
2. Crea el directorio de trabajo en Bazzite, mueve allí el archivo descargado y asígnale permisos de ejecución:
   ```bash
   mkdir -p ~/juegos-nativos/openpete
   mv ~/Descargas/OpenPete*.AppImage ~/juegos-nativos/openpete/OpenPete.AppImage
   chmod +x ~/juegos-nativos/openpete/OpenPete.AppImage
   ```

---

## 3. Paso 2: Vincular el disco base (`SCUS-94228`) y verificar el arranque

1. Copia tu imagen de disco legal de *Spyro the Dragon (USA)* (`SCUS-94228`, formato `.bin`/`.cue` o `.iso` según la estructura esperada por la versión descargada) dentro de `~/juegos-nativos/openpete/`.
2. Lanza el juego una primera vez desde la terminal para verificar que detecta los recursos y abre la ventana Vulkan sin errores:
   ```bash
   cd ~/juegos-nativos/openpete
   ./OpenPete.AppImage
   ```
3. Si el asistente solicita seleccionar la ruta de la imagen de disco `SCUS-94228`, indícala dentro de la misma carpeta `~/juegos-nativos/openpete/` para mantener todas las rutas autocontenidas.

---

## 4. Paso 3: Ajustes gráficos y reemplazos HD recomendados

Abre el menú interno de **OpenPete** durante la ejecución para configurar el perfil visual en Bazzite:

1. **Renderizado y relación de aspecto:**
   * Activa el formato panorámico **Hor+ (16:9)** para ampliar el campo de visión lateral sin deformar los modelos 3D.
   * Selecciona tu resolución nativa (1080p, 1440p o 4K) y activa el **supersampling** si deseas suavizar aún más los bordes poligonales.
   * Desbloquea o ajusta la **tasa de fotogramas alta** (interpolación suave de movimiento respecto a los 30 FPS originales de PS1).
2. **Geometría y distancia de dibujado:**
   * Mantén activada la precisión geométrica moderna (sin *vertex snapping* ni deformación afín de texturas) y amplía la distancia de dibujado (LOD) para eliminar la aparición repentina de elementos en el horizonte.
   * *(Opcional)* Si prefieres la estética original de 1998, puedes alternar en cualquier momento los interruptores de fidelidad PS1 (*vertex snapping*, mapeo afín y *dithering* de 15 bits) o usar *save states* y *rewind*.
3. **Packs de texturas PNG y música WAV (opcional):**
   * Coloca tus texturas de reemplazo en formato `.png` (para escenarios, personajes/*mobys*, HUD o logotipo) o pistas de audio en `.wav` dentro de la carpeta de reemplazos correspondiente en `~/juegos-nativos/openpete/` para que se carguen automáticamente al iniciar.

---

## 5. Paso 4: Empaquetado portátil (`.tar.zst`)

Una vez verificados el arranque, los controles y la configuración gráfica, cierra el juego y genera un archivo comprimido limpio con Zstandard:

```bash
tar --zstd -cf ~/juegos-nativos/openpete-spyro-bazzite.tar.zst -C ~/juegos-nativos openpete
```

---

## 6. Paso 5: Preparación del cartucho USB (`RCS-007`) y despliegue en Steam

### A. Formatear el pendrive en `ext4` (solo la primera vez)

> **Advertencia: el formateo elimina todos los datos de la partición seleccionada.** Haz una copia de seguridad, comprueba modelo, capacidad y ruta con `lsblk -o NAME,SIZE,MODEL,TRAN,FSTYPE,LABEL,MOUNTPOINTS` y no continúes si tienes dudas. No formatees una unidad que ya esté preparada.

Identifica tu pendrive con `lsblk` (sustituye `/dev/sdX1` por su partición real), formatéalo con la etiqueta `CART_SPYRO` y asígnalo a tu usuario:

```bash
udisksctl unmount -b /dev/sdX1
sudo mkfs.ext4 -F -L "CART_SPYRO" /dev/sdX1
sudo mkdir -p /tmp/mnt_rcs && sudo mount /dev/sdX1 /tmp/mnt_rcs
sudo chown -R $USER:$USER /tmp/mnt_rcs
sudo umount /tmp/mnt_rcs && sudo rmdir /tmp/mnt_rcs
udisksctl mount -b /dev/sdX1
```

### B. Extraer el juego en el cartucho USB

```bash
mkdir -p "/run/media/$USER/CART_SPYRO/juegos-nativos"
tar --zstd -xf ~/juegos-nativos/openpete-spyro-bazzite.tar.zst -C "/run/media/$USER/CART_SPYRO/juegos-nativos"
chmod +x "/run/media/$USER/CART_SPYRO/juegos-nativos/openpete/OpenPete.AppImage"
sync
```

### C. Integración en Steam (Modo Juego)

1. En el **Modo Escritorio**, abre Steam y selecciona **Productos > Añadir un producto que no es de Steam a mi biblioteca**.
2. Selecciona `/run/media/<usuario>/CART_SPYRO/juegos-nativos/openpete/OpenPete.AppImage`.
3. Abre **Propiedades** del acceso directo y verifica que **Carpeta de inicio (*Start In*)** apunta exactamente a `/run/media/<usuario>/CART_SPYRO/juegos-nativos/openpete/`.
4. *(Opcional)* Personaliza las carátulas y el logotipo con **SteamGridDB** desde Decky Loader.