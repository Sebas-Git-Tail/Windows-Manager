# Windows-Manager

La versión para Windows del panel de la familia: descargas de videos y música (yt-dlp, directo o con el servidor de
la casa), descargas en masa, respaldos por rsync/SSH al servidor (con versiones anteriores y restaurar) y programas
con winget. C++ / Qt 6 Widgets en `gui/`: una `Pagina*.cpp/.ui` por sección, y la lógica aparte en `Logica*.cpp` y
`Winget.cpp`.

## Compilar y probar
En Linux se compila solo la lógica y sus pruebas (igual que el CI):
```bash
cmake -S gui -B build-pruebas -G Ninja -DWM_PRUEBAS=ON && cmake --build build-pruebas
QT_QPA_PLATFORM=offscreen ctest --test-dir build-pruebas --output-on-failure
```
La app completa se compila en la VM de Windows con
`Compilar-en-Windows.bat QT MINGW CMAKE NINJA SALIDA ISCC`. El `.bat` tiene que quedar con fin de línea **CRLF**. Antes
hay que armar `herramientas/` con `Preparar-herramientas.sh`, que baja yt-dlp, ffmpeg, QuickJS, rsync y ssh y
verifica su SHA-256 (`armar-msys.py` saca los de MSYS2). En la VM, sacar una captura antes de cada clic.

## Reglas
- Lo que se pueda probar sin Windows va en la lógica (`Logica*.cpp`, `Winget.cpp`) con su prueba en `tests/`. Las
  pruebas no tocan la red ni el servidor.
- Las descargas nunca pisan lo que ya está: un nombre repetido pasa a «nombre (2)».
- Todo programa nuevo en `herramientas/` se baja de su fuente oficial con el SHA-256 verificado.
- `askpass` se compila estático, porque lo usa ssh para pedir la contraseña.
- `comun/` (comun-qt) viene por `git subtree`: **no se edita acá**. Se cambia en `../comun-qt` y se trae con `git subtree pull`.
- Los `.ui` son de Qt Designer: se editan respetando su XML. Si renombrás un widget, cambialo también en el `.cpp`.
- La versión es `project(WindowsManager VERSION x.y.z)` en `gui/CMakeLists.txt`.

## Versiones y publicación
- `NOVEDADES.md`: una sección por versión, escrita para la familia y sin jerga. Lo técnico va con `[Sebastián]`,
  que solo aparece en sus equipos.
- Commits en español, con la versión adelante cuando corresponde (`1.7.0: …`).
- No pasa por `publicar.sh`: se compila en la VM y se publica a mano desde el servidor, y solo con el OK de
  Sebastián. Desde la PC: commit y `git push` a `origin` (el servidor). Nunca push a GitHub desde acá.
