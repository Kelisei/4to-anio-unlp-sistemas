# 03 — THREADS

## IDEA CENTRAL

El **proceso** es la unidad de **propiedad de recursos**: tiene espacio de direcciones, archivos abiertos, etc. El **thread** (hilo) es la unidad de **utilización de CPU**: tiene su propio contexto, stack y estado, pero comparte la memoria y los recursos del proceso.

> **Corrección al PDF:** el PDF arranca diciendo “Proceso: unidad básica de utilización de CPU”. Eso corresponde al **thread**. El proceso es la unidad de propiedad de recursos; el thread, la unidad de scheduling/CPU.

## 3.1 PROCESO vs THREAD

| | Proceso | Thread |
|---|---|---|
| Espacio de direcciones | Propio | Compartido con el resto del proceso |
| Recursos | Dueño (archivos, memoria, señales) | Accede a los del proceso |
| Contexto | PCB + espacio de direcciones | Registros, PC, stack, TCB |
| Comunicación | IPC (pipes, sockets, memoria compartida) | Memoria compartida directa |
| Costo de creación | Alto | Bajo |
| Aislamiento | Fuerte | Débil: un thread puede romper a todos |

**Ventajas de usar threads:**

- Mejoran la **respuesta** (un thread atiende mientras otro espera E/S).
- **Comparten recursos** sin IPC pesada.
- Son **económicos** de crear/cambiar frente a procesos.
- Aprovechan **múltiples núcleos** (si el modelo lo permite).

> **Corrección al PDF:** “sincronización de procesos” no es una ventaja de los threads. Al compartir memoria, los threads **exigen** sincronización (mutex, semáforos); la ventaja es la comunicación/compartición, no la sincronización.

## 3.2 ESTRUCTURA DE UN THREAD

- Estado de ejecución (ejecutando, listo, bloqueado).
- Contexto de procesador (registros, PC, SP).
- Stack de usuario y stack de kernel.
- **TCB** (Thread Control Block).
- Acceso a memoria y recursos del proceso: código, datos, archivos abiertos, señales.

Los estados mínimos son **ejecución**, **listo** y **bloqueado**.

## 3.3 ULT vs KLT

### User Level Thread (ULT)

La biblioteca de threads, en modo usuario, crea, destruye y planifica. **El kernel no sabe que existen.**

**Ventajas:** cambio rápido (sin syscall), planificación propia, portabilidad, no requiere soporte del SO.

**Desventajas:** no hay paralelismo real en varios núcleos; si un thread hace `page fault` o una syscall bloqueante, se bloquea **todo el proceso**; un thread puede monopolizar la CPU del proceso.

### Kernel Level Thread (KLT)

El kernel gestiona todo: creación, planificación, destrucción, sincronización.

**Ventajas:** se pueden ejecutar threads del mismo proceso en distintos núcleos; si uno se bloquea, los demás siguen.

**Desventajas:** cada operación implica cambio de modo/syscall; más costo que ULT.

> **Corrección al PDF:** la tabla “Proceso vs Hilo” del original describe **ULT** (cambio sin SO, creación sin SO, planificación por el desarrollador) pero la presenta como si aplicara a **todos** los hilos. En KLT, crear/planificar/destruir lo hace el kernel. La comparación correcta es **ULT vs KLT**, no “hilo” genérico.

## 3.4 MODELOS DE MAPEO

| Modelo | Idea | Ejemplo / nota |
|---|---|---|
| 1:1 | Cada ULT tiene su KLT | Linux NPTL (`pthread`), buen paralelismo, más costo. |
| M:1 | Muchos ULT a un KLT | Bibliotecas verdes; si se bloquea uno, se bloquea todo. |
| M:N | Muchos ULT a varios KLT | Multiplexa; balance entre costo y bloqueo. |

## 3.5 SINCRONIZACIÓN

Para KLT (pthreads): mutex, variables condición, barreras, semáforos.

Para ULT: los mecanismos que provea la biblioteca (mutex/semáforos de la librería).

Regla: **toda memoria compartida necesita un acuerdo de acceso**. Si dos threads escriben lo mismo sin sincronizar, el resultado es una condición de carrera.

## 3.6 FORK, PTHREAD Y PTH

| Llamada | Qué crea | PID / TID | Memoria |
|---|---|---|---|
| `fork()` | Proceso nuevo | PID y TID propios | Copia (copy-on-write) |
| `pthread_create()` | KLT | Mismo PID/TGID; TID distinto | Compartida |
| `pth_create()` | ULT | Mismo PID y TID a nivel kernel; ID interno de la librería | Compartida |

- `fork()` en Linux termina usando `clone()` con flags de proceso.
- `pthread_create()` usa `clone()`/`clone3()` con `CLONE_VM` (misma memoria), `CLONE_THREAD` (mismo grupo de threads), entre otros.
- Un ULT no usa `clone()`: el kernel no lo ve como un thread.

## 3.7 IDs

| Función | Devuelve |
|---|---|
| `getpid()` | PID del proceso (igual para todos los threads del grupo). |
| `gettid()` | TID del thread a nivel kernel. |
| `pthread_self()` | ID POSIX del thread. |
| `pth_self()` | ID interno de la biblioteca ULT. |

## 3.8 CPU-BOUND vs IO-BOUND

- **CPU-bound:** conviene KLT/paralelismo real. ULT no mejora porque hay un solo hilo ejecutándose.
- **IO-bound:** ULT y KLT rinden parecido; mientras uno espera, otro puede avanzar.
- **Python (CPython):** el **GIL** permite un solo thread ejecutando bytecode a la vez; no acelera CPU-bound. Con free-threading (sin GIL) y KLT sí puede haber paralelismo real.

## TRAMPAS

- Thread = unidad de CPU; proceso = unidad de recursos.
- ULT: rápido, pero un bloqueo bloquea todo.
- KLT: paralelismo real, pero cada operación pasa por el kernel.
- `pthread` en Linux es 1:1.
- Memoria compartida sin sincronización = carrera.
- `getpid()` es igual para todos los threads; `gettid()` no.
