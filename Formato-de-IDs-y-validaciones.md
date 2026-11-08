# Formato de IDs y validaciones

## Por que el cambio de ID's
Decidimos cambiar los id's ya que los de prueba proporcionado por el centro de Hogwarts nos parecian algo liosos a la hora de buscarlos mediante el id.
Por eso optamos por una opcions mas viable ya que sabiendo el nombre, primer apellido y la clase del alumno se puede sacar toda su informacion. 

## Formato del identificador

Los estudiantes se identifican con un ID legible compuesto por la **casa**, el **nombre** y el **primer apellido**:

```text
XX-XXX-XXX         ej.: GR-HAR-POT
XX-XXX-XXX-NN      ej.: CE-HAR-POT-02   (sufijo opcional de dos cifras)
```

- Dos letras de la casa, tres del nombre y tres del primer apellido, separadas por guiones.
- El **sufijo `-NN`** distingue homónimos: la API lo añade cuando el ID base ya existe.
- Un **ID base** (sin sufijo) puede devolver varias coincidencias; por eso los clientes muestran un selector.

Expresión regular utilizada en JavaFX:

```regex
[A-Za-z]{2}-[A-Za-z]{3}-[A-Za-z]{3}(?:-[0-9]{2})?
```

## Casa Central

Las matrículas nuevas se crean siempre en la casa **Central** y su ID de vista previa empieza por `CE-`. Ejemplo: Harry Potter Evans → `CE-HAR-POT`. La vista previa **no reserva** el ID: la API devuelve el definitivo.

## Validaciones por cliente

| Aspecto | API | Android | JavaFX | Unity |
|---|---|---|---|---|
| ID | Acepta IDs base con variantes | Mayúsculas, `XX-XXX-XXX` o con `-NN` | Regex anterior; máx. 13 caracteres al escribir | No busca por ID |
| Nombre | Valida nombres, apellidos, fechas y casa | Caracteres válidos; al menos nombre o casa | Letras Unicode, acentos y espacios; máx. 200 | Letras, espacios y apóstrofos; todo en mayúsculas |
| Resultados máx. | `limit` | `limit=20` | 1 a 100 | `limit=100` |
| Fecha de nacimiento | Se valida | — | Opcional; no posterior a hoy | — |

> Validar el formato **no demuestra** que el estudiante exista. Las validaciones de los clientes evitan peticiones inútiles pero no sustituyen a la del servidor.

## Lectura completa en el README

Para una lectura más completa y específica, consulta el README del módulo que te interese:

- [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md)
- [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md)
- [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md)
- [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md)

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
