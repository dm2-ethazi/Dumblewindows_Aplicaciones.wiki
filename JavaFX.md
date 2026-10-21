# JavaFX — DumbleFX

Aplicación de escritorio desarrollada con **JavaFX** para consultar estudiantes y gestionar matrículas mediante la API de Dumblewindows. Su interfaz está ambientada en un castillo mágico inspirado en Hogwarts y funciona en **español, inglés y euskera**.

Es un **cliente**: envía peticiones a la API y presenta sus respuestas. **No se conecta directamente a MariaDB.** Las escrituras son siempre sobre matrículas, no sobre estudiantes históricos (esa restricción también debe aplicarla el servidor).

## Funcionalidades

| Sección | Qué permite hacer |
|---|---|
| Consulta por ID | Localizar un estudiante por su identificador y elegir una coincidencia si hay varias |
| Consulta por datos | Buscar por nombre y casa con un máximo de resultados (1–100) |
| Crear estudiante | Registrar una matrícula con nombre, apellidos, casa (Central) y fecha opcional |
| Actualizar estudiante | Cargar una matrícula y guardar cambios |
| Eliminar estudiante | Consultar una matrícula y eliminarla tras confirmación |

## Tecnologías

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 21 | Lenguaje principal y cliente HTTP del JDK |
| JavaFX | 21.0.6 | Ventanas, controles, formularios, tablas y diálogos |
| FXML | — | Separa la estructura visual de la lógica |
| CSS de JavaFX | — | Colores, fuentes, fondos y estados visuales |
| Jackson Databind | 2.17.2 | JSON ⇄ modelos Java |
| Maven y wrapper | — | Dependencias, compilación y ejecución |
| ResourceBundle | JDK | Textos por idioma |

Versiones declaradas en el `pom.xml` revisado.

## Estructura del proyecto

```text
JavaFX/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/main/
    ├── java/Dumblewindows/javafx/dumblefx/
    │   ├── Launcher.java
    │   ├── Initialize.java
    │   ├── ConfigDialog.java
    │   ├── API/            ApiConfig.java · ApiClient.java
    │   ├── controllers/    MainController.java · StudentController.java
    │   ├── assets/         InputValidation.java · StudentIdPreview.java
    │   ├── Modelos/        Alumno.java · Matricula.java
    │   └── I18n/I18n.java
    └── resources/Dumblewindows/javafx/dumblefx/
        ├── config.properties
        ├── estilos/app.css
        ├── i18n/           messages_es · messages_en · messages_eu (.properties)
        ├── icono/ · imagenes/
        └── ventanas/       hello-view · consulta-id · consulta-datos ·
                            crear-estudiante · actualizar-estudiante ·
                            eliminar-estudiante (.fxml)
```

### Responsabilidad de las clases

| Clase | Responsabilidad |
|---|---|
| `Launcher` | Punto de entrada configurado para ejecutar la aplicación |
| `Initialize` | Prepara la configuración, carga la vista principal, aplica traducciones, estilos e iconos y muestra la ventana |
| `ConfigDialog` | Pide los datos iniciales y permite editarlos desde el botón **Configuración** |
| `ApiConfig` | Localiza y carga propiedades, consulta variables de entorno y resuelve las URLs |
| `ApiClient` | Construye peticiones HTTP, envía la clave y procesa respuestas y errores |
| `MainController` | Cambia la sección visible, su título, la ayuda y el botón activo del menú |
| `StudentController` | Valida formularios, coordina las operaciones y muestra resultados |
| `Alumno` / `Matricula` | Modelos de consulta y de creación/actualización |
| `InputValidation` | Reglas reutilizables de nombres e identificadores |
| `StudentIdPreview` | Calcula la vista previa del ID durante el alta |
| `I18n` | Obtiene traducciones y vincula textos al idioma seleccionado |

Los FXML definen controles y distribución; los controladores responden a las acciones; los modelos representan los datos; la capa API realiza la comunicación externa.

## Siguientes pasos

- [Configuración](JavaFX-Configuracion) (URL, clave, `config.properties`)
- [Pantallas y validaciones](JavaFX-Pantallas-y-validaciones)
- [Compilación y ejecución](JavaFX-Compilacion-y-ejecucion) (Maven, fatjar, instalar Java)

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
