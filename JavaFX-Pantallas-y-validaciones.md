# JavaFX: pantallas y validaciones

## Ventana principal y navegación

`hello-view.fxml` contiene la estructura general. El menú lateral cambia la vista central sin crear una ventana distinta por operación. `MainController` activa la pseudoclase `selected`, y el CSS mantiene un tono más claro en el botón de la sección abierta aunque el foco pase a un campo.

## Consulta por ID

Se introduce un identificador válido y se pide la información a la API. Con una coincidencia se muestran los datos; con varias, aparece un diálogo para elegir (cancelar no carga ninguno). *Por qué:* un ID base puede tener varias coincidencias y no debe darse por buena la primera.

## Consulta por datos

Busca por nombre y casa (ambos opcionales) con un máximo de **1 a 100** resultados. La tabla muestra ID, nombre, apellidos, casa y nacimiento. Los filtros se envían al servidor; no se descarga todo para filtrar en local.

## Crear estudiante o matrícula

Se rellenan nombre y apellidos por separado y, opcionalmente, la fecha de nacimiento. La casa permanece como **Central** y el ID se calcula como **vista previa**; ID y casa están bloqueados en este formulario.

```text
Casa: Central
Nombre: Harry
Apellidos: Potter Evans
ID previsto: CE-HAR-POT
```

La vista previa usa abreviaturas de casa, nombre y primer apellido, en mayúsculas y sin tildes. **No reserva el identificador**: la API devuelve el ID definitivo y puede añadir un sufijo como `-02`. El cliente no impone el ID de la vista previa. Tras crear correctamente, limpia los datos personales y muestra el ID devuelto.

## Actualizar estudiante

1. Introduce un ID y carga sus datos.
2. Si hay varias coincidencias, selecciona una.
3. Edita nombre, **apellidos** o nacimiento (la casa permanece **Central**, deshabilitada).
4. Guarda los cambios.

Se conserva el ID completo elegido y es obligatorio cargar la matrícula antes de actualizar. Si cambias el campo a otro ID, hay que cargarlo antes de guardar. La solicitud envía los datos completos de la matrícula; si la respuesta trae un nuevo ID, la interfaz lo conserva.

## Eliminar estudiante

Primero se consulta el ID; con varias coincidencias aparece el selector. El ID que se elimina debe coincidir con el cargado y después se pide **confirmación final**. Cancelar la selección o la confirmación no elimina nada.

## Validaciones

### IDs

```text
CE-HAR-POT
CE-HAR-POT-02
```

```regex
[A-Za-z]{2}-[A-Za-z]{3}-[A-Za-z]{3}(?:-[0-9]{2})?
```

Dos controles complementarios:

- **Al escribir o pegar:** letras ASCII, cifras y guiones, hasta 13 caracteres, para poder construir el ID progresivamente.
- **Antes de operar:** se exige el formato completo; un ID incompleto no se envía.

### Nombres y apellidos

Admiten letras Unicode, marcas de acentuación y espacios, con un máximo de **200 caracteres por campo**. Son obligatorios en alta y actualización. No admiten números, apóstrofos, guiones ni otros símbolos (el filtro también se aplica al pegar). En la búsqueda por nombre pueden dejarse vacíos.

### Otros campos

- **Casa:** hasta 80 caracteres al guardar; en el alta se mantiene `Central`.
- **Nacimiento:** opcional, con calendario; no puede ser posterior al día actual.
- **Límite de resultados:** entero de 1 a 100.

Estas validaciones evitan peticiones innecesarias pero no sustituyen a las del servidor. Si otro sistema devolviera un ID con otro formato, habría que adaptar la regla de la interfaz.

## Comunicación con la API

| Operación | Método | Ruta predeterminada |
|---|---|---|
| Consulta por ID | `GET` | `/estudiantes/{student_id}` |
| Búsqueda por datos | `GET` | `/estudiantes` |
| Creación | `POST` | `/matriculas` |
| Actualización | `PUT` | `/matriculas/{student_id}` |
| Eliminación | `DELETE` | `/matriculas/{student_id}` |

`ApiClient` usa `HttpClient` y Jackson, añade `Accept: application/json`, `X-API-Key` y, con cuerpo, el tipo de contenido JSON. Codifica identificadores y filtros. Las búsquedas envían `name`, `house` y `limit`; la consulta por ID acepta un objeto o una lista; la búsqueda por datos espera una lista.

- Las llamadas de red van en `Task` con un hilo de trabajo: mientras una operación está en marcha, el panel se deshabilita y se muestra el estado de conexión.
- **Tiempo de conexión: 8 s. Tiempo máximo de petición: 20 s.**
- Ante un error HTTP se muestra el código y el detalle del servidor; si el mensaje contiene la clave, se oculta.

## Idiomas, tooltips y ayuda

El selector cambia entre **español, inglés y euskera** sin reiniciar (`messages_es/en/eu.properties`). Hay un círculo **`?`** que explica la sección abierta, un círculo **`©`** con los créditos, y ayudas en los botones. Los tooltips envuelven el texto y aparecen tras unos 200 ms.

## Diseño visual

`estilos/app.css` centraliza la apariencia. El fondo es `imagenes/hogwarts-background.jpg` (centrado, sin repetición, `cover`). Menú oscuro y formularios claros semitransparentes mantienen el contraste. Los tamaños de letra usan `em`. La ventana empieza en **1100 × 700**, que también es el mínimo.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
