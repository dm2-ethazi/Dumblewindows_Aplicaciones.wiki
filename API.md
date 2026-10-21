# API de estudiantes

Servicio HTTP desarrollado con **FastAPI** para consultar estudiantes históricos y gestionar matrículas nuevas. Se ejecuta con **Docker Compose** e incluye la API, MariaDB para las matrículas y cuatro motores históricos.

## Qué hace

| Motor | Papel |
|---|---|
| **MariaDB** | Guarda las matrículas y los datos de prueba de `data/Central.csv`. Permite crearlas, modificarlas y eliminarlas |
| **Derby, HSQLDB, H2 y Oracle** | Alojan los registros históricos de las cuatro casas. La API los consulta, sin operaciones de escritura |
| **SQLite** | Conserva temporalmente resultados históricos para acelerar consultas repetidas. No sustituye a las bases de datos |

La consulta de estudiantes **combina MariaDB con los datos históricos y evita duplicados**. Las búsquedas por identificador admiten IDs base con variantes. Los CSV inicializan las tablas históricas vacías y las matrículas de Central en MariaDB.

## Cómo funciona

- FastAPI expone las rutas y la documentación interactiva.
- Todas las consultas y operaciones de matrícula (salvo el estado y la documentación) requieren la cabecera **`X-API-Key`**. La clave se configura por instalación.
- `/salud` comprueba la API y MariaDB. `/docs` ofrece Swagger UI; también están disponibles `/redoc` y `/openapi.json`.
- Las conexiones a las bases de datos son internas a la red de Docker. SQLite se guarda en un volumen persistente.

### Primer arranque y carga de datos

- Se crean las tablas y se cargan los CSV en los motores históricos **si están vacíos**.
- `data/Central.csv` se carga en la tabla `enrollments` de MariaDB **solo si esa tabla está vacía**. Si ya tiene alguna matrícula, no se importa nada: no se sobrescriben ni se mezclan datos.
- La carga conserva los IDs del CSV, valida nombres, apellidos, fechas y casa Central, y se confirma en **una sola transacción**: si hay un error, se revierte entera.
- Reiniciar con la tabla no vacía no duplica ni restaura filas eliminadas. Si se vacía por completo, el siguiente arranque la vuelve a cargar.
- Los volúmenes de Docker conservan los datos entre reinicios.

## Por qué está organizado así

- Separar matrículas de históricos evita modificar las fuentes históricas.
- La caché SQLite reduce consultas repetidas sin convertirse en la fuente de verdad.
- Docker Compose permite iniciar el conjunto en otro equipo sin instalar Java, JDBC ni los cinco servidores de bases de datos.
- Las credenciales se generan en el equipo destino, no se trasladan desde el PC original.

## Contenido de la carpeta `API`

| Elemento | Descripción |
|---|---|
| `app/main.py` | Aplicación, endpoints, autenticación, consultas y caché |
| `compose.yaml` | API y servicios de base de datos aislados en Docker |
| `Dockerfile`, `db-image/` | Imágenes de la API y de los motores JDBC |
| `init/mariadb.sql` | Esquema inicial para matrículas nuevas |
| `data/*.csv` | Datos de inicialización para los históricos y para MariaDB (`Central.csv`) |
| `requirements.txt` | Dependencias Python |
| `.env.example`, `preparar_config.py` | Configuración inicial sin secretos reales |
| `test/` | Pruebas automatizadas (`test_api.py`) |

El paquete **no incluye** contraseñas del servidor original, bases de datos en ejecución, cachés, entornos virtuales ni respaldos de matrículas. Los CSV pueden contener datos personales o de prueba: distribuye la carpeta solo con autorización para compartirlos.

## Siguientes pasos

- [Instalación y mantenimiento](API-Instalacion-y-mantenimiento)
- [Endpoints](API-Endpoints)
- [Pruebas](API-Pruebas)

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
