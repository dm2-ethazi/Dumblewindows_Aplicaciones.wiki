# Arquitectura

Dumblewindows sigue un esquema **cliente–servidor**: una única API concentra los datos y tres aplicaciones cliente la consultan por HTTP. Ningún cliente se conecta directamente a las bases de datos.

```mermaid
flowchart LR
    subgraph Clientes
        A[Android<br/>Dumbledroid]
        B[JavaFX<br/>DumbleFX]
        C[Unity<br/>DumbleUnity]
    end
    API[API FastAPI<br/>puerto 8000]
    subgraph Docker Compose
        M[(MariaDB<br/>matrículas)]
        H[(Derby · HSQLDB<br/>H2 · Oracle<br/>históricos)]
        S[(SQLite<br/>caché)]
    end
    A -->|GET| API
    B -->|GET · POST · PUT · DELETE| API
    C -->|GET| API
    API --> M
    API --> H
    API --> S
```

## Reparto de responsabilidades

| Pieza | Responsabilidad |
|---|---|
| **API** | Autenticar con `X-API-Key`, consultar MariaDB y los motores históricos, evitar duplicados y gestionar matrículas |
| **MariaDB** | Guarda las matrículas nuevas (casa **Central**) y es lo único que se puede crear, modificar o eliminar |
| **Derby, HSQLDB, H2 y Oracle** | Alojan los registros históricos de las cuatro casas; la API solo los lee |
| **SQLite (en la API)** | Caché temporal de resultados históricos para acelerar consultas repetidas; no es fuente de verdad |
| **Android** | Cliente de solo lectura con caché local de 24 horas |
| **JavaFX** | Cliente completo: consulta y gestiona matrículas |
| **Unity** | Cliente de solo lectura centrado en la visualización del patronus |

## Decisiones de diseño relevantes

- **Matrículas separadas de los históricos.** Las matrículas nuevas viven en MariaDB y los registros históricos no se modifican nunca.
- **Docker Compose** reúne la API y sus cinco bases de datos para que otro equipo pueda arrancarlo sin instalar Java, JDBC ni los servidores de base de datos.
- **Credenciales por instalación.** La clave y las contraseñas se generan en el equipo destino (`preparar_config.py`) en lugar de trasladarse desde otro PC.
- **Clientes sin secretos en el código.** Android la lee de `secrets.properties`, JavaFX de `config.properties` o variables de entorno y Unity del Inspector.
- **El servidor es la autoridad.** Los clientes validan para evitar peticiones inútiles, pero la validación definitiva (y la asignación de IDs) es de la API.

## Qué puede hacer cada cliente

| Operación | Android | JavaFX | Unity |
|---|:---:|:---:|:---:|
| Buscar por ID | Sí | Sí | No |
| Buscar por nombre | Sí (nombre y casa) | Sí (nombre y casa) | Sí (solo nombre) |
| Crear matrícula | No | Sí | No |
| Modificar matrícula | No | Sí | No |
| Eliminar matrícula | No | Sí | No |
| Ver el patronus animado | No | No | Sí |
| Caché local | Sí (SQLite, 24 h) | No | No |
| Idiomas | es · eu · en | es · en · eu | Interfaz en español |

## Estructura del repositorio

```text
Dumblewindows_Aplicaciones/
├── API/        Servicio FastAPI + Docker Compose + pruebas
├── Android/    Proyecto Dumbledroid (Kotlin) + imágenes de la guía
├── JavaFX/     Proyecto DumbleFX (Java 21, Maven)
├── Unity/      Proyecto DumbleUnity (Unity 6)
└── README.md   (vacío en la rama develop)
```

## Lectura completa en el README

Para una lectura más completa y específica, consulta el README del módulo que te interese:

- [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md)
- [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md)
- [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md)
- [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md)

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
