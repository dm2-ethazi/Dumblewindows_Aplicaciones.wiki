# Android: instalación y generación de APK

Abre la carpeta **`Dumbledroid`** en Android Studio (versión indicada en [Android](Android)).

## Agregar la API_KEY

En la raíz del proyecto Android copia `secrets.properties.example` y renómbralo a `secrets.properties`.

![Archivos secrets.properties.example y secrets.properties](img/secrets.png)

Sustituye el valor de `API_KEY` por el tuyo. Debería quedar algo como:

```properties
API_KEY=adh86jdn876dvfvn
```

> `secrets.properties` no debe subirse al repositorio. Si falta la propiedad, Gradle genera una cadena vacía y la autenticación falla.

## Cambiar los enlaces

Los cambios se hacen en `Dumbledroid\app\src\main\java\com\dm2\dumbledroid\Constantes.kt`:

| Constante | Qué poner | Ejemplo |
|---|---|---|
| `Base_URL` | URL base; si necesita puerto, incluirlo | `localhost:8000` |
| `PATH_DATOS` | Extensión para consultar por datos | `/estudiantes` |
| `PATH_ID` | Extensión para consultar por ID | `/estudiantes/{student_id}` |

> En un móvil, `localhost` / `127.0.0.1` es el propio dispositivo. Usa la dirección real del equipo donde corre la API.

## Arreglar el error de BuildConfig

No es un fallo como tal: Android Studio no genera la clase `BuildConfig` hasta que se le obliga. Espera a que termine la sincronización y haz **una** de estas dos cosas:

| Run | Gradle |
|---|---|
| Pulsa el botón **play** para que cree la clase y ejecute la aplicación a continuación. | Pulsa el icono del **elefante** en la barra lateral derecha y selecciona una de las opciones marcadas (por ejemplo, `testDebugUnitTest`). |
| ![Botón de ejecución](img/play.png) | ![testDebugUnitTest en Gradle](img/testDebug.png) |

## Generación de APKs

### APK de debug

1. Pulsa las rayas junto al nombre del proyecto.
2. En **Build** elige **Generate App Bundles or APKs** y después **Generate APKs**.
3. Aparecerá una ventana a la derecha indicando que la APK está creada; pulsa **locate** (azul) para abrir la carpeta con la APK lista para instalar.

### APK release sin firmar

1. En el panel izquierdo pulsa el icono de **Build Variants**:

   ![Icono de Build Variants](img/buildvariants.png)

2. En el desplegable `debug (default)` selecciona `release` (si no se despliega con un clic, haz doble clic).
3. Repite los pasos de la APK de debug (**Build → Generate App Bundles or APKs → Generate APKs**) y pulsa **locate**.

### APK firmada (debug o release)

1. **Build → Generate Signed App Bundles or APKs**, elige **APK**.
2. Introduce los parámetros de tu **Key** (almacén de claves; **no es la misma que la `API_KEY`**). Si no tienes, crea una.
3. Elige `debug` o `release` y pulsa **Create**.
4. Pulsa **locate** para encontrar la APK.

## Comprobaciones tras instalar

Con Android Studio: sincroniza el proyecto y compila con **Build → Make Project**. Para una revisión manual, consulta la sección de comprobaciones de la [Guía del código](Android-Guia-del-codigo).

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
