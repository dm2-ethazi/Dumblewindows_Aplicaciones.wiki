# API: pruebas automatizadas

La carpeta `API/test/` contiene pruebas del **código real** de `app/main.py` (no hay una copia de la API, así los tests siempre comprueban la implementación actual). Usan `unittest` (incluido con Python), FastAPI `TestClient` y **SQLite temporal**. No necesitan Docker, Java ni servidores de bases de datos.

## Crear el entorno virtual (Windows / PowerShell)

Se requiere **Python 3.10 o posterior** (la preparación se hizo con Python 3.13).

```powershell
cd <ruta-de-la-api>
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Si no existe el comando `python`, usa `py -3 -m venv .venv`. Si `.venv` ya existe, reutilízalo. `requirements.txt` sigue siendo la lista de dependencias del servicio completo en Docker; este entorno no sustituye ese despliegue ni sus controladores JDBC/Oracle.

## Ejecutar los tests

Desde la raíz de la carpeta `API`:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s test -p "test_*.py" -v
```

Un único test:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s test -p "test_*.py" -k test_crear_genera_id_e_ignora_id_cliente -v
```

Si todo va bien aparece `OK`; un fallo muestra la prueba y su motivo.

## Tests disponibles

| Área | Tests |
|---|---|
| Autenticación | `test_rutas_protegidas_sin_clave`, `test_clave_incorrecta`, `test_clave_no_configurada` |
| Validación | `test_limites_invalidos`, `test_fecha_invalida`, `test_validacion_nombres` |
| Consultas | `test_listado_vacio`, `test_busqueda_por_nombre_y_casa`, `test_consultar_matricula_por_id`, `test_consulta_base_devuelve_variantes`, `test_identificadores_repetidos`, `test_historicos_sin_duplicar_matricula` |
| Matrículas | `test_crear_genera_id_e_ignora_id_cliente`, `test_actualizar_matricula`, `test_modificar_inexistente`, `test_eliminar_matricula` |
| Caché y compatibilidad | `test_cache_temporal`, `test_alias_en_ingles` |
| Documentación | `test_openapi_publico` |

## Activación opcional y aislamiento

No hace falta activar el entorno si usas la ruta completa a su `python.exe`. Así no cambias el Python ni los paquetes de otros proyectos ni la política de ejecución de PowerShell. **Nunca uses `pip` global** para estas pruebas.

```powershell
.\.venv\Scripts\Activate.ps1
python -m unittest discover -s test -p "test_*.py" -v
deactivate
```

Si PowerShell bloquea `Activate.ps1`, usa directamente `.\.venv\Scripts\python.exe`. En VS Code selecciona ese intérprete con **Python: Select Interpreter**. Cada proyecto debe tener su propio `.venv`; no lo copies ni lo compartas.

## Qué se aísla y qué no se comprueba

- Cada prueba crea sus bases SQLite en el directorio temporal del sistema y las elimina al terminar. Se usa una clave ficticia: **no se lee `.env`**.
- No se consultan los CSV reales, no se envían peticiones a una API desplegada y no se modifican matrículas ni volúmenes Docker.
- Se sustituyen los controladores externos, las consultas históricas y el bloqueo específico de MariaDB; el CRUD y los modelos usan SQLAlchemy real con SQLite.
- Son pruebas de **lógica y rutas HTTP**, no de integración contra MariaDB, Oracle, H2, HSQLDB o Derby, ni de concurrencia. Para eso haría falta un despliegue de integración separado con datos desechables.

## Lectura completa en el README

Para ampliar la información de este apartado, consulta el [README de API](https://github.com/alain8123/Dumblewindows_Aplicaciones/blob/develop/API/README.md). Incluye la documentación específica del módulo.

Los enlaces apuntan a la rama **develop**, utilizada como referencia de esta wiki. Comprueba que la versión de tu aplicación corresponda a esa documentación.
