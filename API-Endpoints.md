# API: endpoints

Documentación interactiva siempre actualizada en `/docs` (Swagger UI), `/redoc` y `/openapi.json`. Consulta `/docs` para los campos exactos, parámetros y respuestas vigentes.

## Autenticación

Todas las rutas, salvo el estado y la documentación, exigen la cabecera:

```http
X-API-Key: <valor de API_ACCESS_KEY del .env>
```

## Rutas principales

| Método | Ruta | Función |
|---|---|---|
| `GET` | `/salud` | Estado del servicio (comprueba la API y MariaDB) |
| `GET` | `/estudiantes?name=Ana&house=Central&limit=20` | Búsqueda por nombre y casa |
| `GET` | `/estudiantes/{student_id}` | Detalle o coincidencias por ID |
| `POST` | `/matriculas` | Alta en MariaDB |
| `PUT` | `/matriculas/{student_id}` | Modificación en MariaDB |
| `DELETE` | `/matriculas/{student_id}` | Baja en MariaDB |

La API también conserva **alias en inglés** para clientes anteriores.

## Reglas importantes

- Las **escrituras** (`POST`, `PUT`, `DELETE`) solo afectan a **matrículas en MariaDB**, nunca a los registros históricos.
- La consulta por ID admite IDs base: `GET /estudiantes/CE-HAR-POT` puede devolver varias coincidencias (por ejemplo, con sufijos `-02`).
- Al crear una matrícula, el servidor genera el ID e ignora el que mande el cliente. Puede añadir un sufijo como `-02`.
- La consulta combina MariaDB con los históricos y evita duplicados.

## Ejemplo de alta

Cuerpo que envía el cliente JavaFX (`POST /matriculas`):

```json
{
  "full_name": "Harry",
  "apellido": "Potter Evans",
  "house": "Central",
  "birth_date": "2000-01-31"
}
```

Si no hay fecha de nacimiento, el campo se omite.

## Qué usa cada cliente

| Cliente | Endpoints |
|---|---|
| Android | `GET /estudiantes` (`name`, `house`, `limit=20`) y `GET /estudiantes/{student_id}` |
| JavaFX | Todos: consulta por ID y por datos, `POST`, `PUT` y `DELETE` de `/matriculas` |
| Unity | `GET /estudiantes?name=...&limit=100` |

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
