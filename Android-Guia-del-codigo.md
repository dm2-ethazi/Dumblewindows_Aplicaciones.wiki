# Android: guía del código

Explica el código existente de Dumbledroid para poder orientarse sin perderse.

## Por dónde empezar

1. Abre la carpeta `Dumbledroid` en Android Studio.
2. Abre `app/src/main/java/com/dm2/dumbledroid/MainActivity.kt`: coordina la app.
3. Sigue las llamadas a `Utiles/EstudianteRepository.kt`, `Api/ApiService.kt` y `Dao/EstudianteDao.kt`.
4. Mira los XML de `app/src/main/res/layout` junto a las funciones que los cargan.

Los comentarios `/** ... */` son KDoc (documentación Kotlin); los `//` explican pasos concretos; en XML los comentarios son `<!-- ... -->`.

## Vocabulario mínimo

| Concepto | Significado en esta aplicación |
|---|---|
| Activity | Ventana que controla la interfaz; aquí solo hay `MainActivity` |
| Layout XML | Descripción de vistas, tamaños, posiciones y botones |
| ID de vista | Nombre de un control (como `et_estudiante`); **no** es el ID de un alumno |
| Binding | Clase generada para acceder a las vistas sin buscar cada ID |
| Retrofit / OkHttp | Retrofit describe las consultas; OkHttp las envía |
| Repositorio | Decide si devolver datos locales o consultar la API |
| DAO | Concentra las lecturas y escrituras de la base local |
| Caché / TTL | Copia temporal de datos / tiempo durante el que se considera vigente |
| Corrutina | Trabajo que puede suspenderse mientras espera |
| RecyclerView | Lista que reutiliza las vistas de las filas al desplazarse |

## Mapa de archivos

Rutas Kotlin desde `app/src/main/java/com/dm2/dumbledroid/`:

| Archivo | Responsabilidad |
|---|---|
| `MainActivity.kt` | Menú, validación de formularios, navegación, resultados, idioma y estado |
| `Constantes.kt` | Dirección del servidor y rutas; no guarda la clave |
| `Modelos/Estudiante.kt` | Propiedades del alumno que vienen del JSON |
| `Api/ApiService.kt` | Consultas GET y parámetros esperados por el servidor |
| `Utiles/EstudianteRepository.kt` | Estrategia de caché, consulta remota y normalización del JSON |
| `Dao/EstudianteDao.kt` | Guardar, recuperar y limpiar estudiantes locales |
| `Db/DbHelper.kt` | Crear la tabla SQLite y gestionar su versión |
| `Adapters/EstudianteListAdapter.kt` | Convertir cada alumno en una fila y avisar de los clics |
| `Utiles/ErrorUtils.kt` | Convertir excepciones en mensajes traducibles |
| `DialogFragment/MiDialogoFragment.kt` | Ventana de ayuda reutilizable |

Otros archivos importantes: `AndroidManifest.xml` (permiso de Internet, tema y Activity de inicio), `app/build.gradle.kts` (compilación, bibliotecas, Binding y API key), `gradle/libs.versions.toml` (versiones) y `app/src/test` / `app/src/androidTest` (pruebas existentes).

## Pantallas y layouts

Todos en `app/src/main/res/`:

| Layout | Uso | Función que lo abre |
|---|---|---|
| `layout/activity_main.xml` | Menú e idioma | `onCreate` / `mostrar_menu` |
| `layout/buscar_id.xml` | Introducir ID en `et_estudiante` | `mostrar_busqueda_id` |
| `layout/buscar_datos.xml` | `et_Nombre` y `et_Casa` | `mostrar_busqueda_datos` |
| `layout/alumno.xml` | Lista de resultados (`recycler_resultados`) | `mostrarListaAlumnos` |
| `layout/fila_alumno.xml` | Una fila: nombre, apellido, alias, casa | `onCreateViewHolder` |
| `layout/mostrar_alumno.xml` | Ficha individual con imagen y datos | `mostrarDetalleAlumno` |

**Importante:** `alumno.xml` es la lista, `mostrar_alumno.xml` el detalle y `fila_alumno.xml` un elemento de la lista; no son intercambiables.

- La app cambia de pantalla con `setContentView`; no abre otra Activity por formulario.
- `binding` pertenece solo a `activity_main.xml`; las demás pantallas usan `findViewById`. Buscar un ID que no existe en la pantalla visible puede fallar.
- `android:onClick="buscar_estudiante_id"` conecta un botón XML con la función homónima de `MainActivity`.
- `layout-w400dp-land` contiene alternativas de menú y detalle para horizontal. Al cambiar IDs o campos, revisa también esas variantes.

## Recorrido de una búsqueda por ID

```text
Menú → mostrar_busqueda_id → buscar_id.xml
     → escribir en et_estudiante → pulsar bt_Buscar
     → buscar_estudiante_id → validar → getEstudiantesPorId
     → EstudianteRepository.getEstudiantesPorId
        → EstudianteDao.buscarPorIdBase → SQLite
        → si no hay coincidencias vigentes: ApiService_id.getEstudianteRaw
           → normalizar JSON → guardarTodos en SQLite
     → cero resultados: aviso
     → un resultado: mostrarDetalleAlumno → mostrar_alumno.xml
     → varios: mostrarListaAlumnos → alumno.xml → fila_alumno.xml
               → pulsar fila → mostrarDetalleAlumno
```

1. Se eliminan espacios exteriores y el ID se convierte a mayúsculas.
2. Se acepta `XX-XXX-XXX` o `XX-XXX-XXX-NN`. Validar el formato no demuestra que el alumno exista.
3. `idBase` quita un sufijo de dos cifras para buscar variantes locales; la llamada remota conserva el ID completo.
4. La consulta se lanza con `lifecycleScope.launch(Dispatchers.IO)` para no bloquear la interfaz; `withContext(Dispatchers.Main)` vuelve al hilo de las vistas.
5. El servicio por ID devuelve `JsonElement`: el repositorio admite un objeto o un array y lo transforma en `List<Estudiante>`.
6. Los errores pasan por `ErrorUtils` y se muestran en un Toast.

> `ApiService_id.getEstudiantesPorId` es una declaración heredada **no usada** por este recorrido: tiene el marcador `{student_id}` sin su `@Path`. No la copies como ejemplo sin revisarla.

## Búsqueda por nombre y casa

`buscar_estudiante_datos` lee `et_Nombre` y `et_Casa`, valida caracteres y exige al menos un campo.

- En caché, el texto coincide parcialmente con **nombre o apellido**, no con alias.
- En caché, la casa debe coincidir completa, sin distinguir mayúsculas.
- Sin coincidencias locales, Retrofit envía `name`, `house` y `limit=20` a `/estudiantes`.
- Las reglas del servidor dependen de la API; no se deben deducir del filtro local.

## Caché y «último consultado»

Base de datos `dumbledroid_cache.db`, tabla `estudiantes`:

| Columna | Contenido |
|---|---|
| `id` | Clave primaria; identifica al alumno |
| `json` | Objeto `Estudiante` completo convertido a texto con Gson |
| `timestamp` | Momento de guardado (ms), para comprobar las 24 horas |

- Guardar el mismo ID reemplaza sus datos y actualiza el `timestamp`.
- Las lecturas no devuelven registros de **24 horas o más**; al iniciar se eliminan los más antiguos.
- Estrategia **caché primero**: si hay coincidencias locales vigentes, se devuelven sin consultar Internet. La caché puede ser parcial y no garantiza todos los resultados del servidor.
- El **último detalle abierto** se guarda aparte, en SharedPreferences (`dumbledroid_prefs`, clave `ultimo_consultado_id`). Abrir una ficha **no renueva** su `timestamp`: si el registro caduca, el botón deja de poder recuperarlo.
- `obtenerUltimo()` (último guardado por `timestamp`) no es lo mismo que `obtenerUltimoConsultado()` (el que usa el menú).

## Cómo se dibujan los datos

`EstudianteListAdapter` recibe la lista con `submitList`. Su ViewHolder (`VH`) conserva referencias a los cuatro `TextView` de una fila (`n`, `ap`, `al`, `c`: nombre, apellido, alias y casa). El comparador `D` usa el ID para identificar al alumno y la igualdad de la data class para detectar cambios. El callback de clic se define en `MainActivity`: el adaptador avisa pero no decide la navegación. La ficha carga imágenes con Coil y usa `R.mipmap.ejemplo` mientras espera o si falla.

## Estado, idioma y mensajes

- `onSaveInstanceState` guarda pantalla, resultados y textos en un Bundle; `restaurarEstado` los recupera tras recrear la ventana (no reanuda la petición HTTP).
- El selector de idioma usa el orden `es`, `eu`, `en`, igual que `values/idiomas.xml`. Cambiar el idioma puede recrear la Activity.
- Los textos están en `values/strings.xml`, `values-eu` y `values-en`. Los mensajes escritos directamente en Kotlin (como el prefijo «Último:») no se traducen automáticamente.
- `ErrorUtils` convierte fallos de red, HTTP y JSON en textos de recursos; no reintenta. HTTP 401/403 usa un aviso genérico.

## Dónde cambiar algo

| Quiero cambiar… | Debo revisar… |
|---|---|
| El diseño de una fila | `fila_alumno.xml` y los IDs del ViewHolder |
| Los campos de la ficha | `mostrar_alumno.xml`, su variante horizontal y `mostrarDetalleAlumno` |
| Un dato nuevo de la API | Modelo `Estudiante`, respuesta real de la API y presentación |
| Reglas de búsqueda | Validación en `MainActivity`, filtros del DAO y contrato de `ApiService` |
| Dirección del servidor | `Constantes.kt` y `setupRetrofit` |
| Duración de la caché | `TTL_MS` en `EstudianteDao` |
| Estructura de SQLite | `DbHelper` y el DAO (la migración actual borra la caché) |
| Texto o traducción | Claves en las tres carpetas de strings |

No edites archivos de `build/`, Binding ni BuildConfig (se regeneran). No cambies IDs XML sin actualizar Kotlin y las variantes de layout. No guardes claves reales en comentarios ni ejemplos.

## Comprobaciones prácticas

1. Abre la búsqueda por ID e intenta un campo vacío y un formato incorrecto.
2. Consulta un ID válido conocido, con acceso al servidor y una clave configurada.
3. Busca por nombre/casa y abre una fila si hay varios resultados.
4. Vuelve al menú y prueba el botón del último detalle abierto.
5. Gira la pantalla y cambia de idioma; revisa la restauración y las variantes horizontales.
6. Tras una consulta válida, repítela sin red mientras la caché siga vigente.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
