# Ficha de Cartucho: Pokémon Pokopia Recomp

> **Etiqueta física / serigrafía:** `RCS-004 — POKEMON POKOPIA (SWITCH 2)`  
> **Guía de referencia:** `../docs/pokopia-recomp-bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `RCS-004` |
| **Etiqueta de volumen Linux** | `CART_POKOPIA` |
| **Sistema de archivos** | `ext4` / `btrfs` |
| **Tipo de unidad** | Pendrive USB 3.2 rápido / SSD externo |
| **Color / acabado de carcasa 3D** | `[Por definir]` |
| **Capacidad total / usada** | `[Por completar según dump y caché]` |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | Pokémon Pokopia (Recomp) |
| **Plataforma original** | Nintendo Switch 2 |
| **Proyecto / repositorio** | `Dittobyte/Recompia` (`PokopiaRecomp`) |
| **Versión / commit / release** | `[Versión del release]` |
| **Archivo de respaldo** | `pokopia-recomp-bazzite.tar.zst` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_POKOPIA/`
* **Ejecutable / lanzador:** `[Ruta del lanzador o AppImage]`
* **Carpeta de inicio (*Start In*) en Steam:** Carpeta donde reside el lanzador/ejecutable
* **Compatibilidad en Steam:** Proton Experimental (si aplica según el flujo del release)

## 4. Notas de uso y observaciones

* Requiere copia legal propia del juego en la versión compatible y **Proton Experimental** instalado en Steam.
* La preparación inicial y la caché de shaders pueden llevar tiempo en el primer montaje.


## Validación RCS-004 (Recompia 0.16.0)

Etiqueta CART_POKOPIA, ext4, carpeta PokopiaRecomp-0.16.0, ejecutable nativo pkp y biblioteca libpkp_rt.so. Ejecución directa sin Proton, imagen, audio, mando, cierre y persistencia tras reinserción confirmados en Bazzite por el usuario. Detección automática confirmada con perfil PENDING. Integración v0.5.2 propuesta; lanzamiento automático y Gaming Mode pendientes. Directorio save/ presente; escritura efectiva y portabilidad entre equipos pendientes. Véase [guía actualizada](../docs/pokopia-recomp-bazzite.md).
