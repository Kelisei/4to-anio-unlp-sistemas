# 05 — CGROUPS, NAMESPACES Y CONTENEDORES

## IDEA CENTRAL

Un contenedor no es una VM: es un conjunto de procesos **aislados** con **namespaces** (qué ven) y **limitados** con **cgroups** (cuánto consumen), compartiendo el kernel del host. `chroot` fue el abuelo de todo esto, pero solo aísla el filesystem.

## 5.1 CHROOT

`chroot` cambia el `/` aparente de un proceso y sus hijos.

```bash
chroot /nuevo/root /bin/bash
```

**Sirve para:** aislar aplicaciones, probar dependencias, recuperar sistemas.

**No sirve para:** aislar procesos, usuarios, red o dispositivos; tampoco limita CPU/memoria.

**Puntos débiles:** si el proceso es root puede escapar (montar/remontar); `/proc` y `/dev` mal configurados filtran información del host.

**Práctica:** copiar `bash` y sus librerías (`ldd`) dentro del nuevo root. `pwd` muestra `/` aunque físicamente estés en `/root/sobash`.

## 5.2 CGROUPS

Característica del kernel que agrupa procesos en una jerarquía y permite **limitar, medir, priorizar y controlar** recursos: CPU, memoria, E/S, PIDs, etc.

### v1 vs v2

| | v1 | v2 |
|---|---|---|
| Jerarquía | Varias, una por controlador | Única y unificada |
| Montaje | Controladores separados | No se montan por separado |
| Procesos | Un cgroup por jerarquía | Solo en hojas (sin procesos en nodos internos) |
| Ubicación típica | `/sys/fs/cgroup/<controlador>/` | `/sys/fs/cgroup/` |
| Controladores | Más, incluye `net_cls`/`net_prio` | Más simple; sin `net_cls`/`net_prio` |
| Herramientas | `cgcreate`, `libcgroup` | Pseudo-filesystem directo |

> **Corrección al PDF:** en v2 la ruta estándar es `/sys/fs/cgroup/cgroup.controllers`, **no** `/sys/fs/cgroup/unified/...`. `/sys/fs/cgroup/unified/` es el punto de montaje de v2 en un sistema **híbrido** (v1 + v2), no la ubicación universal.

**Reglas de jerarquía (v1):**

- Una jerarquía puede tener uno o más subsistemas.
- Un subsistema puede estar asociado a **una sola** jerarquía.
- Un proceso está en un solo cgroup por jerarquía.
- Los hijos heredan el cgroup del padre.

> **Corrección al PDF:** la regla no es “un subsistema no puede estar en más de una jerarquía si esas jerarquías tienen subsistemas distintos”. La regla es simple: **cada subsistema se asocia como máximo a una jerarquía**.

**Controladores comunes:**

| Controlador | Limita |
|---|---|
| `cpu` | Peso/tiempo de CPU |
| `memory` | RAM y swap |
| `io` / `blkio` | Ancho de banda de disco |
| `pids` | Cantidad de procesos |
| `net_prio` (v1) | Prioridad de tráfico de red |

### Limitar CPU: el ejemplo correcto

> **Corrección al PDF:** `echo 307 > cpu.shares` **no** limita al 30 %. `cpu.shares` es un **peso relativo** (default 1024) que se reparte cuando hay contención; no es un techo.

**v1 — 30 % de un CPU:**

```bash
echo 100000 > /sys/fs/cgroup/cpu/mi_grupo/cpu.cfs_period_us
echo 30000  > /sys/fs/cgroup/cpu/mi_grupo/cpu.cfs_quota_us
```

**v2 — 30 % de un CPU:**

```bash
echo "30000 100000" > /sys/fs/cgroup/mi_grupo/cpu.max
```

**Asignar un proceso (v1):**

```bash
echo $$ > /sys/fs/cgroup/cpu/mi_grupo/cgroup.procs
```

**Archivos clave:**

- v1: `cpu.shares`, `cpu.cfs_quota_us`, `cpu.cfs_period_us`, `memory.limit_in_bytes`, `cgroup.procs`, `tasks`, `blkio.weight`.
- v2: `cgroup.controllers`, `cgroup.subtree_control`, `cgroup.events`, `cpu.max`, `memory.max`, `memory.high`, `cgroup.procs`.

**Forzar v1 (legado):**

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet systemd.unified_cgroup_hierarchy=0"
sudo update-grub && reboot
```

**Casos de uso:** contenedores, servicios críticos, evitar DoS, systemd.

## 5.3 NAMESPACES

Un namespace envuelve un recurso global para que los procesos de adentro vean **su propia instancia**. Aíslan lo que un proceso **puede ver** (y por lo tanto usar).

- Un proceso puede estar en un namespace de cada tipo.
- Un namespace se destruye cuando muere/lo abandona el último proceso.
- Se crean con flags como `CLONE_NEWPID` en `clone()` o `unshare()`.

| Namespace | Aísla |
|---|---|
| PID | IDs de procesos; árboles de procesos anidados |
| Network | Interfaces, puertos, rutas, firewall |
| Mount | Puntos de montaje y vista del filesystem |
| UTS | Hostname y nombre de dominio |
| IPC | Comunicación IPC de System V/POSIX |
| User | UIDs/GIDs (incluido root dentro del namespace) |
| Cgroup | Vista de la jerarquía de cgroups |

**Práctica:**

```bash
unshare --pid --fork --mount-proc sh
ps aux     # solo ve los procesos del namespace; sh es PID 1
```

`--mount-proc` es clave: sin eso, `/proc` sigue siendo el del host y `ps` muestra todo.

```bash
ls -l /proc/$$/ns   # namespaces del proceso actual
lsns                # todos los namespaces del sistema
unshare --uts sh    # hostname aislado
hostname nuevo_nombre
```

## 5.4 CONTENEDORES

Tecnología de virtualización **a nivel de SO**: varios conjuntos de procesos aislados en un mismo host, compartiendo el **mismo kernel**.

- Por fuera son procesos normales; por dentro parecen una máquina.
- No necesitan hypervisor.
- **No** pueden correr un kernel distinto al del host.
- Tipos: de SO (LXC, BSD Jails, Solaris Zones) o de aplicación (Docker, Podman).
- Características: autocontenidos, aislados, independientes, portables.

Un proceso dentro de un contenedor tiene **dos IDs**: uno dentro del namespace PID y otro en el host.

## TRAMPAS

- Contenedor = aislamiento con namespaces + límites con cgroups + rootfs; **no** es una VM.
- `chroot` solo aísla filesystem.
- `cpu.shares` = peso, no porcentaje.
- v2: una sola jerarquía; procesos solo en hojas.
- Namespace ≠ cgroup: ver ≠ consumir.
- Sin `--mount-proc`, el namespace PID muestra el `/proc` del host.
