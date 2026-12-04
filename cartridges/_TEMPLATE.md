# Ficha de Cartucho: `[NOMBRE DEL JUEGO]`

> **Etiqueta física / serigrafía:** `[ID-CARTUCHO] — [TÍTULO CORTO]`  
> **Guía de referencia:** `../docs/[nombre-de-guia].md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `CART-XX` |
| **Etiqueta de volumen Linux** | `CART_[NOMBRE]` |
| **Sistema de archivos** | `ext4` / `btrfs` |
| **Tipo de unidad** | Pendrive USB 3.2 (32 GB) / SSD M.2 + adaptador USB |
| **Color / acabado de carcasa 3D** | `[Color / filamento / detalle]` |
| **Capacidad total / usada** | `[Ej. 32 GB / ~80 MB]` |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | `[Nombre completo del juego]` |
| **Plataforma original** | `[SNES / N64 / Switch 2 / etc.]` |
| **Proyecto / repositorio** | `[Enlace o nombre del repo]` |
| **Versión / commit / release** | `[Versión o commit]` |
| **Archivo de respaldo** | `[nombre-archivo.tar.zst]` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_[NOMBRE]/`
* **Ejecutable / AppImage:** `[./aladdin | ./Kirby64Recompiled | ./Inhale-x86_64.AppImage]`
* **Carpeta de inicio (*Start In*) en Steam:** `[Ruta exacta de trabajo]`
* **Ruta de partidas / caché:** `[En la carpeta del juego | ~/.local/share/... | ~/Games/...]`

## 4. Notas de uso y observaciones

* `[Controles, resolución, widescreen, avisos o particularidades del cartucho]`
