# 07 — COMPOSE, PODMAN Y ORQUESTACIÓN

## IDEA CENTRAL

Docker solo no alcanza cuando la aplicación tiene varios servicios. **Compose** describe el conjunto en YAML; **Podman** ofrece containers/pods sin daemon; un **orquestador** administra muchos nodos, servicios y réplicas.

## 7.1 DOCKER COMPOSE

Herramienta para correr aplicaciones **multi-contenedor**.

```bash
docker compose up -d
```

- `-d`: background.
- Versiones viejas usaban `docker-compose`.
- Define política de reinicio, dependencias de arranque, imágenes construidas por Dockerfile.
- Por defecto crea una red para el proyecto; se pueden definir redes propias.

**Compose vs Dockerfile:**

| Archivo | Define |
|---|---|
| Dockerfile | Cómo **construir** una imagen. |
| Compose | Cómo **ejecutar** uno o más contenedores a partir de imágenes. |

**YAML:** formato de serialización legible. Su nombre actual es “YAML Ain't Markup Language” (antes “Yet Another Markup Language”).

## 7.2 ARCHIVO COMPOSE

| Clave | Para qué |
|---|---|
| `services` | Contenedores/servicios de la app. |
| `build` | Construir imagen desde un Dockerfile. |
| `image` | Imagen a usar. |
| `volumes` | Persistencia/montajes. |
| `restart` | Política de reinicio. |
| `depends_on` | Orden de arranque. |
| `environment` | Variables de entorno. |
| `ports` | Mapeo host:contenedor. |
| `expose` | Documenta puertos internos (no publica). |
| `networks` | Redes del servicio. |

**`depends_on`:** garantiza el **orden de arranque**, no que el servicio esté **listo**. Para eso: `healthcheck` + `depends_on` con condición + lógica de espera (`wait-for-it`, `dockerize`).

## 7.3 COMANDOS DE COMPOSE

| Comando | Qué hace |
|---|---|
| `docker compose create` | Crea sin iniciar. |
| `docker compose up` | Crea e inicia. |
| `docker compose stop` | Detiene sin borrar. |
| `docker compose down` | Detiene y borra contenedores, redes y volúmenes anónimos. |
| `docker compose down -v` | Además borra los volúmenes nombrados del proyecto. |
| `docker compose run` | Contenedor temporal para un servicio. |
| `docker compose exec` | Comando dentro de un contenedor en ejecución. |
| `docker compose ps` | Estado de los servicios. |
| `docker compose logs` | Logs. |

## 7.4 PODMAN

Motor de contenedores **daemonless** y compatible con OCI.

- No necesita `dockerd`.
- Soporta **rootless** (sin root).
- Comandos muy parecidos a Docker (`podman build`, `podman run`, `podman compose`).
- Usa `libpod` para el ciclo de vida y runtimes como `runc`/`crun`.
- Maneja **pods**.

## 7.5 PODS

Un **pod** agrupa uno o más contenedores que comparten recursos.

- Comparten **red** (misma IP y espacio de puertos), **IPC** y **UTS**.
- El namespace de **PID es opcional**: en Kubernetes no se comparte por defecto (`shareProcessNamespace: false`); en Podman se agrega con `--share pid`.
- Incluye un contenedor **infra/pause** que mantiene abiertos los namespaces.
- Se puede crear un pod vacío y agregar contenedores después.
- Ideal para app + proxy, o app + sidecar.

> **Corrección al PDF:** el original dice que todos los contenedores del pod comparten “red, IPC y PID”. PID **no** se comparte siempre. Lo obligatorio es red/IPC/UTS (y el espacio de puertos); PID es configurable.

## 7.6 ORQUESTACIÓN

Un **orquestador** administra contenedores en un **cluster** (grupo de nodos).

| Concepto | Idea |
|---|---|
| Aprovisionar/desplegar | Crear y distribuir servicios. |
| Escalar | Aumentar/disminuir réplicas según carga. |
| Service discovery | Encontrar otros servicios por nombre/IP. |
| Routing | Llevar paquetes entre servicios en distintos nodos. |
| Load balancing | Repartir carga entre réplicas. |
| Nodos manager | Administran el cluster. |
| Nodos worker | Ejecutan las aplicaciones. |
| Declarativo | Describís el estado deseado; el orquestador converge. |

Ejemplos: Kubernetes, Docker Swarm, Nomad.

## TRAMPAS

- Compose describe ejecución; Dockerfile, construcción.
- `depends_on` no espera readiness.
- `down -v` borra volúmenes nombrados: cuidado.
- Pod ≠ suma de contenedores sueltos: comparten red/IPC/UTS.
- PID en pods es opcional.
- Orquestador = cluster + estado deseado + scheduling.
