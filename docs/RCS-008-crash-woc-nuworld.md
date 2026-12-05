# Guía RCS-008 — Crash Bandicoot: The Wrath of Cortex (NuWorld)

Guía para compilar o preparar, probar en **Bazzite** (Minisforum UM790 Pro), empaquetar en **`.tar.zst`** para cartucho USB 3.2 **`ext4`** y lanzar desde **Steam** el juego **RCS-008** (*Crash Bandicoot: The Wrath of Cortex* sobre *NuWorld*, `denzi-gh/crashwoc-nuworld`).

## 1. Preparación en Distrobox

* **Entorno:** Linux `x86_64` con `glibc` 2.35+, **SDL3** y **OpenGL 3.3+**.
* **Herramientas si compilas desde fuente:** `Clang`, `CMake` 3.25+, `Ninja`, `Python` 3.11+ y submódulos recursivos.
* **Imagen de disco:** Ten preparada tu imagen de disco (`.iso` o `.bin`/`.cue`, por ejemplo `SLES-50386` o `SLUS-20238`) para importarla en el primer arranque.

```bash
distrobox enter <nombre-contenedor>
git clone --recursive [https://github.com/denzi-gh/crashwoc-nuworld.git](https://github.com/denzi-gh/crashwoc-nuworld.git)
cd crashwoc-nuworld
cmake --preset release
cmake --build --preset release