 Stack TIG con InfluxDB 3 Core

Laboratorio de monitorización basado en **Telegraf**, **InfluxDB 3 Core**, **Grafana** y **MinIO**.

## Componentes

| Componente       | Descripción                                              |
|------------------|----------------------------------------------------------|
| **InfluxDB 3 Core** | Base de datos de series temporales. Almacena los datos en MinIO. |
| **MinIO**           | Almacenamiento de objetos compatible con S3.             |
| **Telegraf**        | Agente de recolección de métricas del sistema (CPU, memoria, disco, red...). |
| **Grafana**         | Visualización de datos y creación de paneles.            |

## Requisitos

- Docker
- Docker Compose

## Inicio rápido

### 1. Levantar los contenedores

```bash
docker compose up -d
2. Crear el token de administrador de InfluxDB 3
bash
docker exec -it influxdb3 influxdb3 create token --admin
Copia el token que devuelve el comando. No podrás recuperarlo después.

3. Crear la base de datos
bash
docker exec -it influxdb3 influxdb3 create database influxdb-data --token <TU_TOKEN>
4. Configurar Telegraf
Edita el archivo telegraf.conf y pega tu token en la sección [[outputs.influxdb_v2]]:

toml
token = "<TU_TOKEN>"
Reinicia Telegraf para que empiece a enviar datos:

bash
docker compose restart telegraf
5. Configurar Grafana
Accede a http://localhost:3000
Usuario: admin
Contraseña: admin123
Añade una nueva fuente de datos de tipo InfluxDB con la siguiente configuración:
Parámetro	Valor
Query language	SQL
URL	http://influxdb3:8181
Database	influxdb-data
Token	<TU_TOKEN>
Insecure Connection	Activado
Consultas SQL para paneles
Grafana utiliza el lenguaje SQL nativo de InfluxDB 3. Aquí tienes las consultas básicas recomendadas:

CPU total
sql
SELECT "time", "usage_user", "usage_system", "usage_idle"
FROM "cpu"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
  AND "cpu" = 'cpu-total'
ORDER BY "time"
Memoria usada (%)
sql
SELECT "time", "used_percent"
FROM "mem"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
ORDER BY "time"
Disco (raíz)
sql
SELECT "time", "used_percent", "free", "total"
FROM "disk"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
  AND "path" = '/'
ORDER BY "time"
Red
sql
SELECT "time", "bytes_sent", "bytes_recv"
FROM "net"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
  AND "interface" = 'eth0'
ORDER BY "time"
Nota: Ajusta el nombre de la interfaz de red (eth0, ens33, etc.) según tu entorno.

Detener el entorno
bash
docker compose down
Para eliminar también los volúmenes y borrar todos los datos:

bash
docker compose down -v
¡Listo! Ya tienes un laboratorio TIG completo con InfluxDB 3 Core funcionando.


---

¿Quieres que le añada alguna sección extra (estructura del repositorio, variables de entorno, captura de pantalla, licencia, etc.)?