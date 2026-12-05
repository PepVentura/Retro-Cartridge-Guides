# Ficha de Cartucho: Mario Kart 64 (SpaghettiKart HD)

> **Etiqueta física / serigrafía:** `RCS-006 — Mario Kart 64 (N64 / SpaghettiKart)`
>
> **Guía de referencia:** `../docs/mario-kart-64-bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `RCS-006` |
| **Etiqueta de volumen Linux** | `CART_MK64` |
| **Sistema de archivos** | `ext4` (con permisos de propiedad asignados al usuario) |
| **Tipo de unidad** | Pendrive USB 3.2 (8 GB / 16 GB) |
| **Color / acabado de carcasa 3D** | `[Por definir]` |
| **Capacidad total / usada** | ~65 MB base (entre ~400 MB y ~1,5 GB con packs de texturas HD en `mods/`) |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | Mario Kart 64 (1996 — Port Nativo HD / 60 FPS) |
| **Plataforma original** | Nintendo 64 (N64) |
| **Proyecto / repositorio** | [`HarbourMasters/SpaghettiKart`](https://github.com/HarbourMasters/SpaghettiKart) |
| **Versión / compilación** | Linux nativo (`x86_64`, motor libultraship con Vulkan/OpenGL) |
| **Archivos de respaldo** | `spaghettikart-mk64-base-bazzite.tar.zst` (sin mods) / `spaghettikart-mk64-hd-bazzite.tar.zst` (con texturas HD) |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_MK64/`
* **Ejecutable:** `/run/media/<usuario>/CART_MK64/juegos-nativos/spaghettikart/SpaghettiKart`
* **Carpeta de inicio (*Start In*) en Steam:** `/run/media/<usuario>/CART_MK64/juegos-nativos/spaghettikart/`
* **Estructura de archivos en el cartucho:**
  * `SpaghettiKart` (binario ejecutable con permiso `+x`)
  * `mk64.o2r` (recursos base extraídos de la ROM US)
  * `spaghetti.otr` (recursos internos del motor)
  * `spaghettikart.cfg.json` (configuración local del cartucho)
  * `mods/` (subcarpeta opcional con paquetes `.o2r` ordenados alfabéticamente, p. ej. `01_MK64_HD_Textures.o2r`)

## 4. Notas de uso, mods y observaciones

* Formateado en `ext4` para conservar nativamente los permisos de ejecución (`+x`) y guardar las partidas, récords y ajustes gráficos dentro del propio cartucho USB.
* Soporta resolución nativa HD/4K, relación de aspecto panorámica 16:9 real sin estiramiento, 60 FPS desbloqueados y multijugador local a pantalla partida para hasta 4 jugadores.
* **Texturas en Alta Definición:** Utiliza archivos contenedores `.o2r` nativos de *libultraship* ubicados en `mods/` (no admite carpetas de imágenes `.png` sueltas de emuladores tradicionales sin conversión previa). Se activan desde el menú interno activando **Use Alternate Assets** / **Enable Mods** bajo renderizado **Vulkan**.
