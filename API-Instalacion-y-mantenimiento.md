# API: instalación y mantenimiento

## Requisitos

- **Docker Desktop** con contenedores Linux.
- **Python 3** (solo para generar la configuración).
- Conexión a Internet para descargar imágenes y paquetes.
- Recursos suficientes para ejecutar **cinco bases de datos**.
- El paquete está orientado a **x86-64**; Oracle puede requerir una plataforma compatible.

## Instalación en otro equipo

1. Copia la carpeta `API` completa al equipo y abre una terminal en ella.
2. Genera credenciales propias. El script no muestra secretos ni reemplaza un `.env` existente:

   ```powershell
   python preparar_config.py
   ```

   Si `python` no está disponible, prueba `py preparar_config.py`. **No compartas ni subas `.env`.**

3. Valida y arranca el proyecto:

   ```powershell
   docker compose -p api config -q
   docker compose -p api up -d --build
   docker compose -p api ps
   ```

   El primer arranque descarga imágenes, inicia cinco motores y carga los CSV. Puede tardar varios minutos.

4. Comprueba el servicio y abre la documentación:

   ```powershell
   Invoke-RestMethod http://<ip-del-equipo>:8000/salud
   Start-Process http://<ip-del-equipo>:8000/docs
   ```

   En Swagger, pulsa **Authorize** e introduce el valor de `API_ACCESS_KEY` de tu `.env`.

## Mantenimiento

```powershell
docker compose -p api logs --tail=100 api   # ver los últimos registros
docker compose -p api stop                   # parar
docker compose -p api start                  # volver a iniciar
docker compose -p api down                   # eliminar contenedores (conserva volúmenes)
```

> **Cuidado:** `down` conserva los volúmenes. **No uses `down -v`** salvo que quieras borrar permanentemente las bases de datos y la caché de esta instalación.

### Exposición en red

El puerto publicado escucha en `0.0.0.0`, así que la API es accesible desde **cualquier equipo de la red**. Tenlo en cuenta al elegir dónde desplegarla y protege la clave.

## Incorporar cambios en `Central.csv`

Los CSV se copian dentro de la imagen de la API. Tras añadir o cambiar `data/Central.csv`, reconstruye desde la carpeta `API`:

```powershell
docker compose -p api up -d --build
```

Esto conserva los volúmenes. **No borres matrículas ni volúmenes para forzar la importación:** si MariaDB ya contiene datos, se conservan esos datos y habría que planificar una importación adicional por separado.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
