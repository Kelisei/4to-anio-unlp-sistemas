<p align="center">
  <img src="assets/so-husky.gif" width="300" alt="Yo explicando por qué el kernel no bootea">
</p>

<h1 align="center">SO · Resumen Cavernícola</h1>

<p align="center">
  <b>Los 8 temas de Sistemas Operativos en modo cavernícola: bullets, tablas y cero poesía.</b>
</p>

<p align="center">
  <i>«¿Y si lo reinicias?» — el diagnóstico universal.</i>
</p>

---

## ¿Qué es esto?

Resumen de **Sistemas Operativos** armado a partir del PDF “Resumen del Resumen de SO” (45 páginas), condensado y **corregido**. La idea es la misma que el resumen de DSSD: leer esto la noche anterior y no abrir cuarenta slides.

- **8 temas** + mapa + apéndice de errores.
- **PDF compilado** para imprimir.
- Correcciones técnicas marcadas donde el PDF original se equivocaba.

## El PDF

📄 **[Resumen_Cavernicola_SO.pdf](Resumen_Cavernicola_SO.pdf)**

## Índice

| # | Tema | Leer |
|---:|---|---|
| 00 | Mapa de la materia y confusiones típicas | [00_mapa_so.md](00_mapa_so.md) |
| 01 | Kernel | [01_kernel.md](01_kernel.md) |
| 02 | Llamadas al sistema | [02_syscalls.md](02_syscalls.md) |
| 03 | Threads | [03_threads.md](03_threads.md) |
| 04 | Virtualización | [04_virtualizacion.md](04_virtualizacion.md) |
| 05 | cgroups, namespaces y contenedores | [05_cgroups_namespaces.md](05_cgroups_namespaces.md) |
| 06 | Docker | [06_docker.md](06_docker.md) |
| 07 | Compose, Podman y orquestación | [07_compose_podman.md](07_compose_podman.md) |
| 08 | Protección y seguridad | [08_seguridad.md](08_seguridad.md) |
| 09 | Errores corregidos del PDF original | [09_errores_corregidos.md](09_errores_corregidos.md) |

## Cómo estudiar esto

1. Empezá por el **00**: te ubica y te avisa de las confusiones que más se toman.
2. Seguí 01 → 08. Los temas 01–03 son la base; 04–07 son aislamiento y contenedores; 08 es seguridad.
3. Antes del final, leé el **09**: ahí están las trampas donde el resumen viejo te podía hacer perder puntos.
4. Si algo no cierra, reiniciá el servicio. Si sigue sin cerrar, era un problema de kernel.

## Sobre las correcciones

El PDF original tenía errores de precisión importantes: `cpu.shares` como porcentaje, trap-and-emulate “con hardware”, ASLR sin heap, capas de Docker, PID en pods, etc. Todo está corregido en el contenido y listado en el apéndice 09.

## Material extra

- [Parciales, resúmenes y screenshots](../material/) — material de Discord #sistema-operativos.

---

Parte del [índice de la facultad](https://github.com/Kelisei/facultad) · [4to año](https://github.com/Kelisei/4to-anio-unlp-sistemas).

<p align="center">
  <sub>Hecho con apuntes, mate y una cantidad discutible de cafeína.</sub>
</p>
