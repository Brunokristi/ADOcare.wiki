# OpenRouteService (ORS)

## Quick Installation Guide

### 1) Create the required directories
```bash
mkdir -p ors-docker/files
```

### 2) Download map data
Download an **`.osm.pbf`** file for your desired region from [Geofabrik Downloads](https://download.geofabrik.de/).  
Save the file inside the `ors-docker/files` directory you just created.

### 3) Configure the `docker-compose.yml`
In your `docker-compose.yml`, update the following line to point to your downloaded `.osm.pbf` file:

```yaml
ors.engine.source_file: /home/ors/files/[filename].osm.pbf
```

Replace `[filename].osm.pbf` with the actual file name, for example:

```yaml
ors.engine.source_file: /home/ors/files/germany-latest.osm.pbf
```

### 4) Start the containers
From the project directory, run:
```bash
docker compose up -d
```

### 5) (Optional) Rebuild graphs
If you change the map data or need to force a rebuild of the routing graphs, set:
```yaml
REBUILD_GRAPHS: True
```
in your environment or `docker-compose.yml` before restarting the containers.

---

## Additional Resources

If you need a clean/reference `docker-compose.yml` or more detailed setup information, see the official docs:  
[OpenRouteService Installation Guide](https://giscience.github.io/openrouteservice/run-instance/running-with-docker#what-you-get)
