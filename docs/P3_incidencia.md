# P3 · Incidencia INC-01

| Campo | Contenido |
|---|---|
| ID | INC-01 |
| Requisito y prueba | RQ-02 · test_umbral |
| Versión inicial | [SHA-1] (línea base, condición `monto > 100`) · Ejecución #1: [ENLACE] |
| Pasos de reproducción | 1) Clonar el repositorio y ubicarse en el commit [SHA-1]. 2) Ejecutar `python -m unittest -v`. 3) Observar la falla de `test_umbral`. |
| Esperado y observado | Esperado: `total(100)` = 90. Observado: `total(100)` = 100 (`AssertionError: 100 != 90`). |
| Severidad | Alta (incumple una regla de negocio: no se aplica el descuento en el monto límite). |
| Cambio correctivo | `<SHA-2>` — Se corrigió la condición límite en `total.py` cambiando `if monto > 100:` por `if monto >= 100:` (RQ-02) |
| Repetición | Ejecución #2 en GitHub Actions (`https://github.com/MarianaYucra/lab10-calidad/actions/runs/46988493772`) con resultado `success` |
| Estado | Cerrada con verificación |