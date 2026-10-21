# Solución de problemas

## API

| Problema | Qué revisar |
|---|---|
| `python` no existe | Usa `py preparar_config.py` o `py -3 -m venv .venv` |
| El primer arranque tarda mucho | Es normal: descarga imágenes, inicia cinco motores y carga los CSV |
| Oracle no arranca | El paquete está orientado a x86-64; Oracle puede requerir una plataforma compatible |
| `/salud` no responde | `docker compose -p api ps` y `docker compose -p api logs --tail=100 api` |
| Las matrículas no se importan de `Central.csv` | Solo se importan si la tabla `enrollments` está **vacía** |
| Se han borrado datos | `down -v` elimina volúmenes y caché de forma permanente |
| 401 en Swagger | Pulsa **Authorize** e introduce `API_ACCESS_KEY` del `.env` |

## Android

| Problema | Qué revisar |
|---|---|
| Error de `BuildConfig` | No es un fallo: pulsa **play** o lanza una tarea Gradle (p. ej. `testDebugUnitTest`) tras la sincronización |
| La autenticación falla | `secrets.properties` existe y contiene `API_KEY`; recompila tras cambiarla |
| No conecta en el móvil | `localhost` es el propio móvil: usa la dirección real del servidor en `Constantes.kt` |
| Sin resultados sin red | La caché solo guarda lo ya consultado y caduca a las 24 h |
| El botón «último» no recupera nada | El registro ha caducado; abrir una ficha no renueva su `timestamp` |
| La app falla al abrir una pantalla | `findViewById` buscando un ID que no existe en el layout visible |

## JavaFX

| Problema | Qué revisar |
|---|---|
| Reaparece el formulario inicial | Directorio de trabajo, ubicación del archivo y opción `-Ddumblefx.config` |
| No se guarda la configuración | Permisos de escritura y ruta de destino |
| No conecta con la API | URL, red, disponibilidad del servidor y clave |
| Falla una URL específica por ID | Debe conservar literalmente `{student_id}` |
| Se rechaza un ID | Estructura 2-3-3 letras con sufijo opcional de dos cifras |
| No deja actualizar o borrar | Hay que cargar y seleccionar el mismo ID del campo |
| Hay varias coincidencias | Elige el registro concreto en el diálogo |
| Falla un FXML | Ruta, controlador, `fx:id` e importaciones como `Tooltip` |
| Falta una traducción | La misma clave debe estar en los tres archivos de idioma |
| No aparece el fondo | Ruta e inclusión de la imagen como recurso |
| «Faltan componentes de JavaFX» | Usa el fatjar completo y arranca `Launcher` como `Main-Class` |
| No funciona en un servidor Linux | JavaFX necesita entorno gráfico (X11 o Wayland) |

## Unity

| Problema | Qué revisar |
|---|---|
| *Falta la dirección de la API en el inspector* | Rellena **Url Base** en `ControladorConsultaAlumno` y guarda la escena (Ctrl + S) |
| *Configuración incorrecta* | URL vacía o mal escrita |
| *Error de conexión* | Servidor caído, sin red o más de 10 s sin respuesta |
| Android no conecta | No uses `127.0.0.1`; compila con la URL remota |
| El `.exe` no arranca | Hay que repartir la carpeta entera, no solo el `.exe` |
| Los valores se pierden al cerrar Unity | No se guardó la escena |
| El patronus sale vacío | Falta el PNG; la consola de Unity indica el nombre del archivo |
| Los cambios de URL/clave no se notan | Esos valores quedan dentro de la build: recompila |

## Lectura completa en el README

Para una lectura más completa y específica, consulta el README del módulo que te interese:

- [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md)
- [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md)
- [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md)
- [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md)

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
