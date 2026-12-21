# Especificación funcional: API de incidencias

## Alcance

Contoso IT necesita una API local para registrar, consultar y resolver incidencias ficticias. La API se sirve mediante Swagger `/docs`; no se requiere interfaz HTML adicional.

## Restricciones

- Prioridades admitidas: `low`, `medium`, `high`.
- Estados admitidos: `open`, `in_progress`, `resolved`.
- Persistencia en SQLite mediante consultas parametrizadas.
- Sin autenticación; uso exclusivo de demostración local con puerto privado.
- No almacenar PII ni secretos.
- Los errores deben devolver respuestas HTTP sin trazas internas.
- Toda transición de estado correcta debe quedar registrada en una tabla `audit`.
- No publicar puertos ni exponer la API fuera del entorno local.

## US-01 — Registrar una incidencia

Como usuario de demostración, quiero crear una incidencia para que quede registrada con estado inicial `open`.

### Datos de entrada

- `title`: cadena obligatoria de 1 a 120 caracteres y que no esté formada solo por espacios.
- `description`: cadena obligatoria de 1 a 1000 caracteres.
- `priority`: cadena obligatoria cuyo valor sea `low`, `medium` o `high`.

### Resultado esperado

- Una entrada válida devuelve `201` y un registro que incluye `id` y `status: "open"`.
- El registro creado permanece disponible mediante las consultas de US-02.
- Una entrada inválida devuelve `422`; incluye, entre otros casos, título vacío, título de solo espacios, título mayor de 120 caracteres, descripción vacía, descripción mayor de 1000 caracteres y prioridad fuera del conjunto permitido.

### Criterios verificables

- [ ] Con payload válido, el endpoint responde `201`.
- [ ] La respuesta contiene un `id` no vacío y `status` igual a `open`.
- [ ] El `id` creado permite recuperar la incidencia mediante `GET /tickets/{id}`.
- [ ] Los valores de `title`, `description` y `priority` persistidos coinciden con los enviados.
- [ ] Cada límite de longitud se acepta en su borde válido y se rechaza cuando supera el límite.
- [ ] Un título formado solo por espacios devuelve `422`.
- [ ] Una prioridad distinta de `low`, `medium` o `high` devuelve `422`.
- [ ] Los campos obligatorios ausentes devuelven `422`.

## US-02 — Consultar incidencias

Como usuario de demostración, quiero listar las incidencias y consultar una por identificador para revisar su información.

### Resultado esperado

- `GET /tickets` devuelve `200` con una lista de incidencias.
- `GET /tickets/{id}` devuelve `200` con el registro solicitado cuando existe.
- `GET /tickets/{id}` devuelve `404` cuando el identificador no existe.

### Criterios verificables

- [ ] Una lista vacía responde `200` con una colección vacía.
- [ ] Después de crear incidencias, `GET /tickets` devuelve todas las incidencias creadas.
- [ ] Cada elemento de la lista contiene los datos persistidos de la incidencia.
- [ ] `GET /tickets/{id}` devuelve el mismo registro creado para ese `id`.
- [ ] Un `id` inexistente devuelve `404`.
- [ ] Las respuestas de consulta no incluyen trazas internas ni información sensible.

## US-03 — Cambiar el estado de una incidencia

Como usuario de demostración, quiero cambiar el estado de una incidencia para reflejar su resolución.

### Datos de entrada

- `status`: cadena obligatoria cuyo valor sea `open`, `in_progress` o `resolved`.

### Resultado esperado

- Una transición válida devuelve el registro actualizado.
- Un estado fuera del conjunto permitido devuelve `422`.
- Un `id` inexistente devuelve `404`.
- Cada transición válida genera una fila en la tabla `audit` que relaciona el ticket con el estado anterior y el estado nuevo.

### Criterios verificables

- [ ] `PATCH /tickets/{id}/status` con `open`, `in_progress` o `resolved` devuelve el registro actualizado.
- [ ] El estado devuelto coincide con el estado solicitado.
- [ ] El estado actualizado se observa al consultar `GET /tickets/{id}`.
- [ ] Un estado distinto de `open`, `in_progress` o `resolved` devuelve `422`.
- [ ] Un `id` inexistente devuelve `404`.
- [ ] Una transición válida crea exactamente una fila de auditoría asociada al ticket.
- [ ] La fila de auditoría contiene el estado anterior y el estado nuevo.
- [ ] Una solicitud inválida o un `id` inexistente no crea fila de auditoría.
- [ ] Una transición válida no crea ni modifica datos PII.

## Reglas transversales

- Las respuestas de error deben ser consistentes y no revelar trazas internas.
- Las consultas a SQLite deben utilizar parámetros; no se permite concatenar entradas en SQL.
- Swagger `/docs` debe permitir descubrir y probar las operaciones descritas.
- Los identificadores y estados deben mantenerse consistentes entre creación, consulta y actualización.

Estado: aprobada para el laboratorio 