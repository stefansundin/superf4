# SuperF4 1.4.1 (fork local con correcciones)

Fork local de [stefansundin/superf4](https://github.com/stefansundin/superf4) (GPL-3.0).
Mata la ventana en primer plano con `Ctrl+Alt+F4`, o entra en modo «xkill» con
`Win+F4` (también con el botón central del icono de bandeja) y haz clic en la ventana.

## Correcciones sobre v1.4

- **Doble liberación de memoria del portapapeles** al copiar mensajes/URL (`include/error.c`, `include/tray.c`).
  Ahora se usa `GlobalAlloc`/`GlobalLock` y solo se libera si `SetClipboardData` falla.
- **`FormatMessage` sin comprobar fallo** en `_Error()`: `errormsg` podía quedar sin inicializar.
  Se inicializa a `NULL`, se usa un texto de reserva y se recorta el salto de línea con comprobación de longitud.
- **Desbordamiento de pila en el parser de argumentos** (`argv[10]`): reescrito con control de límites y soporte de comillas.
- **Denylist fail-open**: si no se puede obtener el nombre del proceso, ya no se mata (fail-closed).
- **`Kill()`**: se cierran siempre el token y el privilegio `SeDebugPrivilege` en todas las rutas,
  se comprueba `LookupPrivilegeValue`, y `killing` se libera si el kill falla para poder reintentar.
- **Trabajo pesado fuera de los hooks de baja prioridad**: `Kill()` se difiere al bucle de mensajes
  mediante `SWM_KILLTARGET`, evitando exceder `LowLevelHooksTimeout` y que Windows retire el hook.
- **Modificadores izquierdos y derechos**: `AltGr+F4` y `Ctrl`/`Alt`/`Win` derechos funcionan.
- **Carrera en `UnhookMouse()`**: el handle se intercambia atómicamente y se pasa al hilo de retardo,
  que ya no puede desenganchar un hook nuevo. `WM_DESTROY` ya no lanza dos desenganches.
- **Rutas INI**: `BuildIniPath()` con `swprintf` acotado y buffer ampliado (`MAX_PATH+32`).
- **Registro**: `CheckAutostart()` comprueba `RegOpenKeyEx`/`RegQueryValueEx` y termina la cadena;
  `SetAutostart()` cierra la clave en las rutas de error.
- **Ventana**: se comprueban `RegisterClassEx`, `CreateWindowEx` y las reservas de memoria.
- **Manifiesto**: DPI awareness (`PerMonitorV2`) y GUIDs `supportedOS`; el manifiesto y la
  versión se declaran con IDs numéricos (`24` y `1`) para que Windows los cargue también
  al compilar con `llvm-windres`. Esto corrige además el modo xkill en pantallas con escalado DPI.
- **Instalador**: `CloseApp` deja de esperar indefinidamente (máximo ~5 s).
- **Versión**: 1.4.1.

## Compilación

Con mingw-w64 (GCC o llvm-mingw) y NSIS:

```bash
bash build.sh release
# genera bin/32, bin/64 y bin/SuperF4-1.4.1.exe
```

Instalación silenciosa: `bin/SuperF4-1.4.1.exe /S`

## Notas

- No publicado en GitHub; solo copia local en `C:\Proyectos\superf4`.
- El remoto `origin` se renombró a `upstream`.
