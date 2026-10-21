# Dumblewindows — Aplicaciones para Hogwarts

**Dumblewindows** es un conjunto de aplicaciones para consultar y gestionar estudiantes de Hogwarts. Todas se apoyan en una misma **API** y ofrecen tres clientes distintos: una app de **Android**, una aplicación de escritorio en **JavaFX** y una aplicación en **Unity** (Windows y Android) que muestra el *patronus* de cada estudiante.

> Esta wiki se ha generado a partir de los README de las carpetas `API`, `Android`, `JavaFX` y `Unity` (rama `develop`). Ante cualquier duda, el README de cada carpeta es la fuente original.

## Los cuatro componentes

| Componente | Qué es | Tecnología | Qué permite hacer |
|---|---|---|---|
| [API](API) | Servicio HTTP con las bases de datos | FastAPI, Docker Compose, MariaDB, Derby, HSQLDB, H2, Oracle, SQLite | Consultar estudiantes históricos y crear, modificar y eliminar matrículas |
| [Android (Dumbledroid)](Android) | App móvil nativa | Kotlin, Retrofit/OkHttp, SQLite | Buscar por ID o por nombre y casa, con caché local de 24 h |
| [JavaFX (DumbleFX)](JavaFX) | App de escritorio | Java 21, JavaFX 21, Jackson, Maven | Consultar, crear, actualizar y eliminar matrículas, en español, inglés y euskera |
| [Unity (DumbleUnity)](Unity) | App visual para Windows y Android | Unity 6, URP 2D, C# | Buscar por nombre y ver el patronus animado en pixel art |

## Por dónde empezar

1. Lee la [visión general de la arquitectura](Arquitectura) para entender cómo encaja todo.
2. Sigue el [inicio rápido](Inicio-rapido): primero se levanta la API y después se configura el cliente que quieras usar.
3. Entra en la página del componente que te interese.

## Índice de la wiki

**General**
- [Arquitectura](Arquitectura)
- [Inicio rápido](Inicio-rapido)
- [Formato de IDs y validaciones](Formato-de-IDs-y-validaciones)
- [Seguridad y claves](Seguridad-y-claves)
- [Solución de problemas](Solucion-de-problemas)
- [Glosario](Glosario)
- [Flujo de trabajo del repositorio](Flujo-de-trabajo-del-repositorio)

**API**
- [Resumen de la API](API) · [Instalación y mantenimiento](API-Instalacion-y-mantenimiento) · [Endpoints](API-Endpoints) · [Pruebas](API-Pruebas)

**Android**
- [Resumen](Android) · [Instalación y APK](Android-Instalacion-y-APK) · [Guía del código](Android-Guia-del-codigo)

**JavaFX**
- [Resumen](JavaFX) · [Configuración](JavaFX-Configuracion) · [Pantallas y validaciones](JavaFX-Pantallas-y-validaciones) · [Compilación y ejecución](JavaFX-Compilacion-y-ejecucion)

**Unity**
- [Resumen](Unity) · [Configuración y compilación](Unity-Configuracion-y-compilacion) · [Scripts y patronus](Unity-Scripts-y-patronus)

## Autoría y derechos

- La aplicación Unity indica como autor a **Ivan Salazar** y © 2026 Dumblewindows.
- El historial de Git recoge aportaciones de `alain8123`, `Kenneth`/`kenalvsm` e `ivansalcole`.
- El repositorio no incluye un archivo de licencia.

## Lectura completa en el README

Para una lectura más completa y específica, consulta el README del módulo que te interese:

- [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md)
- [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md)
- [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md)
- [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md)

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
