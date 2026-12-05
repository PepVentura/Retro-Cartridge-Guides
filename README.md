# Retro Cartridge Guides — Guías y Fichas de Cartuchos para Ports Nativos en Bazzite

![Retro Cartridge Guides — ports y recompilaciones para PC en Bazzite](assets/retro-cartridge-guides-banner.svg)

Repositorio de documentación con las guías paso a paso y las fichas técnicas de cartuchos para compilar, preparar, empaquetar en `.tar.zst` y desplegar en **Bazzite OS** (Steam Game Mode y cartuchos USB externos) los ports nativos y recompilaciones estáticas compatibles con el proyecto [Retro-Cartridge-System](https://github.com/PepVentura/Retro-Cartridge-System).

## Índice de guías de compilación e instalación

| Juego | Plataforma original | Proyecto / Base | Notas y guía |
| :--- | :--- | :--- | :--- |
| **Disney's Aladdin (Remastered)** | Super Nintendo (SNES) | [`jeff-strutb/aladdinsvhc`](https://github.com/jeff-strutb/aladdinsvhc) | [docs/aladdin-remastered-bazzite.md](docs/aladdin-remastered-bazzite.md) |
| **Kirby 64: The Crystal Shards** | Nintendo 64 (N64) | [`Kirby64Ret/Kirby64Recomp`](https://github.com/kirby64ret/kirby64recomp) | [docs/kirby64-recompiled-bazzite.md](docs/kirby64-recompiled-bazzite.md) |
| **Kirby and the Forgotten Land + Star-Crossed World** | Nintendo Switch 2 | [`mario-ttide/Inhale`](https://github.com/mario-ttide/Inhale) | [docs/inhale-kirby-forgotten-land-bazzite.md](docs/inhale-kirby-forgotten-land-bazzite.md) |
| **Pokémon Pokopia (Recomp)** | Nintendo Switch 2 | `Dittobyte/Recompia` | [docs/pokopia-recomp-bazzite.md](docs/pokopia-recomp-bazzite.md) |
| **Return to Castle Wolfenstein** | PC (id Tech 3) | [`iortcw/iortcw`](https://github.com/iortcw/iortcw) | [docs/gu_a_rtcw_iortcw_en_bazzite.md](docs/gu_a_rtcw_iortcw_en_bazzite.md) |
| **Mario Kart 64 (`RCS-006`)** | Nintendo 64 (N64) | *SpaghettiKart* | [Guía de Mario Kart 64](docs/mario-kart-64-bazzite.md). Soporta *mods* y texturas HD `.o2r` en `mods/`, renderizado Vulkan y filtrado anisotrópico. |
| **Spyro the Dragon (`RCS-007`)** | PlayStation (PS1) | *OpenPete* (`AppImage` x86-64) | [Guía de Spyro](docs/spyro-the-dragon-bazzite.md). Disco NTSC-U (`SCUS-94228`), panorámico *Hor+*, ajustes Vulkan y reemplazos PNG/WAV. |
| **Crash Bandicoot: The Wrath of Cortex (`RCS-008`)** | PlayStation 2 (PS2) | [`denzi-gh/crashwoc-nuworld`](https://github.com/denzi-gh/crashwoc-nuworld) (*NuWorld*, SDL3 / OpenGL 3.3+) | [docs/RCS-008-crash-woc-nuworld.md](docs/RCS-008-crash-woc-nuworld.md) |

## Fichas técnicas y etiquetas de cartuchos

Las fichas de cartuchos residen en [`cartridges/`](cartridges/) siguiendo la numeración alineada con el proyecto `Retro-Cartridge-System` (`RCS-001` a `RCS-008`; puedes revisar los nombres exactos de cada ficha dentro de esa carpeta y usar [cartridges/_TEMPLATE.md](cartridges/_TEMPLATE.md) como base para nuevas incorporaciones):

- **Plantilla base:** [cartridges/_TEMPLATE.md](cartridges/_TEMPLATE.md)
- **Directorio de fichas:** [`cartridges/`](cartridges/) (alineado con la numeración de `Retro-Cartridge-System`)

## Uso con cartuchos USB externos

Para desplegar cada juego en su propio cartucho USB dentro de `Retro-Cartridge-System`:

1. **Formato del volumen:** Formatea cada unidad en `ext4` o `btrfs` (nativo de Linux) con una etiqueta identificativa sencilla (por ejemplo: `CART_ALADDIN`, `CART_KIRBY64`, `CART_INHALE`, `CART_POKOPIA`, `CART_RTCW`, `CART_MK64`, `CART_SPYRO`, `CART_CRASH_WOC`). Evita `FAT32` o `NTFS` para conservar permisos de ejecución y evitar límites de 4 GB.
2. **Despliegue portátil:** Extrae el respaldo `.tar.zst` correspondiente en la raíz del cartucho USB.
3. **Configuración en Steam (Modo Juego):** Añade el binario, lanzador o AppImage como *Juego que no es de Steam* y verifica que la **Carpeta de inicio** (*Start In*) apunte al directorio donde residen el ejecutable y sus archivos de datos (`cart.dat` en *Aladdin*; `NK4E.z64` en *Kirby 64*; `main/` en *Return to Castle Wolfenstein*; packs `.o2r` en `mods/` en *Mario Kart 64*; imagen de disco `SCUS-94228` en *Spyro*; imagen de disco `.iso`/`.bin`+`.cue` en *Crash Bandicoot: The Wrath of Cortex*).

## Notas legales

Ninguna de estas guías ni este repositorio incluye ROMs, claves, volcados comerciales ni binarios con derechos de autor. Cada usuario debe aportar su propia copia legal del título original para extraer los recursos o compilar el juego.