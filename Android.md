# Android — Dumbledroid

Aplicación Android que **consulta estudiantes en la API, muestra los resultados y guarda una copia temporal en el móvil**. No crea, edita ni elimina estudiantes del servidor.

## Funcionalidades

- **Búsqueda por ID** (`XX-XXX-XXX` o `XX-XXX-XXX-NN`, por ejemplo `GR-HAR-POT`).
- **Búsqueda por nombre y casa**, con un máximo de 20 resultados.
- Lista de resultados y **ficha individual** con imagen y datos (nombre, apellido, alias y casa).
- **Caché local SQLite de 24 horas**: permite repetir ciertas consultas sin conexión.
- Botón para recuperar el **último estudiante consultado**.
- **Tres idiomas**: español, euskera e inglés (`es`, `eu`, `en`).
- Variantes de diseño para **horizontal** (`layout-w400dp-land`).

## Tecnologías

| Tecnología | Uso |
|---|---|
| Kotlin | Lenguaje de la aplicación |
| Retrofit + OkHttp + Gson | Consultas HTTP y conversión de JSON |
| SQLite (`DbHelper`, `EstudianteDao`) | Caché local |
| Corrutinas | Consultas sin bloquear la interfaz |
| RecyclerView | Lista de resultados |
| Coil | Carga de imágenes en la ficha |
| ViewBinding | Acceso a las vistas del menú |
| Gradle (`build.gradle.kts`, `libs.versions.toml`) | Compilación y dependencias |

## Versión de Android Studio

Android Studio **Quali 4 | 2026.1.4** (Built on August 28, 2026), según el README del proyecto.

## Cómo empezar

1. Abre en Android Studio la carpeta **`Dumbledroid`** (no la carpeta superior `Android`).
2. Configura la clave y la URL: [Instalación y APK](Android-Instalacion-y-APK).
3. Para entender el código: [Guía del código](Android-Guia-del-codigo).

## Autenticación en una línea

```text
secrets.properties (local) → app/build.gradle.kts al compilar
→ BuildConfig.API_KEY → interceptor de OkHttp → cabecera X-API-Key
```

Cambiar la clave **requiere recompilar**. Detalles en [Seguridad y claves](Seguridad-y-claves).

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
