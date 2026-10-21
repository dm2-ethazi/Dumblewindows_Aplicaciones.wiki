# Unity: configuración y compilación

## Conectar con la API

La aplicación no trae datos propios: todo lo consulta a la **API de Dumblewindows**. Los valores de **Url Base** y **Api Key** salen de esa API.

### Url Base

| Dónde se usa DumbleUnity | Url Base |
|---|---|
| **Windows / editor de Unity** en el **mismo equipo** que la API | `http://127.0.0.1:8000/estudiantes` |
| **Android** | La **URL remota** de la API terminada en `/estudiantes` (p. ej. `https://<servidor>/estudiantes`) |

- **API en local:** arráncala desde la carpeta `API` del repositorio; debe escuchar en el **puerto 8000**. `127.0.0.1` significa «este mismo equipo».
- **Android:** en un móvil `127.0.0.1` sería el propio móvil, así que **solo funciona con la URL remota**. Compílala siempre con esa URL.

### Api Key

La clave está en el archivo **`.env`** de la carpeta `API`. Copia su valor y pégalo en **Api Key**. El `.env` contiene la clave real: **no debe subirse al repositorio ni compartirse.**

### Dónde se introducen

La URL y la clave **no se escriben en el código**: se rellenan en el **Inspector**.

1. Abre la escena `Assets/Scenes/menu.unity` (doble clic en **Project**).
2. En **Hierarchy**, haz clic en **`ControladorConsultaAlumno`**.
3. En el **Inspector**, componente **Consulta Alumno (Script)**:
   - Apartado **API** → **Url Base**.
   - Apartado **Autenticación** → **Api Key**.
4. Guarda la escena con **Ctrl + S**; si no, los valores se pierden al cerrar Unity.

| Campo | Qué poner |
|---|---|
| **Url Base** | Ver tabla anterior |
| **Api Key** | La clave del `.env` de la carpeta `API` |
| **Nombre Cabecera** | Cabecera donde va la clave. Por defecto `X-API-Key` (lo indica Swagger en **Authorize**) |
| **Usar Bearer** | Actívalo solo si la API pide `Authorization: Bearer <clave>` |

Al pasar el ratón por cada campo, Unity muestra un *Tooltip* explicativo.

> **¿Por qué no están en el código?** Para que cada persona configure su propio servidor sin tocar el código y para no subir la dirección ni la clave al repositorio. Si la URL está vacía, la app avisa con *«Falta la dirección de la API en el inspector»*.

## Compilar

Las compilaciones se hacen desde **File → Build Profiles**. En **Scene List** debe estar marcada la escena `Scenes/menu`, la única de la aplicación.

> Antes de compilar, rellena **Url Base** y **Api Key** con los valores de la plataforma (API local para Windows en el mismo equipo, URL remota para Android). **Esos valores se quedan dentro de la aplicación compilada:** si cambian, hay que volver a compilar.

### Windows

1. En **Build Profiles**, elige **Windows** y pulsa **Switch Platform** si no es la activa.
2. En **Player Settings** revisa:
   - **Company Name** (`Dumblewindows`) y **Product Name** (`DumbleUnity`): el `.exe` se llama como el producto.
   - **Resolution and Presentation → Fullscreen Mode**: pensada para 1920 × 1080 a pantalla completa.
3. Pulsa **Build** y elige una carpeta vacía, por ejemplo `Builds/Windows` (`Builds` está en `.gitignore`).
4. Se genera `DumbleUnity.exe` junto con `DumbleUnity_Data`, `UnityPlayer.dll` y otros archivos. **Hay que repartir la carpeta entera:** el `.exe` solo no funciona.

### Android

1. En **Unity Hub → Installs → (versión) → Add modules**, instala **Android Build Support** con *OpenJDK* y *Android SDK & NDK Tools*.
2. En **Build Profiles**, elige **Android** y **Switch Platform** (la primera vez tarda por la reimportación).
3. Ya está configurado:
   - **Package Name:** `com.dumblewindows.dumbleunity`.
   - **Orientación:** horizontal (**Landscape Left**).
   - **IL2CPP** y **ARM64**, con Android 7.1 (API 25) como mínimo.
4. Pon en **Url Base** la **URL remota** de la API.
5. **Build** genera un `.apk`; con el móvil por USB y la **depuración USB** activada, **Build And Run** lo instala y abre.

> Para pruebas basta la firma de depuración por defecto. Para publicar hay que crear un *keystore* propio en **Player Settings → Publishing Settings** y guardarlo bien: sin él no se pueden publicar actualizaciones.

**Diferencias en Android**

- No hay ratón: el recuadro de derechos se ve **mientras se mantiene el dedo** sobre la etiqueta, y el efecto del botón de salir solo se nota al pulsarlo.
- El botón de salir cierra la aplicación igual que en Windows.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
