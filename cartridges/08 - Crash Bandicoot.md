# Ficha de Cartucho: `Crash Bandicoot: The Wrath of Cortex (NuWorld)`

> **Etiqueta física / serigrafía:** `RCS-008 — CRASH WOC`  
> **Guía de referencia:** `../docs/RCS-008-crash-woc-nuworld.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `RCS-008` |
| **Etiqueta de volumen Linux** | `CART_CRASH_WOC` |
| **Sistema de archivos** | `ext4` |
| **Tipo de unidad** | Pendrive USB 3.2 |
| **Color / acabado de carcasa 3D** | `[Por confirmar — carcasa 3D RCS]` |
| **Capacidad total / usada** | `[Por confirmar]` |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | `Crash Bandicoot: The Wrath of Cortex` |
| **Plataforma original** | `PlayStation 2 (2001)` |
| **Proyecto / repositorio** | `https://github.com/denzi-gh/crashwoc-nuworld` (*NuWorld*, SDL3 / OpenGL 3.3+) |
| **Versión / commit / release** | `BETA (compilado en Distrobox)` |
| **Archivo de respaldo** | `RCS-008-crash-woc-nuworld-bazzite.tar.zst` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_CRASH_WOC/`
* **Ejecutable / AppImage:** `./NuWorld`
* **Carpeta de inicio (*Start In*) en Steam:** `/run/media/<usuario>/CART_CRASH_WOC/crash-woc-nuworld`
* **Ruta de partidas / caché:** `~/.local/share/crashwoc-nuworld/` (`$XDG_DATA_HOME`, incluye `settings.toml`, partidas, capturas y `nuworld.log`)

## 4. Notas de uso y observaciones

* Requiere imagen de disco propia (`.iso` o `.bin`/`.cue`, p. ej. `SLES-50386` o `SLUS-20238`), verificada e importada en el primer arranque.
* Soporta 60 Hz en cualquier disco, relación de aspecto libre, interpolación de fotogramas, escala de resolución, MSAA, distancia de dibujado hasta el 400 %, remapeo/vibración de mando, autoguardado + 100 ranuras manuales e importación/exportación de tarjetas de memoria de PCSX2.
* Atajos en fase BETA: `F1` menú principal (ajustes, jugabilidad, guardados, *N. Hanced Movement* y ayuda), `F2`–`F10` perfiles de movimiento de Crash, Coco y vehículos, `F11` pantalla completa, `F12` capturas y `Ctrl+V` para aplicar un perfil copiado.
