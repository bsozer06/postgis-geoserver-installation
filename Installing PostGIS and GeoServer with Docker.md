## The Setup

```text
[Tarayıcı] → [GeoServer :8081] → [PostGIS :5433]
```

- GeoServer external port: **8081**
- PostGIS external port: **5433**
- **The internal ports of containers** are not changed.
    - GeoServer → 8080
    - PostGIS → 5432

The containers talk to each other using **their internal ports.**  

---

## 1- Project Folder

```bash
mkdir postgis-geoserver
cd postgis-geoserver
```

---

## 2- docker-compose.yml

```yaml
version: '3.8'

services:

  postgis:
    image: postgis/postgis:15-3.3
    container_name: postgis_db
    environment:
      POSTGRES_DB: geodata
      POSTGRES_USER: geouser
      POSTGRES_PASSWORD: geopassword
    ports:
      - "5433:5432"   # Host:5433 → Container:5432
    volumes:
      - postgis_data:/var/lib/postgresql/data
    networks:
      - geonet
    restart: unless-stopped

  geoserver:
    image: kartoza/geoserver:2.23.0
    container_name: geoserver_app
    environment:
      GEOSERVER_ADMIN_USER: admin
      GEOSERVER_ADMIN_PASSWORD: geoserver
      INITIAL_MEMORY: 512M
      MAXIMUM_MEMORY: 1G
    ports:
      - "8081:8080"   # Host:8081 → Container:8080
    volumes:
      - geoserver_data:/opt/geoserver/data_dir
    depends_on:
      - postgis
    networks:
      - geonet
    restart: unless-stopped

volumes:
  postgis_data:
  geoserver_data:

networks:
  geonet:
    driver: bridge
```

---

## 3- Run services

```bash
docker compose up -d
```

Check that both containers are running:

```bash
docker compose ps
```

Then open GeoServer in the browser:

```
http://localhost:8081/geoserver
```

---

## 4️- Connecting to PostGIS from the Machine

If you want to connect directly from your host machine (outside the containers), user the published port:

```bash
psql -h localhost -p 5433 -U geouser -d geodata
```

---

## 5️- Connecting GeoServer to PostGIS

When you create the store in GeoServer:

| Field    | Value       |
| -------- | ----------- |
| host     | postgis_db  |
| port     | 5432 ✅      |
| database | geodata     |
| user     | geouser     |
| passwd   | geopassword |

> **Heads up:** Even though you mapped `5433:5432`, GeoServer is talking to PostGIS _inside_ the Docker network. That means it uses the container's actual port, which is still `5432`. Only use `5433` when you're connecting from outside Docker (like from your local terminal or IDE).

---

## How the Port Mapping Works

```text
5433:5432
8081:8080
```

- **Left side** = your machine (host)
- **Right side** = inside the container
- When **containers** talk to each other over the shared network, they always use the **right side.**
- When you talk to them from your browser or terminal, you use the **left side.**

---

**That's it.**  
GeoServer UI: `http://localhost:8081/geoserver`  
PostGIS (from host): `localhost:5433`