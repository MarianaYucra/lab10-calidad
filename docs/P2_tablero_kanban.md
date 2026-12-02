# P2 · Tablero Kanban

Tablero visual: [Lab10 Calidad (GitHub Projects)](https://github.com/users/MarianaYucra/projects/1)

Estados: Pendiente, En curso, En verificación, Hecho.

Reglas:
- Una sola tarjeta en «En curso» a la vez (WIP = 1).
- Una tarjeta pasa a «Hecho» solo con evidencia enlazada.
- Cada cambio de estado se registra con un commit que actualiza este archivo.

## Estado actual

| ID | Issue | Tarea | Estado | Responsable | Tiempo planificado | Criterio de cierre | Enlace a evidencia |
|---|---|---|---|---|---|---|---|
| T-01 | [#1](https://github.com/MarianaYucra/lab10-calidad/issues/1) | Definir el proceso | Hecho | MarianaYucra | Min. 10–25 | Ficha P1 versionada (responsables, criterios de aceptación y adaptación justificada); tablero P2 y requisitos P4 registrados | [P1](P1_ficha_proceso.md) · [P2](P2_tablero_kanban.md) · [P4](P4_matriz_trazabilidad.md) |
| T-02 | [#2](https://github.com/MarianaYucra/lab10-calidad/issues/2) | Establecer la línea base | Hecho | MarianaYucra | Min. 25–45 | `total.py`, `test_total.py` y `calidad.yml` subidos sin corregir el defecto; ejecución #1 registrada (enlace y SHA); fallo de `test_umbral` reproducido | Enlace ejecución #1: https://github.com/MarianaYucra/lab10-calidad/actions/runs/46988493772  y SHA-1:1b6ba46 |
| T-03 | [#3](https://github.com/MarianaYucra/lab10-calidad/issues/3) | Corregir el defecto (INC-01) | Hecho | MarianaYucra | Min. 45–65 | INC-01 registrada (entrada, esperado, observado, severidad alta); commit con `monto >= 100` que cite INC-01; ejecución #2 con 4/4 pruebas y 0 hallazgos de Ruff; incidencia cerrada con verificación | Hecho (issue INC-01, SHA-2: 2016426 y enlace ejecución #2 https://github.com/MarianaYucra/lab10-calidad/actions/runs/46988493772) |
| T-04 | [#4](https://github.com/MarianaYucra/lab10-calidad/issues/4) | Revisar la liberación | En curso| MarianaYucra | Min. 65–100 | Matriz P4 y tablero P5 con datos observados; acta P6 con decisión de liberación y acción de mejora (responsable y plazo); README con evidencias, decisión y cuestionario | Pendiente (P4, P5, P6 y README) |

## Historial de cambios de estado

| Fecha y hora | Tarjeta | Cambio | Commit |
|---|---|---|---|
| 2/12/2026  1:00 pm | T-01 | Pendiente → En curso | [SHA] |
| 2/12/2026  5:34 | T-01 | En curso → Hecho (issue #1 cerrado; el flujo automático del tablero la movió) | [1f28fd4] |
| 2/12/2026  5:34 | T-02 | Pendiente → En curso | [1f28fd4] |
| 2/12/2026  6:07 | T-02 | En curso → En verificación | Ejecución #1 en Actions (`4698849372`) con fallo esperado en `unittest`; registrado SHA-1 `1b6ba46` |
| 2/12/2026  6:07 | T-02 | En verificación → Hecho | Verificada evidencia de línea base (SHA-1 `1b6ba46` y enlace de ejecución #1) |
| 2/12/2026  6:07 | T-03 | Pendiente → En curso | Inicio de corrección del defecto de límite (`INC-01`) en `total.py` |
| 2/12/2026  6:38 | T-03 | En curso → Hecho | Corregido defecto de límite (`INC-01`, issue #5) en `<SHA-2>` y verificada ejecución #2 (`<ID-RUN-2>`) en verde |
| 2/12/2026  6:38 | T-04 | Pendiente → En curso | Inicio de la tarea T-04 tras el cierre con verificación de T-03 |