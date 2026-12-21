# Plan

## Objetivo

Definir el orden de trabajo necesario para entregar una API local de incidencias que satisfaga US-01, US-02 y US-03, con criterios verificables y respeto a SEC-01.

## Fases

### 1. Preparación y contrato

- Confirmar el contrato de entradas, respuestas y códigos HTTP definido en `specs/spec.md`.
- Identificar los puntos de integración de SQLite, Swagger `/docs` y configuración local.
- Acordar cómo aislar la base de datos de pruebas sin afectar datos de demostración.

### 2. Persistencia mínima

- Crear el modelo de persistencia para incidencias y auditoría.
- Garantizar consultas parametrizadas para todas las operaciones con entradas externas.
- Definir la inicialización de tablas y el comportamiento de una base nueva.

### 3. US-01 — Registro

- Implementar `POST /tickets` con validación de `title`, `description` y `priority`.
- Persistir una incidencia con estado inicial `open`.
- Devolver `201` con `id` y `status`.
- Convertir entradas inválidas en respuestas `422`.

### 4. US-02 — Consulta

- Implementar `GET /tickets` para devolver la colección persistida.
- Implementar `GET /tickets/{id}` para devolver el registro existente.
- Devolver `404` para identificadores inexistentes.
- Mantener el formato de los registros consistente con US-01.

### 5. US-03 — Cambio de estado

- Implementar `PATCH /tickets/{id}/status` con validación del estado.
- Actualizar el estado solo cuando el ticket existe y la entrada es válida.
- Registrar una transición en la tabla `audit` con estado anterior y estado nuevo.
- Devolver `404` para ticket inexistente y `422` para estado inválido.

### 6. Verificación

- Ejecutar casos positivos y negativos de US-01, US-02 y US-03.
- Comprobar límites de longitud, conjuntos de valores y códigos HTTP.
- Comprobar persistencia, consistencia entre rutas y ausencia de trazas internas.
- Comprobar que una transición válida genera exactamente una fila de auditoría.
- Comprobar que solicitudes inválidas no cambian datos ni crean auditoría.
- Revisar el cumplimiento de SEC-01: entradas validadas, SQL parametrizado, sin PII ni secretos, sin publicación de puertos y sin autenticación de producción.

## Dependencias

- US-02 depende de la persistencia y el modelo creado en US-01.
- US-03 depende de la existencia del ticket y de la persistencia de estados.
- Las pruebas de US-03 requieren observar el contenido de la tabla `audit`.

## Resultado esperado

Al finalizar, la API debe permitir crear, listar, consultar y cambiar estados mediante las rutas descritas, con respuestas verificables y documentación Swagger disponible en `/docs`.
