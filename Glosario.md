# Glosario

| Término | Significado |
|---|---|
| **API** | Servicio remoto al que los clientes piden datos por HTTP |
| **API Key / `X-API-Key`** | Clave secreta enviada en una cabecera HTTP para autenticar las peticiones |
| **Bearer** | Forma alternativa de autenticar: `Authorization: Bearer <clave>` |
| **Matrícula** | Registro de estudiante nuevo guardado en MariaDB; es lo único que se puede crear, modificar o eliminar |
| **Histórico** | Registro de las cuatro casas en Derby, HSQLDB, H2 y Oracle; solo lectura |
| **Casa Central** | Casa en la que se crean las matrículas nuevas (prefijo `CE-`) |
| **ID base / sufijo** | `XX-XXX-XXX` es el ID base; `-NN` distingue homónimos |
| **Patronus** | Animal asociado a un estudiante; Unity lo muestra animado |
| **Non-corporeal** | Patronus sin forma corpórea; tiene su propio sprite |
| **Caché / TTL** | Copia temporal de datos y tiempo durante el que se considera vigente (24 h en Android) |
| **Docker Compose** | Herramienta que arranca la API y sus cinco bases de datos juntas |
| **Volumen (Docker)** | Almacén persistente de datos; sobrevive a reinicios y a `down` |
| **Swagger / `/docs`** | Documentación interactiva de la API |
| **Retrofit / OkHttp** | Bibliotecas de Android para describir y enviar peticiones HTTP |
| **BuildConfig** | Clase generada al compilar que contiene valores como la API key |
| **FXML** | Lenguaje XML para describir pantallas de JavaFX |
| **Fatjar** | Un único `.jar` con la aplicación y todas sus dependencias |
| **Inspector / Hierarchy** | Paneles de Unity para editar propiedades y ver los objetos de la escena |
| **Prefab** | Objeto de Unity reutilizable |
| **Spritesheet** | Imagen con varios fotogramas en tira; cada patronus usa 8 de 120 × 120 px |
| **Corrutina** | Tarea que espera sin bloquear la interfaz (Kotlin y Unity) |
| **URP 2D** | Universal Render Pipeline para 2D en Unity |

## Lectura completa en el README

Para una lectura más completa y específica, consulta el README del módulo que te interese:

- [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md)
- [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md)
- [README de Android](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Android/README.md)
- [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md)

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
