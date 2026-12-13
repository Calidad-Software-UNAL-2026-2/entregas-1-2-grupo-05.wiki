# Paso 7d — Caracterización del proceso: Verificación y Pruebas

> **Líder del ejercicio de *tailoring*:** `saestradac-design` (ver [[Home]]). Esta página se creó a partir de [[07b-Molde-Caracterizacion-Proceso]]; las secciones 2 a 4 desarrollan la caracterización normativa y la narrativa de implementación del proceso.

---

## 1. Identificación del proceso

- **Nombre del proceso:** Verificación y Pruebas
- **Procesos de la ISO/IEC/IEEE 12207:2017 que lo representan:** 6.4.9 *Verification* y 6.4.11 *Validation*
- **Relacionado con (de la tabla de selección de 07a):** Calidad / Riesgos / Ruta crítica
- **Justificación de la selección:** Es el único proceso que demuestra los 14 RNF. Si falla, los defectos llegan a producción sin ser vistos, como un monto alterado al importar (`RSG-17`) o un hallazgo omitido (`RSG-03`). Incidencias: 14 RNF (`RNF-01` a `RNF-14`), 6 riesgos (`RSG-02`, `RSG-03`, `RSG-07`, `RSG-13`, `RSG-14`, `RSG-17`) y 3 actividades de la ruta crítica (`ACT-21`, `ACT-24` y `ACT-25`), además de dos actividades casi críticas (`ACT-22` y `ACT-23`).

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

El proceso opera de forma continua durante la construcción mediante pruebas unitarias por incremento (`H4`–`H6`) y se consolida en la etapa de verificación y validación integral (**H7**, semanas 15 a 20) y en el piloto real (**H8**, semanas 20 a 22, ver [[04c-Modelo-Ciclo-Vida]]). Se unifican los procesos técnicos **6.4.9 Verificación** (comprobar que el sistema cumple sus requisitos especificados: 30 RF y 14 RNF) y **6.4.11 Validación** (demostrar en un entorno operativo real que el sistema logra las metas de negocio de -30 % en tiempo y -20 % en errores).

### 2.1 Proceso 6.4.9 *Verification*

**Propósito citado (6.4.9.1):** "The purpose of the Verification process is to provide objective evidence that a system or system element fulfills its specified requirements and characteristics."

| Actividad y tarea de 6.4.9.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **a) Prepare for verification.** 1) "Identify verification scope, objectives, constraints, and critical verification parameters." | **Se aplica** | El alcance cubre los 30 RF (criterios Dado/Cuando/Entonces), los 14 RNF (umbrales de rendimiento, seguridad, disponibilidad, usabilidad y accesibilidad) y el bloqueo por retiro en ≤ 10 s. Se fija como restricción estricta el uso exclusivo de datos sintéticos o anonimizados (`RSG-08`). |
| a) 2) "Define a verification strategy." | **Se aplica** | Estrategia en dos niveles: (1) verificación automatizada por incremento (pruebas unitarias y de integración continua con PyTest y Jest); y (2) verificación integral del sistema en **H7** combinando integración/regresión (`ACT-21`) seguida de pruebas especializadas en paralelo de rendimiento (`ACT-22`), seguridad/penetración (`ACT-23`) y usabilidad/accesibilidad (`ACT-24`). |
| a) 3) "Identify and plan for necessary enabling systems or services needed to support verification." | **Se aplica** | En `ACT-20` (semanas 3 y 4) se construyen los lotes contables sintéticos con errores sembrados (coma decimal `es-CO`, desbalances, duplicados y fechas alteradas) y se disponen el entorno de pruebas en la nube, herramientas de carga, analizador WCAG 2.1 AA y la subcontratación de prueba de penetración externa ($ 9.000.000). |
| **b) Perform verification.** 1) "Define and record verification procedures and criteria based on verification strategy." | **Se aplica** | Cada RF y RNF tiene casos de prueba trazados con precondiciones, datos de entrada y criterios objetivos de aprobación (ver [[08a-PMP]], sección 4.5). |
| b) 2) "Verify that the system or system element is properly integrated into the verification environment." | **Se aplica** | Antes de iniciar `ACT-21` (semana 15), se comprueba el despliegue completo de los tres incrementos en el entorno de pruebas con la base de datos SQL y los servicios de 2FA/correo conectados. |
| b) 3) "Conduct verification to demonstrate conformance to specified requirements and characteristics." | **Parcial** | La ejecución efectiva ocurre durante la construcción y en las actividades `ACT-21` a `ACT-25`; en esta etapa de planificación quedan definidas las actividades, los responsables y los lotes de prueba. |
| b) 4) "Record verification results, including anomalies and non-conformances." | **Se aplica** | Todo defecto detectado se registra como issue con label `defecto`, severidad, fase de detección y responsable para controlar la eficacia de eliminación de defectos y los tiempos de cierre. |
| **c) Manage results of verification.** 1) "Analyze verification results against verification criteria." | **Parcial** | Se define el criterio de salida de H7: 100 % de los 14 RNF con evidencia objetiva de cumplimiento y cero defectos críticos o altos abiertos. |
| c) 2) "Identify and record incidents and problems, and initiate corrective action." | **Se aplica** | Los defectos encontrados en `ACT-22`, `ACT-23` y `ACT-24` regresan al ciclo de corrección y regresión final (`ACT-25`) antes de autorizar el despliegue. |
| c) 3) "Record and maintain verification evidence in a repository." | **Se aplica** | Los reportes de cobertura, carga, seguridad y accesibilidad se archivan en la wiki y el repositorio para sustentar el informe de cierre de H7. |
| c) 4) "Provide feedback of verification results to applicable stakeholders." | **Se aplica** | QA reporta resultados al cierre de cada incremento (`H4`–`H6`) y presenta el informe consolidado de H7 al cliente y al comité evaluador. |

### 2.2 Proceso 6.4.11 *Validation*

**Propósito citado (6.4.11.1):** "The purpose of the Validation process is to provide objective evidence that the system, when in use, fulfills its business or mission objectives and stakeholder requirements, achieving its intended use in its intended operational environment."

| Actividad y tarea de 6.4.11.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **a) Prepare for validation.** 1) "Identify validation scope, objectives, constraints, and critical validation parameters." | **Se aplica** | El objetivo de validación es demostrar las metas de negocio `N-1` (`O1`): reducir al menos un 30 % el tiempo de auditoría y un 20 % los errores reportados respecto al proceso manual (`ACT-04`), además de comprobar la satisfacción `SUS ≥ 80` (`RNF-05`) y la curva de aprendizaje ≤ 2 h (`RNF-04`). |
| a) 2) "Define a validation strategy." | **Se aplica** | Se valida mediante sesiones con usuarios reales (auditores, contadores y gerentes financieros en `ACT-24`) y mediante un **piloto controlado con una auditoría real** (`ACT-28`, semanas 20 a 22) comparada directamente contra la línea base manual medida en `ACT-04`. |
| a) 3) "Identify and plan for necessary enabling systems or services needed to support validation." | **Se aplica** | Se presupuestan incentivos para participantes reales ($ 3.000.000), manuales de usuario por rol (`ACT-26`), el entorno de producción (`ACT-27`) y la auditoría real facilitada por el cliente. |
| **b) Perform validation.** 1) "Define and record validation procedures and criteria based on validation strategy." | **Se aplica** | Se definen los protocolos de tareas cronometradas, el cuestionario estándar SUS y la hoja de comparación de tiempos y hallazgos entre el piloto y la medición manual. |
| b) 2) "Verify that the system is properly integrated into the validation environment." | **Se aplica** | Precedido por `ACT-27` (despliegue en producción y pruebas de humo), garantizando que el piloto opere en las condiciones reales de red y permisos del cliente. |
| b) 3) "Conduct validation to demonstrate conformance to intended use in the operational environment." | **Parcial** | El protocolo queda planificado en `ACT-24` y `ACT-28`; su ejecución corresponde a las semanas 17–18 y 20–22 del cronograma. |
| b) 4) "Record validation results, including anomalies and non-conformances." | **Se aplica** | Se registran tiempos de ejecución, puntuación SUS, errores operativos y desviaciones observadas durante el piloto. |
| **c) Manage results of validation.** 1) "Analyze validation results against validation criteria." | **Parcial** | Se contrasta el tiempo y la tasa de errores del piloto frente a los umbrales de -30 % y -20 % para determinar la aceptación del producto. |
| c) 2) "Identify and record incidents and problems, and initiate corrective action." | **Se aplica** | Cualquier hallazgo de usabilidad o defecto operativo en el piloto se registra como issue y se prioriza antes de firmar el acta de cierre (`ACT-29`). |
| c) 3) "Record and maintain validation evidence in a repository." | **Se aplica** | El informe comparativo del piloto se incorpora a los entregables finales de **H8** y al acta de aceptación. |
| c) 4) "Provide feedback of validation results to applicable stakeholders." | **Se aplica** | Los resultados del piloto se presentan a la gerencia financiera y al equipo de auditoría del cliente en el cierre de H8. |

---

## 3. Caracterización según CMMI

Se persigue **GG 2 Institucionalizar un proceso gestionado** para garantizar que la calidad del producto se verifique de forma objetiva, independiente del desarrollador y repetible a lo largo de los incrementos.

> Se cita la traducción oficial de CMMI-DEV v1.3 (`CMU/SEI-2010-TR-033`), donde «gestionado» equivale a «administrado» y «meta» a «objetivo».

### 3.1 Meta y prácticas genéricas (GG 2)

| Práctica genérica (cita textual) | Decisión | Cómo se cumple en el proyecto |
|---|---|---|
| **GG 2 Institucionalizar un proceso gestionado:** "El proceso está institucionalizado como un proceso gestionado." | **Se aplica** | La verificación sigue procedimientos documentados desde `ACT-20`, con autoridad explícita de `QA` para detener una liberación si un RNF carece de evidencia ([[08a-PMP]], sección 8.6). |
| **GP 2.2 Planificar el proceso:** "Establecer y mantener el plan para realizar el proceso." | **Se aplica** | Definido en el plan de aceptación ([[08a-PMP]], sección 4.5) y programado en `ACT-20` a `ACT-25` y `ACT-28`. |
| **GP 2.3 Proporcionar recursos:** "Proporcionar recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Dedicación de `QA` (`saestradac-design`, 432 h), apoyo de `AB`, `FU` y `DS` en pruebas especializadas, prueba de penetración externa ($ 9.000.000) e incentivos para usuarios de usabilidad ($ 3.000.000). |
| **GP 2.4 Asignar responsabilidad:** "Asignar la responsabilidad y la autoridad para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | `QA` lidera el diseño de casos, los lotes sintéticos (`ACT-20`), la integración (`ACT-21`) y la usabilidad (`ACT-24`); `DS` coordina la seguridad (`ACT-23`); `AB` apoya las pruebas de carga (`ACT-22`). |
| **GP 2.6 Controlar los productos de trabajo:** "Poner los productos de trabajo seleccionados del proceso bajo los niveles de control apropiados." | **Se aplica** | Los casos de prueba, los lotes contables sintéticos, el registro de defectos y los informes de verificación quedan versionados en GitHub. |
| **GP 2.7 Identificar e involucrar a las partes interesadas relevantes:** "Identificar e involucrar a las partes interesadas relevantes del proceso, según lo planificado." | **Se aplica** | Participan auditores, contadores y gerentes financieros en las pruebas de usabilidad (`ACT-24`), en las revisiones de incremento (`H4`–`H6`) y en el piloto real (`ACT-28`). |
| **GP 2.10 Revisar el estado con el nivel directivo:** "Revisar con el nivel directivo las actividades, el estado y los resultados del proceso y resolver las cuestiones." | **Se aplica** | El informe de verificación de H7 y los resultados del piloto de H8 se revisan con el cliente y el comité evaluador como condición para firmar el acta de aceptación. |

*No seleccionadas:* **GP 2.1** (no existe una organización externa con políticas corporativas), **GP 2.5** (el equipo domina PyTest, Jest y evaluación heurística/SUS), **GP 2.8** (el seguimiento operativo ocurre en ejecución mediante los KPI de [[E2-03c-KPI-Verificacion-Pruebas]]) y **GP 2.9** (la independencia se asegura separando el rol de `QA` de la codificación principal, complementado con el subcontratista externo de *pentesting*).

### 3.2 Áreas de proceso Verificación (VER) y Validación (VAL)

**Propósito citado de VER:** "El propósito de la Verificación (VER) es asegurar que los productos de trabajo seleccionados cumplen los requisitos especificados."

**Propósito citado de VAL:** "El propósito de la Validación (VAL) es demostrar que un producto o componente de producto cumple con su uso previsto cuando se sitúa en su entorno previsto."

| Meta / práctica específica (cita textual) | Decisión | Justificación |
|---|---|---|
| **VER SG 1 Preparar la verificación:** "La preparación para la verificación se lleva a cabo." | **Se aplica** | Asegura que las pruebas no se improvisen al final de la construcción, sino que se preparen desde la semana 3 (`ACT-20`). |
| **VER SP 1.1 Seleccionar los productos de trabajo para la verificación:** "Seleccionar los productos de trabajo a verificar y los métodos de verificación que se usarán para cada uno." | **Se aplica** | Se seleccionan el documento de arquitectura (`H3`), los tres incrementos de software (`H4`–`H6`), los 14 RNF y el sistema integrado (`H7`), asignando a cada uno su método (revisión cruzada, pruebas automáticas, carga, penetración o evaluación con usuarios). |
| **VER SP 1.2 Establecer el entorno de verificación:** "Establecer y mantener el entorno necesario para dar soporte a la verificación." | **Se aplica** | Entorno aislado de pruebas en la nube (`ACT-10`) con datos sintéticos contables (`ACT-20`), sin acceso a datos reales de clientes (`RSG-08`). |
| **VER SP 1.3 Establecer los procedimientos y criterios de verificación:** "Establecer y mantener los procedimientos y criterios de verificación para los productos de trabajo seleccionados." | **Se aplica** | Criterios Dado/Cuando/Entonces para los 30 RF, umbrales cuantitativos para los 14 RNF y catálogo de errores sembrados para detectar fallos silenciosos (`RSG-03`, `RSG-17`). |
| **VER SG 2 Realizar revisiones entre pares:** "Se realizan revisiones entre pares sobre los productos de trabajo seleccionados." | **Se aplica** | Reduce el costo de corregir defectos tempranos en requisitos, diseño y código antes de llegar a pruebas de sistema. |
| **VER SP 2.1 Preparar las revisiones entre pares:** "Preparar las revisiones entre pares de los productos de trabajo seleccionados." | **Se aplica** | Se define la lista de verificación de revisión cruzada para artefactos de la wiki y *pull requests* de código. |
| **VER SP 2.2 Realizar las revisiones entre pares:** "Realizar las revisiones entre pares sobre los productos de trabajo seleccionados e identificar los problemas resultantes de la revisión." | **Se aplica** | Cada cambio de código lo revisa un par distinto al autor, y cada artefacto de línea base es verificado por otro integrante del equipo. |
| **VER SP 2.3 Analizar los datos de las revisiones entre pares:** "Analizar los datos sobre la preparación, realización y resultados de las revisiones entre pares." | **Parcial** | Durante la ejecución se analiza la recurrencia de defectos en las retrospectivas de cierre de hito ([[08a-PMP]], sección 4.2). |
| **VER SG 3 Verificar los productos de trabajo seleccionados:** "Los productos de trabajo seleccionados se verifican frente a sus requisitos especificados." | **Se aplica** | Constituye el núcleo de las actividades `ACT-21` a `ACT-25`. |
| **VER SP 3.1 Realizar la verificación:** "Realizar la verificación de los productos de trabajo seleccionados." | **Se aplica** | Ejecución de suites unitarias, integración/regresión (`ACT-21`), carga y disponibilidad (`ACT-22`), seguridad y penetración (`ACT-23`) y accesibilidad WCAG 2.1 AA (`ACT-24`). |
| **VER SP 3.2 Analizar los resultados de la verificación:** "Analizar los resultados de todas las actividades de verificación." | **Se aplica** | Se clasifican los defectos por severidad, se verifica que todos los errores sembrados sean capturados y se confirma el cumplimiento de los 14 RNF antes de liberar. |
| **VAL SG 1 Preparar la validación:** "La preparación para la validación se lleva a cabo." | **Se aplica** | Prepara el contraste objetivo del piloto frente al proceso manual. |
| **VAL SP 1.1 Seleccionar los productos para la validación:** "Seleccionar los productos y los componentes de producto a validar y los métodos de validación que se usarán para cada uno." | **Se aplica** | Se selecciona el sistema completo AuditTrack desplegado en producción (`ACT-27`), validado mediante pruebas de tareas con usuarios (`ACT-24`) y el piloto con auditoría real (`ACT-28`). |
| **VAL SP 1.2 Establecer el entorno de validación:** "Establecer y mantener el entorno necesario para dar soporte a la validación." | **Se aplica** | Entorno de producción del cliente con usuarios reales, roles configurados y una auditoría contable real previamente medida en `ACT-04`. |
| **VAL SP 1.3 Establecer los procedimientos y criterios de validación:** "Establecer y mantener los procedimientos y criterios de validación." | **Se aplica** | Criterios de éxito: reducción ≥ 30 % en tiempo de auditoría, reducción ≥ 20 % en errores reportados, `SUS ≥ 80` y curva de aprendizaje ≤ 2 h. |
| **VAL SG 2 Validar el producto o los componentes de producto:** "El producto o los componentes de producto se validan para asegurar que son adecuados para su uso en su entorno operativo previsto." | **Se aplica** | Culmina la demostración de valor de negocio ante el cliente en **H8**. |
| **VAL SP 2.1 Realizar la validación:** "Realizar la validación de los productos y componentes de producto seleccionados." | **Se aplica** | Ejecución del piloto (`ACT-28`) y de las sesiones cronometradas con auditores, contadores y gerentes financieros (`ACT-24`). |
| **VAL SP 2.2 Analizar los resultados de la validación:** "Analizar los resultados de las actividades de validación." | **Se aplica** | Comparación cuantitativa entre el piloto y la línea base manual de `ACT-04` para emitir el informe final y firmar el acta de aceptación (`ACT-29`). |

### 3.3 Limitaciones y adaptaciones al contexto académico

- **VER y VAL pertenecen al nivel de madurez 3 de CMMI**, mientras que el equipo opera con prácticas genéricas de nivel 2 (**GG 2**). Se incorporan ambas áreas porque sin ellas la planificación carecería de criterios objetivos para demostrar los 14 RNF y las metas del negocio; no se declara madurez organizacional de nivel 3.
- **Unificación de Verificación y Validación en un solo proceso del mapa.** En [[03a-Mapa-Procesos-Caracterizacion]], ambos procesos técnicos de ISO 12207 se consolidan bajo **Verificación y Pruebas** liderado por `QA`, manteniendo claramente diferenciados sus entregables: verificación técnica en **H7** y validación operativa mediante piloto en **H8**.
- **Simulación de carga y datos sintéticos en lugar de datos reales en pruebas.** Debido a la Ley 1581 de 2012 (`RSG-08`), la verificación (`ACT-20` a `ACT-25`) utiliza exclusivamente lotes sintéticos con errores sembrados; los datos contables reales solo ingresan en el entorno controlado del cliente durante el piloto de validación (`ACT-28`).

---

## 4. Narrativa de implementación consolidada

El proceso de **Verificación y Pruebas** se planifica desde el inicio del proyecto (**GP 2.2**) bajo el liderazgo de `QA` (`saestradac-design`), quien cuenta con dedicación exclusiva para calidad, el apoyo técnico de `AB`, `FU` y `DS` en pruebas especializadas, y presupuesto para participantes de usabilidad y auditoría externa de seguridad (**GP 2.3, GP 2.4**). Al aprobarse la línea base de requisitos en **H2**, `QA` define el alcance, los objetivos y la estrategia de verificación y validación (**ISO 6.4.9.3 a.1–a.2; 6.4.11.3 a.1–a.2; VER SG 1; VAL SG 1**), seleccionando los productos de trabajo a evaluar —arquitectura, incrementos, los 14 RNF y el sistema completo— junto con sus métodos y criterios objetivos (**VER SP 1.1, SP 1.3; VAL SP 1.1, SP 1.3**).

Como preparación temprana, durante las semanas 3 y 4 (`ACT-20`), `QA` acondiciona el entorno aislado de pruebas (**VER SP 1.2**) y construye los lotes contables sintéticos con errores sembrados específicos del dominio colombiano: montos con coma decimal y punto de miles, asientos desbalanceados, comprobantes duplicados y fechas alteradas (**6.4.9.3 a.3, b.1**). En paralelo, durante la construcción de los tres incrementos (`H4`–`H6`), el equipo aplica revisiones entre pares en cada cambio de código y artefacto de wiki (**VER SG 2, SP 2.1–SP 2.3**) y ejecuta pruebas unitarias automatizadas para detectar defectos antes de integrar.

**Ejemplo práctico de verificación y validación en la ruta crítica.** Al cerrarse el Incremento 3 en **H6** (30/04/2027), los tres incrementos se despliegan en el entorno de pruebas (**6.4.9.3 b.2**) y comienza la fase intensiva **H7** con la actividad crítica `ACT-21` (pruebas de integración y regresión) (**6.4.9.3 b.3; VER SG 3, SP 3.1**). `QA` ejecuta la suite completa contra los lotes de `ACT-20` para comprobar que ningún monto se altere silenciosamente (`RSG-17`), que el motor no omita hallazgos ni dispare falsos positivos (`RSG-03`) y que el retiro de un usuario de una auditoría bloquee su acceso en 10 s o menos (`RF-21`, `RSG-07`). Superada la integración, se ejecutan en paralelo tres frentes especializados: `AB` y `QA` someten el sistema a 10.000 transacciones simultáneas en `ACT-22` para verificar tiempos < 5 s (`RNF-01`) e informes ≤ 3 s (`RNF-02`); el subcontratista externo ejecuta en `ACT-23` la prueba de penetración sobre 2FA, cifrado, aislamiento entre auditorías y bitácora inalterable (`RNF-08`, `RNF-09`, `RNF-14`); y `FU` con `QA` evalúan en `ACT-24` (ruta crítica) la accesibilidad WCAG 2.1 AA, la curva de aprendizaje ≤ 2 h y el cuestionario SUS con usuarios reales (**GP 2.7**).

Cada anomalía encontrada en estas pruebas se documenta como un issue `defecto` bajo control de configuración (**6.4.9.3 b.4, c.2; GP 2.6**). En la actividad crítica `ACT-25`, el equipo corrige los defectos abiertos y ejecuta la regresión final hasta que `QA` analiza los resultados (**6.4.9.3 c.1; VER SP 3.2**), archiva las evidencias en el repositorio (**6.4.9.3 c.3**) y emite el informe de verificación de los 14 RNF para aprobar **H7** (**6.4.9.3 c.4**). A continuación, tras el despliegue en producción y las pruebas de humo (`ACT-27`), el sistema entra al entorno operativo del cliente (**6.4.11.3 b.2; VAL SP 1.2**) para ejecutar el piloto `ACT-28` sobre una auditoría contable real (**6.4.11.3 b.1, b.3; VAL SG 2, SP 2.1**). Al finalizar el piloto, `QA` y `DP` comparan los tiempos y errores registrados contra la línea base manual medida al inicio del proyecto en `ACT-04` (**6.4.11.3 b.4, c.1–c.3; VAL SP 2.2**), verificando que se supere el ahorro del 30 % en tiempo y del 20 % en errores; estos resultados se presentan al cliente y al comité evaluador (**6.4.11.3 c.4; GP 2.10**) como respaldo objetivo para firmar el acta de aceptación y cerrar el proyecto en **H8**.