# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

## 1. Introducción

### 1.1 Propósito

Este documento define cómo el equipo estima el esfuerzo, construye el cronograma y calcula el presupuesto de AuditTrack. Sus resultados son la estimación por Puntos de Función y Planning Poker, el cronograma con PERT y ruta crítica, y el presupuesto con reservas y curva S.

### 1.2 Documentos complementarios

| Página / artefacto | Relación con este documento |
|---|---|
| Issues + vista **Registro de Requisitos** | Insumo: 30 RF y 14 RNF |
| [[02e-Requisitos-Interfaz]] | Insumo: interfaces externas del conteo FPA |
| [[03a-Mapa-Procesos-Caracterizacion]] | Insumo: procesos y roles |
| [[04b-Declaracion-Alcance]], [[04c-Modelo-Ciclo-Vida]] | Insumo: EDT, restricciones y ciclo de vida |
| [[05a-Intro-Gestion-Riesgos]] | Insumo: exposición que dimensiona la contingencia |
| Issues con label `actividad` + vista **Roadmap** | Resultado: cronograma |
| [[06b-Presupuesto-Curva-S]] | Resultado: presupuesto y curva S |
| [[07a-Aplicacion-Normativa]] | Usa la ruta crítica para seleccionar procesos |

### 1.3 Cómo abordará el equipo la estimación, el cronograma y el presupuesto

El equipo no confía en una sola técnica. FPA mide el tamaño desde lo que el usuario recibe, Planning Poker lo mide desde la dificultad que perciben quienes construyen y PERT incorpora la incertidumbre de cada actividad. Si las tres coinciden, la propuesta es defendible. Si difieren, la diferencia señala dónde falta entender el problema. El cronograma nace de la EDT y los costos nacen del cronograma, de modo que un cambio en una actividad se propaga hasta la curva S.

---

## 2. Uso y adaptación de las normas (*tailoring*)

### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Planificación del proyecto

**Propósito citado (6.3.1.1):** "The purpose of the Project Planning process is to produce and coordinate effective and workable plans."

**Contexto que justifica la adaptación.** El ejercicio de 04a aplicó la actividad a) y pospuso la b) para este paso. Aquí se desarrolla la actividad b) con los entregables de la actividad a) como entrada.

| Actividad y tarea de 6.3.1.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **a) Define the project** | **No se aplica aquí** | Se resolvió en el Paso 4. Solo se usan sus resultados |
| **b) Plan project and technical management.** 1) "Define and maintain a project schedule based on management and technical objectives and work estimates." | **Se aplica** | Es el núcleo del paso: estimaciones FPA, Planning Poker y PERT, ruta crítica y Gantt |
| b) 2) "Define achievement criteria for the life cycle stage decision gates, delivery dates and major dependencies on external inputs or outputs." | **Se aplica** | Cada hito tiene criterio de logro y fecha. La dependencia externa principal es la API del software contable |
| b) 3) "Define the costs and plan a budget." | **Se aplica** | Presupuesto, reservas y curva S |
| b) 4) "Define roles, responsibilities, accountabilities, and authorities." | **Se aplica** | Cinco roles con dedicación por actividad. Sin ellos no hay costo ni se detecta sobrecarga |
| b) 5) "Define the infrastructure and services required." | **Se aplica** | Nube, 2FA, correo y herramientas, porque tienen costo y fecha de inicio |
| b) 6) "Plan the acquisition of materials and enabling systems and services supplied from outside the project." | **Parcial** | Se identifican y presupuestan las adquisiciones. La contratación queda fuera de esta entrega |
| b) 7) "Generate and communicate a plan for project and technical management and execution, including reviews." | **Parcial** | Se generan el cronograma y el presupuesto. El plan se consolida en el Paso 8 |
| **c) Activate the project.** 1) "Obtain approval to start the project." 2) "Submit requests and obtain commitments for necessary resources to perform the project." 3) "Implement project plans." | **No se aplica** | Supone que la licitación ya fue adjudicada |

*Procesos relacionados no seleccionados:* 6.3.2 Evaluación y control del proyecto y 6.3.7 Medición. Necesitan datos de ejecución para comparar lo planeado con lo real. El plan deja preparado ese control: línea base de costos, porcentaje de avance planeado por semana y velocidad inicial.

### 2.2 CMMI — Meta y prácticas genéricas

Se persigue **GG 2 Institucionalizar un proceso gestionado**: "El proceso está institucionalizado como un proceso gestionado." Como en el Paso 5, se cita la traducción oficial de CMMI-DEV v1.3, donde «gestionado» equivale a «administrado».

| Práctica genérica (cita textual) | Decisión | Cómo se cumple en el proyecto |
|---|---|---|
| **GP 2.2 Planificar el proceso:** "Establecer y mantener el plan para realizar el proceso." | **Se aplica** | Plan breve de la sección 3.1 |
| **GP 2.3 Proporcionar recursos:** "Proporcionar recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Hoja de cálculo, cartas de Planning Poker, GitHub Projects y una sesión del equipo |
| **GP 2.4 Asignar responsabilidad:** "Asignar la responsabilidad y la autoridad para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Cada técnica tiene responsable y cada actividad, roles asignados |
| **GP 2.5 Formar al personal:** "Formar a las personas para realizar o dar soporte al proceso según sea necesario." | **Parcial** | Antes de votar, el equipo repasa las reglas de Planning Poker vistas en clase |
| **GP 2.6 Controlar los productos de trabajo:** "Poner los productos de trabajo seleccionados del proceso bajo los niveles de control apropiados." | **Se aplica** | La hoja y los issues `[ACT-XX]` son la línea base. Cada cambio se justifica en el historial |
| **GP 2.7 Identificar e involucrar a las partes interesadas relevantes:** "Identificar e involucrar a las partes interesadas relevantes del proceso, según lo planificado." | **Se aplica** | Quienes construyen, estiman. El Product Owner aclara las historias y no vota |
| **GP 2.10 Revisar el estado con el nivel directivo:** "Revisar con el nivel directivo las actividades, el estado y los resultados del proceso y resolver las cuestiones." | **Se aplica** | El cronograma y el presupuesto se presentan al docente o monitor, en su papel de comité evaluador |

*No seleccionadas:* GP 2.1 (no hay una organización que emita políticas), GP 2.8 (no hay ejecución que controlar) y GP 2.9 (se sustituye por la revisión cruzada del Paso 8).

### 2.3 CMMI — Área de proceso Planificación del Proyecto (PP)

**Propósito citado:** "El propósito de la Planificación del Proyecto (PP) es establecer y mantener planes que definan las actividades del proyecto."

| Meta / práctica específica (cita textual) | Decisión | Justificación |
|---|---|---|
| **SG 1 Establecer las estimaciones:** "Se establecen y mantienen las estimaciones de los parámetros de planificación del proyecto." | **Se aplica** | Es la base del cronograma y del costo |
| SP 1.1 Estimar el alcance del proyecto: "Establecer una estructura de descomposición del trabajo (WBS) de alto nivel para estimar el alcance del proyecto." | **Parcial** | La EDT se elabora en el Paso 4. Aquí se agrupa en hitos y actividades |
| SP 1.2 Establecer las estimaciones de los atributos de los productos de trabajo y de las tareas: "Establecer y mantener las estimaciones de los atributos de los productos de trabajo y de las tareas." | **Se aplica** | El atributo es el tamaño: puntos de función y puntos de historia |
| SP 1.3 Definir las fases del ciclo de vida del proyecto: "Definir las fases del ciclo de vida del proyecto sobre las que encuadrar el esfuerzo a planificar." | **No se aplica aquí** | Se definió en el Paso 4. Los hitos la respetan |
| SP 1.4 Estimar el esfuerzo y el coste: "Estimar el esfuerzo y el coste del proyecto para los productos de trabajo y para las tareas, basándose en el análisis razonado de la estimación." | **Se aplica** | Tres técnicas contrastadas y supuestos explícitos |
| **SG 2 Desarrollar un plan de proyecto:** "Se establece y mantiene un plan de proyecto como base para gestionar el proyecto." | **Parcial** | Se desarrollan sus componentes de tiempo, costo y recursos |
| SP 2.1 Establecer el presupuesto y el calendario: "Establecer y mantener el presupuesto y el calendario del proyecto." | **Se aplica** | PERT, ruta crítica, Gantt, presupuesto y curva S |
| SP 2.2 Identificar los riesgos del proyecto: "Identificar y analizar los riesgos del proyecto." | **No se aplica aquí** | Se desarrolla en el Paso 5. Aquí se usa su resultado |
| SP 2.3 Planificar la gestión de los datos: "Planificar la gestión de los datos del proyecto." | **No se aplica** | Se cubre con las políticas de datos de ACT-02 y ACT-07 |
| SP 2.4 Planificar los recursos del proyecto: "Planificar los recursos para realizar el proyecto." | **Se aplica** | Dedicación por rol y otros costos directos |
| SP 2.5 Planificar el conocimiento y las habilidades necesarias: "Planificar las necesidades de conocimiento y de habilidades para realizar el proyecto." | **Parcial** | Solo se identifica la brecha contable y legal, que se cubre con asesoría externa |
| SP 2.6 Planificar la involucración de las partes interesadas: "Planificar la involucración de las partes interesadas identificadas." | **No se aplica aquí** | Las fechas de talleres y piloto están en el cronograma; su gestión detallada se deja al PMP |
| SP 2.7 Establecer el plan de proyecto: "Establecer y mantener el plan global del proyecto." | **No se aplica aquí** | Corresponde al Paso 8 |
| **SG 3 Obtener el compromiso con el plan** | **No se aplica** | Se sustituye por GP 2.10, igual que en 04a |

### 2.4 Limitaciones y adaptaciones

- **La 12207 exige estimaciones, pero no dice con qué técnica.** FPA y Planning Poker vienen de la rúbrica. CMMI sí pide un «análisis razonado de la estimación», y por eso cada cifra declara su supuesto.
- **Sin datos históricos.** La productividad de 8 h por punto de función y la velocidad inicial son supuestos. Se compensa con el contraste entre técnicas, con la sensibilidad de la sección 4.3 y con la recalibración al cerrar el primer sprint (RSG-18).
- **FPA no mide los RNF uno a uno.** Solo entran por el factor de ajuste, que resume 14 características en un número. El esfuerzo de seguridad, rendimiento y accesibilidad se hace visible en el cronograma con actividades propias (ACT-07, ACT-22, ACT-23 y ACT-24).
- **PERT supone actividades independientes** y solo mira la ruta crítica. Con rutas casi críticas, la probabilidad calculada es optimista. Por eso el compromiso se apoya en el P95 y en un colchón, no en la media.

---

## 3. Plan del proceso y roles

### 3.1 Plan breve

| Paso | Actividad | Responsable | Criterio de salida |
|---|---|---|---|
| 1 | Contar puntos de función | AB y QA | Conteo con tipo, RET/FTR y DET por proceso |
| 2 | Estimar con Planning Poker | Todo el equipo; DP presenta y no vota | Consenso y supuestos por historia |
| 3 | Agrupar la EDT en hitos y actividades | DP | Cada actividad con entregable y predecesoras |
| 4 | Estimar O, M y P y calcular la ruta crítica | Responsable de cada actividad | Hoja PERT_CPM sin sobrecarga de roles |
| 5 | Calcular presupuesto, reservas y curva S | DP | La curva S cuadra con el costo directo |
| 6 | Contrastar y aprobar la línea base | Todo el equipo | Diferencias explicadas |

### 3.2 Roles

| Código | Rol | Integrante | Tarifa (COP/h) | Suplente |
|---|---|---|---|---|
| DP | Dirección de proyecto / Product Owner | `AbrahaMD1010` | 85.000 | QA |
| AB | Arquitectura y backend (Python/SQL) | `Jolrueda` | 80.000 | DS |
| FU | Frontend y UX (JavaScript) | `ssaldarriagas-crypto` | 65.000 | AB |
| QA | Aseguramiento de calidad | `saestradac-design` | 60.000 | FU |
| DS | DevOps, seguridad y backend | `andresaris1` | 75.000 | AB |

Los integrantes se asignaron a los roles por sorteo, con acuerdo del equipo. En cada actividad `[ACT-XX]`, los *Assignees* son los integrantes de los roles que participan en ella.

---

## 4. Estimación de esfuerzos (FPA + Planning Poker)

**Hoja de cálculo completa:** [AuditTrack_Paso6_Estimacion.xlsx](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/blob/main/docs/entrega-1/AuditTrack_Paso6_Estimacion.xlsx)

<!-- Arrastra aquí también el archivo AuditTrack_Paso6_Estimacion.xlsx -->

### 4.1 Análisis de Puntos de Función

| Tipo de función | Baja | Media | Alta | Total | PF |
|---|---|---|---|---|---|
| Archivos lógicos internos (ILF) | 4 | 4 | 0 | 8 | 68 |
| Archivos de interfaz externos (EIF) | 1 | 1 | 0 | 2 | 12 |
| Entradas externas (EI) | 1 | 10 | 10 | 21 | 103 |
| Salidas externas (EO) | 0 | 6 | 4 | 10 | 58 |
| Consultas externas (EQ) | 3 | 7 | 0 | 10 | 37 |
| **Puntos de función sin ajustar** | | | | **51** | **278** |

- Grado total de influencia de las 14 características generales: **48**. Factor de ajuste: 0,65 + 0,01 × 48 = **1,13**.
- Puntos de función ajustados: 278 × 1,13 = **314,14 PFA**.
- Esfuerzo: 314,14 × 8 h/PF = **2.513 horas-persona** (ciclo completo, en horas pagadas).

RF-03 no suma transacciones, porque es una regla de permisos sobre procesos ya contados. El detalle de cada proceso elemental está en la hoja `FPA`.

### 4.2 Planning Poker

Se usa la escala de Fibonacci modificada (1, 2, 3, 5, 8, 13, 20, 40, 100) con dos historias de referencia: **RF-05 = 3** y **RF-07 = 5**. El Product Owner presenta y no vota. Las cartas se revelan a la vez y no se promedian: si hay dispersión, explican los extremos y se vuelve a votar.

**Estimación aprobada.** Se partió de una estimación de referencia por analogía con las historias RF-05 y RF-07. En la reunión del **07/12/2026**, el equipo la revisó historia por historia y **aprobó por consenso** los puntos de las 30 historias (AB, FU, QA y DS; el Product Owner presentó y no votó). Son los valores oficiales del plan de construcción y se recalibrarán con la velocidad observada al cerrar el primer sprint. El registro está en [AuditTrack_Planning_Poker_votacion.xlsx](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/blob/main/docs/entrega-1/AuditTrack_Planning_Poker_votacion.xlsx).

| Módulo | Historias (puntos) | Total |
|---|---|---|
| MOD-01 Gestión de usuarios y roles | RF-01 (5), RF-02 (5), RF-03 (2), RF-17 (8), RF-18 (3) | 23 |
| MOD-02 Gestión de auditorías | RF-04 (5), RF-05 (3), RF-06 (3), RF-19 (5), RF-20 (5), RF-21 (8), RF-22 (5) | 34 |
| MOD-03 Importación y datos financieros | RF-07 (5), RF-08 (5), RF-09 (8), RF-10 (13), RF-23 (8), RF-24 (3), RF-25 (3) | 45 |
| MOD-04 Análisis de auditoría | RF-11 (13), RF-12 (5), RF-13 (3), RF-26 (8), RF-27 (5), RF-28 (3) | 37 |
| MOD-05 Informes y visualización | RF-14 (8), RF-15 (5), RF-16 (5), RF-29 (5), RF-30 (5) | 28 |
| **Total** | 30 historias | **167** |

RF-10 y RF-11 quedan en 13 puntos: son candidatas a dividirse antes de entrar a un sprint y coinciden con los riesgos RSG-01, RSG-02 y RSG-03.

**Del tamaño al pronóstico.** No se fija una equivalencia entre puntos y horas. La velocidad inicial se pronostica como propone Cohn: se toman historias, se desagregan en tareas y se suman hasta llenar la capacidad de un sprint. En construcción trabajan AB, FU y DS a tiempo completo y QA al 25 %: 3,25 personas × 10 días × 6 h productivas = **195 h**. Las historias RF-01, RF-02, RF-17, RF-04, RF-05, RF-19, RF-22 suman 192 h y **36 puntos**, que es la velocidad pronosticada.

- Sprints de construcción: 167 / 36 = **4,64**, es decir, **46,4 días hábiles**.
- Esfuerzo de construcción: 4,64 × 195 = **905 horas productivas** (1.206 horas pagadas).

### 4.3 Resumen de resultados y contraste

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | **278 PF sin ajustar, 314,14 PFA, 2.513 h-persona** | Ciclo completo, con 8 h/PF |
| Planning Poker | **167 puntos, 4,64 sprints, 905 h productivas** | Solo construcción |
| PERT (contraste) | **2.392 h-persona en 103,83 días hábiles** | Ciclo completo, en horas pagadas |

- **Esfuerzo total:** PERT está 4,8 % por debajo de FPA. La diferencia es menor que la incertidumbre del supuesto de productividad.
- **Duración de la construcción:** PERT da 43,8 días y Planning Poker 46,4, una diferencia de 5,5 %. El colchón de 19,17 días la absorbe.
- **Esfuerzo de construcción:** PERT está 13,7 % por debajo de Planning Poker. La causa es que la velocidad supone a todo el equipo ocupado, mientras que en la red hay esperas por dependencias.
- **Sensibilidad:** con 6 h/PF el esfuerzo sería 1.885 h y con 10 h/PF, 3.141 h. En este último caso el plan actual no bastaría, y por eso la productividad se vigila desde el primer sprint (RSG-18).

| Módulo | PF de transacción | % FPA | Puntos | % Poker | Diferencia (pp) |
|---|---|---|---|---|---|
| MOD-01 Gestión de usuarios y roles | 31 | 15,7 % | 23 | 13,8 % | −1,9 |
| MOD-02 Gestión de auditorías | 42 | 21,2 % | 34 | 20,4 % | −0,9 |
| MOD-03 Importación y datos financieros | 44 | 22,2 % | 45 | 26,9 % | +4,7 |
| MOD-04 Análisis de auditoría | 46 | 23,2 % | 37 | 22,2 % | −1,1 |
| MOD-05 Informes y visualización | 35 | 17,7 % | 28 | 16,8 % | −0,9 |

La mayor diferencia está en **MOD-03**: pesa más en Planning Poker que en FPA. FPA cuenta procesos y datos, pero no ve la incertidumbre de integrarse con un software ajeno ni de interpretar archivos heterogéneos. Es el mismo hallazgo que registran RSG-01 y RSG-17, y explica que la ruta crítica pase por ese módulo.

---

## 5. Cronograma: hitos, PERT, ruta crítica y Gantt

Inicio: **18/01/2027**. Límite de seis meses: **16/07/2027** (123 días hábiles, descontados los festivos de Colombia).

### 5.1 De la EDT a los hitos

| Hito (Milestone) | Paquetes de la EDT que agrupa | Actividades | Fecha | Criterio de logro |
|---|---|---|---|---|
| **H1** Proyecto iniciado y planificado | Gestión: plan base, plan de calidad y riesgos | ACT-01 a ACT-02 | 27/01/2027 | Plan base y línea base de riesgos aprobados |
| **H2** Línea base de requisitos aprobada | Requisitos: RF, RNF y medición del proceso manual | ACT-03 a ACT-05 | 04/02/2027 | 30 RF y 14 RNF aprobados, sin métricas abiertas ni contradichas |
| **H3** Arquitectura y diseño aprobados | Diseño: arquitectura, seguridad, UX e infraestructura | ACT-06 a ACT-10 | 25/02/2027 | Prueba técnica superada y prototipo evaluado |
| **H4** Incremento 1: usuarios, roles y auditorías | MOD-01, MOD-02 y extensión | ACT-11 a ACT-13 | 08/04/2027 | Bloqueo en 10 s o menos y 2FA en todas las cuentas |
| **H5** Incremento 2: importación y gestión de datos financieros | MOD-03 | ACT-14 a ACT-15 | 01/04/2027 | Lote importado por CSV, Excel y API con totales conciliados |
| **H6** Incremento 3: análisis, hallazgos e informes | MOD-04 y MOD-05 | ACT-16 a ACT-19 | 30/04/2027 | Flujo completo, de la auditoría al informe |
| **H7** Sistema verificado y validado | Verificación y validación | ACT-20 a ACT-25 | 01/06/2027 | Todos los RNF con evidencia de cumplimiento |
| **H8** AuditTrack en producción y cierre | Transición: manuales, despliegue, piloto y cierre | ACT-26 a ACT-29 | 18/06/2027 | Piloto medido contra la línea base y acta firmada |

### 5.2 PERT y ruta crítica (días hábiles)

TE = (O + 4M + P) / 6 y σ = (P − O) / 6. Las actividades con ★ pertenecen a la ruta crítica.

| Actividad | Pred. | O | M | P | TE | σ | ES | EF | LS | LF | Holgura | Semanas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ★ **ACT-01** Iniciar el proyecto y consolidar el plan base | — | 3 | 4 | 6 | 4,17 | 0,50 | 0,00 | 4,17 | 0,00 | 4,17 | 0,00 | S1–S1 |
| **ACT-02** Planificar calidad, seguridad y riesgos | 01 | 2 | 3 | 5 | 3,17 | 0,50 | 4,17 | 7,33 | 8,17 | 11,33 | 4,00 | S1–S2 |
| ★ **ACT-03** Refinar RF y RNF con auditores y contadores | 01 | 5 | 7 | 10 | 7,17 | 0,83 | 4,17 | 11,33 | 4,17 | 11,33 | 0,00 | S1–S3 |
| **ACT-04** Medir la línea base del proceso manual de auditoría | 01 | 4 | 5 | 8 | 5,33 | 0,67 | 4,17 | 9,50 | 89,33 | 94,67 | 85,17 | S1–S2 |
| ★ **ACT-05** Aprobar la línea base de requisitos | 02, 03 | 1 | 2 | 4 | 2,17 | 0,50 | 11,33 | 13,50 | 11,33 | 13,50 | 0,00 | S3–S3 |
| ★ **ACT-06** Diseñar la arquitectura y el modelo de datos SQL | 05 | 6 | 8 | 12 | 8,33 | 1,00 | 13,50 | 21,83 | 13,50 | 21,83 | 0,00 | S3–S5 |
| **ACT-07** Diseñar seguridad, permisos y cumplimiento | 05 | 3 | 5 | 8 | 5,17 | 0,83 | 13,50 | 18,67 | 18,00 | 23,17 | 4,50 | S3–S4 |
| **ACT-08** Diseñar la interfaz accesible (UX/UI) | 05 | 6 | 8 | 11 | 8,17 | 0,83 | 13,50 | 21,67 | 21,17 | 29,33 | 7,67 | S3–S5 |
| ★ **ACT-09** Prueba técnica: API contable y 10.000 transacciones | 06 | 4 | 6 | 10 | 6,33 | 1,00 | 21,83 | 28,17 | 21,83 | 28,17 | 0,00 | S5–S6 |
| **ACT-10** Preparar la infraestructura en la nube y CI/CD | 06, 07 | 4 | 6 | 9 | 6,17 | 0,83 | 21,83 | 28,00 | 23,17 | 29,33 | 1,33 | S5–S6 |
| **ACT-11** Construir MOD-01: usuarios, roles, 2FA y bitácora | 07, 08, 10 | 8 | 11 | 16 | 11,33 | 1,33 | 28,00 | 39,33 | 29,33 | 40,67 | 1,33 | S6–S8 |
| **ACT-12** Construir MOD-02: gestión de auditorías | 11 | 8 | 10 | 14 | 10,33 | 1,00 | 39,33 | 49,67 | 40,67 | 51,00 | 1,33 | S8–S11 |
| **ACT-13** Construir la extensión: retiro y bloqueo de usuarios | 12 | 4 | 6 | 10 | 6,33 | 1,00 | 49,67 | 56,00 | 65,50 | 71,83 | 15,83 | S11–S12 |
| ★ **ACT-14** Construir la importación CSV/Excel con mapeo y validación | 09 | 10 | 13 | 18 | 13,33 | 1,33 | 28,17 | 41,50 | 28,17 | 41,50 | 0,00 | S6–S9 |
| ★ **ACT-15** Construir la integración por API con software contable | 14 | 6 | 9 | 15 | 9,50 | 1,50 | 41,50 | 51,00 | 41,50 | 51,00 | 0,00 | S9–S11 |
| ★ **ACT-16** Construir el motor de análisis y sus reglas | 12, 15 | 9 | 12 | 18 | 12,50 | 1,50 | 51,00 | 63,50 | 51,00 | 63,50 | 0,00 | S11–S14 |
| **ACT-17** Construir la gestión de hallazgos | 12 | 6 | 8 | 11 | 8,17 | 0,83 | 49,67 | 57,83 | 55,33 | 63,50 | 5,67 | S11–S13 |
| ★ **ACT-18** Construir los informes y la exportación a Excel | 16, 17 | 6 | 8 | 12 | 8,33 | 1,00 | 63,50 | 71,83 | 63,50 | 71,83 | 0,00 | S14–S15 |
| **ACT-19** Construir los paneles, gráficos y comparativas | 16, 17 | 6 | 8 | 11 | 8,17 | 0,83 | 63,50 | 71,67 | 63,67 | 71,83 | 0,17 | S14–S15 |
| **ACT-20** Preparar casos de prueba y datos contables sintéticos | 05 | 4 | 6 | 9 | 6,17 | 0,83 | 13,50 | 19,67 | 65,67 | 71,83 | 52,17 | S3–S4 |
| ★ **ACT-21** Ejecutar pruebas de integración y regresión | 13, 18, 19, 20 | 5 | 7 | 11 | 7,33 | 1,00 | 71,83 | 79,17 | 71,83 | 79,17 | 0,00 | S15–S17 |
| **ACT-22** Ejecutar pruebas de rendimiento, carga y disponibilidad | 21 | 4 | 5 | 8 | 5,33 | 0,67 | 79,17 | 84,50 | 79,83 | 85,17 | 0,67 | S17–S18 |
| **ACT-23** Ejecutar pruebas de seguridad y penetración | 21 | 4 | 5 | 8 | 5,33 | 0,67 | 79,17 | 84,50 | 79,83 | 85,17 | 0,67 | S17–S18 |
| ★ **ACT-24** Evaluar usabilidad, aprendizaje y accesibilidad | 21 | 4 | 6 | 8 | 6,00 | 0,67 | 79,17 | 85,17 | 79,17 | 85,17 | 0,00 | S17–S18 |
| ★ **ACT-25** Corregir defectos y ejecutar la regresión final | 22, 23, 24 | 4 | 6 | 10 | 6,33 | 1,00 | 85,17 | 91,50 | 85,17 | 91,50 | 0,00 | S18–S20 |
| **ACT-26** Elaborar manuales y material de capacitación | 18, 19 | 4 | 6 | 8 | 6,00 | 0,67 | 71,83 | 77,83 | 88,67 | 94,67 | 16,83 | S15–S17 |
| ★ **ACT-27** Desplegar en producción y ejecutar pruebas de humo | 25 | 2 | 3 | 5 | 3,17 | 0,50 | 91,50 | 94,67 | 91,50 | 94,67 | 0,00 | S20–S20 |
| ★ **ACT-28** Ejecutar el piloto y medirlo contra la línea base | 04, 26, 27 | 5 | 7 | 10 | 7,17 | 0,83 | 94,67 | 101,83 | 94,67 | 101,83 | 0,00 | S20–S22 |
| ★ **ACT-29** Cerrar y transferir el proyecto | 28 | 1 | 2 | 3 | 2,00 | 0,33 | 101,83 | 103,83 | 101,83 | 103,83 | 0,00 | S22–S22 |

![Red de actividades y ruta crítica](https://raw.githubusercontent.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/main/docs/entrega-1/img/red-cpm.png)

**Ruta crítica:** ACT-01 → ACT-03 → ACT-05 → ACT-06 → ACT-09 → ACT-14 → ACT-15 → ACT-16 → ACT-18 → ACT-21 → ACT-24 → ACT-25 → ACT-27 → ACT-28 → ACT-29.

| Indicador | Valor |
|---|---|
| Duración esperada | **103,83 días hábiles**; cierre el 18/06/2027, en la semana 22 |
| Varianza y desviación estándar de la ruta crítica | 13,97 y 3,74 días |
| P80 / P95 | 107,0 / 110,0 días hábiles |
| Colchón hasta el límite de seis meses | **19,17 días hábiles** |
| Probabilidad de terminar en el plazo | La aproximación PERT de una sola ruta resulta superior al 99,9 %, pero no debe interpretarse como una probabilidad confiable de compromiso: omite riesgos discretos y posibles cambios de ruta crítica |
| Actividades casi críticas (holgura de 1,5 días o menos) | ACT-10, ACT-11, ACT-12, ACT-19, ACT-22, ACT-23 |

**Lectura de la ruta crítica.** Pasa por la prueba técnica, la importación, la API contable y el motor de análisis (ACT-09, ACT-14, ACT-15 y ACT-16), es decir, por la integridad del dato financiero. La cadena de usuarios y auditorías (ACT-10, ACT-11 y ACT-12) está a solo 1,33 días de volverse crítica. ACT-04 tiene mucha holgura numérica, pero no debe aplazarse: si el cliente ya usa AuditTrack, el proceso manual deja de existir y no se puede medir (RSG-11).

**Control de sobrecarga.** Con las fechas más tempranas, ningún rol supera el 100 % de dedicación en ningún momento.

### 5.3 Diagrama de Gantt

![Diagrama de Gantt](https://raw.githubusercontent.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/main/docs/entrega-1/img/gantt.png)

El cronograma se gestiona en el Project del equipo, vista **Roadmap**, agrupado por Milestone.

---

## 6. Narrativa de implementación

### 6.1 Un proceso planificado, con recursos y responsables

El equipo estima bajo **GG 2 Institucionalizar un proceso gestionado**. DP mantiene el plan de la sección 3.1 (**GP 2.2**) y reserva una sesión, la hoja de cálculo y el Project (**GP 2.3**). Las responsabilidades quedan por técnica y por actividad (**GP 2.4**). Antes de votar, el equipo repasa las reglas de Planning Poker, sobre todo no promediar y no convertir puntos en horas (**GP 2.5**). Estiman quienes construyen, y el Product Owner solo aclara (**GP 2.7**).

### 6.2 Estimar tamaño, esfuerzo y costo

AB y QA recorren los 30 RF y clasifican cada proceso elemental (**PP SG 1 y SP 1.2**). «Importar CSV» es una entrada externa que toca tres archivos lógicos y diez datos: complejidad alta, 6 puntos. Después, el equipo vota las historias. En RF-10 es previsible una dispersión amplia: quien piensa en una sola API documentada votará 5, y quien piensa en reintentos, conciliación y ausencia de entorno de pruebas votará 13. Los extremos explican y se vota de nuevo, y el supuesto «un solo conector» queda registrado. Con ambos tamaños se calcula el esfuerzo, declarando el razonamiento y los supuestos (**SP 1.4**).

### 6.3 Construir el cronograma

DP agrupa la EDT en ocho hitos y 29 actividades (**SP 1.1**, parcial) y define criterios de logro, fechas y la dependencia externa de la API contable (**ISO 6.3.1.3 b.2**). Cada responsable estima O, M y P. La hoja calcula TE, fechas tempranas y tardías, holgura y ruta crítica, y el resultado se organiza en semanas y se dibuja en el Gantt (**b.1; PP SG 2 y SP 2.1**). Los roles y su autoridad se asignan por actividad (**b.4**) y se revisa que nadie quede por encima de su capacidad (**SP 2.4**).

### 6.4 Presupuestar

DP multiplica la duración por la dedicación y la tarifa de cada rol, y añade infraestructura y servicios (**b.5**) y las adquisiciones externas: prueba de penetración, entorno del software contable y póliza (**b.6**). La brecha de conocimiento contable y legal se cubre con asesoría (**SP 2.5**). A ese costo se suman la reserva de contingencia, dimensionada con el Registro de Riesgos, y la reserva de gestión, y se obtiene el presupuesto con su curva S (**b.3; SP 1.4; SP 2.1**).

### 6.5 Contrastar, revisar y fijar la línea base

El equipo compara las tres técnicas y explica cada diferencia antes de aprobar. La hoja y los issues `[ACT-XX]` quedan como línea base (**GP 2.6**): si ACT-15 cambia su estimación pesimista, se actualizan la hoja y el issue con un comentario que lo justifique. El cronograma y el presupuesto se presentan al docente o monitor (**GP 2.10**) y pasan al PMP, donde se comunica el plan completo con sus revisiones (**b.7**).

**Análisis de sensibilidad.** Con una velocidad de 28 puntos por sprint frente a los 36 pronosticados, la reducción es del 22,2 % y activa el disparador de RSG-18. En ese escenario, 167 / 28 = 5,96 sprints, aproximadamente 59,6 días hábiles frente a 46,4 pronosticados: una diferencia de 13,3 días calculada antes de redondear. Para determinar el impacto en el plazo general, DP recalcula la red de actividades, los recursos y las dependencias. Una respuesta posible es acordar con el cliente el aplazamiento de RF-30 y RF-28 (8 puntos), sin reducir las pruebas.

### 6.6 Resultado

El proyecto queda con una estimación contrastada por tres vías, un cronograma de 22 semanas con ruta crítica conocida y un presupuesto con reservas justificadas por sus propios riesgos.