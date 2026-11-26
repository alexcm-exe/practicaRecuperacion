# **TECNOLÓGICO NACIONAL DE MÉXICO**
## **INSTITUTO TECNOLÓGICO DE MILPA ALTA II**
## **CUESTIONARIO: RECUPERACIÓN DE UN SGBD EN MARIADB**
### **ADMINISTRACIÓN DE BASE DE DATOS**
#### **Alumno:** Alexander Castañeda Meza
#### **Profesor:** Diego Alberto Bollas Paredes
##### **Fecha:** 26 de noviembre de 2026

---

## Preguntas y Respuestas

### 1. ¿Qué datos se habrían perdido si solo hubieras usado el respaldo de la Parte A?
Se habrían perdido todos los registros y modificaciones realizados **después** de haber generado el archivo de respaldo `tienda_backup.sql`. En el caso específico de la práctica, se habrían perdido los dos clientes insertados posteriormente (**Pedro Nunez** y **Laura Vega**), quedando únicamente los 5 clientes iniciales.

---

### 2. ¿Para qué sirve la opción `--master-data=2`?
Sirve para escribir como comentario dentro del archivo de respaldo `.sql` la sentencia `CHANGE MASTER TO`, la cual indica el **nombre exacto del archivo binlog** (`MASTER_LOG_FILE`) y la **posición exacta** (`MASTER_LOG_POS`) en la que se encontraba el servidor al momento de realizar el respaldo. Este dato es indispensable para saber desde qué punto exacto empezar a reaplicar los eventos del binlog durante una recuperación a un punto en el tiempo (PITR).

---

### 3. ¿Por qué es necesario activar el binlog *antes* de que ocurra el error?
Porque el **binlog** únicamente registra las operaciones de modificación (`INSERT`, `UPDATE`, `DELETE`, `DDL`) a partir del momento en que se habilita. Si ocurre un borrado accidental y el binlog estaba desactivado, MariaDB no habrá guardado el historial de transacciones posteriores al último respaldo, haciendo imposible recuperar esos datos recientes.

---

### 4. ¿Por qué se esperaron 5 segundos antes y después de anotar la hora?
Para crear un margen de tiempo claro y separado entre las marcas de tiempo (*timestamps*) de cada evento en el binlog. De esta manera, la hora obtenida con `SELECT NOW()` queda estrictamente **después** de los `INSERT` válidos y estrictamente **antes** del `DELETE` accidental, evitando que al ejecutar `--stop-datetime` se quede fuera algún registro válido o se llegue a reaplicar el borrado por coincidir en el mismo segundo.