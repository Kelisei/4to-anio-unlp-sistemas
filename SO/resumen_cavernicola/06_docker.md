# 06 — DOCKER

## IDEA CENTRAL

Docker empaqueta una aplicación con sus dependencias en una **imagen** y la ejecuta como **contenedor**: procesos aislados con namespaces, limitados con cgroups y con un filesystem por capas. Todo comparte el kernel del host.

## 6.1 COMPONENTES

| Componente | Rol |
|---|---|
| `dockerd` | Daemon: crea/ejecuta/monitorea contenedores y construye imágenes. |
| API | Interfaz para que los clientes hablen con el daemon. |
| CLI (`docker`) | Cliente de línea de comandos. |

## 6.2 CÓMO AÍSLA

- **Namespaces:** espacio aislado por contenedor (PID, net, IPC, mnt, UTS, user).
- **Cgroups:** límites opcionales de CPU, memoria, E/S, PIDs.
- **Union filesystem:** apila capas de solo lectura y una capa escribible por contenedor.

> **Corrección al PDF:** no es que “solo la última capa de la imagen sea R/W”. **Todas las capas de la imagen son de solo lectura**. Al crear el contenedor se agrega **una capa escribible nueva** arriba; esa capa es del contenedor, no de la imagen. Al borrar el contenedor se borra esa capa; las de la imagen quedan.

## 6.3 RED

Por defecto Docker crea el bridge `docker0` con la subred **172.17.0.0/16**.

- IPs útiles: `172.17.0.1` a `172.17.255.254`.
- Cada contenedor recibe una IP única al arrancar.
- Se pueden crear redes propias con `docker network create`.

Dos contenedores del mismo host no pueden publicar el mismo puerto en la misma IP.

## 6.4 IMAGEN, CONTENEDOR, REGISTRY

| Concepto | Qué es |
|---|---|
| Imagen | Plantilla de solo lectura con capas e instrucciones. |
| Contenedor | Instancia en ejecución de una imagen (con su capa escribible). |
| Registry | Almacén de imágenes (Docker Hub por defecto; público o privado). |

Una imagen puede generar muchos contenedores; cada uno es autónomo.

## 6.5 DOCKERFILE

Receta para construir una imagen.

```bash
docker build -t nginx-aplicacion:2025.01 .
docker run -d -p 80:80 --name mi-aplicacion nginx-aplicacion:2025.01
```

> **Corrección al PDF:** el ejemplo original usa `–name` (guion tipográfico). El flag correcto es `--name`.

## 6.6 ALMACENAMIENTO

| Opción | Dónde vive | Portabilidad |
|---|---|---|
| Volumen | Área administrada por Docker (`/var/lib/docker/volumes`) | Alta; recomendado para datos |
| Bind mount | Cualquier ruta del host | Baja; depende del filesystem del host |

Los bind mounts son más flexibles, pero cualquier proceso del host puede modificarlos.

## 6.7 NETWORKING

- Por defecto hay conectividad saliente.
- Se pueden definir redes y conectar varios contenedores; se ven por IP o por nombre (DNS interno de Docker).
- Un contenedor puede estar en varias redes.
- Para acceder desde fuera hay que **publicar** el puerto (`-p host:contenedor`).
- Los contenedores usan los DNS del host, salvo configuración explícita.

**`expose`:**

> **Corrección al PDF:** `expose` **no** “abre el puerto solo para otros contenedores”. Es documentación/metadata de la imagen: no publica el puerto al host, pero tampoco restringe el acceso. Cualquier contenedor en la misma red puede intentar conectarse al puerto, esté o no en `expose`.

## 6.8 COMANDOS BÁSICOS

| Comando | Qué hace |
|---|---|
| `docker pull <img>` | Baja una imagen del registry. |
| `docker run <img>` | Crea y ejecuta un contenedor. |
| `docker build -t nombre:tag .` | Construye una imagen desde el Dockerfile. |
| `docker ps` | Contenedores en ejecución (`-a` incluye detenidos). |
| `docker images` | Lista imágenes. |
| `docker logs <c>` | Logs del contenedor. |
| `docker exec -it <c> sh` | Entra a un contenedor en ejecución. |
| `docker stop/rm <c>` | Detiene/elimina. |

## TRAMPAS

- Imagen = solo lectura; contenedor = capa escribible.
- Contenedor ≠ VM: comparte kernel.
- `-p` publica; `expose` solo documenta.
- Volumen = datos persistentes; bind mount = ruta del host.
- `docker0` = bridge por defecto, 172.17.0.0/16.
- `--name`, con dos guiones.
