# P4 · Matriz de trazabilidad

## Requisitos registrados

| Requisito | Descripción | Criterio de aceptación (entrada → salida) | Prueba(s) asignada(s) |
|---|---|---|---|
| RQ-01 | Sin descuento | 99 → 99 | test_menor |
| RQ-02 | Con descuento | 100 → 90 y 101 → 91 | test_umbral y test_mayor |
| RQ-03 | Rechazo de monto negativo | -1 → excepción ValueError | test_negativo |

## Matriz de trazabilidad (datos observados)

| Requisito | Criterio | Prueba(s) | Versión | Ejecución | Resultado | Incidencia |
|---|---|---|---|---|---|---|
| RQ-01 | 99 → 99 | test_menor | [1b6ba46] | #1 | Aprobado → validado | — |
| RQ-02 | 100 → 90 y 101 → 91 | test_umbral, test_mayor | [1b6ba46] | #1 | test_umbral falla, test_mayor aprueba → no validado | INC-01 |
| RQ-03 | -1 → ValueError | test_negativo | [1b6ba46] | #1 | Aprobado → validado | — |
| RQ-01 | 99 → 99 | test_menor | [2016426] | #2 | Aprobado → validado | — |
| RQ-02 | 100 → 90 y 101 → 91 | test_umbral, test_mayor | [2016426] | #2 | Ambas aprueban → validado | INC-01 (cerrada) |
| RQ-03 | -1 → ValueError | test_negativo | [2016426] | #2 | Aprobado → validado | — |

Enlaces: Ejecución #1: [[ENLACE](https://github.com/MarianaYucra/lab10-calidad/actions/runs/46988493772)] · Ejecución #2: [[ENLACE](https://github.com/MarianaYucra/lab10-calidad/actions/runs/46993926061")]