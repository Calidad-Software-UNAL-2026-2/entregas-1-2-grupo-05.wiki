# Entrega 2 · Paso 3 — KPI del proceso crítico: Diseño y Arquitectura

> Página creada a partir de [[E2-03a-Molde-KPI-Proceso]]. Líder del proceso en la Entrega 1: `Jolrueda`.

---

## 1. Identificación del proceso

- **Proceso:** Diseño y Arquitectura
- **Caracterización en la Entrega 1:** [[07c-Proceso-Diseno-Arquitectura]]
- **Por qué fue crítico:** Calidad, riesgos y ruta crítica. Toma las decisiones que hacen posibles o imposibles 8 de los 14 RNF; concentra 7 riesgos, entre ellos los de mayor exposición técnica (#53 [RSG-01] y #54 [RSG-02]), y 2 actividades de la ruta crítica (#80 [ACT-06] y #83 [ACT-09]). Sumó 17 incidencias en el análisis de Pareto de [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*

> Objetivo: Analizar el proceso de Diseño y Arquitectura con el propósito de controlarlo con respecto a la cobertura de los RNF en las decisiones de diseño, la validación temprana de los supuestos de mayor riesgo y el cumplimiento de su tramo de la ruta crítica, desde el punto de vista del rol de arquitectura y backend (AB), en el contexto del proyecto AuditTrack.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Cada RNF que depende de la arquitectura tiene una decisión de diseño explícita y revisada antes de empezar a construir? | #25, #26, #27, #31, #32, #35, #37, #38 (RNF) y #73 [RSG-21] |
| P2 | ¿La prueba técnica valida, antes de construir, los supuestos de mayor riesgo? | #83 [ACT-09], #53 [RSG-01], #54 [RSG-02] y #69 [RSG-17] |
| P3 | ¿Cuánto retrabajo de diseño aparece después de aprobar la arquitectura? | #57 [RSG-05], #58 [RSG-06] y #61 [RSG-09] |
| P4 | ¿El tramo crítico de diseño termina en la fecha planeada? | #80 [ACT-06] y #83 [ACT-09] |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Cobertura de RNF arquitectónicos | P1 | X = A/B. A = número de RNF arquitectónicos con al menos una decisión de diseño documentada, trazada y revisada por un integrante distinto de su autor; B = 8 (RNF-01, 02, 03, 07, 08, 11, 13 y 14). Fuente: matriz de trazabilidad RNF → decisión en el documento de arquitectura (wiki). Se recolecta al cerrar ACT-06 y en la revisión del hito H3 | Razón (0 a 1) | 1,0 | < 0,875 (más de un RNF sin decisión) | Un RNF que llega a construcción sin decisión de diseño se resuelve con parches. Se tolera uno pendiente porque RNF-07 depende de que el cliente acuerde el volumen objetivo (#73 [RSG-21]). |
| KPI-2 Supuestos de riesgo validados por la prueba técnica | P2 | X = A/B. A = número de supuestos técnicos críticos validados con evidencia ejecutable al cerrar ACT-09; B = supuestos críticos definidos al iniciar ACT-09. Son 5: leer un balance completo por la API, procesar 10.000 transacciones en menos de 5 s con todas las reglas, importar archivos con coma decimal, revertir un lote completo y aislar los datos entre auditorías. Fuente: informe de la prueba técnica en la wiki. Se recolecta al cerrar ACT-09 | Razón (0 a 1) | 1,0 | < 0,8 (más de un supuesto sin validar) | Con un supuesto sin validar se activa su plan de riesgo. Con dos o más, el diseño entra a construcción con incertidumbre en la ruta crítica, que es justo lo que ACT-09 debía evitar. |
| KPI-3 Tasa de cambios de diseño después de la línea base | P3 | X = A/B. A = número de cambios aprobados al documento de arquitectura o al modelo de datos después de H3 que obligan a modificar código ya construido; B = número de decisiones de diseño de la línea base de H3. Fuente: issues de cambio de diseño y el historial de la wiki. Se recolecta al cerrar cada sprint | Razón (0 a 1) | ≤ 0,10 | > 0,20 | Un modelo incremental admite ajustes menores al diseño. Si más de una de cada cinco decisiones se revisa, el diseño se aprobó sin validarlo lo suficiente. |
| KPI-4 Desviación del tramo crítico de diseño | P4 | X = fecha real de fin − fecha planeada de fin, en días hábiles, de ACT-06 y de ACT-09 (se toma la mayor). Fuente: fechas de cierre de los issues #80 y #83 frente a su Target date en el Roadmap. Se recolecta al cerrar cada actividad | Intervalo (días; puede ser negativo) | ≤ 0 | > 2 días | Ambas actividades tienen holgura cero. El PMP (sección 6.3) fija 2 días de retraso en una actividad crítica como límite para tomar una acción correctiva. |

> **Recuerde:** un KPI mide **el proceso** (cómo trabaja el equipo: tiempos, esfuerzo, retrabajo, cumplimiento, defectos detectados…), **no el producto**. "El tiempo de respuesta del sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su desarrollo" es un KPI del proceso de requisitos.
