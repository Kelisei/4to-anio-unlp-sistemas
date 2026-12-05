# 02 — LLAMADAS AL SISTEMA (SYSCALLS)

## IDEA CENTRAL

La **syscall** es el mecanismo por el que un proceso de usuario pide un servicio al kernel. Es la única puerta controlada: cambia de modo usuario a supervisor, el kernel valida y ejecuta, y vuelve.

## 2.1 DEFINICIÓN

- El SO provee una **API** para pedir recursos (archivos, memoria, procesos, red).
- El SO actúa como servidor; los procesos son clientes.
- Define mecanismo, parámetros y valores de retorno.

Ejemplo clásico:

```c
count = read(fd, buffer, nbytes);
```

- `fd`: archivo (file descriptor).
- `buffer`: dónde guardar lo leído.
- `nbytes`: cuántos bytes leer.
- Retorno: bytes leídos, `0` en EOF o `-1` en error.

## 2.2 PASOS DE UNA SYSCALL

1. La libc recibe la llamada y arma los argumentos.
2. Pone el **número de syscall** en un registro y los argumentos en los registros que correspondan (en x86-64: `rax` para el número; `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9` para los argumentos).
3. Ejecuta la instrucción de entrada al kernel: `syscall` en x86-64; `int 0x80`/`sysenter` en x86 de 32 bits.
4. La CPU cambia a modo supervisor y salta al handler.
5. El dispatcher mira el número y ejecuta la syscall.
6. El kernel valida los parámetros (¡vienen del usuario!).
7. Se ejecuta el servicio y se retorna el resultado; se vuelve a modo usuario con `sysret`/`iret`.

> **Corrección al PDF:** “para todas las syscalls se usa la misma interrupción” es una simplificación vieja. En x86-64 se usa la instrucción `syscall`; en 32 bits, `int 0x80` o `sysenter`. Lo que sí es común es el **número** de syscall en un registro.

## 2.3 CATEGORÍAS

- Control de procesos (`fork`, `exec`, `wait`, `exit`).
- Manejo de archivos (`open`, `read`, `write`, `close`).
- Manejo de dispositivos (`ioctl`, `read`, `write`).
- Mantenimiento de información (`getpid`, `time`, `uname`).
- Comunicaciones (`socket`, `send`, `recv`, `pipe`).

## 2.4 LINUX

- Cada syscall tiene un **número**.
- Máximo **6 argumentos** en x86-64.
- Tablas: `arch/x86/entry/syscalls/syscall_64.tbl` y `syscall_32.tbl`.
- El dispatcher usa el número para encontrar la función.
- Agregar una syscall propia implica **agregar la entrada en la tabla**, además de definir la función.

**Validación de parámetros** (clave de seguridad):

- No asumir que los valores son correctos.
- Los punteros no pueden apuntar al espacio del kernel.
- Deben ser direcciones válidas del proceso que llamó.
- Para copiar entre usuario y kernel se usan `copy_from_user()`, `copy_to_user()`, `get_user()`, `put_user()`.

## 2.5 LIBC Y POSIX

- La **libc** es la API/librería que provee el SO en GNU/Linux.
- Corre en modo usuario; el wrapper hace la transición al kernel.
- POSIX define la interfaz común para portabilidad: programás contra la API, no contra el kernel.

**Macro `syscall`:** permite invocar una syscall por número sin el wrapper específico de la libc. Útil para syscalls sin wrapper, bajo nivel o pruebas.

**`SYSCALL_DEFINE`:** macro del kernel para **definir** una syscall.

> **Corrección al PDF:** `SYSCALL_DEFINE` no “registra automáticamente” la syscall en la tabla. Define la función; la entrada en `syscall_64.tbl` (y el consecuente rebuild) sigue siendo necesaria.

## 2.6 HERRAMIENTAS

| Herramienta | Para qué |
|---|---|
| `strace` | Muestra las syscalls que hace un programa y sus resultados. |
| `ausyscall` | Consulta números/nombres de syscalls (audit). |
| `ltrace` | Traza llamadas a bibliotecas (complementa a `strace`). |

## 2.7 DRIVERS

Un **driver** traduce las operaciones genéricas del SO a comandos específicos del dispositivo. En Linux suele ser un módulo del kernel. Un bug en un driver corre en modo supervisor: puede romper estabilidad y seguridad.

**Conceptos:**

- **Major number**: identifica el driver.
- **Minor number**: identifica la instancia del dispositivo.
- **`ssize_t`**: tamaño/resultado de una transferencia; positivo = bytes, `0` = EOF/sin datos, negativo = error.
- **`file_operations`**: tabla de funciones que atiende `open`, `read`, `write`, `ioctl`, etc.
- **`register_chrdev(major, name, fops)`**: registra un dispositivo de caracteres; `major = 0` pide uno dinámico.
- **`unregister_chrdev(major, name)`**: lo da de baja.

## 2.8 /DEV

`/dev` contiene **archivos especiales** que son la interfaz de usuario hacia los drivers:

| Tipo | Uso |
|---|---|
| Bloque | Acceso en bloques de tamaño fijo (discos, SSDs). |
| Caracteres | Acceso secuencial byte a byte (terminales, puertos, impresoras). |
| Pseudo-dispositivos | No representan hardware (`/dev/null`, `/dev/zero`, `/dev/random`). |
| Red | Interfaces/sockets (según el caso). |

> **Corrección al PDF:** los archivos de dispositivo **no son el driver**. Son el punto de entrada; el driver está en el kernel y se selecciona por major/minor.

## TRAMPAS

- Syscall ≠ función de libc: la libc es la API; la syscall es la entrada al kernel.
- El número de syscall es la clave del dispatcher.
- Los punteros de usuario se validan/copian con `copy_*_user`.
- `/dev` es interfaz, no implementación.
- `register_chrdev` con major 0 = asignación dinámica.
