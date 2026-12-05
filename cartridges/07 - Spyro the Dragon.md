# Ficha de Cartucho: Spyro the Dragon (OpenPete HD)

> **Etiqueta física / serigrafía:** `RCS-007 — Spyro the Dragon (PS1 / OpenPete)`
>
> **Guía de referencia:** `../docs/spyro-the-dragon-bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `RCS-007` |
| **Etiqueta de volumen Linux** | `CART_SPYRO` |
| **Sistema de archivos** | `ext4` (con permisos de propiedad asignados al usuario) |
| **Tipo de unidad** | Pendrive USB 3.2 (8 GB / 16 GB) |
| **Color / acabado de carcasa 3D** | `[Por definir]` |
| **Capacidad total / usada** | ~650 MB base (variable según packs de texturas PNG o pistas WAV añadidas) |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | Spyro the Dragon (1998 — Recompilación Estática Nativa HD) |
| **Plataforma original** | PlayStation (PS1 — Edición NTSC-U `SCUS-94228`) |
| **Proyecto / repositorio** | **OpenPete** (Port nativo / recompilación estática en C++ con Vulkan) |
| **Versión / compilación** | Linux nativo (`x86_64` — `OpenPete.AppImage` o binario compilado) |
| **Archivo de respaldo** | `openpete-spyro-bazzite.tar.zst` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_SPYRO/`
* **Ejecutable:** `/run/media/<usuario>/CART_SPYRO/juegos-nativos/openpete/OpenPete.AppImage`
* **Carpeta de inicio (*Start In*) en Steam:** `/run/media/<usuario>/CART_SPYRO/juegos-nativos/openpete/`
* **Estructura de archivos en el cartucho:**
  * `OpenPete.AppImage` (binario ejecutable con permiso `+x`)
  * Imagen / datos del disco NTSC-U (`SCUS-94228`) requeridos en su directorio de trabajo
  * Carpeta de reemplazos de texturas PNG y audio WAV (si se utilizan packs HD personalizados)
  * Archivos de configuración y partidas guardadas locales dentro de la carpeta del juego

## 4. Notas de uso, mejoras gráficas y observaciones

* Formateado en `ext4` para conservar nativamente los permisos de ejecución (`+x`) del ejecutable Linux y almacenar las partidas y ajustes dentro del propio cartucho USB.
* **Renderizado moderno en Vulkan:** Ofrece tasa de fotogramas alta interpolada, formato panorámico real *Hor+* (16:9 / ultrawide), *supersampling*, distancia de dibujado ampliada o sin recorte y corrección geométrica limpia frente a los artefactos de PS1 (con opción en el menú para alternar el modo clásico de PS1, *save states* y *rewind*).
* **Personalización:** Permite sustituir texturas mediante archivos PNG en su directorio de reemplazos y pistas musicales en formato WAV sin modificar los datos originales del juego.
