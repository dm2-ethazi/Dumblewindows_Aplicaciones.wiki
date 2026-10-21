# JavaFX: configuración

## Flujo de inicio

1. Se ejecuta `Launcher`.
2. `Initialize` prepara la configuración mediante `ConfigDialog`.
3. Si falta, se muestra el **formulario inicial** antes de abrir la ventana principal.
4. Guardar permite continuar; **cancelar o cerrar ese formulario termina la aplicación**.
5. Se carga `hello-view.fxml`, se aplican estilos e iconos y se muestra la ventana.
6. El controlador abre inicialmente la consulta por ID.

*Por qué:* evita abrir el espacio de trabajo sin los datos de conexión.

## Archivo de configuración

En desarrollo, ejecutando desde la raíz del proyecto, el código busca:

```text
<directorio-de-trabajo>/src/main/resources/Dumblewindows/javafx/dumblefx/config.properties
```

Se puede indicar otro archivo con una opción de la JVM:

```text
-Ddumblefx.config=C:\ruta\config.properties
```

`ApiConfig` contempla una configuración incluida como recurso si no se indica una ruta externa, **pero el `pom.xml` excluye los `config.properties` de los recursos empaquetados**. Para distribuir la aplicación, usa un archivo externo.

## Variables

| Variable | Función |
|---|---|
| `DUMBLEFX_API_URL` | URL base del servidor |
| `DUMBLEFX_API_KEY` | Clave enviada en la cabecera `X-API-Key` |
| `DUMBLEFX_API_URL_CONSULTA_ID` | URL opcional de consulta por ID |
| `DUMBLEFX_API_URL_CONSULTA_DATOS` | URL opcional de búsqueda |
| `DUMBLEFX_API_URL_CREAR` | URL opcional de creación |
| `DUMBLEFX_API_URL_ELIMINAR` | URL opcional de eliminación |
| `DUMBLEFX_API_URL_ACTUALIZAR` | URL opcional de actualización |

Ejemplo ilustrativo, sin credenciales reales:

```properties
DUMBLEFX_API_URL=https://api.ejemplo.invalid
DUMBLEFX_API_KEY=REEMPLAZAR_POR_TU_CLAVE

# Ejemplo: https://api.ejemplo.invalid/estudiantes/{student_id}
DUMBLEFX_API_URL_CONSULTA_ID=
# Ejemplo: https://api.ejemplo.invalid/estudiantes
DUMBLEFX_API_URL_CONSULTA_DATOS=
# Ejemplo: https://api.ejemplo.invalid/matriculas
DUMBLEFX_API_URL_CREAR=
# Ejemplo: https://api.ejemplo.invalid/matriculas/{student_id}
DUMBLEFX_API_URL_ELIMINAR=
# Ejemplo: https://api.ejemplo.invalid/matriculas/{student_id}
DUMBLEFX_API_URL_ACTUALIZAR=
```

### Reglas de prioridad

- Si una URL opcional está **vacía**, se usa la URL base más la ruta predeterminada de la operación. Si se indica, **tiene prioridad**.
- Las URLs específicas de consulta por ID, actualización y eliminación deben conservar literalmente **`{student_id}`**.
- Las **variables de entorno no vacías** del mismo nombre prevalecen sobre el archivo.
- Los cambios guardados desde **Configuración** se aplican a las siguientes peticiones **sin reiniciar**. Si editas el archivo externamente o cambias el entorno, reinicia la aplicación.

## Botón «Configuración» del menú

Situado al pie del menú lateral, abre un formulario modal para revisar la URL base, la clave (oculta) y las cinco URLs de operación sin abandonar la pantalla actual.

- **Guardar cambios** valida HTTP/HTTPS, los campos obligatorios y `{student_id}` en las URLs específicas.
- Se precargan las propiedades del archivo y se conservan otras propiedades que no salen en el formulario.
- La escritura usa un temporal y un reemplazo atómico cuando el sistema lo permite; la configuración activa solo se actualiza si el guardado termina bien. Las peticiones ya en curso no se reinician.
- **Cancelar** o cerrar el diálogo no escribe cambios (en el primer arranque, cancelar cierra la aplicación).
- `saveInitialConfiguration` protege los archivos existentes; `saveConfiguration` permite reemplazarlos y actualizar la configuración activa.

## Seguridad

El formulario oculta la clave al escribirla, pero **el archivo la guarda en texto plano**. No lo publiques, no lo incluyas en el repositorio ni muestres la clave en capturas. Una clave en un cliente de escritorio no equivale a autenticación individual por usuario. Validar una URL no comprueba que el servidor esté disponible ni que la clave sea válida.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
