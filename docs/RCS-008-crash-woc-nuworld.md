# Guía RCS-008 — Crash Bandicoot: The Wrath of Cortex (NuWorld)

Procedimiento para preparar, probar y desplegar **RCS-008** (*Crash Bandicoot: The Wrath of Cortex* mediante *NuWorld*, `denzi-gh/crashwoc-nuworld`) en **Bazzite** (Minisforum UM790 Pro), empaquetarlo en **`.tar.zst`** para un cartucho USB 3.2 **`ext4`** y lanzarlo desde **Steam**.

## 1. Preparación en Distrobox

* **Requisitos:** Linux `x86_64` con `glibc` 2.35+, **SDL3** y **OpenGL 3.3+**. Si compilas desde fuente: `Clang`, `CMake` 3.25+, `Ninja`, `Python` 3.11+ y submódulos recursivos.
* **Disco base:** Ten lista tu imagen de disco (`.iso` o `.bin`/`.cue`, p. ej. `SLES-50386` o `SLUS-20238`) para importarla al iniciar por primera vez.

```bash
distrobox enter <nombre-contenedor>
git clone --recursive [https://github.com/denzi-gh/crashwoc-nuworld.git](https://github.com/denzi-gh/crashwoc-nuworld.git)
cd crashwoc-nuworld
cmake --preset release
cmake --build --preset release