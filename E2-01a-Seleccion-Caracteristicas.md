# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Seleccione **como mínimo tres (3)** de las ocho características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes. Cuando la justificación se apoye en un RNF, escriba su número precedido de `#`.

| Característica | ¿Se incluye? (Sí / No) | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | Sí | AuditTrack produce evidencia para una opinión de auditoría: un análisis que omite una diferencia contable o una función faltante en el recorrido de la auditoría invalida el resultado. Ningún RNF lo cubre, así que se registran **necesidades implícitas** (ver #55 [RSG-03]). | #104 |
| Eficiencia de desempeño | Sí | El modelo verbal fija umbrales de tiempo concretos: #25 (10.000 transacciones en menos de 5 s) y #26 (informes en 3 s o menos en el 95 % de los casos). #31 (escalabilidad) se ubica aquí como capacidad. | #105 |
| Compatibilidad | No | La interoperabilidad con el software contable (RF-10) es crítica, pero se controla como riesgo y como actividad de la ruta crítica (#53 [RSG-01], ACT-09 y ACT-15), y su resultado se observa en la medida de pertinencia funcional (#110). La coexistencia no aplica: AuditTrack es una aplicación web en la nube que no comparte recursos con otros programas del cliente. | — |
| Usabilidad | Sí | Conviven auditores, contadores, gerentes y directivos con perfiles muy distintos, y el modelo verbal exige aprendizaje en 2 h o menos (#28) y WCAG 2.1 AA (#30). #29 (SUS) se mide como satisfacción en la calidad en uso del Paso 2. | #108 |
| Fiabilidad | Sí | Las auditorías tienen fechas de cierre fijas: #27 (99,9 % de disponibilidad), #34 (menos de 1 % de errores críticos) y #37 (reversión completa de importaciones fallidas). Se agrega como necesidad implícita el tiempo de recuperación tras una falla. | #106 |
| Seguridad | Sí | Los datos son estados financieros confidenciales y la trazabilidad es lo que da valor de evidencia a la auditoría: #32 (protección de datos), #33 (2FA) y #38 (trazabilidad), además de la extensión del Paso 1 (bloqueo por retiro, #42 y #43). | #107 |
| Mantenibilidad | No | #35 se refiere a mantener la documentación al día con cada cambio, que es una práctica del proceso de construcción más que una propiedad medible del producto. Se controla con los KPI del proceso de Construcción (Paso 3). | — |
| Portabilidad | No | #36 pide funcionar en los navegadores y sistemas operativos aprobados, y se verifica con la matriz de compatibilidad en ACT-24. AuditTrack no se instala en equipos del cliente ni debe reemplazar a otro producto, así que la instalabilidad y la reemplazabilidad no aplican. | — |

> **Nota sobre los nombres de la Entrega 1:** el formulario de RNF no usaba exactamente los nombres de la norma. Ubique cada RNF en la característica de la ISO/IEC 25010:2011 que corresponda.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

### Resumen del plan de medición

| Característica | Medida | Medida ISO/IEC 25023 | Umbral | Origen |
|---|---|---|---|---|
| #104 Adecuación funcional | #109 Corrección del motor de análisis | FCr-1-G Functional correctness | X = 1,0 | Implícita |
| #104 Adecuación funcional | #110 Pertinencia para cerrar una auditoría | FAp-1-G Functional appropriateness of usage objective | X = 1,0 | Implícita |
| #105 Eficiencia de desempeño | #111 Tiempo medio de procesamiento de 10.000 transacciones | PTb-3-G Mean turnaround time | X < 5 s | #25 |
| #105 Eficiencia de desempeño | #112 Adecuación del tiempo de respuesta de informes | PTb-2-G Response time adequacy | X ≤ 0,67 | #26 |
| #106 Fiabilidad | #113 Disponibilidad del sistema | RAv-1-G System availability | X ≥ 0,999 | #27 |
| #106 Fiabilidad | #114 Tiempo medio de recuperación | RRe-1-G Mean recovery time | X ≤ 15 min | Implícita |
| #107 Seguridad | #115 Control de acceso a los datos de una auditoría | SCo-1-G Access controllability | X = 1,0 | #32 |
| #107 Seguridad | #116 Completitud de la bitácora de acciones | SAc-1-G User audit trail completeness | X = 1,0 | #38 |
| #108 Usabilidad | #117 Accesibilidad para usuarios con discapacidad | UAc-1-G Accessibility for users with disabilities | X = 1,0 | #30 |
| #108 Usabilidad | #118 Completitud de la guía de usuario | ULe-1-G User guide completeness | X ≥ 0,9 | #28 |

**Necesidades implícitas registradas** (no modifican la línea base de la Entrega 1; muestran qué faltó en el levantamiento de requisitos): la exactitud del motor de análisis (#109), poder completar una auditoría sin volver al proceso manual (#110) y el tiempo de recuperación tras una falla (#114). Las tres son propias del dominio: una auditoría produce evidencia para terceros y tiene fechas de cierre que no se mueven.

**Trazabilidad de los RNF:**

| RNF | Dónde se mide |
|---|---|
| #25, #26, #27, #28, #30, #32, #38 | Medida de producto propia (tabla anterior) |
| #29 (SUS) | Satisfacción en la calidad en uso ([[E2-02a-Calidad-En-Uso]]) |
| #31 (escalabilidad) | Sin medida propia hasta que se acuerde el volumen objetivo (#73 [RSG-21]); entonces se agregará una medida de capacidad |
| #33 (2FA), #34 (errores críticos), #37 (integridad de importaciones) | Motivan su característica; en esta versión se verifican con pruebas de aceptación (ACT-21 y ACT-23) y se priorizaron las medidas de mayor riesgo. Son candidatos a la siguiente versión del plan |
| #35 (mantenibilidad), #36 (compatibilidad) | Características excluidas (ver la tabla de selección) |

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
