# Tareas

## Preparación

- [ ] Leer `docs/input/brief.md`, `docs/input/contrato-api.md`, `docs/project-state.md` y `docs/security-policy.md`.
- [ ] Confirmar que `specs/spec.md` refleja el contrato aprobado y sus criterios verificables.
- [ ] Confirmar la estrategia de aislamiento de la base SQLite para pruebas locales.
- [ ] Confirmar que la API se ejecutará solo con puerto privado y sin autenticación de producción.

## US-01 — Registrar una incidencia

- [ ] Definir el esquema de persistencia para `title`, `description`, `priority`, `id` y estado inicial `open`.
- [ ] Implementar validación de `title`: obligatorio, 1–120 caracteres y no solo espacios.
- [ ] Implementar validación de `description`: obligatorio y 1–1000 caracteres.
- [ ] Implementar validación de `priority`: obligatorio y uno de `low`, `medium`, `high`.
- [ ] Implementar `POST /tickets` con respuesta `201` y campos `id` y `status`.
- [ ] Garantizar que entradas inválidas devuelvan `422` sin crear registros.
- [ ] Verificar los límites válidos e inválidos de longitud y los valores de prioridad.
- [ ] Verificar que el registro creado puede recuperarse mediante US-02.

## US-02 — Consultar incidencias

- [ ] Implementar `GET /tickets` con respuesta `200` y colección de registros.
- [ ] Implementar `GET /tickets/{id}` con respuesta `200` para un registro existente.
- [ ] Implementar respuesta `404` para un `id` inexistente.
- [ ] Verificar el comportamiento con base vacía y con varias incidencias.
- [ ] Verificar que cada consulta devuelve los datos persistidos sin trazas internas.
- [ ] Verificar que el registro obtenido por `id` coincide con el creado por US-01.

## US-03 — Cambiar el estado

- [ ] Definir el esquema de `audit` con relación al ticket y estados anterior y nuevo.
- [ ] Implementar validación de `status`: obligatorio y uno de `open`, `in_progress`, `resolved`.
- [ ] Implementar `PATCH /tickets/{id}/status`.
- [ ] Actualizar el estado y devolver el registro actualizado.
- [ ] Registrar exactamente una transición válida en `audit`.
- [ ] Devolver `422` para estado inválido sin modificar el ticket ni crear auditoría.
- [ ] Devolver `404` para ticket inexistente sin crear auditoría.
- [ ] Verificar que el nuevo estado persiste y se observa mediante `GET /tickets/{id}`.
- [ ] Verificar que la fila de auditoría contiene ticket, estado anterior y estado nuevo.

## Seguridad y calidad

- [ ] Revisar todas las consultas SQLite y confirmar que usan parámetros.
- [ ] Confirmar que no se almacenan PII ni secretos.
- [ ] Confirmar que los errores no exponen trazas internas.
- [ ] Confirmar que no se publica ningún puerto fuera del entorno local.
- [ ] Confirmar que `/docs` muestra las rutas de US-01, US-02 y US-03.
- [ ] Ejecutar la suite de pruebas y registrar los resultados de casos positivos y negativos.
- [ ] Revisar la implementación contra `docs/security-policy.md` antes de finalizar.
