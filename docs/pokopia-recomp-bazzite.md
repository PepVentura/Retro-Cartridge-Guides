# Guía de instalación y uso: Pokémon Pokopia Recomp (Recompia) en Bazzite

Esta guía recoge los pasos para preparar, configurar y desplegar la recompilación nativa de **Pokémon Pokopia** (Nintendo Switch 2) en **Bazzite OS** (Steam Game Mode y unidades/cartuchos USB externos). No incluye archivos del juego ni volcados comerciales; debes aportar tu propia copia legal.

## 1. Requisitos previos y archivos del juego

* **Juego requerido:** Copia legal propia de *Pokémon Pokopia* (Nintendo Switch 2), en la versión/actualización compatible indicada por el lanzador (por ejemplo, actualización 2.0.1a según el release correspondiente).
* **Formatos aceptados:** Carpeta con los archivos extraídos del juego (subcarpetas `base` y `updates`, o estructura de dump requerida por el lanzador) o un paquete `.nup` compatible.
* **Herramientas en Bazzite:**
  * Tener instalado **Proton Experimental** desde Steam (en *Biblioteca > Herramientas*, realizando el paso inicial en *Modo Escritorio* si es necesario), ya que el lanzador y/o el proceso de preparación/caché de shaders emplea Proton en Linux/SteamOS.
  * Paquete para Linux (`PokopiaRecomp-*-linux-x64.tar.gz` o `PokopiaLauncher-*.AppImage` de las releases oficiales en GitHub).
  * Suficiente espacio libre en disco para las herramientas de compilación, los archivos generados y la caché de shaders.

## 2. Paso 1: Descargar y extraer el paquete en Bazzite

1. Cambia al **Modo Escritorio** en Bazzite.
2. Descarga desde la página de *Releases* del proyecto (`Dittobyte/Recompia`) el paquete de Linux (`PokopiaRecomp-*-linux-x64.tar.gz` o el `AppImage` correspondiente).
3. Extrae el archivo en una carpeta local fuera de rutas sincronizadas en la nube (por ejemplo, `~/juegos-nativos/pokopia-recomp/`):

```bash
mkdir -p ~/juegos-nativos/pokopia-recomp
tar -xf ~/Descargas/PokopiaRecomp-*-linux-x64.tar.gz -C ~/juegos-nativos/pokopia-recomp/
```

4. Si utilizas un `AppImage` (`PokopiaLauncher-*.AppImage`), asígnale permiso de ejecución:

```bash
chmod +x ~/juegos-nativos/pokopia-recomp/PokopiaLauncher-*.AppImage
```

## 3. Paso 2: Preparar el juego y compilar los shaders

1. Ejecuta el lanzador desde su carpeta (haciendo doble clic o desde terminal).
2. Selecciona la carpeta que contiene tu copia del juego (o el archivo `.nup` compatible).
3. Pulsa **Set up** para validar los archivos, descargar las herramientas necesarias si es la primera vez (como Python y Zig en el flujo del lanzador), compilar el juego y preparar la caché de shaders.
4. Ten en cuenta que la compilación inicial y la generación de la caché de shaders pueden tardar bastante según el equipo y el número de núcleos/hilos (el proceso admite pausa y reanudación en las versiones que lo soportan).
5. Una vez completado, pulsa **Play** para verificar el funcionamiento antes de pasarlo al Modo Juego.

## 4. Paso 3: Integración en el Modo Juego de Bazzite (Steam)

1. En el **Modo Escritorio**, abre **Steam** y selecciona **Añadir un producto que no es de Steam a mi biblioteca...**
2. Selecciona el lanzador o ejecutable dentro de `~/juegos-nativos/pokopia-recomp/` (o la ruta correspondiente si está en un cartucho USB).
3. Abre las **Propiedades** del acceso directo en Steam:
   * Verifica que la **Carpeta de inicio** (*Start In*) apunte al directorio donde reside el lanzador/ejecutable.
   * Si el lanzador o el juego lo requiere en tu versión, activa en **Compatibilidad** la opción *Forzar el uso de una herramienta específica de compatibilidad de Steam Play* y elige **Proton Experimental** (o **GE-Proton**).
4. *(Opcional)* Asigna arte gráfico con **SteamGridDB** desde Decky Loader.
5. Vuelve al **Modo Juego** y lanza el título desde tu biblioteca.

## 5. Paso 4: Copia de seguridad y empaquetado portátil (`.tar.zst`)

Una vez completada la preparación y verificado que el juego arranca sin errores, crea un respaldo comprimido en `.tar.zst` para restaurarlo o moverlo fácilmente:

```bash
mkdir -p ~/juegos-nativos/respaldos
tar --zstd -cf ~/juegos-nativos/respaldos/pokopia-recomp-bazzite.tar.zst -C ~/juegos-nativos pokopia-recomp
```

Comprobar el contenido del archivo:

```bash
tar -tf ~/juegos-nativos/respaldos/pokopia-recomp-bazzite.tar.zst
```

Restaurar en el futuro:

```bash
tar --zstd -xf ~/juegos-nativos/respaldos/pokopia-recomp-bazzite.tar.zst -C ~/juegos-nativos/
```

*(Conserva siempre a salvo tu copia original del juego y tus partidas guardadas antes de borrar carpetas de trabajo.)*


## 6. Cartucho RCS-004 — integración v0.5.2

Configuración probada el 6 de diciembre de 2026 en Bazzite: pendrive de 64 GB nominales, ext4, etiqueta CART_POKOPIA, 20 GiB ocupados aproximadamente. Conservar la carpeta preparada completa, permisos y archivos ocultos. No renombrar la versión validada.

```text
CART_POKOPIA/
  cartridge.json
  PokopiaRecomp-0.16.0/
    pkp
    libpkp_rt.so
    PokopiaLauncher.AppImage
    save/
    shader_cache/
    nup_dump/
    assets/
    fonts/
    tools/
    build/
    modtopia/
    licenses/
```

Con el monitor RCS detenido y el juego cerrado, probar:
```bash
cd "/run/media/$USER/CART_POKOPIA/PokopiaRecomp-0.16.0"
./pkp
echo $?
ldd ./pkp
cd ~
```
El usuario confirmó ejecución directa sin Proton, imagen, sonido, mando, salida 0 y persistencia de progreso tras desmontar y reinsertar. ldd resolvió libpkp_rt.so desde el cartucho y las demás dependencias listadas desde Bazzite. Proton puede seguir siendo necesario para la preparación de otras versiones. La escritura efectiva en save/ y la portabilidad entre equipos no están demostradas por esta prueba.

Una vez incorporada v0.5.2 a main de Retro-Cartridge-System, actualizar el repositorio local, detener el monitor y copiar el manifiesto actualizado (respaldar el anterior fuera del cartucho antes de aceptar la sustitución):
```bash
cd ~/Retro-Cartridge-System
git pull
systemctl --user stop rcs-monitor.service
cp -i examples/v02/RCS-004/cartridge.json "/run/media/$USER/CART_POKOPIA/"
cd software
python3 rcs_v02.py check --root "/run/media/$USER/CART_POKOPIA"
python3 rcs_v031.py authorize --root "/run/media/$USER/CART_POKOPIA" --trust-cartridge
```
Autorizar únicamente binarios propios y de confianza. READY indica validación estructural. La detección, retirada y reinserción ya se probaron con el manifiesto anterior PENDING; lanzamiento automático y Gaming Mode verificados posteriormente (véase sección 7). Cerrar el juego y salir de cualquier terminal situada en el cartucho antes de desmontar desde Dolphin. No retirar si está ocupado. Expulsión integrada v0.5.1 y coexistencia con SteamMachine pendientes de validación.

## 7. Validación Gaming Mode — v0.5.3

Prueba del 6 de diciembre de 2026 en Bazzite, cartucho provisional ext4 CART_POKOPIA, Recompia 0.16.0. El monitor independiente de la sesión conservó PID 44738 durante el cambio KDE/Gaming Mode y regreso. A las 23:24:46 CET detectó el cartucho y emitió READY; seleccionó Steam a las 23:24:49, RUNNING a las 23:24:50 y RETURNED 0 a las 23:25:44. Lanzamiento automático confirmado por el usuario, aproximadamente 4,37 s desde detección hasta RUNNING; 53,36 s de ejecución registrada. El lanzamiento automático KDE también terminó con código 0 en la prueba anterior.

Usar el acceso directo RCS Launcher ya configurado en Steam, sin forzar Proton para el puente Python. Consultar [procedimiento de actualización del sistema](https://github.com/PepVentura/Retro-Cartridge-System/blob/main/software/V053.md) una vez fusionada la v0.5.3. Insertar el cartucho después de iniciar el monitor y estabilizar Gaming Mode; no cambiar de sesión con el juego abierto.

Pendientes: verificar el instalador definitivo, reinicio completo, imagen/audio/mando y guardado en Gaming Mode, escritura efectiva en save/ mediante hashes o fechas, portabilidad entre equipos y expulsión integrada con coexistencia SteamMachine. Persistencia en el mismo equipo ya confirmada en pruebas anteriores. El pendrive es provisional, no SSD definitivo. READY no certifica todos los datos del juego. No se distribuyen archivos comerciales.
