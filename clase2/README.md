# Clase 2 - Dockerización de Mi Aplicación con Multi-Stage Build

## Objetivo

Aprender a construir imágenes optimizadas usando multi-stage builds para una aplicación Node.js + Express, reduciendo el tamaño final de la imagen y mejorando la seguridad.

---

## Descripción de la Aplicación

API REST simple con Express que expone:
- `GET /` - Mensaje de bienvenida con timestamp
- `GET /health` - Estado de salud de la aplicación
- `GET /api/users` - Lista de usuarios (dummy data)
- `GET /api/users/:id` - Usuario específico por ID

---

## Parte 1: Construcción de la Imagen

### Comandos a Ejecutar

```bash
# Navegar al directorio del la tarea
cd C:\Users\david.apaza\Desktop\Cursos\curso-docker-kubernetes-tareas\clase2\node

# Construir la imagen con multi-stage
docker build -t mi-app-nodejs:1.0 .


# Ver la imagen creada
docker images  mi-app-nodejs
```
![Container corriendo](screenshots/docker-build.JPG)
### Salida Esperada

```
[+] Building 2.0s (17/17) FINISHED                                                                 docker:desktop-linux
 => [internal] load build definition from Dockerfile                                                               0.0s
 => => transferring dockerfile: 1.31kB                                                                             0.0s
 => [internal] load metadata for docker.io/library/node:18-alpine                                                  1.2s
 => [auth] library/node:pull token for registry-1.docker.io                                                        0.0s
 => [internal] load .dockerignore                                                                                  0.0s
 => => transferring context: 121B                                                                                  0.0s
 => [build 1/5] FROM docker.io/library/node:18-alpine@sha256:8d6421d663b4c28fd3ebc498332f249011d118945588d0a35cb9  0.1s
 => => resolve docker.io/library/node:18-alpine@sha256:8d6421d663b4c28fd3ebc498332f249011d118945588d0a35cb9bc4b8c  0.1s
 => [internal] load build context                                                                                  0.1s
 => => transferring context: 159B                                                                                  0.0s
 => CACHED [build 2/5] WORKDIR /app                                                                                0.0s
 => CACHED [build 3/5] COPY package*.json ./                                                                       0.0s
 => CACHED [build 4/5] RUN npm install                                                                             0.0s
 => CACHED [build 5/5] COPY . .                                                                                    0.0s
 => CACHED [stage-1 2/7] RUN addgroup -g 1001 -S nodejs &&     adduser -S nodejs -u 1001                           0.0s
 => CACHED [stage-1 3/7] WORKDIR /app                                                                              0.0s
 => CACHED [stage-1 4/7] COPY package*.json ./                                                                     0.0s
 => CACHED [stage-1 5/7] RUN npm install --only=production --silent                                                0.0s
 => CACHED [stage-1 6/7] COPY --from=build /app/app.js ./                                                          0.0s
 => CACHED [stage-1 7/7] RUN chown -R nodejs:nodejs /app                                                           0.0s
 => exporting to image                                                                                             0.3s
 => => exporting layers                                                                                            0.0s
 => => exporting manifest sha256:1f9bb64c88dd308b9311f70fa941edf52f70a613eb9b69b50b05b8d2b5c6cc2a                  0.0s
 => => exporting config sha256:3a6b419b109040013302f3b2c7391f1ae0af501521dcf282d0486cc3543f44a7                    0.0s
 => => exporting attestation manifest sha256:d0843deec7c9595524c2ecfa44e1704f98e2047763e3ec25f5cd0ae0e701e69b      0.2s
 => => exporting manifest list sha256:45d681bff2a67ad7b07a0c7208142b26f66631e667a1fb6aa3d89699f554b0f3             0.1s
 => => naming to docker.io/library/mi-app-nodejs:1.0                                                               0.0s
 => => unpacking to docker.io/library/mi-app-nodejs:1.0                                                            0.0s
```

```
REPOSITORY      TAG       IMAGE ID       CREATED          SIZE
mi-app-nodejs   single    9e1cda8e553e   35 minutes ago   203MB
mi-app-nodejs   1.0       45d681bff2a6   2 hours ago      205MB
```
---



## Parte 2: Ejecutar el Container

### Comandos

```bash
# Ejecutar en segundo plano con mapeo de puerto
docker run -d -p 3000:3000 --name mi-app-container mi-app-nodejs:1.0

# Verificar que está corriendo
docker ps

# Ver logs
docker logs mi-app-container
```

### Salida Esperada

```
CONTAINER ID   IMAGE          COMMAND                  CREATED       STATUS                   PORTS                                         NAMES
daa071716fd6   48811550162c   "docker-entrypoint.s…"   2 hours ago   Up 2 hours (unhealthy)   0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp   mi-app-container

```

```
Server running on port 3000
Environment: production
```

---

## Parte 3: Probar la API

### Endpoint raíz

```bash
curl http://localhost:3000/
```

**Respuesta:**
```json
{"message":"Hello from Node.js + Express!","version":"1.0.0","timestamp":"2025-11-01T03:00:56.828Z"}
```

### Endpoint de salud

```bash
curl http://localhost:3000/health
```

**Respuesta:**
```json
{"status":"UP","uptime":7282.119299892,"timestamp":"2025-11-01T03:01:20.642Z"}
```

### Endpoint de usuarios

```bash
    curl http://localhost:3000/api/users
```

**Respuesta:**
```json
{"users":[{"id":1,"name":"Juan Pérez","email":"juan@example.com"},{"id":2,"name":"María García","email":"maria@example.com"},{"id":3,"name":"Carlos López","email":"carlos@example.com"}]}
```

### Usuario específico

```bash
curl http://localhost:3000/api/users/1
```

**Respuesta:**
```json
{"id":1,"name":"Juan Pérez","email":"juan@example.com"}
```

---

## Parte 4: Inspeccionar el Container

### Ver detalles de la imagen

```bash
# Ver capas de la imagen
docker history  mi-app-nodejs:1.0
```

**Salida esperada:**
```
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
45d681bff2a6   2 hours ago    CMD ["node" "app.js"]                           0B        buildkit.dockerfile.v0
<missing>      2 hours ago    HEALTHCHECK &{["CMD-SHELL" "node -e \"requir…   0B        buildkit.dockerfile.v0
<missing>      2 hours ago    ENV NODE_ENV=production PORT=3000               0B        buildkit.dockerfile.v0
<missing>      2 hours ago    EXPOSE [3000/tcp]                               0B        buildkit.dockerfile.v0
<missing>      2 hours ago    USER nodejs                                     0B        buildkit.dockerfile.v0
<missing>      2 hours ago    RUN /bin/sh -c chown -R nodejs:nodejs /app #…   4.64MB    buildkit.dockerfile.v0
<missing>      2 hours ago    COPY /app/app.js ./ # buildkit                  12.3kB    buildkit.dockerfile.v0
<missing>      2 hours ago    RUN /bin/sh -c npm install --only=production…   15.7MB    buildkit.dockerfile.v0
<missing>      8 days ago     COPY package*.json ./ # buildkit                12.3kB    buildkit.dockerfile.v0
<missing>      8 days ago     WORKDIR /app                                    8.19kB    buildkit.dockerfile.v0
<missing>      8 days ago     RUN /bin/sh -c addgroup -g 1001 -S nodejs &&…   41kB      buildkit.dockerfile.v0
<missing>      7 months ago   CMD ["node"]                                    0B        buildkit.dockerfile.v0
<missing>      7 months ago   ENTRYPOINT ["docker-entrypoint.sh"]             0B        buildkit.dockerfile.v0
<missing>      7 months ago   COPY docker-entrypoint.sh /usr/local/bin/ # …   20.5kB    buildkit.dockerfile.v0
<missing>      7 months ago   RUN /bin/sh -c apk add --no-cache --virtual …   5.47MB    buildkit.dockerfile.v0
<missing>      7 months ago   ENV YARN_VERSION=1.22.22                        0B        buildkit.dockerfile.v0
<missing>      7 months ago   RUN /bin/sh -c addgroup -g 1000 node     && …   122MB     buildkit.dockerfile.v0
<missing>      7 months ago   ENV NODE_VERSION=18.20.8                        0B        buildkit.dockerfile.v0
<missing>      8 months ago   CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      8 months ago   ADD alpine-minirootfs-3.21.3-x86_64.tar.gz /…   8.5MB     buildkit.dockerfile.v0

```

```bash
# Inspeccionar metadata
docker inspect  mi-app-nodejs:1.0
```

**Salida esperada:**
```
[
    {
        "Id": "sha256:45d681bff2a67ad7b07a0c7208142b26f66631e667a1fb6aa3d89699f554b0f3",
        "RepoTags": [
            "mi-app-nodejs:1.0"
        ],
        "RepoDigests": [
            "mi-app-nodejs@sha256:45d681bff2a67ad7b07a0c7208142b26f66631e667a1fb6aa3d89699f554b0f3"
        ],
        "Parent": "",
        "Comment": "buildkit.dockerfile.v0",
        "Created": "2025-11-01T01:02:45.427079955Z",
        "DockerVersion": "",
        "Author": "",
        "Architecture": "amd64",
        "Os": "linux",
        "Size": 48604371,
        "GraphDriver": {
            "Data": null,
            "Name": "overlayfs"
        },
        "RootFS": {
            "Type": "layers",
            "Layers": [
                "sha256:08000c18d16dadf9553d747a58cf44023423a9ab010aab96cf263d2216b8b350",
                "sha256:0b1f26057bd0491a50f56fd7f2983bd3ad478511f12fff2b361a97c50cb5828b",
                "sha256:f3b40b0cdb1caad1db11b8589c814f85b3e69f3ed33f64a686e465e74a47c9f0",
                "sha256:82140d9a70a706b719632fec8e4d083419fc62159f94afec80dcabc52e0ed0d2",
                "sha256:1c66bcfaa8d8927fc9b800e3b7d0fde8a03ae57c722fa009749ed911f4f85f1c",
                "sha256:fad7a68ced267165fe98279ef797128bb42ab3cb64ce625fb4abba0521e7fdbb",
                "sha256:87061a0fa4adad66db5fd58691cd597cf0ed81b4afef8264efa02e84dd924405",
                "sha256:846100cbb8e811c8f8b20246894c524ad3bd13c84ce331b7ef60a8f399db3ea8",
                "sha256:f7ac528d9aa78dd4cf13b7e14f6961e5f9ad3af2d6c30d24111e83cb41d6ab83",
                "sha256:982bb772c166baff104affe9dfd3f6e99fc8df286aaac0b7431f3d7694638003"
            ]
        },
        "Metadata": {
            "LastTagTime": "2025-11-01T02:53:36.939194905Z"
        },
        "Descriptor": {
            "mediaType": "application/vnd.oci.image.index.v1+json",
            "digest": "sha256:45d681bff2a67ad7b07a0c7208142b26f66631e667a1fb6aa3d89699f554b0f3",
            "size": 856
        },
        "Config": {
            "ArgsEscaped": true,
            "Cmd": [
                "node",
                "app.js"
            ],
            "Entrypoint": [
                "docker-entrypoint.sh"
            ],
            "Env": [
                "PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
                "NODE_VERSION=18.20.8",
                "YARN_VERSION=1.22.22",
                "NODE_ENV=production",
                "PORT=3000"
            ],
            "ExposedPorts": {
                "3000/tcp": {}
            },
            "Healthcheck": {
                "Interval": 30000000000,
                "Retries": 3,
                "StartPeriod": 5000000000,
                "Test": [
                    "CMD-SHELL",
                    "node -e \"require('http').get('http://localhost:3000/health', (r) =\u003e {process.exit(r.statusCode === 200 ? 0 : 1)})\""
                ],
                "Timeout": 3000000000
            },
            "Labels": null,
            "OnBuild": null,
            "User": "nodejs",
            "Volumes": null,
            "WorkingDir": "/app"
        }
    }
]
```


### Verificar usuario no-root

```bash
# Ejecutar comando dentro del container
docker exec  mi-app-container whoami
```

**Salida esperada:**
```
nodejs
```

### Verificar healthcheck

```bash
# Ver estado de salud

docker inspect mi-app-container | findstr "Health"

---

## Parte 5: Comparación con Build Sin Multi-Stage

### Crear Dockerfile sin multi-stage

Crea un archivo `Dockerfile.single`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "app.js"]
```

### Construir y comparar

```bash
# Build sin multi-stage
docker build -f Dockerfile.single -t mi-app-nodejs:single .

# Comparar tamaños
docker images | findstr mi-app-nodejs
```

**Salida esperada:**
```
mi-app-nodejs           single    76d5fccac6f1   About an hour ago   203MB
mi-app-nodejs           1.0       45d681bff2a6   2 hours ago         205MB
```

**Diferencia:** ~2MB más pequeña con multi-stage (no incluye devDependencies)

---


## Limpieza

```bash
# Detener y eliminar container
docker stop mi-app-container
docker rm mi-app-container

# Eliminar imágenes
docker rmi mi-app-nodejs :1.0
docker rmi mi-app-nodejs :single
```


**Salida esperada:**
```
mi-app-nodejs           single    76d5fccac6f1   About an hour ago   203MB
mi-app-nodejs           1.0       45d681bff2a6   2 hours ago         205MB
```

```bash
# docker histori
docker stop mi-app-container
docker rm mi-app-container

# Eliminar imágenes
docker rmi mi-app-nodejs :1.0
docker rmi mi-app-nodejs :single
```


![Docker Images](screenshots/docker-images.JPG)
![Docker Build](screenshots/docker-build.JPG)
![Docker Login](screenshots/docker-login.JPG)
![Docker Login](screenshots/comparison-sizes.JPG)