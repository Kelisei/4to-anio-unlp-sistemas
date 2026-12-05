# 04 — VIRTUALIZACIÓN

## IDEA CENTRAL

Virtualizar es meter una **capa de abstracción** entre el hardware y los sistemas, para que un equipo físico parezca varios. Cada SO invitado cree que tiene el hardware para él solo, pero el **VMM/hypervisor** reparte y controla los recursos.

## 4.1 TIPOS DE VIRTUALIZACIÓN

| Nivel | Idea | Ejemplo |
|---|---|---|
| Proceso | Aísla la aplicación del SO para portabilidad | JVM |
| Almacenamiento | Vista lógica del almacenamiento | RAID, LVM |
| Red | Integra recursos de red físicos y virtuales | VLAN, SDN |
| SO | Varias instancias de usuario aisladas sobre el mismo kernel | Contenedores |
| Sistema | Máquinas virtuales completas | KVM, VMware, VirtualBox |

## 4.2 POR QUÉ VIRTUALIZAR

- Aprovechar servidores poco usados.
- Correr software legacy en hardware/SO nuevo.
- Probar software inseguro sin riesgo.
- Crear entornos con recursos limitados.
- Simular hardware o redes independientes.
- Correr varios SO a la vez.
- Testear performance, migrar, ahorrar energía.

**Ventajas:** fácil de copiar/backupear, expandir recursos y mover de servidor.

## 4.3 COMPONENTES

- **Host:** el hardware + SO que sostiene todo.
- **Guest:** el SO que corre virtualizado.
- **VMM/hypervisor:** software que crea y controla las VMs, planifica guests y virtualiza recursos.

El VMM corre en **modo supervisor**; el guest corre en un modo **no privilegiado** (de-privileged). Las instrucciones privilegiadas del guest deben generar un trap al VMM.

## 4.4 PROPIEDADES DE UNA VM

| Propiedad | Qué exige |
|---|---|
| Equivalencia / fidelidad | Un programa en la VM se comporta igual que sobre el hardware real. |
| Control de recursos | El VMM controla todo el hardware virtual en todo momento. |
| Eficiencia | La mayoría de las instrucciones corren nativas, sin intervención del VMM. |

## 4.5 INSTRUCCIONES

| Tipo | Qué son |
|---|---|
| Inocuas / no privilegiadas | No afectan al VMM; corren nativas. |
| Privilegiadas | Solo deberían ejecutarse en modo supervisor; en usuario generan trap. |
| Sensibles | Cambian o revelan estado privilegiado (E/S, MMU, interrupciones). |

**Condición de Popek y Goldberg:** para poder virtualizar con **trap-and-emulate**, todas las instrucciones **sensibles** deben ser **privilegiadas**. Si hay instrucciones sensibles que no son privilegiadas, no alcanza con trap-and-emulate.

> **Corrección al PDF:** el PDF dice que las instrucciones sensibles “deben ejecutarse en modo kernel”. Eso no las define: una instrucción sensible puede no ser privilegiada (por eso x86 clásico no era virtualizable). Lo correcto: son las que afectan/observan estado privilegiado; para trap-and-emulate deben ser un subconjunto de las privilegiadas.

## 4.6 TÉCNICAS

### Emulación

Se simula el hardware completo, instrucción por instrucción. Permite otra arquitectura (QEMU emulando SPARC en x86). Es la más lenta: **todas** las instrucciones pasan por el emulador.

### Virtualización completa (nativa)

El guest no se modifica y corre sobre la misma arquitectura. Se puede implementar con:

- **Traducción binaria:** el VMM traduce bloques del kernel guest a instrucciones seguras.
- **Asistencia de hardware:** VT-x/AMD-V permiten que el guest corra en un modo no-root y que las instrucciones conflictivas hagan trap.

### Paravirtualización

El guest **se modifica** para llamar al hypervisor por **hypercalls** en vez de ejecutar instrucciones sensibles. Menos overhead, pero necesita SO/drivers modificados. Puede ser completa (kernel paravirtualizado) o parcial (drivers paravirtualizados).

## 4.7 HYPERVISORS

| | Tipo 1 (bare-metal) | Tipo 2 (hosted) |
|---|---|---|
| Dónde corre | Directo sobre el hardware | Como proceso sobre un SO host |
| Ejemplos | Xen, ESXi, Hyper-V | VirtualBox, VMware Workstation |
| Guest | Corre de-privileged; el VMM controla | La VM es un proceso del host |
| ¿Requiere VT-x/AMD-V? | **No siempre**: puede usar paravirtualización o traducción binaria | Tampoco es obligatorio, pero es lo habitual para rendimiento |

> **Corrección al PDF:** el original dice que el Tipo 1 “debe tener asistencia de hardware **siempre**” y que “cada VM se ejecuta como un proceso de usuario en Ring 3”. Ambas cosas son falsas como regla general: Xen PV funciona sin VT-x, y en Tipo 1 el kernel guest no es un simple proceso de usuario del host; corre en un modo no privilegiado controlado por el hypervisor (con VT-x, en VMX non-root ring 0).

## 4.8 TRAP-AND-EMULATE vs TRADUCCIÓN BINARIA

| | Trap-and-emulate | Traducción binaria |
|---|---|---|
| Cómo | Instrucción privilegiada → trap → VMM emula | VMM traduce bloques de código del guest |
| Guest sin modificar | Sí | Sí |
| Requisito | Sensibles ⊆ privilegiadas | No necesita esa condición |
| Costo | Trap por instrucción conflictiva | Traducción + cache de bloques |

> **Corrección al PDF:** trap-and-emulate **no requiere** soporte de hardware por definición. Es la técnica clásica de Popek y Goldberg. En x86 hizo falta VT-x/AMD-V (o traducción binaria/paravirtualización) porque algunas instrucciones sensibles no eran privilegiadas.

## 4.9 VIRTUALIZACIÓN vs EMULACIÓN

- **Virtualización:** mismo tipo de arquitectura; se ejecuta código nativo la mayor parte del tiempo. Ej.: x86 sobre x86.
- **Emulación:** se imita otra arquitectura por software; todo pasa por el emulador. Ej.: SPARC sobre x86.

## TRAMPAS

- Virtualizar ≠ emular.
- Trap-and-emulate no es sinónimo de VT-x.
- Tipo 1 no siempre necesita hardware assist.
- El guest no corre en Ring 0 real: corre de-privileged.
- Paravirtualizar = modificar el guest para usar hypercalls.
- Full virtualization puede usar traducción binaria **o** asistencia de hardware.
