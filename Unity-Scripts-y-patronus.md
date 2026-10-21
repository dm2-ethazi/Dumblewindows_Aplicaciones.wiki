# Unity: scripts, patronus y ampliación

Todos los scripts están en `Assets/Scripts`. Cada uno tiene documentación XML (`///`) que aparece como ayuda en Visual Studio o Rider.

## Scripts

### `ConsultaAlumno.cs` — controlador principal

Coordina toda la búsqueda: lee y valida el nombre, llama a la API, interpreta la respuesta y abre la ventana correspondiente.

- **Validación mientras se escribe:** solo deja letras (de cualquier idioma), espacios y apóstrofos, y pasa todo a mayúsculas. `onValidateInput` filtra cada tecla y `onValueChanged` limpia el texto completo (cubre el **pegado** con Ctrl+V).
- **Validación final** con expresión regular: admite `MARÍA JOSÉ` u `O'BRIEN`; rechaza números, símbolos, espacios dobles o apóstrofos sueltos.
- **Petición HTTP** con `UnityWebRequest` en una **corrutina** (no congela la interfaz). Tiempo límite: **10 segundos**.
- **Autenticación** opcional por cabecera (`X-API-Key` u otra) o `Authorization: Bearer`.
- **Anti doble clic:** mientras `consultando = true`, el botón Buscar no hace nada.

Campos extra del inspector (todos con *Tooltip*): **Animaciones personalizadas** (patronus → prefab), **Valores sin patronus** (por defecto `Non-corporeal`) y **Mostrar Logs** (código HTTP de cada respuesta en la consola).

### `RespuestaAlumnosJson.cs` — lector del JSON

Convierte el JSON de la API en una lista de `RespuestaApi` (nombre, apellido y patronus). `JsonUtility` **no sabe leer una lista suelta**, así que la envuelve en un objeto (`{"alumnos": [...]}`) antes de leerla. También acepta un único estudiante (`{...}`). Sin estudiantes válidos lanza una excepción que se convierte en el aviso *«Respuesta incorrecta»*.

### `PopupBase.cs` — base de las ventanas

Todas las ventanas se colocan **por encima de todo**, **bloquean y oscurecen** el menú y aparecen/desaparecen con un **fundido y un pequeño zoom de 0,15 s** (con `unscaledDeltaTime`, así funcionan aunque el juego esté en pausa). Así cada ventana solo programa lo suyo.

### `PopupAviso.cs`

Muestra un título y un mensaje; se usa para todos los errores y avisos.

### `PopupSeleccionAlumno.cs`

Crea un botón por estudiante a partir de una plantilla, en una lista con scroll.

- No hace peticiones: solo muestra la lista y **avisa a `ConsultaAlumno`** del elegido.
- La búsqueda ya incluye el patronus: **no hay segunda petición**.
- Se muestra **aunque haya un solo resultado**, para que el usuario confirme que es quien buscaba.
- La ventana se cierra *antes* de avisar de la elección, para no desbloquear el menú mientras ya se abre la del patronus.

### `PopupAlumno.cs`

Muestra la animación del patronus sobre fondo oscuro con el nombre del animal. Usa el prefab propio configurado en *Animaciones personalizadas* o, si no hay, `PatronusSpriteAnimation` con el spritesheet correspondiente (y crea el objeto por código si no existe).

### `PatronusSpriteAnimation.cs` — reproductor de spritesheets

Carga la tira de un patronus, la divide en **8 fotogramas** y los reproduce en bucle a **10 fps**.

- **Normaliza el nombre** de la API: minúsculas, sin tildes y con `_` en lugar de espacios o guiones. `"Polar Bear"` → `polar_bear` → `polar_bear_pixel_8f.png`.
- Reconoce varias formas de «no corpóreo» (`Non-corporeal`, `No corpóreo`…) y usa el sprite `non_corporeal`.
- Libera los sprites al cambiar de patronus.

*Por qué spritesheets y no Animator:* añadir un patronus es dejar un PNG con el nombre correcto, sin crear animaciones ni tocar código.

### `VideoFondo.cs`

Reproduce en bucle `castillo_animado.mp4` a pantalla completa: el `VideoPlayer` pinta en una `RenderTexture` del tamaño real del vídeo y un `RawImage` la muestra. Funciona en el editor sin pulsar Play (`[ExecuteAlways]`), sin sonido.

### `BotonSalir.cs`

Cierra la aplicación. Al pasar el ratón, el botón crece un 12 % y se inclina un poco. En el editor, `Application.Quit()` no hace nada, así que detiene el modo Play.

### `EtiquetaDerechos.cs`

Al pasar el ratón sobre *«© Dumblewindows»* activa el recuadro de derechos y lo desactiva al salir. El recuadro es un objeto normal de la escena: texto, colores y tamaño se editan en el inspector.

## Animaciones de los patronus

| Propiedad | Valor |
|---|---|
| Carpeta | `Assets/Resources/PatronusPixelSprites/` |
| Nombre de archivo | `<nombre_normalizado>_pixel_8f.png` |
| Tamaño | 960 × 120 px: **8 fotogramas** de 120 × 120 en tira horizontal |
| Estilo | Pixel art azul «fantasmal», contorno oscuro y brillo exterior |
| Importación | Filtro **Point** y sin compresión |

**Patronus incluidos:** `boar` · `cat` · `crocodile` · `deer` · `doe` · `dog` · `fox` · `goat` · `hare` · `hedgehog` · `horse` · `jack_russell_terrier` · `lioness` · `magpie` · `mink` · `non_corporeal` · `otter` · `owl` · `persian_cat` · `phoenix` · `polar_bear` · `raven_or_crow` · `rhinoceros` · `stag` · `swan` · `unicorn` · `weasel` · `wolf`

Todos los sprites están centrados en su fotograma. Si la API devuelve un patronus sin sprite, la ventana se abre con el recuadro vacío y la consola de Unity indica qué archivo falta.

## Mensajes de error

| Situación | Aviso |
|---|---|
| Campo vacío | *Nombre vacío* |
| Números o símbolos en el nombre | *Nombre no válido* |
| URL vacía o mal escrita en el inspector | *Configuración incorrecta* |
| HTTP 404 o lista vacía | *Alumno no encontrado* |
| HTTP 400 / 422 | *Nombre no válido* (la API rechazó la búsqueda) |
| HTTP 401 / 403 | *Acceso denegado* (clave incorrecta) |
| Sin conexión, servidor caído o más de 10 s sin respuesta | *Error de conexión* |
| JSON ilegible | *Respuesta incorrecta* |
| Estudiante sin patronus | *Sin patronus* |

## Cómo ampliar la aplicación

### Añadir un patronus nuevo

1. Crea una tira PNG de 960 × 120 con 8 fotogramas de 120 × 120.
2. Nómbrala con el nombre normalizado: para `"Jack Russell terrier"`, `jack_russell_terrier_pixel_8f.png`.
3. Déjala en `Assets/Resources/PatronusPixelSprites/`.
4. En el inspector de la imagen pon **Filter Mode = Point** y **Compression = None**.

No hace falta tocar código.

### Usar una animación propia para un patronus

1. Crea un prefab de UI (por ejemplo, un `Image` con un `Animator`).
2. En **ControladorConsultaAlumno → Animaciones personalizadas**, añade una entrada con el texto del patronus tal como lo devuelve la API (p. ej. `Stag`) y el prefab.

### Cambiar el texto de derechos de autor

Edita `TextoDerechos` (dentro de `EtiquetaDerechos → RecuadroDerechos`). Si no cabe, ajusta el tamaño de `RecuadroDerechos`.

## Decisiones de diseño

| Decisión | Motivo |
|---|---|
| Búsqueda por nombre en lugar de ID | El usuario conoce el nombre, no el ID |
| Mostrar siempre la lista | El usuario confirma a quién busca |
| Sin segunda petición al elegir | La búsqueda ya incluye el patronus |
| URL y clave en el inspector | Configurables sin tocar código y fuera del repositorio |
| Validación al escribir y al pulsar Buscar | Mensajes claros y menos peticiones inútiles |
| Corrutinas | La interfaz no se congela |
| Clase base para las ventanas | Comportamiento común sin repetir código |
| Spritesheets cargados por nombre | Añadir un patronus es añadir un PNG |
| Tiempo real (`unscaledDeltaTime`) | Funcionan aunque el juego esté en pausa |

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
