# Windows-Manager

**The Windows version of my family's control panel: video and music downloads with yt-dlp, bulk downloads, rsync backups to a home server with restore, and program installs through winget. C++ / Qt 6, with an Inno Setup installer.**

[English](#english) · [Español](#español)

## English

Sister app of [Arch-Linux-Manager](https://github.com/Sebas-Git-Tail/Arch-Linux-Manager) for the PCs that still run Windows.

### Features
- **Videos and music** with yt-dlp: format (MKV/MP4/WebM), quality, audio and subtitle tracks, cookies from Firefox/LibreWolf or a `cookies.txt`. Optionally the home server downloads and the PC fetches the files.
- **Bulk downloads**: paste a list of links and get them all. Existing files are never overwritten (`name (2)`).
- **Backups** to the home server with rsync over SSH: previous versions kept for 30 days, restore everything, a folder or a single file, never deleting anything on the PC, plus user-defined exclusions.
- **Programs**: search, install and update Windows programs with winget, with clear messages for winget's error codes.
- Self-update, release notes, crash reports without personal data, light and dark themes, remembers the window.

### Tech
| Part | Stack |
|---|---|
| App | C++17, Qt 6 Widgets, pages in Qt Designer; logic (`Logica*.cpp`, `Winget.cpp`) kept separate from the UI |
| Bundled tools | yt-dlp, ffmpeg, QuickJS, rsync and ssh, downloaded from their official sources with SHA-256 checks (`Preparar-herramientas.sh`) |
| Shared code | [comun-qt](https://github.com/Sebas-Git-Tail/comun-qt) via `git subtree` |
| Tests | QtTest suites for backups, winget and downloads that run on Linux, without network |
| Build / CI | MinGW + Ninja in a Windows VM (`Compilar-en-Windows.bat`), installer with Inno Setup; GitHub Actions runs the tests and packages the app with windeployqt |

### Install
Download `Windows-Manager-*-instalador.exe` from [Releases](../../releases/latest) and run it.

### Run the tests on Linux
```bash
cmake -S gui -B build-pruebas -G Ninja -DWM_PRUEBAS=ON && cmake --build build-pruebas
QT_QPA_PLATFORM=offscreen ctest --test-dir build-pruebas --output-on-failure
```

### License
[GPL-3.0](LICENSE). You can use, study, change and share it; if you distribute a modified version, its source must be available under the same license. [Monocypher](comun/terceros/monocypher/LICENCE.md) keeps its own license (BSD-2-Clause or CC0).

---

## Español

**La versión para Windows del panel de la familia: descargas de videos y música con yt-dlp, descargas en masa, respaldos con rsync a un servidor de la casa (con restaurar) e instalación de programas con winget. C++ / Qt 6, con instalador de Inno Setup.**

La hermana de [Arch-Linux-Manager](https://github.com/Sebas-Git-Tail/Arch-Linux-Manager) para las PC que siguen con Windows.

### Qué hace
- **Videos y música** con yt-dlp: formato (MKV/MP4/WebM), calidad, pistas de audio y subtítulos, cookies de Firefox/LibreWolf o de un `cookies.txt`. También puede bajar el servidor de la casa y la PC trae los archivos.
- **Descargas en masa**: pegás una lista de enlaces y baja todos. Nunca pisa lo que ya está (`nombre (2)`).
- **Respaldos** al servidor con rsync por SSH: guarda 30 días las versiones anteriores, restaura todo, una carpeta o un archivo sin borrar nada de la PC, y deja excluir carpetas propias.
- **Programas**: buscar, instalar y actualizar programas de Windows con winget, con mensajes claros para sus códigos de error.
- Se actualiza sola, muestra novedades, manda informes de fallas sin datos personales, modo claro y oscuro, recuerda la ventana.

### Tecnología
| Parte | Con qué |
|---|---|
| App | C++17, Qt 6 Widgets, páginas en Qt Designer; la lógica (`Logica*.cpp`, `Winget.cpp`) separada de la interfaz |
| Programas incluidos | yt-dlp, ffmpeg, QuickJS, rsync y ssh, bajados de su fuente oficial con SHA-256 verificado (`Preparar-herramientas.sh`) |
| Código compartido | [comun-qt](https://github.com/Sebas-Git-Tail/comun-qt) por `git subtree` |
| Pruebas | Suites de QtTest de respaldo, winget y descargas que corren en Linux, sin red |
| Compilación / CI | MinGW + Ninja en una VM de Windows (`Compilar-en-Windows.bat`), instalador con Inno Setup; GitHub Actions corre las pruebas y arma la app con windeployqt |

### Instalar
Bajá `Windows-Manager-*-instalador.exe` de [Releases](../../releases/latest) y ejecutalo.

### Correr las pruebas en Linux
```bash
cmake -S gui -B build-pruebas -G Ninja -DWM_PRUEBAS=ON && cmake --build build-pruebas
QT_QPA_PLATFORM=offscreen ctest --test-dir build-pruebas --output-on-failure
```

### Licencia
[GPL-3.0](LICENSE). Se puede usar, estudiar, cambiar y compartir; quien distribuya una versión modificada tiene que dar también su código, con la misma licencia. [Monocypher](comun/terceros/monocypher/LICENCE.md) conserva la suya (BSD-2-Clause o CC0).
