# Stack TIG con InfluxDB 3 Core

Laboratorio de monitorización basado en **Telegraf**, **InfluxDB 3 Core**, **Grafana** y **MinIO**.

## Componentes

| Componente | Descripción |
|---|---|
| **InfluxDB 3 Core** | Base de datos de series temporales. Almacena los datos en MinIO. |
| **MinIO** | Almacenamiento de objetos compatible con S3. |
| **Telegraf** | Agente de recolección de métricas del sistema, como CPU, memoria, disco y red. |
| **Grafana** | Visualización de datos y creación de paneles. |

## Requisitos

- Docker
- Docker Compose

## Inicio rápido

### 1. Levantar los contenedores

Desde la carpeta del proyecto, ejecuta:

```bash
docker compose up -d
```

### 2. Crear el token de administrador de InfluxDB 3

```bash
docker exec -it influxdb3 influxdb3 create token --admin
```

Copia el token que devuelve el comando y guárdalo en un lugar seguro. No podrás recuperarlo después.

### 3. Crear la base de datos

Sustituye `<TU_TOKEN>` por el token que acabas de crear:

```bash
docker exec -it influxdb3 influxdb3 create database influxdb-data --token <TU_TOKEN>
```

### 4. Configurar Telegraf

Edita `telegraf.conf` y pega el token en la sección `[[outputs.influxdb_v2]]`:

```toml
token = "<TU_TOKEN>"
```

Reinicia Telegraf para que empiece a enviar datos:

```bash
docker compose restart telegraf
```

### 5. Configurar Grafana

Abre [http://localhost:3000](http://localhost:3000) e inicia sesión con estas credenciales:

- **Usuario:** `admin`
- **Contraseña:** `admin123`

Añade una fuente de datos de tipo **InfluxDB** y configura estos parámetros:

| Parámetro | Valor |
|---|---|
| Query language | SQL |
| URL | `http://influxdb3:8181` |
| Database | `influxdb-data` |
| Token | `<TU_TOKEN>` |
| Insecure Connection | Activado |

## Consultas SQL para paneles

Grafana puede consultar InfluxDB 3 con SQL. Estas consultas sirven como base para crear paneles.

### CPU total

```sql
SELECT "time", "usage_user", "usage_system", "usage_idle"
FROM "cpu"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
  AND "cpu" = 'cpu-total'
ORDER BY "time"
```

### Memoria usada (%)

```sql
SELECT "time", "used_percent"
FROM "mem"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
ORDER BY "time"
```

### Disco raíz

```sql
SELECT "time", "used_percent", "free", "total"
FROM "disk"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
  AND "path" = '/'
ORDER BY "time"
```

### Red

```sql
SELECT "time", "bytes_sent", "bytes_recv"
FROM "net"
WHERE "time" >= $__timeFrom AND "time" <= $__timeTo
  AND "interface" = 'eth0'
ORDER BY "time"
```

> **Nota:** cambia `eth0` por el nombre de la interfaz de red de tu entorno, por ejemplo `ens33`.

## Detener el entorno

Para detener los contenedores sin eliminar los datos:

```bash
docker compose down
```

Para detenerlos y eliminar también los volúmenes y sus datos:

```bash
docker compose down -v
```
