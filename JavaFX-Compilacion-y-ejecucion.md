# JavaFX: compilación y ejecución

## Requisitos

- **JDK 21** configurado para el proyecto.
- Acceso al servidor de la API y una clave válida.
- Conexión para descargar dependencias si aún no están disponibles.

## Desde IntelliJ IDEA

1. Abre el proyecto y configura el SDK de Java 21.
2. Importa o recarga Maven.
3. Selecciona la raíz `JavaFX` como directorio de trabajo de la ejecución.
4. Ejecuta `Dumblewindows.javafx.dumblefx.Launcher`.
5. Completa el formulario inicial si falta configuración.

## Desde Windows (Maven wrapper)

Desde la raíz del proyecto:

```powershell
.\mvnw.cmd javafx:run          # ejecutar
.\mvnw.cmd clean package       # compilar y empaquetar
```

Si Maven no encuentra Java, revisa el JDK y `JAVA_HOME`.

## Fatjar

Un *fatjar* es un único `.jar` con la aplicación y todas sus dependencias (JavaFX y Jackson), que se ejecuta sin Maven. Se genera con `mvnw clean package` y queda en `target/`. El nombre exacto depende del `artifactId`, la versión y el `pom.xml` (por ejemplo `target/dumblefx-1.0-SNAPSHOT-fat.jar`). Aquí se usa `dumblefx-fat.jar` como nombre ilustrativo.

También puede descargarse la versión publicada en GitHub y ejecutarse con doble clic o con `java -jar`.

Requisito: **JDK o JRE 21**. Compruébalo con `java -version`.

### Instalar Java 21 si no lo tienes

**Windows**

```powershell
winget install EclipseAdoptium.Temurin.21.JDK
```

O descarga el `.msi` de Temurin 21 desde <https://adoptium.net> y activa **Set JAVA_HOME variable** y **Add to PATH**. Cierra y vuelve a abrir la terminal y ejecuta `java -version`.

**Linux (Debian / Ubuntu / Linux Mint)**

```bash
sudo apt update && sudo apt install openjdk-21-jdk
```

Si tu distribución no ofrece Java 21 (por ejemplo Debian 12), instala Temurin 21 desde <https://adoptium.net> o usa [SDKMAN!](https://sdkman.io):

```bash
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install java 21-tem
```

Si hay varias versiones instaladas, selecciona la 21 con `sudo update-alternatives --config java` (Debian/Ubuntu) o `sudo alternatives --config java` (Fedora/RHEL).

### Ejecutar en Windows (PowerShell o CMD)

```powershell
java -jar ruta\dumblefx_v1_.jar
```

Con archivo de configuración externo (las opciones de la JVM van **antes** de `-jar`):

```powershell
java -Ddumblefx.config=C:\ruta\config.properties -jar target\dumblefx-fat.jar
```

Con variables de entorno, solo para esa sesión:

```powershell
$env:DUMBLEFX_API_URL = "https://api.ejemplo.invalid"
$env:DUMBLEFX_API_KEY = "REEMPLAZAR_POR_TU_CLAVE"
java -jar target\dumblefx-fat.jar
```

Si la ruta tiene espacios, enciérrala entre comillas. Para abrir sin consola, usa `javaw` en lugar de `java`.

### Ejecutar en Linux (bash)

```bash
java -jar ruta/dumblefx_v1.jar
```

```bash
export DUMBLEFX_API_URL="https://api.ejemplo.invalid"
export DUMBLEFX_API_KEY="REEMPLAZAR_POR_TU_CLAVE"
java -jar ruta/dumblefx_v1.jar
```

No hace falta `chmod +x`. JavaFX necesita **entorno gráfico** (X11 o Wayland), así que no funciona en un servidor sin escritorio. Si faltan bibliotecas gráficas, instala GTK 3 (por ejemplo `sudo apt install libgtk-3-0`).

### Notas comunes

- **Configuración:** `config.properties` no se empaqueta en el jar. Usa `-Ddumblefx.config=...` o variables de entorno; si no, la aplicación busca el archivo respecto al directorio desde el que se lanza y mostrará el formulario inicial.
- **Seguridad:** no escribas la clave real en scripts ni en un historial de terminal compartido.
- Si aparece *«faltan componentes de JavaFX»*, el jar no es un fatjar completo o se arrancó una clase que extiende `Application` directamente. El punto de entrada debe ser `Launcher`, declarado como `Main-Class` en el manifiesto.

## Javadoc

Las clases Java incluyen Javadoc. Para generar el sitio desde la raíz del proyecto con JDK 21 y Maven:

```powershell
.\mvnw.cmd javadoc:javadoc -Dshow=private -Ddocencoding=UTF-8 -Dencoding=UTF-8 -Dcharset=UTF-8
```

Abre `target/site/apidocs/index.html` al terminar. Maven puede descargar el plugin la primera vez.

## Ventanas, FXML y eventos

- Los métodos `onAction="#..."` deben existir en el controlador declarado en `fx:controller` y llevar `@FXML` si son privados.
- Las vistas deben abrirse con `FXMLLoader` y el catálogo de traducciones; abrir un FXML aislado no reproduce el arranque normal.
- Las vistas de alta y consulta por datos usan el namespace de **JavaFX 21**, la versión de Maven.
- El arranque ya no solicita el icono de 512 px (no existe entre los recursos y provocaba una excepción).
- Si IntelliJ marca un `onAction` pero la app carga la vista bien, recarga Maven y comprueba el SDK 21 del proyecto y del ejecutor Maven. Distingue ese aviso del editor de una excepción real de `FXMLLoader`.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de JavaFX](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/JavaFX/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
