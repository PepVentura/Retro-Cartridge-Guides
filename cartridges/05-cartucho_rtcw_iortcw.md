# Ficha de Cartucho: Return to Castle Wolfenstein (iortcw)

> **Etiqueta física / serigrafía:** `RCS-005 — RTCW (PC / id Tech 3)`
>
> **Guía de referencia:** `../docs/gu_a_rtcw_iortcw_en_bazzite.md`

## 1. Identificación y hardware del cartucho

| Campo | Valor | 
| ----- | ----- | 
| **ID de cartucho** | `RCS-005` | 
| **Etiqueta de volumen Linux** | `CART_RTCW` | 
| **Sistema de archivos** | `ext4` / `btrfs` | 
| **Tipo de unidad** | Pendrive USB 3.2 (16 GB o 32 GB) | 
| **Color / acabado de carcasa 3D** | `[Por definir]` | 
| **Capacidad total / usada** | `[Por completar según archivos en main/ y patch-data]` | 

## 2. Juego y compilación

| Campo | Valor | 
| ----- | ----- | 
| **Título** | Return to Castle Wolfenstein (2001) | 
| **Plataforma original** | PC (id Tech 3) | 
| **Proyecto / repositorio** | [`iortcw/iortcw`](https://github.com/iortcw/iortcw) | 
| **Versión / commit / release** | Linux `x86_64` + `patch-data-*` | 
| **Archivo de respaldo** | `rtcw-iortcw-bazzite.tar.zst` | 

## 3. Ruta de ejecución y Steam (Modo Juego)

* **Ruta de montaje en Bazzite:** `/run/media/<usuario>/CART_RTCW/`

* **Ejecutable:** `./iowolfsp.x86_64` (un jugador) / `./iowolfmp.x86_64` (multijugador)

* **Carpeta de inicio (*Start In*) en Steam:** Carpeta raíz de `iortcw` (donde está `main/`)

* **Ruta de partidas / configuración:** Directorio de usuario en Linux (`~/.wolf/` por defecto, o ruta definida con `+set fs_homepath`)

## 4. Notas de uso y observaciones

* Requiere copiar `pak0.pk3`, `sp_pak1.pk3`, `sp_pak2.pk3` y `sp_pak3.pk3` desde `Main` de la copia original hacia `main/`, además de extraer `patch-data-*`.

* Binario nativo de Linux (`x86_64`); no requiere Proton.
