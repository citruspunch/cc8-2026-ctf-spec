## Checklist obligatorio

Antes de solicitar la revisión de este Pull Request, confirma que has completado **todos** los siguientes puntos:

- [ ] Se abrió previamente un **Issue de tipo RFC** que describe este cambio y fue **aprobado por la clase** en los comentarios del Issue.  
  _Issue de referencia: #`<númerodelissue>`_

- [ ] El cambio está correctamente documentado en [`SPEC.md`](./SPEC.md), en la(s) sección(es) correspondiente(s).

- [ ] Se actualizó la **tabla de control de cambios** en la Sección 6.3 de `SPEC.md` con la nueva versión, fecha, descripción del cambio y autor(es).

- [ ] Se actualizó [`CHANGELOG.md`](./CHANGELOG.md) bajo la versión correspondiente, siguiendo el formato [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/).

- [ ] Si el cambio es **incompatible hacia atrás** (cambio MAYOR según SemVer), se incrementó la versión del protocolo (campo `v`) en el documento y en todos los ejemplos de mensajes afectados.

---

## Resumen del cambio

Explica en pocas líneas qué modifica este PR y por qué es necesario.

---

## Tipo de cambio (SemVer)

Selecciona el tipo de cambio que corresponde según el versionado semántico definido en la Sección 6.1 de `SPEC.md`:

- [ ] **PARCHE:** Corrección de redacción, erratas o formato. No cambia comportamiento ni `v`.
- [ ] **MENOR:** Nuevos campos opcionales o aclaraciones compatibles hacia atrás. No cambia `v`.
- [ ] **MAYOR:** Cambio incompatible en el cable. Incrementa el campo `v` del protocolo.

---

## Evidencia de consenso

Adjunta un enlace a la discusión del Issue RFC donde la clase aprobó este cambio, o cualquier otra evidencia del acuerdo (acta de clase, hilo en el canal oficial, etc.).

---

> Los PRs que no cumplan con este checklist seran devueltos para su correccion antes de ser revisados.
