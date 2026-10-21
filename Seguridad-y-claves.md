# Seguridad y claves

## Cómo se autentica todo

La API exige la cabecera **`X-API-Key`** en todas las consultas y operaciones de matrícula (excepto `/salud` y la documentación). El valor es `API_ACCESS_KEY` del archivo `.env` de la carpeta `API`, generado en cada instalación con `preparar_config.py`.

## Dónde guarda la clave cada pieza

| Pieza | Dónde | Notas |
|---|---|---|
| **API** | `.env` | No compartir ni subir. Se genera en el equipo destino |
| **Android** | `secrets.properties` (propiedad `API_KEY`) | Pasa a `BuildConfig.API_KEY` al compilar; cambiarla exige recompilar. Existe `secrets.properties.example` como plantilla |
| **JavaFX** | `config.properties` o `DUMBLEFX_API_KEY` | Se guarda en **texto plano**; el formulario solo la oculta al escribirla |
| **Unity** | Inspector de `ControladorConsultaAlumno` | Queda **dentro de la aplicación compilada** |

## Buenas prácticas

- **No subas al repositorio** `.env`, `secrets.properties` ni `config.properties` con claves reales.
- No pegues la clave en capturas, comentarios, scripts compartidos ni historiales de terminal de uso común.
- Usa claves distintas por instalación; no traslades credenciales del PC original.
- Si una clave se expone, genérala de nuevo y recompila los clientes que la llevan incrustada (Android y Unity).
- La API publica el puerto en `0.0.0.0`: es accesible desde cualquier equipo de la red. Limita su exposición según tu entorno.
- Una clave en un cliente de escritorio o móvil **no equivale a autenticación individual por usuario**: cualquiera con acceso a la aplicación podría extraerla.

## Datos personales

Los CSV de `API/data` pueden contener datos personales o de prueba. Distribuye la carpeta solo con autorización para compartirlos.

## Errores relacionados

| Síntoma | Causa probable |
|---|---|
| Unity: *Acceso denegado* (HTTP 401/403) | Clave incorrecta o cabecera mal configurada |
| Android: aviso genérico por 401/403 | Falta `API_KEY` o no coincide; con propiedad ausente Gradle genera una cadena vacía |
| JavaFX: error HTTP con código y detalle | URL, red o clave; si el mensaje contiene la clave, se oculta |

## Lectura completa en el README

Para una lectura más completa y específica, consulta el README del módulo que te interese:

- [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md)
- [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md)
- [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md)
- [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md)

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
