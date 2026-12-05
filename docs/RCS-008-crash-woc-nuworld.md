# Guía de compilación e instalación: Crash Bandicoot: The Wrath of Cortex (NuWorld) en Bazzite

Esta guía proporciona instrucciones paso a paso para preparar o compilar, probar y desplegar el puerto nativo de *Crash Bandicoot: The Wrath of Cortex* (**NuWorld**) en **Bazzite OS** (Steam Game Mode y cartuchos USB externos), ejecutando el código del juego de forma nativa sobre **SDL3** y **OpenGL 3.3+** sin emulación convencional.

## 1. Requisitos previos y datos del disco

El proyecto [`crashwoc-nuworld`](https://github.com/denzi-gh/crashwoc-nuworld) es un puerto nativo para PC construido a partir de la decompilación del juego original de PlayStation 2 (2001). El repositorio no incluye datos comerciales del juego: debes aportar tu propia imagen de disco.

| Parámetro | Valor / requisito |
| :--- | :--- |
| **Formato de imagen** | `.iso` o `.bin` / `.cue` |
| **Versiones de disco compatibles** | Copias propias (p. ej., PAL `SLES-50386` o NTSC-U `SLUS-20238`) |
| **Sistema / gráficos en Linux** | Linux `x86_64`, `glibc` 2.35+ y soporte **OpenGL 3.3+** |
| **Importación inicial** | Verificación e importación de datos en el primer arranque del ejecutable |

> **Nota sobre la primera ejecución:** *NuWorld* solicita la imagen de disco al iniciarse por primera vez, verifica su integridad e importa los datos necesarios antes de arrancar el juego.

## 2. Paso 1: Preparar el entorno de compilación en Bazzite (Distrobox)

Dado que Bazzite es un sistema inmutable basado en Fedora Atomic, utiliza **Distrobox** para mantener las herramientas de compilación aisladas:

```bash
distrobox create -n nuworld-dev --image fedora:latest
distrobox enter nuworld-dev