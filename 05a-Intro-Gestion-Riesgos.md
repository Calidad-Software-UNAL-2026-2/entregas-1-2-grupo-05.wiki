# Paso 5.1 — Introducción a la Gestión de Riesgos

## 1. Introducción

### 1.1 Propósito

Este documento define cómo el equipo gestiona los riesgos de AuditTrack, desde la estrategia hasta el seguimiento. Su resultado es el **Registro de Riesgos**, que establece la línea base de riesgos del proyecto: 22 riesgos con causa, efecto, responsable, análisis cualitativo, estrategia de respuesta y plan de acción.

AuditTrack produce evidencia para terceros. Si un riesgo se materializa, el daño no se limita al software: un monto mal importado o un hallazgo alterado puede llevar a un auditor a una conclusión equivocada. Por eso el equipo prioriza la **integridad del dato**, la **independencia del auditor** y la **trazabilidad** por encima de la velocidad de entrega.

### 1.2 Documentos complementarios

| Página / artefacto | Relación con este documento |
|---|---|
| [[01-Extension-Modelo-Verbal]] | Fuente de los riesgos del bloqueo por retiro (RSG-07) |
| [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]] | Objetivos que los riesgos pueden afectar |
| [[02e-Requisitos-Interfaz]] | Fuente de los riesgos externos (RSG-01, RSG-16) |
| Issues + vista **Registro de Requisitos** | Los 30 RF y 14 RNF que se revisaron para identificar riesgos |
| [[03a-Mapa-Procesos-Caracterizacion]] | Procesos en los que se ejecutan las respuestas |
| [[04b-Declaracion-Alcance]] | Límites del alcance (RSG-15) |
| Issues con label `riesgo` + vista **Registro de Riesgos** | Resultado de este proceso |
| [[06a-Intro-Estimacion]], [[06b-Presupuesto-Curva-S]] | Reciben la exposición para dimensionar la reserva de contingencia |
| [[07a-Aplicacion-Normativa]] | Usa el registro para seleccionar los procesos críticos |

### 1.3 Cómo abordará el equipo los riesgos

El equipo trata el riesgo como una actividad continua, no como una tabla que se llena una vez. Primero fija las reglas: fuentes, escalas y umbrales. Después identifica riesgos leyendo cada RF, RNF, interfaz y actividad del cronograma con una pregunta: ¿qué podría hacer que esto falle y quién resultaría afectado? Luego los valora con una matriz de probabilidad por impacto, define una respuesta y asigna un responsable. Por último, revisa el registro en cada cierre de hito y al final de cada semana en la que se trabaje una actividad de la ruta crítica.

---

## 2. Uso y adaptación de las normas (*tailoring*)

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.4 Gestión de riesgos

**Propósito citado (6.3.4.1):** "The purpose of the Risk Management process is to identify, analyze, treat and monitor the risks continually."

**Contexto que justifica la adaptación.** El proyecto se planifica en el marco de una licitación: aún no hay ejecución ni proveedores contratados. Se aplican por completo las actividades que producen la línea base de riesgos y, de forma parcial, las que dependen de la ejecución.

| Actividad y tarea de 6.3.4.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **a) Plan risk management.** 1) "Define the risk management strategy." | **Se aplica** | Sin estrategia, cada integrante valoraría con su propio criterio. Queda en la sección 3. |
| a) 2) "Define and record the context of the Risk Management process." | **Se aplica** | El contexto fija interesados, fuentes y categorías. Es lo que hace específico el registro: auditoría contable, datos de terceros y normativa colombiana. |
| **b) Manage the risk profile.** 1) "Define and record the risk thresholds and conditions under which a level of risk may be accepted." | **Se aplica** | Permite decidir qué riesgos se pueden aceptar. Sin umbral, aceptar sería una opinión. |
| b) 2) "Establish and maintain a risk profile." | **Se aplica** | El perfil es el Registro de Riesgos en los issues con label `riesgo`. |
| b) 3) "Periodically provide the relevant risk profile to stakeholders based upon their needs." | **Parcial** | Se comunica a través de la vista del Project y en las revisiones con el docente o monitor. No hay otros interesados reales a quienes reportar. |
| **c) Analyze risks.** 1) "Identify risks in the categories described in the risk management context." | **Se aplica** | Produce los 22 riesgos del registro. |
| c) 2) "Estimate the likelihood of occurrence and consequences of each identified risk." | **Se aplica, de forma cualitativa** | La rúbrica no exige análisis cuantitativo y el equipo carece de datos históricos. |
| c) 3) "Evaluate each risk against its risk thresholds." | **Se aplica** | Clasifica los riesgos en alto, medio o bajo. |
| c) 4) "For each risk that does not meet its risk threshold, define and record recommended treatment strategies and measures." | **Se aplica y se amplía** | Se definen estrategia y plan para todos los riesgos, incluso los que cumplen el umbral, porque la rúbrica lo exige. |
| **d) Treat risks.** 1) "Identify recommended alternatives for risk treatment." | **Se aplica** | Cada riesgo no aceptado tiene una acción preventiva y una de contingencia. |
| d) 2) "Implement risk treatment alternatives for which the stakeholders determine that actions should be taken to make a risk acceptable." | **Parcial** | La implementación ocurre en la ejecución. Aquí se integra al plan: varias respuestas ya son actividades del cronograma (ACT-04, ACT-09, ACT-20, ACT-23). |
| d) 3) "When the stakeholders accept a risk that does not meet its threshold, consider it a high priority and monitor it continually to determine if future risk treatment actions are necessary or if its priority has changed." | **No se aplica** | Ningún riesgo por encima del umbral fue aceptado. Los aceptados (RSG-19 y RSG-20) están por debajo. |
| d) 4) "Once a risk treatment is selected, coordinate management action." | **Se aplica** | Cada respuesta tiene un responsable y se vincula a actividades y reservas. |
| **e) Monitor risks.** 1) "Continually monitor risks and the risk management context for changes and evaluate the risks when their state has changed." | **Parcial** | Se define la frecuencia y un disparador observable por riesgo. El seguimiento real corresponde a la ejecución. |
| e) 2) "Implement and monitor measures to evaluate the effectiveness of risk treatments." | **No se aplica en esta entrega** | Requiere datos de ejecución. Se deja registrado el nivel residual esperado para poder contrastarlo después. |
| e) 3) "Continually monitor for the emergence of new risks and sources throughout the life cycle." | **Parcial** | Se planifica una revisión en cada hito. Los riesgos nuevos continúan la numeración RSG. |

*Proceso relacionado no seleccionado:* 6.3.2 Evaluación y control del proyecto. Supone medir el avance real, y en esta entrega todavía no hay ejecución.

### 2.2 CMMI — Meta y prácticas genéricas

Se persigue **GG 2 Institucionalizar un proceso gestionado**: "El proceso está institucionalizado como un proceso gestionado." Se busca que la gestión de riesgos no dependa de la memoria o la experiencia de una sola persona.

> Se cita la traducción oficial de CMMI-DEV v1.3 (CMU/SEI-2010-TR-033). Las páginas 02a y 04a usan otra traducción: «administrado» equivale aquí a «gestionado» y «objetivo» a «meta».

| Práctica genérica (cita textual) | Decisión | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso:** "Establecer y mantener el plan para realizar el proceso." | **Se aplica** | Plan breve de la sección 3.1 |
| **GP 2.3 Proporcionar recursos:** "Proporcionar recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | GitHub (issues, labels y Project), esfuerzo en ACT-02, asesoría legal y contable, y reserva de contingencia |
| **GP 2.4 Asignar responsabilidad:** "Asignar la responsabilidad y la autoridad para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Un responsable (*Assignee*) por riesgo, según el rol |
| **GP 2.6 Controlar los productos de trabajo:** "Poner los productos de trabajo seleccionados del proceso bajo los niveles de control apropiados." | **Se aplica** | Historial de la wiki y de los issues. Todo cambio de probabilidad, impacto o estrategia se justifica con un comentario |
| **GP 2.7 Identificar e involucrar a las partes interesadas relevantes:** "Identificar e involucrar a las partes interesadas relevantes del proceso, según lo planificado." | **Se aplica** | Cada riesgo señala a los actores afectados. El docente o monitor aclara dudas en nombre del cliente |
| **GP 2.8 Monitorizar y controlar el proceso:** "Monitorizar y controlar el proceso frente al plan para realizar el proceso y tomar las acciones correctivas apropiadas." | **Parcial** | Se definen disparadores y frecuencia. El control real queda para la ejecución |
| **GP 2.10 Revisar el estado con el nivel directivo:** "Revisar con el nivel directivo las actividades, el estado y los resultados del proceso y resolver las cuestiones." | **Se aplica** | Los riesgos altos se presentan al docente o monitor, que cumple el papel de comité evaluador |

*No seleccionadas:* GP 2.1 (el equipo no tiene una organización que emita políticas), GP 2.5 (la técnica cualitativa no exige una formación adicional a la del curso) y GP 2.9 (la evaluación independiente se sustituye por la revisión cruzada del Paso 8).

### 2.3 CMMI — Área de proceso Gestión de Riesgos (RSKM)

**Propósito citado:** "El propósito de la Gestión de Riesgos (RSKM) es identificar problemas potenciales antes de que ocurran, para que las actividades de tratamiento de riesgos puedan planificarse e invocarse según sea necesario a lo largo de la vida del producto o del proyecto para mitigar los impactos adversos sobre la consecución de objetivos."

| Meta / práctica específica (cita textual) | Decisión | Justificación |
|---|---|---|
| **SG 1 Preparar la gestión de riesgos:** "La preparación de la gestión de riesgos se lleva a cabo." | **Se aplica** | Es la base de una valoración comparable |
| SP 1.1 Determinar las fuentes y las categorías de riesgos: "Determinar las fuentes y las categorías de los riesgos." | **Se aplica** | Seis categorías propias del dominio (sección 3.2) |
| SP 1.2 Definir los parámetros de riesgos: "Definir los parámetros usados para analizar y clasificar los riesgos y para controlar el esfuerzo de la gestión de riesgos." | **Se aplica** | Escalas y umbrales de las secciones 3.3 y 3.4 |
| SP 1.3 Establecer una estrategia de gestión de riesgos: "Establecer y mantener la estrategia que se usará para la gestión de riesgos." | **Se aplica** | Sección 3 |
| **SG 2 Identificar y analizar los riesgos:** "Los riesgos se identifican y analizan para determinar su importancia relativa." | **Se aplica** | Produce la línea base |
| SP 2.1 Identificar los riesgos: "Identificar y documentar los riesgos." | **Se aplica** | Un issue por riesgo |
| SP 2.2 Evaluar, clasificar y priorizar los riesgos: "Evaluar y clasificar cada riesgo identificado usando las categorías y los parámetros definidos para el riesgo, y determinar su prioridad relativa." | **Se aplica** | Matriz de probabilidad por impacto |
| **SG 3 Mitigar los riesgos:** "Los riesgos son tratados y mitigados de manera apropiada para reducir los impactos adversos sobre la obtención de los objetivos." | **Parcial** | Se planifica; la ejecución es posterior |
| SP 3.1 Desarrollar los planes de mitigación de riesgos: "Desarrollar un plan de mitigación de riesgos en concordancia con la estrategia de gestión de riesgos." | **Se aplica** | Campo *Plan de acción* de cada issue |
| SP 3.2 Implementar los planes de mitigación de riesgos: "Monitorizar el estado de cada riesgo periódicamente e implementar el plan de mitigación de riesgos según sea apropiado." | **Parcial** | Se definen disparadores y frecuencia; la implementación ocurre en la ejecución |

**Práctica de apoyo en otra área — Planificación del Proyecto (PP), SP 2.2 Identificar los riesgos del proyecto:** "Identificar y analizar los riesgos del proyecto." **Se aplica**: es la práctica de PP que se pospuso en 04a y que este paso desarrolla.

### 2.4 Limitaciones y adaptaciones

- **RSKM pertenece al nivel de madurez 3**, mientras que el equipo opera con prácticas genéricas del nivel 2. Se toma RSKM porque PP SP 2.2 por sí sola no exige umbrales ni planes de mitigación. No se afirma que el equipo tenga nivel 3: eso requeriría un proceso definido a nivel de organización (GG 3).
- **La 12207 no prescribe escalas ni técnicas.** El equipo eligió una matriz de 3 × 3 porque el formulario de issues ofrece tres niveles por dimensión. Su costo es una menor resolución: riesgos distintos pueden empatar, y por eso el empate se resuelve a favor del riesgo ligado a la ruta crítica.
- **La 12207 admite que un riesgo sea también una oportunidad.** El registro se limita a amenazas, porque el formulario solo ofrece evitar, transferir, mitigar y aceptar.
- **Contexto académico:** la probabilidad se estima por juicio del equipo y no por frecuencia observada. Se compensa con un disparador medible en cada riesgo.

---

## 3. Estrategia de gestión de riesgos

### 3.1 Plan breve del proceso

| Paso | Actividad | Responsable | Criterio de salida |
|---|---|---|---|
| 1 | Definir contexto, categorías, escalas y umbrales | Dirección de proyecto (DP) | Secciones 3.2 a 3.4 acordadas |
| 2 | Identificar riesgos por RF, RNF, interfaz y actividad | Todo el equipo | Un issue `[RSG-XX]` por riesgo |
| 3 | Valorar y priorizar | Todo el equipo | Probabilidad, impacto y nivel asignados |
| 4 | Definir estrategia, plan y responsable | Responsable del riesgo | Formulario completo y *Assignee* asignado |
| 5 | Aprobar la línea base de riesgos | Todo el equipo | Vista **Registro de Riesgos** revisada por otra persona |
| 6 | Revisar en cada hito | DP | Comentario en los issues que cambien |

### 3.2 Fuentes y categorías

| Categoría | Qué reúne | Riesgos |
|---|---|---|
| Externa | Software contable, nube y proveedores de 2FA y correo | RSG-01, RSG-16 |
| Técnica | Rendimiento, análisis, concurrencia y escalabilidad | RSG-02, RSG-03, RSG-07, RSG-21 |
| Datos y seguridad | Integridad del dato financiero, confidencialidad y evidencia | RSG-05, RSG-09, RSG-17, RSG-22 |
| Normativa y legal | Datos personales, conservación e independencia del auditor | RSG-06, RSG-08, RSG-10, RSG-20 |
| Gestión | Alcance, plazo, metas y equipo | RSG-04, RSG-11, RSG-15, RSG-18, RSG-19 |
| Usuario y adopción | Disponibilidad, aprendizaje y accesibilidad | RSG-12, RSG-13, RSG-14 |

### 3.3 Parámetros

| Probabilidad | Valor | Criterio | | Impacto | Valor | Criterio |
|---|---|---|---|---|---|---|
| Baja | 1 | Menos de 20 % | | Bajo | 1 | Hasta 2 días de retraso, sin RNF afectado |
| Media | 2 | Entre 20 % y 50 % | | Medio | 2 | De 3 a 9 días, o un RNF afectado que se puede recuperar |
| Alta | 3 | Más de 50 % | | Alto | 3 | 10 días o más, RNF contractual incumplido o evidencia contable comprometida |

### 3.4 Umbrales de aceptación (exposición = probabilidad × impacto)

| Nivel | Exposición | Regla |
|---|---|---|
| **Alto** | 6 o 9 | No se puede aceptar. Exige evitar, transferir o mitigar, con seguimiento semanal |
| **Medio** | 3 o 4 | Se trata, o se acepta con plan de contingencia. Se revisa en cada hito |
| **Bajo** | 1 o 2 | Se puede aceptar con contingencia. Se revisa en cada hito |

---

## 4. Línea base de riesgos

![Matriz de probabilidad por impacto](https://raw.githubusercontent.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/main/docs/entrega-1/img/matriz-riesgos.png)

Se identificaron **22 riesgos**: 12 altos, 9 medios y 1 bajo. Las estrategias son mitigar (13), evitar (5), transferir (2) y aceptar (2). Los tres de mayor exposición son RSG-01 (API contable), RSG-04 (disponibilidad contradictoria) y RSG-17 (montos alterados sin error visible).

| Código | Riesgo | Categoría | P | I | Exposición | Estrategia | Responsable | Residual esperado |
|---|---|---|---|---|---|---|---|---|
| RSG-01 | API del software contable no disponible o incompatible | Externa | Alta | Alto | 9 (Alto) | Mitigar | AB | 4 (Medio) |
| RSG-02 | No cumplir 10.000 transacciones en menos de 5 s con todas las reglas activas | Técnica | Media | Alto | 6 (Alto) | Mitigar | AB | 3 (Medio) |
| RSG-03 | El motor omite hallazgos o genera demasiados falsos positivos | Técnica | Media | Alto | 6 (Alto) | Mitigar | QA | 3 (Medio) |
| RSG-04 | Compromiso de disponibilidad contradictorio (90 % frente a 99,9 %) | Gestión | Alta | Alto | 9 (Alto) | Evitar | QA | 2 (Bajo) |
| RSG-05 | Exposición de datos financieros entre empresas o auditorías | Datos y seguridad | Media | Alto | 6 (Alto) | Mitigar | DS | 3 (Medio) |
| RSG-06 | Pérdida de segregación de funciones por el acceso administrativo transversal | Normativa y legal | Media | Alto | 6 (Alto) | Evitar | DP | 2 (Bajo) |
| RSG-07 | El bloqueo por retiro supera 10 s o pierde trabajo guardado | Técnica | Media | Medio | 4 (Medio) | Mitigar | FU | 2 (Bajo) |
| RSG-08 | Incumplimiento en el tratamiento de datos personales | Normativa y legal | Media | Alto | 6 (Alto) | Transferir | DP | 3 (Medio) |
| RSG-09 | Bitácora alterable por personal con acceso a la base de datos | Datos y seguridad | Baja | Alto | 3 (Medio) | Mitigar | DS | 2 (Bajo) |
| RSG-10 | Política de conservación de evidencias sin definir | Normativa y legal | Media | Medio | 4 (Medio) | Evitar | QA | 2 (Bajo) |
| RSG-11 | Metas de -30 % y -20 % imposibles de demostrar | Gestión | Alta | Medio | 6 (Alto) | Mitigar | QA | 2 (Bajo) |
| RSG-12 | Usuarios clave no disponibles por cierre contable y temporada tributaria | Usuario y adopción | Alta | Medio | 6 (Alto) | Mitigar | FU | 2 (Bajo) |
| RSG-13 | No alcanzar SUS de 80 ni la curva de aprendizaje de 2 h | Usuario y adopción | Media | Medio | 4 (Medio) | Mitigar | FU | 2 (Bajo) |
| RSG-14 | Gráficos e informes no accesibles según WCAG 2.1 AA | Usuario y adopción | Media | Medio | 4 (Medio) | Mitigar | FU | 2 (Bajo) |
| RSG-15 | Crecimiento del alcance por nuevos conectores y formatos | Gestión | Alta | Medio | 6 (Alto) | Evitar | DP | 2 (Bajo) |
| RSG-16 | Caída de terceros que impide el 99,9 % | Externa | Media | Medio | 4 (Medio) | Transferir | DS | 2 (Bajo) |
| RSG-17 | Importación de montos o fechas alterados sin error visible | Datos y seguridad | Alta | Alto | 9 (Alto) | Mitigar | AB | 3 (Medio) |
| RSG-18 | Estimación sin datos históricos frente a un plazo fijo | Gestión | Media | Alto | 6 (Alto) | Mitigar | DP | 4 (Medio) |
| RSG-19 | Indisponibilidad de un integrante con rol único | Gestión | Media | Medio | 4 (Medio) | Aceptar | DP | 4 (Medio) |
| RSG-20 | Cambio normativo contable o tributario durante el proyecto | Normativa y legal | Baja | Medio | 2 (Bajo) | Aceptar | QA | 1 (Bajo) |
| RSG-21 | Escalabilidad sin volumen objetivo definido | Técnica | Media | Medio | 4 (Medio) | Evitar | AB | 2 (Bajo) |
| RSG-22 | Contenido malicioso en archivos importados o exportados | Datos y seguridad | Baja | Alto | 3 (Medio) | Mitigar | DS | 2 (Bajo) |

Roles e integrantes (asignados por sorteo con acuerdo del equipo): **DP** = Dirección de proyecto / Product Owner (`AbrahaMD1010`); **AB** = Arquitectura y backend (Python/SQL) (`Jolrueda`); **FU** = Frontend y UX (JavaScript) (`ssaldarriagas-crypto`); **QA** = Aseguramiento de calidad (`saestradac-design`); **DS** = DevOps, seguridad y backend (`andresaris1`). El responsable de cada riesgo es el *Assignee* de su issue.

### 4.1 Riesgos que no son evidentes sin conocer el dominio

- **RSG-17, dato alterado sin error.** En Colombia se usa coma decimal y punto de miles. Un archivo mal interpretado no produce un fallo, sino una cifra distinta y válida. Validar el formato no basta: hay que conciliar totales de débito y crédito contra el origen.
- **RSG-06, independencia del auditor.** RF-03 permite al administrador actuar como auditor. Puede funcionar exactamente como fue pedido y, aun así, invalidar el resultado: quien administra los accesos también podría modificar los hallazgos.
- **RSG-12, calendario contable.** Un inicio en enero coincide con el cierre de estados financieros y las asambleas ordinarias del primer trimestre, justo cuando se necesita a los auditores y contadores en los talleres.
- **RSG-11, metas sin punto de comparación.** Reducir 30 % el tiempo y 20 % los errores no se puede demostrar sin medir antes el proceso manual. De ahí nace ACT-04.
- **RSG-16, disponibilidad compuesta.** Con 2FA obligatorio, una caída del proveedor de autenticación equivale a una caída de AuditTrack. El 99,9 % depende de terceros.
- **RSG-22, inyección de fórmulas.** Un informe exportado a Excel puede ejecutar contenido malicioso que llegó dentro de un archivo importado.

---

## 5. Narrativa de implementación

### 5.1 Un proceso planificado, con recursos y responsables

El equipo gestiona los riesgos como un proceso gestionado (**GG 2 Institucionalizar un proceso gestionado**), no como una reacción a los problemas. La dirección de proyecto (DP) mantiene el plan breve de la sección 3.1 (**GP 2.2**). Los recursos son los issues, el label `riesgo` y la vista del Project, el esfuerzo de ACT-02, la asesoría legal y contable presupuestada y la reserva de contingencia (**GP 2.3**). Cada riesgo tiene un responsable con autoridad para activar su contingencia (**GP 2.4**): por ejemplo, arquitectura y backend (AB) puede ordenar el conector simulado de RSG-01 sin esperar una reunión.

### 5.2 Preparar: estrategia, contexto y umbrales

En ACT-02, DP define la estrategia (**ISO 6.3.4.3 a.1; RSKM SG 1 y SP 1.3**) y registra el contexto (**a.2**). Para AuditTrack el contexto incluye un producto cuya salida es evidencia, datos financieros de terceros, normativa colombiana y un plazo fijo de seis meses. De él salen las seis categorías (**SP 1.1**), las escalas (**SP 1.2**) y los umbrales, que fijan bajo qué condiciones se acepta un riesgo (**b.1**).

### 5.3 Identificar y analizar

Cada integrante revisa los RF, RNF, interfaces y actividades a su cargo e identifica riesgos por categoría (**c.1; RSKM SG 2 y SP 2.1; PP SP 2.2**). Calidad (QA), por ejemplo, compara cada RNF con el modelo verbal y encuentra que RNF-03 declara 90 % de disponibilidad donde el cliente pide 99,9 %: nace RSG-04. El equipo estima probabilidad y consecuencia (**c.2**), contrasta el resultado con los umbrales (**c.3**) y prioriza (**SP 2.2**). RSG-04 obtiene 9, queda en nivel alto y no puede aceptarse. Para ese riesgo, y para todos los que superan el umbral, se registran estrategia y medidas (**c.4**).

### 5.4 Tratar

El responsable propone alternativas (**d.1; RSKM SG 3**) y desarrolla el plan (**SP 3.1**), con una acción preventiva y una de contingencia. La respuesta elegida se coordina con el resto del plan (**d.4**): RSG-01 y RSG-02 originan la prueba técnica ACT-09, RSG-11 origina la medición ACT-04 y RSG-03 y RSG-17 originan los lotes sintéticos con errores sembrados de ACT-20. Durante la ejecución, esas acciones se implementan cuando los interesados decidan que hacen falta para volver aceptable el riesgo (**d.2; SP 3.2**). La tarea **d.3** no se activa, porque ningún riesgo por encima del umbral fue aceptado.

### 5.5 Seguir y comunicar

Los 22 issues forman el perfil de riesgos (**b.2**) y quedan bajo control de cambios: modificar la probabilidad o la estrategia exige un comentario que lo justifique (**GP 2.6**). En cada hito, DP revisa el registro y sus disparadores (**e.1; GP 2.8**), pregunta si aparecieron riesgos nuevos (**e.3**) y comparte la vista con los interesados según su necesidad (**b.3; GP 2.7**): al gerente financiero le interesan los riesgos de los informes, y al equipo de TI, los de disponibilidad. Los riesgos altos se presentan al docente o monitor, que representa al comité evaluador (**GP 2.10**). La medición de la eficacia de las respuestas (**e.2**) queda para la ejecución, con el nivel residual esperado como referencia.

**Ejemplo completo.** En la semana 13, mientras se construye el motor (ACT-16), la prueba automática de RSG-02 marca 4,3 s y supera el disparador de 4 s. AB comenta el issue, sube la probabilidad a alta (**e.1**) y aplica la contingencia: precalcula agregados al importar (**d.2, SP 3.2**). En la revisión del hito H6, DP comprueba que la prueba volvió a 3,1 s, restablece el nivel y deja constancia en el issue (**GP 2.6, GP 2.8**).

### 5.6 Resultado

Al cerrar este paso, el proyecto tiene una línea base de riesgos conocida por todos, con responsables, disparadores y respuestas integradas al cronograma y al presupuesto. La exposición alimenta la reserva de contingencia del Paso 6, y las causas se usan en el Paso 7 para elegir los procesos críticos.
