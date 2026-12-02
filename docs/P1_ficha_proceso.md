# P1 · Ficha de proceso

| Campo | Contenido |
|---|---|
| Versión | 1.0 |
| Objetivo y alcance | Verificar y validar la regla de descuento de la función `total(monto)` (RQ-01 a RQ-03) con un ciclo planificar-hacer-verificar-actuar ágil, en un proyecto piloto individual. Alcance: solo la capa de lógica; no incluye interfaz web ni otros proyectos. |
| Brechas iniciales | 1) No existe un proceso definido para planificar, revisar y controlar cambios (sin ficha, tablero ni reglas de adaptación). 2) No hay línea base versionada ni pruebas automatizadas vinculadas a requisitos, por lo que no se puede trazar defectos ni demostrar el cumplimiento de la regla de negocio. |
| Entradas | Descripción del caso, requisitos RQ-01 a RQ-03, archivos base (`total.py`, `test_total.py`, `.github/workflows/calidad.yml`). |
| Secuencia de actividades | 1) Diagnosticar y definir alcance. 2) Definir proceso y preparar tarjetas. 3) Establecer línea base y ejecutar controles. 4) Registrar incidencia, corregir y repetir controles. 5) Completar matriz, indicadores y revisión. 6) Decidir liberación y proponer mejora. |
| Responsable por actividad | Mariana Yucra en todas las actividades (proyecto individual; asume los roles de analista, desarrollador, verificador y revisor). |
| Salidas | Línea base, incidencia INC-01, versión corregida, matriz de trazabilidad (P4), tablero de control (P5), acta de revisión y mejora (P6) y README. |
| Criterios de aceptación | 4/4 pruebas aprobadas; 3/3 requisitos validados con evidencia enlazada; 0 defectos altos abiertos; 0 hallazgos de Ruff; todas las evidencias de la misma versión final. |
| Adaptación y justificación | Se usa un Kanban con una sola tarea activa (WIP = 1) y autorrevisión con lista de control en lugar de revisión independiente, por tratarse de un laboratorio individual de 100 minutos. Se conservan los controles esenciales: control de versiones, pruebas automatizadas, registro de defectos y evidencias. La revisión independiente, la formación y la adopción sostenida se consignan como evidencias organizacionales pendientes. |

## Reglas del proceso

- Una sola tarjeta en «En curso» a la vez.
- Una tarjeta pasa a «Hecho» solo con evidencia enlazada.
- Todo cambio al código se registra en un commit que cite el identificador de la incidencia.
- Un requisito está validado solo si todas sus pruebas pasan y la evidencia está enlazada a la versión evaluada.
- La liberación se autoriza solo si se cumplen las cuatro metas con evidencias de la misma versión final; en caso contrario se registra «liberación pendiente», causa y acción correctiva.