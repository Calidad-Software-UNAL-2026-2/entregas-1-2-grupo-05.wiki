# Entrega 2 · Paso 3 — KPI del proceso crítico: Construcción y Desarrollo

> Página creada a partir de [[E2-03a-Molde-KPI-Proceso]]. Líder del proceso en la Entrega 1: `andresaris1`.

---

## 1. Identificación del proceso

- **Proceso:** Construcción y Desarrollo
- **Caracterización en la Entrega 1:** [[07e-Proceso-Construccion]]
- **Por qué fue crítico:** Calidad, riesgos y ruta crítica. Concentra el 42 % de la duración de la ruta crítica (#88 [ACT-14], #89 [ACT-15], #90 [ACT-16] y #92 [ACT-18]) y los riesgos técnicos de mayor exposición (#53 [RSG-01] y #69 [RSG-17]). Sumó 18 incidencias en el análisis de Pareto de [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*

> Objetivo: Analizar el proceso de Construcción y Desarrollo con el propósito de controlarlo con respecto al cumplimiento del plan de incrementos y a la calidad del código que entrega a verificación, desde el punto de vista del rol de dirección de proyecto (DP), en el contexto del proyecto AuditTrack.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿El equipo construye al ritmo pronosticado en el Paso 6? | #70 [RSG-18] y #85 a #93 (ACT-11 a ACT-19) |
| P2 | ¿El tramo crítico de construcción avanza según el plan? | #88 [ACT-14], #89 [ACT-15], #90 [ACT-16], #92 [ACT-18] y #53 [RSG-01] |
| P3 | ¿El código llega a verificación protegido por pruebas automáticas? | #25 [RNF-01], #37 [RNF-13], #69 [RSG-17] y #74 [RSG-22] |
| P4 | ¿Cuánto retrabajo genera lo construido y se mantiene la documentación al día? | #55 [RSG-03] y #35 [RNF-11] |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Cumplimiento de la velocidad | P1 | X = V_obs / V_pron. V_obs = puntos de historia terminados en el sprint según la definición de terminado; V_pron = 36 puntos (velocidad pronosticada en [[06a-Intro-Estimacion]]). Fuente: issues de historia cerrados en el sprint. Se recolecta al cerrar cada sprint | Razón | ≥ 1,0 | < 0,8 | El umbral coincide con el disparador de #70 [RSG-18]: una velocidad 20 % menor que la pronosticada consume casi todo el colchón de 19 días del cronograma. |
| KPI-2 Índice de desempeño del cronograma del tramo crítico (SPI) | P2 | X = EV/PV de ACT-14, ACT-15, ACT-16 y ACT-18. EV = porcentaje completado de cada actividad × su costo presupuestado; PV = valor planeado a la fecha según la curva S de [[06b-Presupuesto-Curva-S]]. Fuente: avance de los issues `[ACT-XX]` y hoja de presupuesto. Se recolecta cada semana entre las semanas 6 y 15 | Razón | ≥ 1,0 | < 0,9 | Son actividades con holgura cero. El PMP (sección 6.3) fija SPI < 0,9 como límite para tomar una acción correctiva. |
| KPI-3 Historias con pruebas automáticas al entregarse a verificación | P3 | X = A/B. A = número de historias entregadas a verificación con pruebas unitarias y de integración automáticas que cubren todos sus criterios de aceptación; B = número de historias entregadas a verificación. Fuente: revisión de código de cada cambio y reporte de la integración continua. Se recolecta al cerrar cada sprint | Razón (0 a 1) | 1,0 | < 0,9 | Las importaciones y el motor de análisis tienen errores silenciosos (#69 [RSG-17]): una historia sin pruebas automáticas deja pasar montos alterados que nadie verá hasta producción. |
| KPI-4 Tasa de retrabajo | P4 | X = A/B. A = puntos de historia reabiertos (devueltos por QA o por el cliente en la revisión de un hito); B = puntos de historia entregados en el incremento. Fuente: issues reabiertos o con label `retrabajo`. Se recolecta al cerrar cada incremento (H4, H5 y H6) | Razón (0 a 1) | ≤ 0,10 | > 0,15 | Un 10 % de retrabajo es habitual en un primer contacto del cliente con el producto. Por encima del 15 %, el retrabajo consume la capacidad del siguiente sprint y desplaza el tramo crítico. |
| KPI-5 Cambios con documentación técnica actualizada | P4 | X = A/B. A = número de cambios integrados en el sprint que actualizan la documentación técnica afectada en la misma revisión; B = número de cambios integrados en el sprint que requerían actualizar la documentación. Fuente: lista de verificación de la revisión de código. Se recolecta al cerrar cada sprint | Razón (0 a 1) | 1,0 | < 0,9 | #35 [RNF-11] exige documentación actualizada con cada cambio; es la forma de controlar ese RNF desde el proceso, ya que la mantenibilidad no se seleccionó como característica de producto en [[E2-01a-Seleccion-Caracteristicas]]. |

> **Recuerde:** un KPI mide **el proceso** (cómo trabaja el equipo: tiempos, esfuerzo, retrabajo, cumplimiento, defectos detectados…), **no el producto**. "El tiempo de respuesta del sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su desarrollo" es un KPI del proceso de requisitos.
