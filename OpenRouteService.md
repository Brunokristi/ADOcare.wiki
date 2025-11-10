# OpenRouteService (ORS)

## Fast installation:

create dirs for ors:

```bash
mkdir -r ors-docker/files
```

download **.osm.pbf** file from [[here](https://download.geofabrik.de/)](https://download.geofabrik.de/)

In `docker-copmpose` file set

```
ors.engine.source_file: /home/ors/files/[filename].osm.pbf
```

in project dir start containers:

```bash
docker compose up -d
```

if you need to rebuild do not forget to set `REBUILD_GRAPHS: True`

## In case of need

[[installation page](https://giscience.github.io/openrouteservice/run-instance/running-with-docker#what-you-get)](https://giscience.github.io/openrouteservice/run-instance/running-with-docker#what-you-get)

Get clean docker compose file from hear.