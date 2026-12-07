# Guia de Instalacion - Evolution X 17 (Android 17) - Motorola Edge 30 Pro (hiphi)

- **Dispositivo:** Motorola Edge 30 Pro / Edge+ 2022 (`hiphi`)
- **Estado:** Variante `user` | SELinux `Enforcing` | Firmada (`release-keys`)
- **Requisitos:** Bootloader desbloqueado, firmware Stock Android 13/14 y Platform-Tools.

## Archivos necesarios
1. `vbmeta.img`
2. `vbmeta_system.img`
3. `boot.img`
4. `dtbo.img`
5. `vendor_boot.img`
6. `recovery.img`
7. `super_empty.img`
8. `EvolutionX-17-hiphi-SIGNED.zip`

## Instalacion limpia (desde Stock u otra ROM)
> Borra todos los datos internos. Hace respaldo antes de continuar.

1. Inicia en **Bootloader** (`adb reboot bootloader` o **Vol Abajo + Power**).
2. Flashea las particiones base:
   ```bash
   fastboot flash vbmeta vbmeta.img
   fastboot flash vbmeta_system vbmeta_system.img
   fastboot flash boot boot.img
   fastboot flash dtbo dtbo.img
   fastboot flash vendor_boot vendor_boot.img
   fastboot flash recovery recovery.img
   fastboot wipe-super super_empty.img
   ```
3. **Reinicio forzado:** tras `wipe-super`, el bootloader se congela. Mantene **Vol Abajo + Power** ~10s hasta volver a **Bootloader**, elegi **Recovery Mode** con volumen y confirma con **Power**.
4. En Recovery: **Factory reset -> Format data/factory reset**, luego **Apply update -> Apply from ADB** y ejecuta:
   ```bash
   adb sideload EvolutionX-17-hiphi-SIGNED.zip
   ```
5. Al terminar (`Total xfer: 1.00x`), elegi **No** si pide instalar otro paquete y luego **Reboot system now**.

## Actualizacion (Dirty Flash sobre Evolution X 17 release-keys)
1. Inicia en **Recovery Mode** (`adb reboot recovery`) -> **Apply update -> Apply from ADB**.
2. Ejecuta `adb sideload EvolutionX-17-hiphi-SIGNED.zip` y luego **Reboot system now**.
