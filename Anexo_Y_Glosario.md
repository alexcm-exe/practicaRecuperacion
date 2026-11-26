# **TECNOLÓGICO NACIONAL DE MÉXICO**
## **INSTITUTO TECNOLÓGICO DE MILPA ALTA II**
## **ANEXO: INVESTIGACIÓN DE TÉRMINOS Y HERRAMIENTAS**
### **ADMINISTRACIÓN DE BASE DE DATOS**
#### **Alumno:** Alexander Castañeda Meza
#### **Profesor:** Diego Alberto Bollas Paredes
##### **Fecha:** 26 de noviembre de 2026

---

## Glosario de Términos y Herramientas

* **`mariadb-dump` (antes `mysqldump`):** Herramienta de línea de comandos incluida en MariaDB que genera respaldos lógicos en formato de texto plano (`.sql`). Contiene todas las sentencias SQL necesarias (`CREATE DATABASE`, `CREATE TABLE`, `INSERT`) para reconstruir la estructura y los datos de una o varias bases de datos.
* **Binary Log (`binlog`):** Archivo de registro binario donde MariaDB almacena en orden cronológico todos los eventos que modifican los datos o la estructura de las bases de datos. Es la base tanto para la replicación entre servidores como para la recuperación a un punto en el tiempo.
* **`mariadb-binlog`:** Utilidad de terminal que permite leer, inspeccionar y convertir los archivos binarios del `binlog` a sentencias SQL legibles, permitiendo filtrar eventos por posición (`--start-position`, `--stop-position`) o por fecha y hora (`--start-datetime`, `--stop-datetime`) para reaplicarlos en el servidor.
* **PITR (*Point-in-Time Recovery*):** Técnica de recuperación a un punto específico en el tiempo. Combina la restauración de un respaldo completo previo con la reaplicación controlada del `binlog` para devolver la base de datos al instante exacto anterior a un fallo o error humano.
* **Opción `--flush-logs`:** Parámetro de `mariadb-dump` que indica al servidor cerrar el archivo de registro binario actual y abrir uno nuevo en el momento exacto en que inicia el respaldo, facilitando la organización de los logs para una futura recuperación.
* **InnoDB (Redo Log y Undo Log):** Motor de almacenamiento transaccional predeterminado en MariaDB. Utiliza el **Redo Log** para rehacer transacciones confirmadas (`COMMIT`) que no alcanzaron a escribirse en disco tras una caída, y el **Undo Log** para revertir transacciones incompletas (`ROLLBACK`), garantizando la recuperación automática (*crash recovery*).
* **Propiedades ACID (Atomicidad y Durabilidad):** Conjunto de características que garantizan la confiabilidad de las transacciones en un SGBD. La **Atomicidad** asegura que una transacción se ejecute por completo o no se ejecute en absoluto; la **Durabilidad** garantiza que una vez confirmada una transacción, sus cambios permanecen incluso ante un fallo del sistema.
* **RPO y RTO:** Métricas clave en un plan de recuperación ante desastres. El **RPO** (*Recovery Point Objective*) define la cantidad máxima de datos que una organización puede permitirse perder (medida en tiempo), mientras que el **RTO** (*Recovery Time Objective*) define el tiempo máximo aceptable que el servicio puede permanecer caído.
* **Regla 3-2-1:** Buena práctica estándar de respaldos que recomienda mantener **3** copias de los datos, almacenadas en **2** tipos de medios diferentes, con al menos **1** copia guardada fuera del sitio físico principal.