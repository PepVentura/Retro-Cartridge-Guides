# Ficha de Cartucho: Kirby 64: The Crystal Shards (Recompiled)

> **Etiqueta física / serigrafía:** `RCS-002 — KIRBY 64 (N64)`  
> **Guía de referencia:** `../docs/kirby64-recompiled-bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `RCS-002` |
| **Etiqueta de volumen Linux** | `CART_KIRBY64` |
| **Sistema de archivos** | `ext4` / `btrfs` |
| **Tipo de unidad** | Pendrive USB 3.2 (32 GB) |
| **Color / acabado de carcasa 3D** | `[Por definir]` |
| **Capacidad total / usada** | `32 GB / ~80 MB` |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | Kirby 64: The Crystal Shards |
| **Plataforma original** | Nintendo 64 (N64 — NTSC-U) |
| **Proyecto / repositorio** | [`Kirby64Ret/Kirby64Recomp`](https://github.com/kirby64ret/kirby64recomp) |
| **Versión / commit / release** | Recompilación estática (`Kirby64Recompiled`) |
| **Archivo de respaldo** | `kirby64-recompiled-bazzite.tar.zst` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_KIRBY64/`
* **Ejecutable / AppImage:** `./Kirby64Recompiled` (junto a `NK4E.z64`)
* **Carpeta de inicio (*Start In*) en Steam:** Carpeta `build/` (o carpeta donde residan `Kirby64Recompiled` y `NK4E.z64`)
* **Ruta de partidas / caché:** Carpeta portátil junto al ejecutable

## 4. Notas de uso y observaciones

* Requiere ROM `NK4E.z64` en formato *big-endian* (`33.554.432` bytes / 32 MB).
* Compilación en Distrobox con Clang reciente (`fedora:rawhide`).
