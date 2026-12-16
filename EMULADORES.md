# Emuladores / Emulators

Extrae la distribución portátil de Windows de cada emulador que vayas a usar en la ruta indicada, junto a sus DLL y carpetas auxiliares. Las rutas son relativas a `Super Mega Retro Estudio.exe`.

Extract the Windows portable distribution for each emulator you plan to use to the listed path, keeping its DLLs and support folders alongside it. Paths are relative to `Super Mega Retro Estudio.exe`.

| Emulador / Emulator | Ejecutable / Executable |
| --- | --- |
| ares | `emuladores/ares/ares.exe` |
| Azahar | `emuladores/azahar/azahar.exe` |
| BigPEmu | `emuladores/bigpemu/BigPEmu.exe` |
| Cemu | `emuladores/cemu/Cemu.exe` |
| Dolphin | `emuladores/dolphin/Dolphin.exe` |
| DuckStation | `emuladores/duckstation/duckstation-qt-x64-ReleaseLTCG.exe` |
| Eden | `emuladores/eden/eden.exe` |
| Flycast | `emuladores/flycast/flycast.exe` |
| Kega Fusion | `emuladores/kega/Fusion.exe` |
| MAME | `emuladores/mame/mame.exe` |
| melonDS | `emuladores/melonds/melonDS.exe` |
| Model 2 Emulator | `emuladores/model2/EMULATOR.EXE` y / and `emulator_multicpu.exe` |
| PCSX2 | `emuladores/pcsx2/pcsx2-qt.exe` |
| PPSSPP | `emuladores/ppsspp/PPSSPPWindows64.exe` |
| RetroArch | `emuladores/retroarch/retroarch.exe` |
| RPCS3 | `emuladores/rpcs3/rpcs3.exe` |
| Supermodel | `emuladores/supermodel/supermodel.exe` |
| Vita3K | `emuladores/vita3k/Vita3K.exe` |
| xemu | `emuladores/xemu/xemu.exe` |
| Xenia Canary | `emuladores/xenia/xenia_canary.exe` |

RetroArch busca los núcleos `*_libretro.dll` en `emuladores/retroarch/cores/`. Instala desde RetroArch los núcleos de tu sistema. El archivo `codigo/Estudio/Catalogo.cs` del ZIP contiene la configuración de los núcleos.

RetroArch expects its `*_libretro.dll` cores in `emuladores/retroarch/cores/`. Use RetroArch to install the cores for your system. See `codigo/Estudio/Catalogo.cs` in the ZIP for the core configuration.

La pestaña **BIOS** permite comprobar e importar los archivos de tu sistema. Los manuales originales describen la instalación local del autor, que incluía emuladores y firmware. En el paquete de GitHub se preparan por separado.

Use the **BIOS** tab to check and import the files for your system. The original manuals describe the author's local installation, which included emulators and firmware. Set them up separately for the GitHub package.

El ZIP incluye 7-Zip y sus avisos de licencia en `herramientas/7z`. / The ZIP includes 7-Zip and its license notices in `herramientas/7z`. [Descargas y código fuente de 7-Zip / 7-Zip downloads and source](https://www.7-zip.org/download.html)
