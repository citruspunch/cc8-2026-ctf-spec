# Estándar del Protocolo CTF — CC8 2026

![Estado](https://img.shields.io/badge/Estado-Vigente_(v1.1.0)-brightgreen) ![Protocolo](https://img.shields.io/badge/Versión_de_Cable-v1-blue) ![Última modificación](https://img.shields.io/badge/Última_modificación-2026--07--25-lightgrey)

---

## Resumen Ejecutivo

Este repositorio contiene la especificación oficial del protocolo de comunicación para el proyecto **Capture The Flag (CTF)** de la asignatura **Ciencias de la Computación 8 (CC8)** del ciclo 2026. El estándar define, de manera normativa y vinculante, todas las reglas de interoperabilidad que permiten que los juegos desarrollados por cada estudiante —en distintos lenguajes de programación, librerías gráficas y plataformas— puedan conectarse entre sí, formando una única red de partidas multijugador.

El protocolo adopta una **arquitectura híbrida TCP/UDP**: TCP se utiliza para toda la comunicación del juego (unirse, moverse, interactuar con la bandera y recibir el estado) garantizando entrega ordenada y confiable, mientras que UDP se reserva exclusivamente para el descubrimiento de servidores en la red local mediante broadcast. Los mensajes se codifican en **JSON delimitado por salto de línea (`\n`)**, sin caracteres de retorno de carro, y se interpretan bajo codificación **UTF-8**.

El juego simula una arena cuadrada de **1000×1000 unidades lógicas** con un círculo central de radio 300. Los jugadores compiten individualmente por capturar una bandera ubicada en el centro y sacarla completamente del círculo. El servidor actúa como **única autoridad**: valida movimiento, captura, robo y condición de victoria; los clientes se limitan a enviar intenciones (`input`, `interact`) y renderizar el estado recibido. El estándar establece un **tick rate fijo de 20 Hz** y un límite de **100 jugadores simultáneos** por partida.

---

## Navegacion Rapida

| Documento | Descripción |
| :--- | :--- |
| [`SPEC.md`](./SPEC.md) | Texto completo del estándar del protocolo (versión vigente). |
| [`CHANGELOG.md`](./CHANGELOG.md) | Historial de cambios bajo el formato Keep a Changelog. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Guía de contribución, flujo de RFC, reglas de PRs y versionado. |
| [`GUIA_PROYECTO.md`](./GUIA_PROYECTO.md) | Guía general de la asignatura con requisitos institucionales. |

---

## Parametros Fundamentales del Protocolo

| Parámetro | Valor | Descripción |
| :--- | :--- | :--- |
| **Puerto UDP (descubrimiento)** | `8888` | Fijo e idéntico para todos los proyectos de la clase. |
| **Puerto TCP (juego)** | Dinámico | Elegido libremente por cada servidor; se anuncia en `server_info`. |
| **Formato de mensaje** | JSON + `\n` | Una línea JSON completa terminada en salto de línea; sin `\r`. |
| **Codificación** | UTF-8 | Todo el texto se codifica y decodifica en UTF-8. |
| **Tick rate** | 20 Hz | El servidor envía `state` 20 veces por segundo. |
| **Tamaño de arena** | 1000×1000 | Mapa cuadrado en unidades lógicas; centro en (500, 500). |
| **Radio del círculo** | 300 | Distancia desde el centro que define la zona de la bandera. |
| **Radio del jugador** | 15 | Radio del cuerpo del jugador para ajuste de límites. |
| **Radio de interacción** | 40 | Distancia máxima para tomar o robar la bandera. |
| **Velocidad** | 200 u/s | Velocidad de movimiento de los jugadores. |
| **Jugadores máximos** | 100 | Límite de conexiones simultáneas por servidor. |
| **Jugadores mínimos** | 2 | Mínimo para disparar y mantener el countdown. |
| **Tamaño máximo de mensaje** | 64 KB | Aplica a mensajes TCP y datagramas UDP. |
| **Versión del protocolo** | `v=1` | Campo `v` en `discover`, `server_info` y `join`. |

---

## Gobernanza del Repositorio

### Procedimiento de modificación del estándar

El estándar NO puede ser modificado unilateralmente por ningún alumno o grupo. Toda propuesta de cambio sigue el flujo documentado en la [Sección 6 del SPEC.md](./SPEC.md#6-control-de-cambios) y detallado en [`CONTRIBUTING.md`](./CONTRIBUTING.md):

1. **RFC Proposal:** Abrir un Issue usando la plantilla [`rfc_proposal`](./.github/ISSUE_TEMPLATE/rfc_proposal.md).
2. **Discusión y votación:** La clase debate la propuesta en los comentarios del Issue hasta alcanzar consenso.
3. **Implementación del cambio:** Crear un Fork o rama con el prefijo `rfc/`, editar `SPEC.md` y `CHANGELOG.md`, y abrir un Pull Request.
4. **Revisión y merge:** Se revisa el PR y se hace merge a `main`.

### Reglas de versionado (SemVer)

El documento sigue versionado semántico **MAYOR.MENOR.PARCHE**:

- **MAYOR:** Cambios incompatibles en el cable (rompen interoperabilidad). Incrementa también el campo `v` del protocolo.
- **MENOR:** Nuevos campos opcionales o aclaraciones compatibles hacia atrás. No modifica `v`.
- **PARCHE:** Correcciones de redacción, erratas o formato. No modifica `v`.

---

## Licencia y Autoria

Este estándar es el resultado del trabajo colectivo de la clase **CC8 — Ciencias de la Computación 8**, ciclo 2026. El documento se mantiene como un bien común del curso y su uso está restringido al ámbito académico del proyecto.
