---
name: Propuesta de Cambio al Estándar (RFC)
about: Proponer una modificación, adición o eliminación en el protocolo CTF
title: "[RFC]: <Breve descripción de la propuesta>"
labels: rfc, enhancement
assignees: ""
---

## Seccion afectada de `SPEC.md`

Indica la sección, subsección o mensaje del catálogo que se vería modificado.

> **Ejemplos:** Sección 2.3 — Catálogo de mensajes, mensaje `state`. / Sección 3.3 — Reglas del dominio, condición de victoria. / Sección 5.1 — Tabla de errores comunes.

---

## Motivo del cambio / Problema detectado

Describe el problema que motiva esta propuesta. Sé específico:

- ¿Hay un caso de uso que el protocolo actual no cubre?
- ¿Existe una ambigüedad que cada proyecto interpreta de forma distinta?
- ¿Hay una ineficiencia o limitación que afecta la experiencia de juego?
- ¿Se detectó un comportamiento no deseado en las pruebas de interoperabilidad?

Adjunta ejemplos concretos o referencias a discusiones previas si existen.

---

## Propuesta detallada del cambio

Explica exactamente qué se debe modificar en el estándar. Incluye:

- **Texto actual** (cita literal de `SPEC.md`) y **texto propuesto** (redacción nueva).
- Si el cambio afecta al catálogo de mensajes, incluye ejemplos de payloads JSON antes y después del cambio:

```json
// ANTES
{"type": "join", "v": 1, "name": "Jugador1"}

// DESPUÉS
{"type": "join", "v": 1, "name": "Jugador1", "color": "#FF5733"}
```

- Si el cambio afecta constantes o límites, especifica los valores nuevos y su justificación.
- Si el cambio agrega o modifica un código de error, indica el nombre del código en `MAYÚSCULAS_CON_GUIONES_BAJOS` y si la conexión se cierra o no.

---

## Impacto de compatibilidad

Evalúa el impacto de tu propuesta sobre los proyectos existentes:

- **¿Rompe código existente?** ¿Un proyecto que implementa la versión actual del estándar dejaría de funcionar al conectarse con uno que implementa el cambio propuesto?
- **¿Es un cambio MAYOR, MENOR o PARCHE según SemVer?** (Ver Sección 6.1 de `SPEC.md` y [`CONTRIBUTING.md`](./CONTRIBUTING.md)).
- **¿Requiere incrementar el campo `v` del protocolo en el cable?**
- **¿Puede implementarse de forma gradual** (ej. el servidor soporta ambas versiones durante una transición)?

---

## Informacion adicional

Cualquier otro dato relevante: enlaces a implementaciones de referencia, protocolos similares en otros juegos, capturas de pantalla, diagramas, etc.

---

> **Recordatorio:** Las propuestas de RFC deben discutirse y aprobarse por la clase en los comentarios de este Issue antes de pasar a la fase de implementacion (Fork + PR). Nadie modifica el estandar por cuenta propia.
