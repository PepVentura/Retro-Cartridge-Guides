# Ficha de Cartucho: Disney's Aladdin (Remastered)

> **Etiqueta física / serigrafía:** `CART-01 — ALADDIN (SNES)`  
> **Guía de referencia:** `../docs/aladdin-remastered-bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `CART-01` |
| **Etiqueta de volumen Linux** | `CART_ALADDIN` |
| **Sistema de archivos** | `ext4` / `btrfs` |
| **Tipo de unidad** | Pendrive USB 3.2 (32 GB) |
| **Color / acabado de carcasa 3D** | `[Por definir]` |
| **Capacidad total / usada** | `32 GB / ~10 MB` |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | Disney's Aladdin (Remastered) |
| **Plataforma original** | Super Nintendo (SNES — USA) |
| **Proyecto / repositorio** | [`jeff-strutb/aladdinsvhc`](https://github.com/jeff-strutb/aladdinsvhc) |
| **Versión / commit / release** | Puerto nativo Vulkan (`nativeshvc` `8b5461e`) |
| **Archivo de respaldo** | `aladdin-remastered-bazzite.tar.zst` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_ALADDIN/`
* **Ejecutable / AppImage:** `./aladdin` (junto a `cart.dat`)
* **Carpeta de inicio (*Start In*) en Steam:** Carpeta donde se encuentran `aladdin` y `cart.dat`
* **Ruta de partidas / caché:** Carpeta portátil junto al ejecutable

## 4. Notas de uso y observaciones

* Requiere ROM limpia `Aladdin (USA).sfc` (`1.310.720` bytes, SHA-1 `bd5fea18ce7456cc0231a39473927d8ea9c6589b`) para extraer `cart.dat`.
* Ajustes de pantalla panorámica (*widescreen*), controles y guardado disponibles desde el menú de pausa.
