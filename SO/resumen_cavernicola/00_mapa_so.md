# 00 — MAPA DE LA MATERIA

## HILO

El SO es el intermediario entre los programas y el hardware. Todo lo demás cuelga de esa idea:

- **Kernel**: el núcleo que corre en modo supervisor y administra los recursos.
- **Syscalls**: la puerta de entrada controlada al kernel.
- **Threads**: la unidad real de ejecución de la CPU.
- **Virtualización**: aislar SO completos sobre el mismo hardware.
- **cgroups + namespaces**: aislar procesos y recursos sin hypervisor.
- **Docker / Compose / Podman**: empaquetar y orquestar ese aislamiento.
- **Seguridad**: proteger recursos, dominios y código.

## ORDEN DE LECTURA

**01 → 02 → 03 → 04 → 05 → 06 → 07 → 08.**

Si venís con poco tiempo: 01 (kernel), 02 (syscalls), 03 (threads) y 05 (cgroups/namespaces) son la base. Después 06/07 son aplicación y 08 es la parte de seguridad.

## LAS CONFUSIONES QUE MÁS SE TOMAN

| Confusión | Lo correcto |
|---|---|
| “El proceso es la unidad de CPU” | El **thread** es la unidad de utilización de CPU; el proceso es la unidad de propiedad de recursos. |
| “Linux es un kernel híbrido” | Linux es **monolítico modular**: monolítico + módulos cargables. Híbrido es Windows NT o XNU. |
| “Trap-and-emulate necesita VT-x” | No. Es la técnica clásica. En x86 hizo falta VT-x/AMD-V (o traducción binaria) porque algunas instrucciones sensibles no eran privilegiadas. |
| “Contenedor = máquina virtual” | El contenedor **comparte el kernel** del host; la VM tiene su propio kernel. |
| “cgroup = namespace” | **cgroup** limita y mide recursos; **namespace** aísla lo que el proceso ve. |
| “`cpu.shares` es un porcentaje” | Es un **peso relativo**. Para un porcentaje se usa `cpu.cfs_quota_us`/`cpu.cfs_period_us` (v1) o `cpu.max` (v2). |

## REGLA DE ORO

Si algo “oculta” hardware, aísla procesos o limita recursos, preguntate **quién lo implementa**: ¿el kernel, un hypervisor, un runtime o una biblioteca? Eso te ubica en el tema correcto.

> **Nota:** este resumen corrige errores técnicos del PDF original. El detalle está en **09 — Errores corregidos**.
