# Inicio rápido

El orden recomendado es **primero la API, después el cliente**. Todos los clientes necesitan la dirección de la API y su clave.

## 1. Levantar la API

Requisitos: Docker Desktop con contenedores Linux, Python 3 y conexión a Internet. Más detalle en [API: instalación y mantenimiento](API-Instalacion-y-mantenimiento).

```powershell
cd API
python preparar_config.py              # genera .env con tus credenciales
docker compose -p api config -q        # valida la configuración
docker compose -p api up -d --build    # primer arranque: puede tardar varios minutos
docker compose -p api ps
```

Comprueba que responde y abre la documentación interactiva:

```powershell
Invoke-RestMethod http://<ip-del-equipo>:8000/salud
Start-Process http://<ip-del-equipo>:8000/docs
```

## 2. Obtener la clave

La clave está en el valor `API_ACCESS_KEY` del archivo `.env` de la carpeta `API`. Es secreta: no la compartas ni la subas al repositorio (ver [Seguridad y claves](Seguridad-y-claves)).

## 3. Configurar el cliente

| Cliente | Dónde se configura la URL y la clave | Guía |
|---|---|---|
| Android | `secrets.properties` (clave) y `Constantes.kt` (URL) | [Instalación y APK](Android-Instalacion-y-APK) |
| JavaFX | Formulario inicial o `config.properties` / variables `DUMBLEFX_*` | [Configuración](JavaFX-Configuracion) |
| Unity | Inspector de `ControladorConsultaAlumno` | [Configuración y compilación](Unity-Configuracion-y-compilacion) |

## 4. Elegir bien la URL

| Situación | URL base |
|---|---|
| Cliente de escritorio en el **mismo equipo** que la API | `http://127.0.0.1:8000` |
| Cliente en **otro equipo** de la red | `http://<ip-del-equipo-de-la-API>:8000` |
| **Android** (móvil) | La URL remota de la API; `127.0.0.1` sería el propio móvil |

> Unity y Android usan la ruta `/estudiantes` completa (por ejemplo `http://127.0.0.1:8000/estudiantes` en Unity). JavaFX pide la URL base y le añade las rutas de cada operación.

## 5. Probar

- Busca un estudiante por nombre (por ejemplo, `Harry`).
- Si aparece "Acceso denegado" o un error 401/403, la clave no coincide con la del `.env`.
- Si hay errores de conexión, consulta [Solución de problemas](Solucion-de-problemas).

## Lectura completa en el README

Para una lectura más completa y específica, consulta el README del módulo que te interese:

- [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md)
- [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md)
- [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md)
- [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md)

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
