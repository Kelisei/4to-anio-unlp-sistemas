# 09 — ERRORES CORREGIDOS DEL PDF ORIGINAL

El PDF “Resumen del Resumen de SO” tiene varias imprecisiones que arrastran errores conceptuales. Estas son las correcciones aplicadas en este resumen. No cambian el temario: cambian la respuesta que conviene dar.

| # | El PDF decía | Lo correcto | Tema |
|---:|---|---|---|
| 1 | “Proceso: unidad básica de utilización de CPU.” | El **thread** es la unidad de utilización de CPU; el proceso es la unidad de propiedad de recursos. | Threads |
| 2 | “El de Linux es Monolítico Híbrido porque permite módulos.” | Linux es **monolítico modular**. Los módulos cargables no lo convierten en híbrido; híbridos son Windows NT o XNU. | Kernel |
| 3 | Al entrar a un proceso de usuario, el bit “se pone en modo usuario mediante una interrupción”. | La entrada al kernel es por interrupción/trap; la **vuelta a usuario** es por retorno (`iret`/`sysret`). | Kernel |
| 4 | “initrd-tools: herramientas para crear discos RAM”; initramfs como “disco RAM”. | initramfs es un archivo **cpio comprimido** que se descomprime en un `tmpfs`; no es un disco. | Kernel |
| 5 | “Para todas las System Calls se utiliza la misma interrupción.” | En x86-64 se usa la instrucción **`syscall`**; en 32 bits, `int 0x80`/`sysenter`. Lo común es el número de syscall, no la interrupción. | Syscalls |
| 6 | `SYSCALL_DEFINE` “se registra automáticamente en la tabla”. | Define la función; hay que **agregar la entrada** en `syscall_64.tbl` (y recompilar). | Syscalls |
| 7 | Los archivos de `/dev` de bloque/caracteres “son un tipo de driver”. | Son **archivos especiales** (interfaz de usuario); el driver está en el kernel y se elige por major/minor. | Syscalls |
| 8 | La tabla “Proceso vs Hilo” describe el comportamiento de **ULT** como si fuera el de todos los hilos. | En **KLT** el kernel crea, planifica y destruye; en ULT lo hace la biblioteca. Hay que separar ULT/KLT. | Threads |

<div class="pagebreak"></div>

| # | El PDF decía | Lo correcto | Tema |
|---:|---|---|---|
| 9 | “Sincronización de Procesos” como ventaja de los threads. | La ventaja es **compartir recursos/comunicarse**; al compartir memoria, la sincronización es una **exigencia**, no una ventaja. | Threads |
| 10 | “Trap and emulate requiere soporte hardware (VT-x/AMD-V).” | Es la técnica clásica; **no requiere** hardware. En x86 hizo falta VT-x/AMD-V (o traducción binaria/paravirtualización) porque había instrucciones sensibles no privilegiadas. | Virtualización |
| 11 | El hypervisor Tipo 1 “debe tener asistencia de hardware **siempre**”. | No: Xen PV y la traducción binaria funcionan sin VT-x/AMD-V. La asistencia es para rendimiento/compatibilidad. | Virtualización |
| 12 | En Tipo 1, “cada VM se ejecuta como un proceso de usuario en modo usuario (Ring 3)”. | Eso describe mejor al Tipo 2. En Tipo 1 el guest corre **de-privileged** (con VT-x, VMX non-root ring 0), controlado por el VMM. | Virtualización |
| 13 | “Las instrucciones sensibles deben ejecutarse en modo kernel.” | Ser **sensible** ≠ ser **privilegiada**. Sensible = afecta/observa estado privilegiado. Para trap-and-emulate, las sensibles deben ser un subconjunto de las privilegiadas. | Virtualización |
| 14 | La virtualización completa “emula la totalidad del hardware”. | Puede usar **traducción binaria** o **asistencia de hardware**; no necesariamente emula todo, y puede ser rápida. | Virtualización |
| 15 | La traducción binaria traduce “las instrucciones privilegiadas”. | Traduce **bloques de código** del guest y reemplaza las instrucciones conflictivas; no solo las privilegiadas. | Virtualización |
| 16 | `echo 307 > cpu.shares` limita la CPU al 30 %. | `cpu.shares` es un **peso relativo** (default 1024), no un porcentaje. Para 30 %: `cpu.cfs_quota_us=30000` + `cpu.cfs_period_us=100000` (v1) o `cpu.max="30000 100000"` (v2). | cgroups |
| 17 | La ruta de cgroups v2 es `/sys/fs/cgroup/unified/`. | En un sistema v2 puro es **`/sys/fs/cgroup/`**; `unified/` es el montaje de v2 en un esquema híbrido. | cgroups |

<div class="pagebreak"></div>

| # | El PDF decía | Lo correcto | Tema |
|---:|---|---|---|
| 18 | Regla v1: “un subsistema no puede estar en más de una jerarquía si esas jerarquías tienen subsistemas distintos”. | La regla es: **cada subsistema se asocia como máximo a una jerarquía**. | cgroups |
| 19 | En Docker, “solo la última capa es R/W”; las demás son de solo lectura. | **Todas las capas de la imagen son de solo lectura**. El contenedor agrega **una capa escribible nueva** arriba. | Docker |
| 20 | `expose` “expone puertos solo para otros contenedores de la misma red”. | `expose` es **metadata/documentación**; no publica al host ni restringe el acceso. El acceso lo define la red. | Docker |
| 21 | ASLR valor `2` randomiza “data”; no menciona heap. | `1` randomiza stack, VDSO, shared memory y **data**; `2` **agrega heap**. | Seguridad |
| 22 | “Todos los contenedores de un pod comparten red, IPC y **PID**.” | Comparten red, IPC y UTS; **PID es opcional** (`shareProcessNamespace`/`--share pid`). | Pods |
| 23 | `MemoryMax` “termina el servicio” si se pasa. | El kernel mata procesos del cgroup por **OOM**; systemd puede reiniciar el servicio según la política. | systemd |
| 24 | `docker run ... –name mi-aplicacion` (guion tipográfico). | El flag correcto es **`--name`**. | Docker |
| 25 | YAML = “Yet Another Markup Language”. | Nombre actual: **“YAML Ain't Markup Language”**; “Yet Another Markup Language” es el histórico. | Compose |

## Cómo leer esta tabla

- Si el PDF y este resumen dicen cosas distintas, **quedate con este resumen**.
- Si el docente corrigió algo en clase, gana el docente.
- Las correcciones 10–15 son las más importantes para un final de virtualización; las 16–18, para cgroups; la 1 y la 8, para threads.
