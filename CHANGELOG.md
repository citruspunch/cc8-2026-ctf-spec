# Changelog

Todas las modificaciones notables a este proyecto se documentan en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/), y este proyecto adhiere al [Versionado Semántico](https://semver.org/lang/es/) tal como se define en la Sección 6.1 de `SPEC.md`.

---

## [1.1.0] — 2026-07-25

Versión consolidada y ratificada por la clase. Todos los proyectos DEBEN implementar esta versión.

### Añadido

- Broadcast dual de descubrimiento UDP: el cliente envía `discover` tanto a `255.255.255.255:8888` como al broadcast de su subred, maximizando la probabilidad de descubrimiento en redes con routers restrictivos.
- Respaldo de conexión manual por IP (`IP:8888` vía unicast UDP) y por `IP:puerto` (TCP directo sin descubrimiento) para casos en que el broadcast falle.
- Opciones `SO_REUSEADDR` y `SO_REUSEPORT` obligatorias en el socket UDP del servidor para tolerar reinicios rápidos y pruebas locales con múltiples procesos.
- Código de error `GAME_STARTED`: rechaza joins en fases `countdown` y `playing` con cierre de conexión.
- Mecanismo de aborto de countdown: si el número de jugadores cae por debajo de `min_players` (2), se cancela la cuenta regresiva y se envía broadcast de `lobby` para retornar a la sala de espera.
- Transición post-partida: tras `game_over`, el servidor espera `post_game_seconds` (5 s) con las conexiones TCP abiertas y luego hace broadcast de `lobby`; los clientes regresan a la sala de espera sin reconectarse.
- Fórmula de spawn en anillo: posiciones iniciales aleatorias con radio R ∈ [350, 450] y ángulo θ ∈ [0, 2π), garantizando aparición equitativa siempre fuera del círculo.
- Sección 6 completa: Control de cambios con reglas de versionado (SemVer), procedimiento formal de modificación del estándar y tabla de historial.
- Regla de lectura tolerante: el receptor DEBE ignorar silenciosamente cualquier campo no documentado en el estándar, permitiendo agregar campos opcionales sin romper compatibilidad.
- Advertencia de tolerancia a `\r` en framing: el receptor PUEDE aceptar `\r\n` (estilo Windows) descartando el `\r` antes del parseo.

### Cambiado

- Centro del mapa y del círculo fijado oficialmente en (500, 500) (= `map_size` / 2).
- Condición de victoria formalizada como transición obligatoria: el portador debe pasar de distancia ≤ 315 a > 315 del centro conservando la bandera. Robar estando ya fuera del círculo NO otorga victoria instantánea; se debe reingresar y volver a salir.
- `flag.owner` libre fijado exclusivamente en `null` (eliminada la ambigüedad con `0`).
- Bandera portada: en cada `state`, `flag.x` y `flag.y` transmiten la posición exacta del portador, para que todos los clientes dibujen la bandera pegada al jugador.
- Robo de bandera: la distancia (≤ 40) es el **único** requisito; aplica tanto dentro como fuera del círculo, sin tiempo de espera ni inmunidad.
- Desconexiones inferidas comparando `state.players[]` entre ticks consecutivos, en lugar de un mensaje explícito de baja.
- Catálogo de errores unificado: todos los códigos de `error.reason` en `MAYÚSCULAS_CON_GUIONES_BAJOS`, con tabla normativa que especifica si cada error cierra o no la conexión.
- Límite de 64 KB (`message_max_size`) aplicado también a datagramas UDP.
- Constantes de `welcome.config` declaradas fijas y no configurables, con justificación normativa en el estándar.

### Corregido

- Redacción ambigua sobre el orden de procesamiento: ahora explícito que el servidor procesa mensajes de a uno en orden de llegada TCP, aplicando cada uno por completo antes del siguiente.
- Aclaración sobre `state` coalescible: ante un cliente lento se descartan los `state` pendientes y se envía solo el más reciente; los demás mensajes (`lobby`, `countdown`, `start`, `game_over`, `error`) nunca se descartan ni reordenan.
- Orden de evaluación dentro del tick: primero movimiento y condición de victoria, después interacciones pendientes. Un portador que cruza el límite gana antes de que se evalúe cualquier robo.

### Eliminado

- Campos fantasma del borrador 1.0.0: `flag_version`, `action_id`, `input_seq`, `mode`, `version++`, `arrival_ordinal`, `request_id`, `match_ended`, `flag_changed`. Todo desempate se basa exclusivamente en orden de llegada TCP más ejecución secuencial del servidor.
- Timeout de inactividad de 8 segundos. La versión 1 del protocolo NO define timeout; las conexiones rotas se detectan únicamente por el propio TCP (cierre o error de escritura).

---

## [1.0.0] — 2026-07-18

### Añadido

- Versión inicial borrador del estándar, generada como punto de partida para la revisión grupal.
- Definición de transporte híbrido TCP/UDP.
- Catálogo preliminar de mensajes (`discover`, `server_info`, `join`, `input`, `interact`, `welcome`, `lobby`, `countdown`, `start`, `state`, `game_over`, `error`).
- Reglas básicas de framing (JSON + `\n`), codificación UTF-8 y constantes de juego.
- Estructura general del documento con secciones 1 a 5.

> **No implementar esta version.** Contenía campos no definidos en el catálogo, timeout de 8 s, códigos de error inconsistentes, `flag.owner` con valores ambiguos (`null` o `0`), y reglas de victoria y descubrimiento incompletas. Fue utilizada exclusivamente como base para la revisión colaborativa que produjo la versión 1.1.0.

---

[1.1.0]: https://github.com/cc8-2026/cc8-2026-ctf-spec/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/cc8-2026/cc8-2026-ctf-spec/releases/tag/v1.0.0
