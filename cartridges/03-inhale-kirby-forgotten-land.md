# Ficha de Cartucho: Kirby and the Forgotten Land + Star-Crossed World (Inhale)

> **Etiqueta física / serigrafía:** `CART-03 — KIRBY SWITCH 2 (INHALE)`  
> **Guía de referencia:** `../docs/inhale-kirby-forgotten-land-bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `CART-03` |
| **Etiqueta de volumen Linux** | `CART_INHALE` |
| **Sistema de archivos** | `ext4` / `btrfs` |
| **Tipo de unidad** | Pendrive USB 3.2 rápido (32 GB o superior) |
| **Color / acabado de carcasa 3D** | `[Por definir]` |
| **Capacidad total / usada** | `~12 GB` (datos de juego + preparación) |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | Kirby and the Forgotten Land – Nintendo Switch 2 Edition + Star-Crossed World |
| **Plataforma original** | Nintendo Switch 2 |
| **Proyecto / repositorio** | [`mario-ttide/Inhale`](https://github.com/mario-ttide/Inhale) |
| **Versión / commit / release** | Linux AppImage (`Inhale-x86_64.AppImage`) |
| **Archivo de respaldo** | `inhale-kirby-forgotten-land-bazzite.tar.zst` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_INHALE/`
* **Ejecutable / AppImage:** `./Inhale-x86_64.AppImage`
* **Carpeta de inicio (*Start In*) en Steam:** Carpeta del AppImage
* **Ruta de partidas / caché:** `~/Games/Inhale` y `~/.local/share/inhale`

## 4. Notas de uso y observaciones

* Requiere copia propia (`.nup` o carpetas `exefs/` y `aoc/`) preparada previamente con `--prepare`.
* Requiere CPU x86-64 con AVX2 y controlador Vulkan 1.3; la tecla `Insert` abre el menú interno del port.
