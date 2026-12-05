# 01 — KERNEL

## IDEA CENTRAL

El **SO** es el software que media entre los programas y el hardware. El **kernel** es la parte del SO que queda en memoria principal y ejecuta los servicios esenciales en **modo supervisor**. Un proceso de usuario no toca el hardware directamente: pide una **syscall** y el kernel decide.

## 1.1 QUÉ ES UN SO

Dos miradas:

| Perspectiva | Qué hace |
|---|---|
| Usuario | Oculta el hardware y da abstracciones cómodas (archivos, procesos, sockets). |
| Administración de recursos | Reparte CPU, memoria, E/S y dispositivos entre procesos; multiplexa en tiempo y espacio. |

**Objetivos:** comodidad, eficiencia y evolución (agregar funciones sin romper lo anterior).

## 1.2 KERNEL

Parte que queda en memoria y administra los recursos. Servicios esenciales:

- Manejo de memoria.
- Manejo de CPU y planificación.
- Administración de procesos.
- Comunicación y concurrencia.
- Gestión de E/S.
- Interfaz de **llamadas al sistema**.

El kernel corre en **modo supervisor**; los procesos, en **modo usuario**. Linux usa una interfaz de syscalls y reparte el código en subsistemas mantenidos por responsables que aceptan o rechazan parches.

## 1.3 TIPOS DE KERNEL

| Tipo | Idea |
|---|---|
| Monolítico | Todos los servicios del SO en un bloque que corre en modo supervisor. |
| Microkernel | Mínimo código en modo supervisor; el resto corre en espacio de usuario. |
| Híbrido | Mezcla de monolítico y microkernel (Windows NT, XNU/macOS). |
| Exokernel | Da acceso casi directo al hardware; las políticas quedan en bibliotecas de usuario. |
| Tiempo real | Garantiza plazos de respuesta (RTOS). |

> **Corrección al PDF:** Linux **no** es “monolítico híbrido” por tener módulos. Es **monolítico modular**: la base es monolítica, pero acepta módulos cargables en caliente. Los módulos no lo convierten en híbrido.

## 1.4 APOYO DEL HARDWARE

Sin ayuda del hardware, el kernel no podría mandar:

- **Interrupción de clock**: evita que un proceso se apropie de la CPU para siempre.
- **Protección de memoria**: límites por proceso (clásicamente registros base y límite; hoy, paginación).
- **Modos de ejecución**: un bit en la CPU indica usuario o supervisor. Las instrucciones privilegiadas solo corren en supervisor.

> **Corrección al PDF:** el pasaje de supervisor a usuario no se hace “mediante una interrupción”. Se hace al **retornar** de la interrupción/syscall con `iret`/`sysret` (según arquitectura). La interrupción/trap es la que entra al kernel; el retorno es el que vuelve a usuario.

## 1.5 MÓDULOS

Un módulo es código que se carga o descarga del kernel **bajo demanda**, sin reiniciar. Todo el código del módulo corre en modo kernel.

**Ventajas frente a compilarlo built-in:**

- Flexibilidad: se carga solo si se usa.
- Actualización sin reinicio.
- Kernel base más chico.
- Depuración más simple.
- Ideal para hardware opcional.

**Comandos y macros:**

| Elemento | Para qué |
|---|---|
| `lsmod` | Lista módulos cargados. |
| `modprobe` | Carga/descarga resolviendo dependencias. |
| `dmesg` | Mensajes del kernel (carga, errores). |
| `module_init(fn)` | Se ejecuta al cargar: registra dispositivos, pide recursos. |
| `module_exit(fn)` | Se ejecuta al descargar: libera recursos. |
| `/lib/modules/<ver>/modules.dep` | Dependencias entre módulos. |
| `/proc/modules` | Vista de los módulos cargados. |

**Parche:** archivo `diff` que aplica cambios sobre una versión base del kernel.

## 1.6 COMPILAR EL KERNEL

**¿Por qué?** Soportar hardware nuevo, agregar funcionalidad (filesystems), optimizar, adaptar al equipo, corregir bugs.

**Herramientas:** `gcc`, `make`, `binutils`, `libc6` (headers), `ncurses` (para `menuconfig`), herramientas de initramfs.

**Pasos:**

1. Obtener el código fuente.
2. Preparar el árbol de fuentes.
3. Configurar: `make menuconfig` (o `config`, `xconfig`).
4. Compilar e instalar módulos: `make -jN` y `make modules_install`.
5. Instalar el kernel: `make install`.
6. Crear el **initramfs**.
7. Actualizar el gestor de arranque (GRUB): `update-grub`.
8. Reiniciar y probar.

**Configuradores:**

| Comando | Interfaz | Cuándo |
|---|---|---|
| `make config` | Texto secuencial | Último recurso, sin dependencias. |
| `make xconfig` | Gráfica (X11) | Escritorio con entorno gráfico. |
| `make menuconfig` | Texto con menús (ncurses) | Servidores y terminal. |

**Otros comandos:** `make clean` (borra generados), `make modules` (obsoleto: solo módulos), `make modules_install`, `make install`.

## 1.7 INITRAMFS Y GRUB

**initramfs:** imagen comprimida que se carga en RAM al arrancar. Contiene lo mínimo para montar la raíz real:

- Drivers de disco (SATA/SCSI/NVMe).
- Módulo del filesystem raíz (ext4, etc.).
- Soporte de LVM/cifrado (`dm-mod`, `dm-crypt`).
- Shell, `mount`, `modprobe`, scripts de arranque.

> **Corrección al PDF:** initramfs **no es un “disco RAM”**: es un archivo cpio comprimido que se descomprime en un `tmpfs`. `initrd-tools` es legado.

**GRUB:** hay que regenerar la configuración (`update-grub`) para que detecte el kernel nuevo. No siempre lo detecta solo.

## TRAMPAS

- Kernel en supervisor, procesos en usuario.
- Syscall = frontera; sin syscall no hay acceso directo al hardware.
- Monolítico modular ≠ híbrido.
- `make install` no actualiza GRUB por arte de magia.
- initramfs contiene lo justo para llegar a la raíz; si falta el driver del disco, no bootea.
