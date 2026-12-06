# Ficha de Cartucho: Pokémon Pokopia Recomp

> **Etiqueta física / serigrafía:** `RCS-004 — POKEMON POKOPIA (SWITCH 2)`  
> **Guía de referencia:** `../docs/pokopia-recomp-bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor |
| :--- | :--- |
| **ID de cartucho** | `RCS-004` |
| **Etiqueta de volumen Linux** | `CART_POKOPIA` |
| **Sistema de archivos** | `ext4` (probado) |
| **Tipo de unidad** | Pendrive USB 3.2 rápido / SSD externo |
| **Color / acabado de carcasa 3D** | `[Por definir]` |
| **Capacidad total / usada** | `64 GB nominales / aproximadamente 20 GiB ocupados` |

## 2. Juego y compilación

| Campo | Valor |
| :--- | :--- |
| **Título** | Pokémon Pokopia (Recomp) |
| **Plataforma original** | Nintendo Switch 2 |
| **Proyecto / repositorio** | `Dittobyte/Recompia` (`PokopiaRecomp`) |
| **Versión / commit / release** | `0.16.0` |
| **Archivo de respaldo** | `pokopia-recomp-bazzite.tar.zst` |

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_POKOPIA/`
* **Ejecutable / lanzador:** ``PokopiaRecomp-0.16.0/pkp``
* **Carpeta de inicio (*Start In*) en Steam:** Carpeta donde reside el lanzador/ejecutable
* **Compatibilidad en Steam:** Sin Proton para la ejecución nativa probada; preparación según release

## 4. Notas de uso y observaciones

* Requiere copia legal propia del juego en la versión compatible; Proton Experimental puede ser necesario según el flujo de preparación.
* La preparación inicial y la caché de shaders pueden llevar tiempo en el primer montaje.


## Validación RCS-004 (Recompia 0.16.0)

Etiqueta CART_POKOPIA, ext4, carpeta PokopiaRecomp-0.16.0, ejecutable nativo pkp y biblioteca libpkp_rt.so. Ejecución directa sin Proton, imagen, audio, mando, cierre y persistencia tras reinserción confirmados en Bazzite por el usuario. Detección automática confirmada con perfil PENDING. Integración v0.5.2 incorporada; lanzamiento automático KDE y Gaming Mode verificados posteriormente. Directorio save/ presente; escritura efectiva y portabilidad entre equipos pendientes. Véase [guía actualizada](../docs/pokopia-recomp-bazzite.md).

## Validación Gaming Mode — v0.5.3

Prueba del 6 de diciembre de 2026 en Bazzite, cartucho provisional ext4 CART_POKOPIA, Recompia 0.16.0. El monitor independiente de la sesión conservó PID 44738 durante el cambio KDE/Gaming Mode y regreso. A las 23:24:46 CET detectó el cartucho y emitió READY; seleccionó Steam a las 23:24:49, RUNNING a las 23:24:50 y RETURNED 0 a las 23:25:44. Lanzamiento automático confirmado por el usuario, aproximadamente 4,37 s desde detección hasta RUNNING; 53,36 s de ejecución registrada. El lanzamiento automático KDE también terminó con código 0 en la prueba anterior.

Usar el acceso directo RCS Launcher ya configurado en Steam, sin forzar Proton para el puente Python. Consultar [procedimiento de actualización del sistema](https://github.com/PepVentura/Retro-Cartridge-System/blob/main/software/V053.md) una vez fusionada la v0.5.3. Insertar el cartucho después de iniciar el monitor y estabilizar Gaming Mode; no cambiar de sesión con el juego abierto.

Pendientes: verificar el instalador definitivo, reinicio completo, imagen/audio/mando y guardado en Gaming Mode, escritura efectiva en save/ mediante hashes o fechas, portabilidad entre equipos y expulsión integrada con coexistencia SteamMachine. Persistencia en el mismo equipo ya confirmada en pruebas anteriores. El pendrive es provisional, no SSD definitivo. READY no certifica todos los datos del juego. No se distribuyen archivos comerciales.
