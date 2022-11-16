Las convenciones definidas aquí se discutieron y acordaron entre todos les miembres del grupo.

## 🆎Nombres

### De archivos

- **Archivos SQL:** grupo universidad-siglas de la universidad. Ejemplo: `GFUNRioCuarto.sql`
- **DAG:** grupo universidad-nombre abreviado de la universidad, seguido por *"_dag_elt.py"*. Ejemplo: `GFUNRioCuarto_dag_etl.py`
- **csv:** grupo universidad-nombre abreviado de la universidad, seguido por *"_select.csv"*. Ejemplo: `GFUNRioCuarto_select.csv`
- **txt:** grupo universidad-nombre abreviado de la universidad, seguido por *"_process.txt"*. Ejemplo: `GFUNRioCuarto_process.txt`
- **Configuración de logs:** `logger.cfg`
- **Logs:** nombre del DAG sobre el que se loggea. Ejemplo: `GFUNRioCuarto_dag_etl.log`
- **DAGs dinámicos:** 
  - **Templates:** grupo universidad_template_dag. Ejemplo: `GF_template_dag.jinja2`
  - **Archivos config:** grupo universidad_config_nombre abreaviado de la universidad. Ejemplo: `GF_config_UNRioCuarto.yaml`
  -**Generador:** se utilizaó un único generador para todos los templates `generator.py`.

### De conexiones
- **Nombre de la conexión Postgres:** `alkemy_db`
- **Nombre de la conexión S3:** `aws_s3_bucket`
- **Nombre del bucket S3:** alkemy-nombre abreviado de la universidad. Ejemplo: `alkemy-GF`

## ⚙Configuraciones
- **Ubicación de los logs:** localmente en `dags/logs` y en el contenedor en `airflow/mylogs` 
- **Ubicación de los archivos para generar DAGs dinámicos:** localmente en `dynamic_dags/` 
- **Ubicación de las notebooks:** localmente en `notebooks/` 

