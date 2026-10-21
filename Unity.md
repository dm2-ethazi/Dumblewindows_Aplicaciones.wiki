# Unity — DumbleUnity

Aplicación para **Windows** y **Android** hecha en **Unity** que permite buscar a un estudiante de Hogwarts por su **nombre** y ver su **patronus animado en pixel art**. Los datos vienen de la API de Dumblewindows; esta aplicación es la interfaz visual.

## Qué hace

1. Muestra un menú con un **vídeo animado del castillo** de fondo.
2. El usuario escribe el **nombre** de un estudiante.
3. La aplicación consulta la API y enseña una **lista** con todos los que coinciden.
4. Al elegir uno, se abre una ventana con su **patronus animado** y el nombre del animal.
5. Si algo falla (nombre no válido, sin conexión, estudiante sin patronus…), aparece un **aviso** explicando el problema.

## Requisitos

| Elemento | Versión / detalle |
|---|---|
| Unity | **6000.3.24f1** (Unity 6) |
| Render pipeline | Universal Render Pipeline (URP) 2D |
| Texto | TextMeshPro (incluido en `com.unity.ugui`) |
| Entrada | Input System (nuevo sistema de entrada) |
| Módulos de Unity Hub | **Windows Build Support** y/o **Android Build Support** (con *OpenJDK* y *Android SDK & NDK Tools*) |
| API | API de Dumblewindows: local para Windows en el mismo equipo, o remota para Android |

## Puesta en marcha rápida

1. Abre la carpeta `DumbleUnity` con **Unity Hub** usando la versión indicada.
2. Abre la escena `Assets/Scenes/menu.unity`.
3. En **Hierarchy** selecciona **ControladorConsultaAlumno**.
4. En el **Inspector**, componente **Consulta Alumno (Script)**, rellena la URL y la clave (ver [Configuración y compilación](Unity-Configuracion-y-compilacion)).
5. Pulsa **Play**.

## Estructura del proyecto

```text
Assets/
├── Prefabs/UI/                 BotonMenu · BotonSalir · PopupAlumno ·
│                               PopupAviso · PopupSeleccionAlumno
├── Resources/PatronusPixelSprites/   Una tira de animación por patronus
├── Scenes/menu.unity           Única escena de la aplicación
├── Scripts/                    Código C#
├── Settings/                   Configuración de URP y del Input System (no tocar)
├── Sprites/boton_salir.png
├── TextMesh Pro/               Fuentes, shaders y recursos
└── Videos/castillo_animado.mp4 Vídeo de fondo del menú
```

> **¿Por qué solo los patronus están en `Resources`?** `Resources.Load` solo carga por nombre lo que está en una carpeta `Resources`. Los sprites se eligen según lo que devuelve la API, así que deben estar ahí. Todo lo de `Resources` se incluye siempre en la build, por eso no conviene poner nada más.

## La escena

La escena `menu` tiene un único `Canvas`:

```text
Canvas
├── VideoFondo_Imagen       Vídeo del castillo a pantalla completa
├── Panel                   Menú: título, escudo, lema, campo de nombre y botón Buscar
├── BotonSalir              Botón X abajo a la derecha
├── EtiquetaDerechos        "© Dumblewindows" abajo a la izquierda
│   └── RecuadroDerechos    Recuadro de derechos (desactivado hasta pasar el ratón)
├── PopupAlumno             Ventana del patronus animado
├── PopupAviso              Ventana de avisos y errores
└── PopupSeleccionAlumno    Lista de estudiantes encontrados

ControladorConsultaAlumno   Objeto con el script principal (ConsultaAlumno)
EventSystem                 Necesario para clics y teclado
Main Camera / Global Light 2D
```

Las tres ventanas emergentes están **desactivadas** en la escena y asignadas en el inspector de `ControladorConsultaAlumno`. Al abrirse oscurecen y bloquean el `Panel`.

## Flujo de una búsqueda

```text
Usuario escribe "HARRY"
        │
        ▼
ConsultaAlumno.AlPulsarBuscar()
   ├─ ¿Nombre vacío o no válido?         → PopupAviso
   ├─ ¿URL o cabecera mal configuradas?   → PopupAviso
        │
        ▼
GET <urlBase>?name=HARRY&limit=100        (corrutina, no congela la app)
        │
        ▼
ConsultaAlumno.GestionarRespuesta()
   ├─ Error HTTP (404, 401, sin conexión…) → PopupAviso
        │
        ▼
RespuestaAlumnosJson.Leer()               JSON → lista de estudiantes
        │
        ▼
PopupSeleccionAlumno                      El usuario elige un estudiante
        │
        ▼
ConsultaAlumno.MostrarAlumno()
   ├─ ¿Sin patronus o "Non-corporeal"?   → PopupAviso (o sprite no corpóreo)
        │
        ▼
PopupAlumno + PatronusSpriteAnimation     Patronus animado en bucle
```

## Más información

- [Configuración y compilación](Unity-Configuracion-y-compilacion) (URL, clave, Windows, Android)
- [Scripts y patronus](Unity-Scripts-y-patronus) (código, animaciones, errores, cómo ampliar)

**Autor:** Ivan Salazar · © 2026 Dumblewindows.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de Unity](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/Unity/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
