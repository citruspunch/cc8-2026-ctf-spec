# Guía de Contribución al Estándar CTF — CC8 2026

Este documento describe el proceso oficial para proponer, discutir e integrar cambios en la especificación. **Ningún alumno o grupo puede modificar el estándar de forma unilateral.** Todo cambio debe seguir el flujo aquí descrito, en cumplimiento de la [Sección 6 del SPEC.md](./SPEC.md#6-control-de-cambios).

---

## Principios Fundamentales

1. **El estándar es un bien común de la clase.** Cualquier modificación afecta la interoperabilidad de TODOS los proyectos. Un cambio no consensuado puede romper la compatibilidad y perjudicar las calificaciones de otros estudiantes.
2. **La discusión es pública y vinculante.** Las propuestas se debaten en los Issues del repositorio, con participación de la clase y el profesor. El consenso alcanzado en esa discusión es el que autoriza el cambio.
3. **El versionado es estricto.** Toda modificación debe reflejarse en el número de versión del documento (SemVer) y, cuando corresponda, en el campo `v` del protocolo en el cable.

---

## Flujo de Trabajo para Proponer Cambios (RFC)

```
┌───────────────┐     ┌─────────────────┐     ┌────────────────────┐     ┌──────────────┐
│ 1. ISSUE RFC  │ ──▶ │ 2. DISCUSIÓN Y  │ ──▶ │ 3. FORK/RAMA + PR  │ ──▶ │ 4. REVISIÓN  │
│   (propuesta) │     │    VOTACIÓN     │     │   (implementación) │     │   Y MERGE    │
└───────────────┘     └─────────────────┘     └────────────────────┘     └──────────────┘
```

### Paso 1: Abrir un Issue de tipo RFC Proposal

Utiliza la plantilla [`rfc_proposal`](./.github/ISSUE_TEMPLATE/rfc_proposal.md) para crear un nuevo Issue. Tu propuesta DEBE incluir:

- La **sección específica** de `SPEC.md` que se vería afectada.
- El **motivo del cambio** o problema detectado (ambigüedad, caso no cubierto, mejora de diseño, etc.).
- La **propuesta detallada** del cambio, incluyendo ejemplos de payloads JSON si el cambio afecta al catálogo de mensajes.
- El **impacto de compatibilidad**: ¿rompe código existente? ¿Requiere incrementar la versión `v` del protocolo?

> **Regla de oro:** Si tu cambio agrega, modifica o elimina un campo de un mensaje del protocolo, es casi seguro un cambio MAYOR. Si solo agrega un campo opcional nuevo que los receptores pueden ignorar (gracias a la regla de lectura tolerante, Seccion 2.2 de SPEC.md), puede ser MENOR.

### Paso 2: Discusión y votación

- La clase discute la propuesta en los comentarios del Issue.
- Se espera que todos los estudiantes interesados participen.
- **No se avanza al Paso 3 hasta que se alcance un consenso explicito** en el hilo del Issue.

### Paso 3: Crear Fork/Rama e implementar el cambio

Una vez alcanzado el consenso:

1. Crea un **Fork** del repositorio o una **rama** con el prefijo `rfc/` seguido de un nombre descriptivo corto (ej. `rfc/agregar-ping`, `rfc/corregir-spawn`).
2. Realiza las modificaciones acordadas en los siguientes archivos:
   - **`SPEC.md`**: Actualiza la sección afectada con la nueva redacción, ajusta el número de versión en el encabezado y registra el cambio en la tabla de la Sección 6.3 (Control de cambios).
   - **`CHANGELOG.md`**: Agrega una nueva sección `[MAYOR.MENOR.PARCHE]` con la fecha y los detalles del cambio, siguiendo el formato [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/).
3. Abre un **Pull Request** contra la rama `main` utilizando la plantilla [`PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md).

### Paso 4: Revisión y merge

- Los mantenedores designados revisan el PR para verificar que:
  - El cambio refleja fielmente lo acordado en el Issue RFC.
  - La documentación es correcta, consistente y no introduce nuevas ambigüedades.
  - El versionado (SemVer y campo `v`) es el adecuado.
  - El checklist del PR está completo.
- Si la revisión es satisfactoria, el PR se fusiona a `main`.
- Se notifica a la clase a través del canal oficial que una nueva versión del estándar está disponible, y todos los proyectos DEBEN actualizar su implementación antes del siguiente día de pruebas.

---

## Reglas de Versionado (SemVer)

El estándar sigue versionado semántico tal como se define en la Sección 6.1 de `SPEC.md`:

| Tipo | Descripción | ¿Modifica `v` del protocolo? | Ejemplo |
| :--- | :--- | :--- | :--- |
| **MAYOR** (`X.0.0`) | Cambio incompatible en el cable: mensajes nuevos obligatorios, campos eliminados o renombrados, reglas que alteran el comportamiento de otros proyectos. | **Sí** | Eliminar el mensaje `interact` y reemplazarlo por `action`. |
| **MENOR** (`0.X.0`) | Campos opcionales nuevos o aclaraciones compatibles hacia atrás. Los proyectos existentes siguen funcionando sin cambios gracias a la regla de campos desconocidos. | **No** | Agregar un campo opcional `color` en `join`. |
| **PARCHE** (`0.0.X`) | Correcciones de redacción, erratas, ejemplos o formato. Sin cambio de comportamiento. | **No** | Corregir "recivido" por "recibido" en un ejemplo. |

> El campo `v` en los mensajes (`discover`, `server_info`, `join`) identifica la version del **protocolo en el cable**, no la del documento. Solo se incrementa con cambios MAYOR.

---

## Convenciones para Commits y PRs

- Usa mensajes de commit descriptivos en español: `Agrega campo opcional 'color' a mensaje join`.
- Un PR debe abordar UN solo RFC. No mezcles múltiples propuestas en un mismo PR.
- Si el PR cierra un Issue, usa la sintaxis `Closes #XX` en la descripción.
- Las ramas efímeras (`rfc/...`) se eliminan después del merge.

---

## Preguntas Frecuentes

### ¿Puedo proponer un cambio que solo afecta a mi proyecto?

No. El estándar define el contrato de interoperabilidad para TODA la clase. Cualquier cambio en el protocolo afecta potencialmente a todos. Si necesitas una funcionalidad específica para tu proyecto, implementala como una extensión local que no altere los mensajes del protocolo ni viole las reglas del estándar.

### ¿Qué hago si encuentro una ambigüedad en el estándar?

Abre un Issue usando la plantilla [`bug_report`](./.github/ISSUE_TEMPLATE/bug_report.md). Si además tienes una propuesta de cómo resolverla, puedes complementarla con un Issue RFC por separado o incluir tu sugerencia en el mismo reporte.

### ¿Cuánto tiempo tengo para actualizar mi proyecto tras un cambio en el estándar?

El estándar establece que todos los proyectos deben actualizarse "antes del siguiente día de pruebas". 