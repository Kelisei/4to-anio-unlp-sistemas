# 08 — PROTECCIÓN Y SEGURIDAD

## IDEA CENTRAL

**Protección** es el conjunto de mecanismos del SO para controlar quién accede a qué recurso. **Seguridad** es la confianza de que el sistema y sus datos se mantienen íntegros, confidenciales y disponibles. La seguridad se apoya en la protección, pero también en políticas, hardware y código correcto.

## 8.1 PROTECCIÓN vs SEGURIDAD

| | Protección | Seguridad |
|---|---|---|
| Pregunta | ¿Quién puede hacer qué sobre cada objeto? | ¿Qué tan confiable es el sistema frente a ataques/fallas? |
| Alcance | Mecanismos internos del SO | Amenazas, intrusos, errores, disponibilidad |
| Ejemplos | Permisos, ACL, capabilities, anillos | Autenticación, ASLR, AppArmor, backups |

**Acceso al sistema:** autenticación + control de usuarios.
**Acceso a recursos:** permisos + control de acceso.

**Amenazas clásicas (CIA):**

- **Confidencialidad:** intercepción.
- **Integridad:** modificación.
- **Disponibilidad:** interrupción.

También: intrusos y pérdida accidental (desastres, fallas de HW/SW, errores humanos).

## 8.2 POLÍTICAS Y MECANISMOS

- **Política (qué):** objetivos, reglas, roles. Rara vez incluye configuración.
- **Mecanismo (cómo):** implementación concreta. Un mismo objetivo puede lograrse con distintos mecanismos.

## 8.3 OBJETOS Y DOMINIOS

Un sistema es una colección de **procesos** y **objetos** (HW o SW).

- Cada objeto tiene un identificador único.
- Un **dominio** es un conjunto de pares `(objeto, derechos)`.
- Un **derecho** autoriza operaciones sobre un objeto.

Ejemplo: dominio `D = {(archivo A, {read, write})}` → el proceso en `D` puede leer y escribir A.

**POLA / need-to-know:** cada proceso accede solo a lo que necesita para su tarea.

**Relación proceso-dominio:**

- **Estática:** el conjunto de objetos no cambia; puede dar más privilegios de los necesarios en algunas fases.
- **Dinámica:** el proceso puede cambiar de dominio; ejemplo: bits **SETUID/SETGID** en UNIX.

En UNIX, el dominio se asocia a `(UID, GID)`; dos procesos con el mismo par acceden al mismo conjunto de archivos. Los anillos (rings) son dominios jerárquicos: más adentro, más privilegios.

## 8.4 MATRIZ DE ACCESO

- **Filas:** dominios.
- **Columnas:** objetos.
- `access(i,j)`: derechos del dominio `D_i` sobre el objeto `O_j`.

**Derechos especiales:**

| Derecho | Sobre | Qué permite |
|---|---|---|
| `switch` | Dominio | Cambiar de `D_i` a `D_j`. |
| `copy` | Objeto (columna) | Copiar un derecho dentro de la misma columna, con `*`. |
| `owner` | Objeto (columna) | Agregar/borrar derechos en la columna. |
| `control` | Dominio (fila) | Borrar/modificar derechos en la fila del dominio. |

**Variantes de copy:**

- **Transferencia:** el derecho pasa de `(i,j)` a `(k,j)` y desaparece de `(i,j)`.
- **Propagación/copia limitada:** se copia el derecho pero no el derecho a copiar (`R*` → `R`).

## 8.5 IMPLEMENTACIONES

### Tabla global

Tuplas `<dominio, objeto, derechos>`. Fácil de implementar, pero puede ser enorme y no entrar en memoria.

### ACL (Access Control List)

Por **objeto**, una lista de `<dominio, derechos>`. Es la matriz por columnas, sin huecos.

Ejemplo: archivo F1 con dos entradas:

- Usuario A: `read`, `write`.
- Usuario B: `read`.
- Todos los demás: sin acceso.

### Lista de capacidades

Por **dominio/proceso**, una lista de `<objeto, derechos>`. Es la matriz por filas.

- El proceso no la manipula directamente: la administra el SO.
- Revocar/modificar un permiso sobre un objeto obliga a recorrer todas las listas.
- Cada capacidad otorga derechos sobre un objeto.

## 8.6 ERRORES EN CÓDIGO

Los procesos y el kernel son amenazas potenciales. Un atacante busca errores para cambiar el comportamiento normal:

- **Desbordamiento de buffer:** escribir más allá del buffer; puede pisar datos, punteros o la dirección de retorno.
- **Cadenas de formato:** `printf(user_input)` interpreta `%n`/`%s` y permite leer/escribir memoria.
- **Retorno a libc (ret2libc):** en vez de inyectar shellcode, se salta a funciones de la libc.
- **Desbordamiento de enteros:** un cálculo wraps y produce tamaños inesperados.
- **Inyección de código:** introducir instrucciones ejecutables.

## 8.7 ASLR

**ASLR** (Address Space Layout Randomization) aleatoriza direcciones clave en cada ejecución: stack, heap, bibliotecas, VDSO, etc. Dificulta predecir dónde está el código/dato que el ataque quiere usar.

Linux lo controla con `/proc/sys/kernel/randomize_va_space`:

| Valor | Qué randomiza |
|---|---|
| `0` | Nada (ASLR off). |
| `1` | Stack, VDSO, memoria compartida y **segmento de datos** (los datos quedan después del texto). |
| `2` | Todo lo anterior **y además el heap**. |

> **Corrección al PDF:** el original dice que el valor `2` randomiza “data” y no menciona el heap. Lo correcto es: `1` ya incluye el segmento de datos; `2` **agrega el heap**.

**KASLR:** ASLR para el kernel; aleatoriza estructuras internas al arrancar.

## 8.8 BUFFER OVERFLOW CON RET (PRÁCTICA)

1. **Bug:** `char password[16]; gets(password);` — `gets()` no controla el largo.
2. **Objetivo:** pisar la dirección de retorno de la función.
3. **Payload:** relleno hasta la dirección de retorno (en el ejercicio, 24 bytes) + dirección de `privileged_fn()`.
4. **SETUID:** si el binario es SETUID root, la función privilegiada corre con **EUID 0**.
5. **Resultado:** shell/root sin autenticarse.

**Defensas:**

| Defensa | Qué hace |
|---|---|
| ASLR | Cambia direcciones en cada ejecución; complica saber a dónde saltar. |
| NX | Stack/heap no ejecutables; bloquea shellcode clásico. |
| Stack canaries | Detectan el pisado de la pila y abortan. |
| PIE | Ejecutable con direcciones relativas, para que ASLR también lo mueva. |
| SMEP/SMAP | Impiden que el kernel ejecute/acceda páginas de usuario. |

## 8.9 SYSTEMD COMO SANDBOX

Systemd usa namespaces, cgroups y capabilities para endurecer servicios.

| Opción | Efecto |
|---|---|
| `User=` / `Group=` | Corre con usuario/grupo sin privilegios. |
| `ProtectHome=` | Oculta/protege `/home`, `/root`, `/run/user`. |
| `PrivateTmp=` | `/tmp` privado para el servicio. |
| `ProtectProc=` | Restringe la vista de `/proc`. |
| `NoNewPrivileges=` | Impide ganar privilegios (setuid, capabilities). |
| `IPAddressDeny=` / `IPAddressAllow=` | Filtra conexiones por IP. |
| `MemoryAccounting=` | Habilita contabilidad de memoria. |
| `MemoryHigh=` | Límite blando: el kernel intenta reducir el consumo. |
| `MemoryMax=` | Límite duro: al superarlo, el OOM killer mata procesos del cgroup. |

> **Corrección al PDF:** `MemoryMax` no “termina el servicio” necesariamente: el kernel mata procesos del cgroup (OOM); systemd puede reiniciarlo según la política.

**Comandos:** `systemctl enable/disable/start/stop/status/daemon-reload`, `systemd-cgls`, `journalctl -u <unit>`.

## 8.10 APPARMOR

**MAC** (Mandatory Access Control): el sistema impone políticas más allá de los permisos UNIX.

- Perfiles que definen qué archivos, comandos y redes puede usar cada programa.
- Modos: `enforce` (bloquea) y `complain` (solo registra).
- Aplica incluso a root si el perfil está en enforce.
- Herramientas: `aa-status`, `aa-enabled`, `aa-genprof`, `aa-enforce`, `aa-complain`, `aa-logprof`.
- Defensa en profundidad: si un programa es comprometido, el perfil limita el daño; no reemplaza ASLR, NX, parches ni menores privilegios.

## TRAMPAS

- Protección = mecanismos; seguridad = confianza/objetivos.
- Matriz: filas = dominios, columnas = objetos.
- ACL = por objeto; capacidades = por dominio.
- `copy`/`owner` trabajan sobre columnas; `control` sobre filas.
- ASLR 2 agrega heap.
- SETUID da EUID, no “root mágico”.
- AppArmor no reemplaza todo: suma capas.
