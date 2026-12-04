# Retro Cartridge Guides — Guías y Fichas de Cartuchos para Ports Nativos en Bazzite

Repositorio de documentación con las guías paso a paso y las fichas técnicas de cartuchos para compilar, preparar, empaquetar en `.tar.zst` y desplegar en **Bazzite OS** (Steam Game Mode y cartuchos USB externos) los ports nativos y recompilaciones estáticas compatibles con el proyecto [Retro-Cartridge-System](https://github.com/PepVentura/Retro-Cartridge-System).

## Índice de guías de compilación e instalación

| Juego | Plataforma original | Proyecto | Guía detallada |
| :--- | :--- | :--- | :--- |
| **Disney's Aladdin (Remastered)** | Super Nintendo (SNES) | [`jeff-strutb/aladdinsvhc`](https://github.com/jeff-strutb/aladdinsvhc) | [docs/aladdin-remastered-bazzite.md](docs/aladdin-remastered-bazzite.md) |
| **Kirby 64: The Crystal Shards** | Nintendo 64 (N64) | [`Kirby64Ret/Kirby64Recomp`](https://github.com/kirby64ret/kirby64recomp) | [docs/kirby64-recompiled-bazzite.md](docs/kirby64-recompiled-bazzite.md) |
| **Kirby and the Forgotten Land + Star-Crossed World** | Nintendo Switch 2 | [`mario-ttide/Inhale`](https://github.com/mario-ttide/Inhale) | [docs/inhale-kirby-forgotten-land-bazzite.md](docs/inhale-kirby-forgotten-land-bazzite.md) |
| **Pokémon Pokopia (Recomp)** | Nintendo Switch 2 | `Dittobyte/Recompia` | [docs/pokopia-recomp-bazzite.md](docs/pokopia-recomp-bazzite.md) |

## Fichas técnicas y etiquetas de cartuchos

Para documentar cada cartucho físico/USB y su configuración en el sistema, consulta la plantilla y las fichas en [`cartridges/`](cartridges/):

* **Plantilla base:** [cartridges/_TEMPLATE.md](cartridges/_TEMPLATE.md)
* **Cartucho 01 — Aladdin Remastered:** [cartridges/01-aladdin-remastered.md](cartridges/01-aladdin-remastered.md)
* **Cartucho 02 — Kirby 64 Recompiled:** [cartridges/02-kirby64-recompiled.md](cartridges/02-kirby64-recompiled.md)
* **Cartucho 03 — Inhale (Kirby and the Forgotten Land):** [cartridges/03-inhale-kirby-forgotten-land.md](cartridges/03-inhale-kirby-forgotten-land.md)
* **Cartucho 04 — Pokémon Pokopia Recomp:** [cartridges/04-pokopia-recomp.md](cartridges/04-pokopia-recomp.md)

## Uso con cartuchos USB externos

Para desplegar cada juego en su propio cartucho USB dentro de `Retro-Cartridge-System`:

1. **Formato del volumen:** Formatea cada unidad en `ext4` o `btrfs` (nativo de Linux) con una etiqueta identificativa sencilla (por ejemplo: `CART_ALADDIN`, `CART_KIRBY64`, `CART_INHALE`, `CART_POKOPIA`). Evita `FAT32` o `NTFS` para conservar permisos de ejecución y evitar límites de 4 GB.
2. **Despliegue portátil:** Extrae el respaldo `.tar.zst` correspondiente en la raíz del cartucho USB.
3. **Configuración en Steam (Modo Juego):** Añade el binario, lanzador o AppImage como *Juego que no es de Steam* y verifica que la **Carpeta de inicio** (*Start In*) apunte al directorio donde residen el ejecutable y sus archivos de datos (`cart.dat` en *Aladdin*; `NK4E.z64` en *Kirby 64*).

## Notas legales

Ninguna de estas guías ni este repositorio incluye ROMs, claves, volcados comerciales ni binarios con derechos de autor. Cada usuario debe aportar su propia copia legal del título original para extraer los recursos o compilar el juego.