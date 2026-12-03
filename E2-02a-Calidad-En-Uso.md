# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para **un usuario, una tarea y un contexto** determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).

---

## 1. Escenarios de uso

Cada escenario indica el **actor** (de la Entrega 1, página [[02b-Actores]]), la **tarea** que realiza y las **condiciones** en que la realiza (dispositivo, entorno, restricciones del dominio). Cada medida de la sección 3 se asocia a uno de estos escenarios; un mismo escenario puede servir para varias medidas.

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| ESC-01 | AC1 - Auditor | Crear una auditoría, importar desde un CSV el libro de movimientos de un mes (unas 10.000 transacciones), mapear columnas, ejecutar el análisis automático y registrar los hallazgos | Portátil con navegador común, en la oficina del cliente y con la red corporativa. Temporada de cierre contable (enero a marzo), con presión de tiempo. Archivo con coma decimal y punto de miles. Ya hizo la capacitación de 2 h |
| ESC-02 | AC3 - Gerente financiero | Generar un informe personalizado de hallazgos por severidad y exportarlo a Excel para el comité financiero | Equipo de escritorio, en la oficina de la empresa, el día antes del comité. Uso esporádico: no usa AuditTrack todos los días |
| ESC-03 | AC5 - Auditor principal | Retirar a un contador (AC6) de una auditoría en curso, eligiendo el motivo, mientras ese contador tiene una sesión abierta | Portátil y navegador común; el contador retirado está editando un hallazgo en ese momento. La auditoría contiene datos confidenciales de la empresa |

## 2. Selección de características de calidad en uso

Seleccione **como mínimo tres (3)** de las cinco características, teniendo en cuenta los RNF de la Entrega 1, el modelo verbal y su extensión. Justifique por qué se **incluye** cada característica seleccionada y por qué se **excluye** cada una de las restantes.

| Característica | ¿Se incluye? (Sí / No) | Justificación |
|---|---|---|
| Efectividad | Sí | Si el auditor no logra completar la auditoría en el sistema, vuelve al proceso manual y no hay beneficio. Es la condición previa de las metas del proyecto (N-1). |
| Eficiencia | Sí | El objetivo principal del modelo verbal es **reducir al menos 30 % el tiempo de auditoría**; solo se demuestra midiendo el tiempo de las tareas del auditor frente a la línea base manual (ACT-04). |
| Satisfacción | Sí | #29 [RNF-05] exige un SUS de 80 o más. Además, la adopción depende de usuarios ocasionales, como el gerente financiero, que no usarán el sistema si les resulta incómodo. |
| Ausencia de riesgo | No | Es relevante en el dominio, porque un análisis equivocado tiene consecuencias económicas y legales. Pero sus medidas de la ISO/IEC 25022 (por ejemplo, retorno de la inversión) necesitan meses de operación después del cierre del proyecto. Mientras tanto, ese riesgo se controla con medidas de producto (#109, #115 y #116) y con el registro de riesgos. Se propone medirla en la operación. |
| Cobertura del contexto | No | El contexto de uso es acotado y conocido: aplicación web en navegadores comunes, en oficinas con conexión corporativa. No hay uso móvil, sin conexión ni en entornos distintos que justifiquen medir flexibilidad. La compatibilidad con navegadores se verifica con #36 [RNF-12]. |

## 3. Medidas de calidad en uso

Como mínimo **una medida de la ISO/IEC 25022:2016 por característica seleccionada** (mínimo 3 en total). El objetivo usa la plantilla de Basili, desde el punto de vista del actor del escenario: *"Analizar [el sistema o módulo] con el propósito de evaluarlo con respecto a [característica], desde el punto de vista de [actor], en el contexto de [escenario]"*.

| Característica | Objetivo (Basili) | Medida 25022 (código y nombre) | Escenario | Métrica y definición operativa | Escala | Umbral y justificación | Características de producto (Paso 1) que la influyen |
|---|---|---|---|---|---|---|---|
| Efectividad | Analizar AuditTrack con el propósito de evaluarlo con respecto a la efectividad, desde el punto de vista del auditor (AC1), en el contexto de preparar el análisis de una auditoría en temporada de cierre (ESC-01). | Ef-1-G — Tasks completed | ESC-01 | X = A/B. A = número de tareas únicas completadas correctamente sin ayuda (crear auditoría, importar, mapear, analizar, registrar hallazgos); B = número total de tareas únicas intentadas. Fuente: observación de al menos 5 auditores en la prueba de usabilidad de ACT-24 y en el piloto (ACT-28). Se cuenta como completada si el resultado coincide con el esperado y el usuario no pidió ayuda | Razón (0 a 1) | X ≥ 0,9. Son usuarios profesionales que ya hicieron la capacitación de 2 h (#28 [RNF-04]); un 10 % de tareas sin completar sin ayuda es el margen máximo antes de que el auditor vuelva al proceso manual | #108 Usabilidad, #104 Adecuación funcional |
| Efectividad | Analizar AuditTrack con el propósito de evaluarlo con respecto a la efectividad, desde el punto de vista del auditor principal (AC5), en el contexto de retirar a un participante de una auditoría en curso (ESC-03). | Ef-1-G — Tasks completed | ESC-03 | X = A/B. A = número de retiros completados correctamente sin ayuda: motivo elegido, acceso bloqueado en 10 s o menos y aportes previos conservados; B = número de retiros intentados. Fuente: prueba con usuarios en ACT-24 (mínimo 5 participantes, 2 retiros cada uno) | Razón (0 a 1) | X = 1,0. Es una acción de seguridad: un retiro mal completado deja a un usuario no autorizado con acceso a datos confidenciales (extensión del Paso 1) | #107 Seguridad, #108 Usabilidad |
| Eficiencia | Analizar AuditTrack con el propósito de evaluarlo con respecto a la eficiencia, desde el punto de vista del auditor (AC1), en el contexto de preparar el análisis de una auditoría (ESC-01). | Ey-1-G — Task time | ESC-01 | X = T. T = tiempo, en minutos, desde que el auditor crea la auditoría hasta que termina de registrar los hallazgos, solo en tareas completadas con éxito. Fuente: cronometraje en el piloto (ACT-28) de la misma auditoría de referencia que se midió en el proceso manual (ACT-04). Se compara con T<sub>manual</sub> | Razón (minutos) | X ≤ 0,7 × T<sub>manual</sub>. Sale directamente del objetivo del modelo verbal: reducir al menos 30 % el tiempo de auditoría (O1 en [[04b-Declaracion-Alcance]]) | #105 Eficiencia de desempeño, #108 Usabilidad, #104 Adecuación funcional |
| Satisfacción | Analizar AuditTrack con el propósito de evaluarlo con respecto a la satisfacción, desde el punto de vista del gerente financiero (AC3), en el contexto de preparar informes para el comité (ESC-02). | SUs-1-G — Overall satisfaction | ESC-02 (también se aplica tras ESC-01) | X = Σ Ai, con el cuestionario SUS: 10 preguntas, cada Ai con la conversión estándar del SUS y el total multiplicado por 2,5 (de 0 a 100). Fuente: cuestionario aplicado al final de la sesión de ACT-24 y del piloto, a todos los participantes (mínimo 8 respuestas); se reporta la media | Intervalo (0 a 100) | X ≥ 80. Sale de #29 [RNF-05]; en la escala de interpretación de Bangor, Kortum y Miller (2009), un SUS cercano a 80 corresponde a «excelente», muy por encima del promedio de referencia de 68 | #108 Usabilidad, #105 Eficiencia de desempeño, #106 Fiabilidad |

> **Nota:** para *Satisfacción* puede usarse, por ejemplo, el cuestionario **SUS** visto en clase, con su tabla de interpretación como referencia para el umbral.
>
> **Recuerde:** la calidad de producto influye en la calidad en uso, pero no la garantiza. En la última columna enlace los issues `[CAR-XX]` del Paso 1 con su número precedido de `#`.
