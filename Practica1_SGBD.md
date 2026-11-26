# **TECNOLÓGICO NACIONAL DE MÉXICO**
## **INSTITUTO TECNOLÓGICO DE MILPA ALTA II**
## **PRÁCTICA 1: RECUPERACIÓN DE UNA BASE DE DATOS EN MARIADB**
### **ADMINISTRACIÓN DE BASE DE DATOS**
#### **Alumno:** Alexander Castañeda Meza
#### **Profesor:** Diego Alberto Bollas Paredes
##### **Fecha:** 26 de noviembre de 2026

---

## Introducción

En la administración de Sistemas Gestores de Bases de Datos (SGBD), la **recuperación** es un proceso fundamental que garantiza la integridad y disponibilidad de la información ante fallos del sistema, errores de disco o errores humanos (como un `DROP DATABASE` o un `DELETE` accidental).

En esta práctica puse a prueba dos métodos esenciales de recuperación en **MariaDB**: el respaldo y restauración lógica mediante `mariadb-dump` (Parte A), y la recuperación a un punto en el tiempo (*Point-in-Time Recovery* o **PITR**) utilizando el registro binario o **binlog** (Parte B) para rescatar datos insertados después del último respaldo.

### ✅ Objetivos de la Práctica

- [x] Preparar el entorno de trabajo en la terminal.
- [x] **Parte A:** Realizar un respaldo lógico, simular la pérdida total de la base de datos y restaurarla.
- [x] **Parte B:** Activar el *binlog*, registrar cambios posteriores al respaldo, simular un borrado accidental y recuperar los datos exactos antes del error.

---

## Desarrollo

### Preparación del Entorno (Requisitos)

Antes de iniciar, creé una carpeta de trabajo en la terminal para almacenar mis archivos de respaldo:

```bash
mkdir practica1 && cd practica1
```

---

### PARTE A: Respaldo y restauración con `mariadb-dump`

#### Paso 1. Crear la base de datos y los datos

Ingresé al cliente de MariaDB desde la terminal:

```bash
mariadb -u root -p
```

Creé la base de datos `tienda`, la tabla `clientes` e inserté 5 registros iniciales:

```sql
CREATE DATABASE tienda;
USE tienda;

CREATE TABLE clientes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(100)
);

INSERT INTO clientes (nombre, email) VALUES
('Ana Torres', 'ana@correo.com'),
('Luis Perez', 'luis@correo.com'),
('Maria Gomez', 'maria@correo.com'),
('Carlos Ruiz', 'carlos@correo.com'),
('Sofia Diaz', 'sofia@correo.com');

SELECT COUNT(*) FROM clientes;
```

**Resultado obtenido:** `5` registros insertados. Salí con `EXIT;`.

*Captura de la creación de la base de datos y conteo inicial:*
<img src="./capturas/createbd.png" width="90%">
<img src="./capturas/t_tienda.png" width="90%">
<img src="./capturas/cap1.png" width="90%">

---

#### Paso 2. Hacer el respaldo

Desde la terminal de Linux, generé el archivo de respaldo lógico `tienda_backup.sql` y verifiqué su tamaño:

```bash
mariadb-dump -u root -p --databases tienda > tienda_backup.sql
ls -lh tienda_backup.sql
```

**Resultado obtenido:** El archivo `tienda_backup.sql` fue creado correctamente con un tamaño mayor a 0 bytes.

*Captura de la creación y verificación del archivo de respaldo:*
<img src="./capturas/cap2.png" width="90%">

---

#### Paso 3. Simular el desastre

Entré nuevamente a MariaDB y eliminé la base de datos `tienda` por completo:

```bash
mariadb -u root -p
```

```sql
DROP DATABASE tienda;
SHOW DATABASES;
EXIT;
```

**Resultado obtenido:** La base de datos `tienda` ya no aparece en el listado.

*Captura del borrado de la base de datos:*
<img src="./capturas/deletebd.png" width="90%">

---

#### Paso 4 y 5. Restaurar el respaldo y verificar la recuperación

Restauré el respaldo desde la terminal y consulté los registros para comprobar que todo volvió a la normalidad:

```bash
mariadb -u root -p < tienda_backup.sql
mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```

**Resultado obtenido:** Se recuperaron los 5 clientes originales.

*Captura de la restauración y verificación de los 5 clientes:*
<img src="./capturas/recuperacion.png" width="90%">

*Aquí se visualiza cómo volvió a aparecer la BD de tienda:*
<img src="./capturas/showbd.png" width="90%">

---

### PARTE B: Recuperar datos posteriores al respaldo con el binlog (PITR)

#### Paso 1. Activar el binlog

Edité el archivo de configuración de MariaDB:

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Debajo de la sección `[mariadbd]` agregué las siguientes líneas:

```ini
log_bin = mariadb-bin
server_id = 1
```

> **Nota técnica:** En mi entorno (MariaDB 11.8.6 sobre Ubuntu), la ruta por defecto de datos es `/var/lib/mariadb/` y no `/var/lib/mysql/`. Por ello configuré `log_bin = mariadb-bin` sin ruta fija para que el servicio guardara los archivos binarios automáticamente en su directorio correspondiente.

Reinicié el servicio y verifiqué que `log_bin` estuviera activo:

```bash
sudo systemctl restart mariadb
mariadb -u root -p -e "SHOW VARIABLES LIKE 'log_bin%';"
```

**Resultado obtenido:** `log_bin = ON` con ruta base `/var/lib/mariadb/mariadb-bin`.

*Captura de la activación y verificación del binlog:*
<img src="./capturas/binlog.png" width="90%">

---

#### Paso 2. Hacer un respaldo que guarde la posición del binlog

Generé un nuevo respaldo usando `--flush-logs` y `--master-data=2`, y busqué la posición registrada:

```bash
mariadb-dump -u root -p --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql
grep "CHANGE MASTER" tienda_pitr.sql
```

**Datos anotados:**
- **Archivo binlog (`MASTER_LOG_FILE`):** `mariadb-bin.000002`
- **Posición (`MASTER_LOG_POS`):** `375`

*Captura de la posición del binlog obtenida:*
<img src="./capturas/newrespaldo.png" width="90%">

---

#### Paso 3. Agregar datos nuevos (posteriores al respaldo)

Ingresé a MariaDB e inserté 2 nuevos clientes (`Pedro Nunez` y `Laura Vega`):

```bash
mariadb -u root -p
```

```sql
USE tienda;
INSERT INTO clientes (nombre, email) VALUES
('Pedro Nunez', 'pedro@correo.com'),
('Laura Vega', 'laura@correo.com');

SELECT COUNT(*) FROM clientes;
```

Esperé unos 5 segundos y consulté la hora exacta en el servidor:

```sql
SELECT NOW();
```

**Hora anotada antes del error:** `2026-11-26 16:01:24`

*Captura de los 7 clientes y la hora registrada:*
<img src="./capturas/anteserror.png" width="90%">

---

#### Paso 4. Simular el error

Esperé otros 5 segundos y ejecuté un `DELETE` sin `WHERE` para simular un error humano grave:

```sql
DELETE FROM clientes;
SELECT COUNT(*) FROM clientes;
EXIT;
```

**Resultado obtenido:** `0` registros en la tabla `clientes`.

*Captura del borrado accidental:*
<img src="./capturas/count0.png" width="90%">

---

#### Paso 5 y 6. Restaurar el respaldo y aplicar el binlog

Primero restauré el respaldo completo (que solo contiene los 5 clientes iniciales):

```bash
mariadb -u root -p < tienda_pitr.sql
```

Posteriormente, apliqué los eventos del binlog desde la posición anotada en el Paso 2 hasta la hora exacta anotada en el Paso 3:

```bash
sudo mariadb-binlog --start-position=375 --stop-datetime="2026-11-26 16:01:24" /var/lib/mariadb/mariadb-bin.000002 | mariadb -u root -p
```

---

#### Paso 7. Verificar la recuperación completa

Consulté la tabla `clientes` para confirmar que se recuperaron todos los datos sin aplicar el `DELETE`:

```bash
mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```

**Resultado obtenido:** Aparecen los **7 clientes**, incluyendo a **Pedro Nunez** y **Laura Vega**.

*Captura de la verificación final con los 7 registros recuperados:*
<img src="./capturas/recup_log.png" width="90%">

---

## Conclusiones

La realización de esta práctica me permitió comprobar la importancia de contar con una estrategia de respaldos adecuada en MariaDB. Mientras que el respaldo lógico con `mariadb-dump` (Parte A) permite restaurar una base de datos completa de forma sencilla, por sí solo no protege los cambios realizados después de generar el archivo `.sql`.

Al activar el registro binario (**binlog**) y aplicar la recuperación a un punto en el tiempo (**PITR** en la Parte B), comprobé que es posible rescatar transacciones recientes y detener la recuperación justo antes de un error humano crítico, garantizando así la durabilidad e integridad de la información.