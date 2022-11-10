## 🆎Nombres

### De archivos

- **Archivos SQL:** grupo universidad-siglas de la universidad. Ejemplo: `GFUNRioCuarto.sql`
- **DAG\*:** grupo universidad-siglas de la universidad, seguido por *"_dag_elt.py"*. Ejemplo: `GFUNRioCuarto_dag_etl.py`
- **csv\*:** grupo universidad-siglas de la universidad, seguido por *"_select.csv"*. Ejemplo: `GFUNRioCuarto_select.csv`
- **txt\*:** grupo universidad-siglas de la universidad, seguido por *"_process.txt"*. Ejemplo: `GFUNRioCuarto_process.txt`
- **Configuración de logs:** `logger.cfg`
- **Logs:** nombre del DAG sobre el que se loggea. Ejemplo: `GFUNRioCuarto_dag_etl.log`

! *Los nombres marcados con \* fueron proporcionados en las especificaciones.*

### De conexiones
- **Nombre de la conexión Postgres:** `alkemy_db`
- **Nombre de la conexión S3:** `aws_s3_bucket`


## ⚙Configuraciones
- **Ubicación de los logs:** localmente en `dags/logs` y en el contenedor en `airflow/mylogs` 


## ➡Branches

> aqui abajo se referian a los nombres de las branches o de las funciones??

* Story 4 Operador Python para extracción? o c/u le pone el que quiere
* Story 5 Operador Python para transformacion o c/u le pone el que quiere
* Story 6 Funcion Python pandas para normalizacion? o c/u le pone el que quiere
* Story 9 DAG Dinamico
* Story 10 Notebooks

