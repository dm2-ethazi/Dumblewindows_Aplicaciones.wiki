# Flujo de trabajo del repositorio

> Esta página describe lo **observable en el historial de Git**; los README no incluyen una guía de contribución formal.

## Ramas

| Rama | Contenido |
|---|---|
| `main` | Estructura inicial (README vacíos) |
| `develop` | Rama de integración: reúne el trabajo de todos los componentes |
| `Api` | Desarrollo de la API |
| `android` | Desarrollo de la app Android |
| `javaFX` | Desarrollo de la app JavaFX |
| `unity` | Desarrollo de la app Unity |

El trabajo de cada componente se integra en `develop` mediante *pull requests* (por ejemplo, #3 `javaFX`, #4 `Api`, #5 `unity`, #6 `android`).

## Convención de commits

Los mensajes siguen mayoritariamente el patrón `Tipo: descripción`:

| Prefijo | Uso |
|---|---|
| `Feat` | Nueva funcionalidad (p. ej., botón de modificación de variables) |
| `Fix` / `hotfix` | Corrección de errores |
| `Docs` / `docs` | Documentación y README |

## Archivos que nunca deben subirse

- `.env` (API), `secrets.properties` (Android), `config.properties` con claves (JavaFX).
- `.venv` (entorno de pruebas de la API) y carpetas `Builds` de Unity (ya en `.gitignore`).
- Bases de datos en ejecución, cachés y respaldos de matrículas.

## Estructura

Consulta [Arquitectura](Arquitectura) para la estructura de carpetas y [Seguridad y claves](Seguridad-y-claves) para el manejo de secretos.
