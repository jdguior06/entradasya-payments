# payments en Docker

Imagen de **payments** (pagos simulados, interno), puerto **3004**. Todavía sin Docker Compose: un contenedor a la vez, que usa lo que corre en tu PC.

Necesita: PostgreSQL (`payments_db`) en tu PC.

## 1. Construir la imagen

```powershell
docker build -t entradasya-payments .
```

El `Dockerfile` tiene dos etapas: **build** instala todas las dependencias y compila TypeScript; la imagen final copia solo `dist/`, `node_modules`, `prisma/` y corre con el usuario `node` (sin privilegios). El `.dockerignore` deja fuera `node_modules`, `.env`, llaves y `dist` de tu PC.

## 2. Variables de entorno

```powershell
Copy-Item docker.env.example docker.env
```

`docker.env` es igual que `.env.example`, pero con `host.docker.internal` en lugar de `localhost` (dentro del contenedor, `localhost` es el propio contenedor) y las rutas de las llaves y carpetas dentro de la imagen. `docker.env` no se sube a git.

## 3. Ejecutar

Detén antes el payments que corre con `dev.ps1` (o con `npm run start:dev`): usan el mismo puerto.

```powershell
docker run -d --name payments -p 3004:3004 --env-file docker.env entradasya-payments
```

- `-d`: en segundo plano · `--name payments`: nombre del contenedor · `-p 3004:3004`: publica el puerto en tu PC.
- `--env-file docker.env`: las variables del paso 2.

Al arrancar, el contenedor aplica las migraciones pendientes (`prisma migrate deploy`) y después inicia el servicio. Si la base ya está migrada no hace nada. Para saltarlo: `-e MIGRAR=false`.

## 4. Comprobar

```powershell
docker ps                                  # STATUS: Up … (healthy)
docker logs -f payments                         # logs del servicio (Ctrl+C para salir)
curl.exe http://localhost:3004/health
```

## 5. Detener y borrar

```powershell
docker stop payments
docker rm payments
```

> En Linux (sin Docker Desktop) agrega `--add-host=host.docker.internal:host-gateway` al `docker run`.
