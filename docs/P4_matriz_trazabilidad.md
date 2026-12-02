# P4 · Matriz de trazabilidad

## Requisitos registrados

| Requisito | Descripción | Criterio de aceptación (entrada → salida) | Prueba(s) asignada(s) |
|---|---|---|---|
| RQ-01 | Sin descuento | 99 → 99 | test_menor |
| RQ-02 | Con descuento | 100 → 90 y 101 → 91 | test_umbral y test_mayor |
| RQ-03 | Rechazo de monto negativo | -1 → excepción ValueError | test_negativo |

## Matriz de trazabilidad (se completa con datos observados)

| Requisito | Criterio | Prueba(s) | Versión | Ejecución | Resultado | Incidencia asociada |
|---|---|---|---|---|---|---|
| RQ-01 | 99 → 99 | test_menor | pendiente | pendiente | pendiente | — |
| RQ-02 | 100 → 90 y 101 → 91 | test_umbral, test_mayor | pendiente | pendiente | pendiente | pendiente |
| RQ-03 | -1 → ValueError | test_negativo | pendiente | pendiente | pendiente | — |