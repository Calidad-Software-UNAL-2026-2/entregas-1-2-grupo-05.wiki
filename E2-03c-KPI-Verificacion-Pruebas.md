# Entrega 2 · Paso 3 — KPI del proceso crítico: Verificación y Pruebas

> Página creada a partir de [[E2-03a-Molde-KPI-Proceso]]. Líder del proceso en la Entrega 1: `saestradac-design`.

---

## 1. Identificación del proceso

- **Proceso:** Verificación y Pruebas
- **Caracterización en la Entrega 1:** [[07d-Proceso-Verificacion-Pruebas]]
- **Por qué fue crítico:** Calidad, riesgos y ruta crítica. Es el único proceso que demuestra los 14 RNF; si falla, los defectos llegan a producción sin ser vistos (#55 [RSG-03] y #69 [RSG-17]). Tiene 3 actividades críticas (#95 [ACT-21], #98 [ACT-24] y #99 [ACT-25]). Sumó 23 incidencias, la mayor del análisis de Pareto de [[07a-Aplicacion-Normativa]].

## 2. Objetivo GQM

*"Analizar [el proceso] con el propósito de [controlarlo / mejorarlo] con respecto a [foco], desde el punto de vista de [rol del proyecto], en el contexto de [proyecto]."*

> Objetivo: Analizar el proceso de Verificación y Pruebas con el propósito de controlarlo con respecto a su capacidad de detectar defectos antes de producción y de demostrar a tiempo el cumplimiento de los RNF, desde el punto de vista del rol de aseguramiento de calidad (QA), en el contexto del proyecto AuditTrack.

## 3. Preguntas

| # | Pregunta | Origen (RNF, riesgo o actividad, con `#NN`) |
|---|---|---|
| P1 | ¿Qué proporción de los defectos se detecta antes de llegar a producción? | #34 [RNF-10], #55 [RSG-03] y #69 [RSG-17] |
| P2 | ¿Cada RNF tiene evidencia de verificación antes del despliegue? | #25 a #38 (los 14 RNF), medidas #111 a #118, #96 [ACT-22], #97 [ACT-23] y #98 [ACT-24] |
| P3 | ¿Las pruebas detectan los errores propios de los datos contables? | #94 [ACT-20], #69 [RSG-17] y #55 [RSG-03] |
| P4 | ¿Los defectos críticos se corrigen sin desplazar el despliegue? | #99 [ACT-25] y #101 [ACT-27] |

## 4. KPI

| KPI | Pregunta que responde | Fórmula y definición operativa | Escala | Meta | Umbral de alerta | Justificación de meta y umbral |
|---|---|---|---|---|---|---|
| KPI-1 Eficacia de eliminación de defectos (DRE) | P1 | X = E/(E + D). E = defectos detectados antes del despliegue (pruebas unitarias, de integración y de sistema, ACT-21 a ACT-25); D = defectos reportados durante el piloto y el primer mes de producción. Fuente: issues con label `defecto` y su campo de fase de detección. Se recolecta al terminar el primer mes de producción y como proyección al cerrar el piloto | Razón (0 a 1) | ≥ 0,95 | < 0,90 | #34 [RNF-10] exige menos de 1 % de errores críticos en operación, lo que solo es posible si casi todos los defectos se eliminan antes. La DRE es la métrica de proceso que se vio en clase para este fin (Kan, 2002). |
| KPI-2 Cobertura de verificación de RNF | P2 | X = A/B. A = número de RNF con evidencia de verificación: su medida de producto calculada contra el umbral, o su prueba de aceptación ejecutada y registrada; B = 14. Fuente: issues de medidas `[MED-XX]` y los informes de ACT-22, ACT-23 y ACT-24. Se recolecta cada semana entre la semana 17 y H7 | Razón (0 a 1) | 1,0 en H7 | < 0,85 al iniciar ACT-25 (más de dos RNF sin evidencia) | ACT-25 es la última oportunidad de corregir antes del despliegue. Con más de dos RNF sin evidencia al empezarla, no queda tiempo para verificarlos y corregir lo que falle. |
| KPI-3 Detección de errores sembrados | P3 | X = A/B. A = número de errores sembrados en los lotes contables sintéticos que la suite de pruebas detecta; B = número de errores sembrados (duplicados, desbalances, coma decimal mal interpretada, fechas alteradas y montos largos truncados). Fuente: informe automático de la suite contra los lotes de ACT-20. Se recolecta en cada integración continua y al cerrar cada incremento | Razón (0 a 1) | 1,0 | < 0,95 | Es la versión de dominio del puntaje de mutación visto en clase: mide si las pruebas detectarían los errores que un auditor no puede permitirse. Un error sembrado que pasa sin detectarse es un hueco en la suite. |
| KPI-4 Tiempo medio de corrección de defectos críticos | P4 | X = Σ (fecha de cierre − fecha de apertura) / n, en días hábiles, de los defectos de severidad crítica o alta abiertos entre ACT-21 y ACT-25. Fuente: issues con label `defecto`. Se recolecta cada semana entre las semanas 15 y 20 | Razón (días) | ≤ 2 días | > 3 días | ACT-25 dura en promedio 6,33 días y está en la ruta crítica. Si los defectos críticos tardan más de 3 días en cerrarse, no caben dos ciclos de corrección y regresión dentro de la actividad y el despliegue se desplaza. |

> **Recuerde:** un KPI mide **el proceso** (cómo trabaja el equipo: tiempos, esfuerzo, retrabajo, cumplimiento, defectos detectados…), **no el producto**. "El tiempo de respuesta del sistema es menor a 2 s" es una medida de producto (Paso 1). En cambio, "porcentaje de requisitos funcionales cuyos criterios de aceptación fueron validados con el cliente antes de iniciar su desarrollo" es un KPI del proceso de requisitos.
