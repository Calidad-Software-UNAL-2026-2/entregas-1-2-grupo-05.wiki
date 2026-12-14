# Paso 8.2 — Plan de Gestión del Proyecto (PMP) — AuditTrack

## Portada

| Campo | Valor |
|---|---|
| Proyecto | AuditTrack — Sistema de Auditoría Contable |
| Documento | Plan de Gestión del Proyecto (PMP), estructura ISO/IEC/IEEE 16326:2009 |
| Identificador | PMP-AT-G05 · versión 2.0 |
| Fecha de emisión | Diciembre de 2026 |
| Organización emisora | Grupo 05 — Calidad de Software, Universidad Nacional de Colombia (consultora proponente en la licitación) |

## Página de firmas

| Rol | Integrante | Aprobación |
|---|---|---|
| Dirección de proyecto / Product Owner (DP) | `AbrahaMD1010` | Pendiente |
| Arquitectura y backend (AB) | `Jolrueda` | Pendiente |
| Frontend y UX (FU) | `ssaldarriagas-crypto` | Pendiente |
| Aseguramiento de calidad (QA) | `saestradac-design` | Pendiente |
| DevOps, seguridad y backend (DS) | `andresaris1` | Pendiente |
| Representante del cliente (comité evaluador) | Docente / monitor | Pendiente |

La aprobación de cada integrante se registra con un comentario en el issue de revisión cruzada del PMP (#121).

## Historial de cambios

| Versión | Fecha | Secciones que cambiaron | Por qué |
|---|---|---|---|
| 1.0 | 02/12/2026 | Versión inicial: secciones 1 a 9 y resumen de brechas | Entrega 1 |
| 1.1 | 07/12/2026 | 1.1.4, 4.5, 5.1.1 y resumen de brechas | Se redactó el contrato ([[08b-Contrato]]): los pagos, el acta de aceptación y el procedimiento de rechazo dejan de ser brecha. El equipo aprobó por consenso los puntos de Planning Poker (07/12/2026) |
| 2.0 | 13/12/2026 | Portada, 1.2, 2, 3, 4.2, 4.5, 6.5, 8.4, 8.6, 8.7, 8.8, 8.9, 9 y resumen de brechas | Entrega 2: se incorporan el plan de medición de la calidad del producto y en uso, los KPI de los procesos críticos, el primer ciclo PDCA y las prácticas de mejora continua. Se cierra la brecha del Paso 7 al corregir sus citas textuales |

## Prefacio

Este plan describe cómo la consultora del Grupo 05 ejecutará AuditTrack si resulta adjudicataria de la licitación. Consolida los Pasos 1 a 7 de la Entrega 1 en la estructura de la ISO/IEC/IEEE 16326:2009 y remite al detalle en la wiki, los issues y el Project solo como referencia. Las secciones que todavía no tienen contenido del proyecto se declaran como **brechas**.

## Índice

1. Visión general del proyecto · 2. Referencias · 3. Definiciones · 4. Contexto del proyecto · 5. Planificación del proyecto · 6. Evaluación y control · 7. Entrega del producto · 8. Planes de procesos de soporte · 9. Planes adicionales · Anexos · Resumen de brechas

## Lista de figuras

| Figura | Ubicación |
|---|---|
| Mapa de procesos | [[03a-Mapa-Procesos-Caracterizacion]] |
| EDT | [[04b-Declaracion-Alcance]] |
| Modelo de ciclo de vida | [[04c-Modelo-Ciclo-Vida]] |
| Matriz de riesgos | [[05a-Intro-Gestion-Riesgos]] |
| Red de actividades y ruta crítica; diagrama de Gantt | [[06a-Intro-Estimacion]] |
| Curva S | [[06b-Presupuesto-Curva-S]] |

## Lista de tablas

Las tablas de este documento resumen las de las páginas de origen; cada sección indica de dónde provienen.

---

## 1. Visión general del proyecto

### 1.1 Resumen del proyecto

#### 1.1.1 Propósito, alcance y objetivos

Las empresas auditan sus estados financieros con procesos manuales y herramientas dispersas: la auditoría es lenta, propensa a errores y difícil de rastrear. AuditTrack es una plataforma web que permite crear auditorías, importar datos financieros desde el software contable (por API, CSV o Excel), ejecutar análisis automáticos, registrar y seguir hallazgos, y generar informes y paneles para gerentes y directivos, con trazabilidad completa de cada acción.

El proyecto entrega los cinco módulos funcionales (MOD-01 a MOD-05) más los requisitos transversales (MOD-00): 30 requisitos funcionales y 14 no funcionales. Incluye además la funcionalidad propuesta por el equipo: el retiro de un usuario de una auditoría con bloqueo automático de su acceso en 10 s o menos.

| Objetivo | Cómo se comprueba |
|---|---|
| Reducir al menos 30 % el tiempo de auditoría y 20 % los errores | Piloto (ACT-28) frente a la medición del proceso manual (ACT-04) |
| Cumplir los 30 RF y 14 RNF | Pruebas de aceptación de cada RF y verificación de cada RNF (H7) |
| Terminar en seis meses | Cierre planeado el 18/06/2027; límite el 16/07/2027 |
| No superar la línea base de costos | Control con valor ganado contra $ 240.110.145 |

**Referencia oficial de requisitos:** la vista **Registro de Requisitos** del Project, junto con [[02b-Actores]], [[02c-Necesidades-Negocio]], [[02d-Necesidades-Interesados]] y [[02e-Requisitos-Interfaz]].

#### 1.1.2 Supuestos y restricciones

**Restricciones:** seis meses; cinco integrantes con un rol cada uno; Python, JavaScript y SQL según el modelo verbal; aplicación web; un único conector por API; Ley 1581 de 2012 (datos personales), Ley 962 de 2005 art. 28 (conservación de papeles por diez años) y WCAG 2.1 AA. Detalle en [[04b-Declaracion-Alcance]].

**Supuestos:**
- El cliente designa auditores y contadores para los talleres de enero, aunque coinciden con el cierre contable (RSG-12).
- Existe al menos un software contable con API utilizable y un entorno de pruebas (RSG-01).
- El cliente facilita una auditoría real para el piloto.
- Las tarifas y los precios de terceros del presupuesto se confirman con cotizaciones antes de firmar.

**Fuera de alcance:** más conectores, llevar la contabilidad, facturación electrónica, emisión automática del dictamen del auditor, migración de auditorías históricas, apps móviles nativas, modelos predictivos y soporte posterior al cierre.

#### 1.1.3 Entregables del proyecto

| Entregable | Hito | Fecha | Medio |
|---|---|---|---|
| PMP y línea base de riesgos | H1 | 27/01/2027 | Wiki del repositorio |
| Especificación de requisitos aprobada y medición del proceso manual | H2 | 04/02/2027 | Wiki e issues |
| Documento de arquitectura, prototipos y entornos | H3 | 25/02/2027 | Wiki y repositorio |
| Incremento 2: importación y datos financieros | H5 | 01/04/2027 | Entorno de pruebas |
| Incremento 1: usuarios, roles, auditorías y retiro de usuarios | H4 | 08/04/2027 | Entorno de pruebas |
| Incremento 3: análisis, hallazgos e informes | H6 | 30/04/2027 | Entorno de pruebas |
| Informe de verificación de los 14 RNF | H7 | 01/06/2027 | Wiki |
| Sistema en producción, manuales, resultado del piloto y acta de cierre | H8 | 18/06/2027 | Nube del cliente y repositorio |

**Entregables internos:** EDT, cronograma, registro de riesgos, hoja de estimación, casos de prueba y datos sintéticos. Se entregan una sola vez, en formato digital, por medio del repositorio de GitHub.

#### 1.1.4 Resumen de cronograma y presupuesto

| Nivel 1 de la EDT | Fin | Costo de mano de obra (COP) |
|---|---|---|
| H1 Gestión del proyecto | 27/01/2027 | 6.523.333 |
| H2 Requisitos | 04/02/2027 | 10.770.000 |
| H3 Diseño y arquitectura | 25/02/2027 | 20.433.333 |
| H4 Incremento 1 | 08/04/2027 | 30.666.667 |
| H5 Incremento 2 | 01/04/2027 | 17.353.333 |
| H6 Incremento 3 | 30/04/2027 | 26.286.667 |
| H7 Verificación y validación | 01/06/2027 | 31.073.333 |
| H8 Transición y cierre | 18/06/2027 | 13.843.333 |
| Gestión continua | Todo el proyecto | 17.651.667 |
| Otros costos directos | — | 42.300.000 |
| Reserva de contingencia | — | 23.208.478 |
| **Línea base de costos (BAC)** | | **240.110.145** |
| Reserva de gestión | — | 19.208.812 |
| **Presupuesto total** | | **259.318.957** |

Duración esperada: 103,83 días hábiles (P95 = 110), con 19 días de colchón frente al límite.

**Pagos:** 15 % a la firma, 20 % en H3, 25 % en H6, 25 % en H7 y 15 % con el acta de aceptación en H8, según [[08b-Contrato]].

### 1.2 Evolución del plan

El PMP es un documento vivo en la wiki, cuyo historial de git es su control de configuración. La versión 1.0 es la línea base de la Entrega 1 y la 2.0 incorpora el plan de calidad de la Entrega 2. Se actualiza de forma **programada** al cierre de cada hito y de forma **no programada** cuando un riesgo alto se materializa, cuando se aprueba un cambio de alcance, cuando la velocidad observada se desvía más de un 20 % del pronóstico o cuando un ciclo PDCA estandariza un cambio en un proceso. Cada cambio se registra en el historial de cambios con las secciones afectadas y el motivo, se revisa por un integrante distinto del autor y se comunica en el issue de seguimiento del hito.

---

## 2. Referencias

| Documento | Uso en este plan |
|---|---|
| Modelo verbal «Sistema de Auditoría Contable AuditTrack», Calidad de Software 2025-2 | Requisitos del cliente (funciona como RFP) |
| ISO/IEC/IEEE 16326:2009, *Project management* | Estructura de este PMP |
| ISO/IEC/IEEE 12207:2017, *Software life cycle processes* | Procesos y *tailoring* (Pasos 3 a 7) |
| CMMI para Desarrollo v1.3, CMU/SEI-2010-TR-033, traducción oficial al español | Prácticas de RSKM, PP y metas genéricas |
| IIBA, BABOK v3 | Estructura de necesidades y requisitos (Paso 2) |
| IFPUG, *Function Point Counting Practices Manual* | Conteo de puntos de función (Paso 6) |
| Cohn, M. (2005). *Agile Estimating and Planning* | Planning Poker y pronóstico de velocidad |
| W3C, WCAG 2.1 | Accesibilidad (RNF-06) |
| Ley 1581 de 2012 y Ley 962 de 2005 (Colombia) | Datos personales y conservación de documentos |
| ISO/IEC 25010:2011, modelo de calidad de sistemas y software | Características de calidad del producto y en uso (Entrega 2) |
| ISO/IEC 25023:2016 y ISO/IEC 25022:2016 | Medidas de calidad del producto y en uso (Entrega 2) |
| Basili, V., Caldiera, G. y Rombach, H. D. (1994). *The Goal Question Metric Approach* | Objetivos, preguntas y métricas (GQM) |
| Brooke, J. (1996). *SUS: A quick and dirty usability scale*; Bangor, A., Kortum, P. y Miller, J. (2009) | Cuestionario e interpretación del SUS |
| Rúbricas de las Entregas 1 y 2 y guías de implementación en GitHub | Entregables y criterios |

**Desviación declarada:** la Entrega 2 usa la ISO/IEC 25010:2011 y no la versión 2023 vista en clase, porque las medidas de la ISO/IEC 25023 y la 25022 están construidas sobre la de 2011. La ISO/IEC/IEEE 16326:2009 remite a la ISO/IEC 12207:2008, pero el proyecto aplica la versión 2017, que es la del curso. Los procesos de planificación, riesgos y control conservan propósito y actividades equivalentes, y las citas textuales de los Pasos 5 a 7 provienen de la versión 2017.

## 3. Definiciones

| Término | Definición |
|---|---|
| ACT / RSG / RF / RNF / MOD | Prefijos de los issues de actividad, riesgo, requisito funcional, requisito no funcional y módulo |
| BAC | Línea base de costos: costo directo más reserva de contingencia |
| CPM / PERT | Método de la ruta crítica / técnica de estimación con tres valores (optimista, más probable y pesimista) |
| EDT | Estructura de desglose del trabajo |
| FPA / PFA | Análisis de puntos de función / puntos de función ajustados |
| PV / EV / AC | Valor planeado, valor ganado y costo real |
| SUS | System Usability Scale, de 0 a 100 |
| 2FA | Autenticación de dos factores |
| Hallazgo | Resultado de la auditoría que el auditor documenta con evidencia, severidad y responsable |
| Materialidad | Monto a partir del cual una diferencia contable se considera relevante para la auditoría |
| GQM | Goal-Question-Metric: método que deriva cada métrica de una pregunta y cada pregunta de un objetivo |
| KPI | Indicador clave de desempeño de un proceso, con meta y umbral de alerta |
| DRE | Eficacia de eliminación de defectos: proporción de defectos detectados antes de producción |
| PDCA | Ciclo Planificar-Hacer-Verificar-Actuar con el que se corrige un proceso desviado |
| Necesidad implícita | Necesidad del dominio que ningún requisito de la línea base declara; se registra sin modificar esa línea base |
| CAR / MED | Prefijos de los issues de característica de calidad y de medida de producto |

---

## 4. Contexto del proyecto

### 4.1 Modelo de procesos

El proyecto sigue un **modelo incremental** ([[04c-Modelo-Ciclo-Vida]]). Requisitos y diseño son comunes. Luego se construyen tres incrementos, los dos primeros en paralelo, cada uno con su verificación unitaria. Después viene la verificación y validación del sistema y, al final, la transición con piloto. Los procesos se seleccionaron de la ISO/IEC/IEEE 12207:2017 y se clasificaron en estratégicos, clave y de apoyo ([[03a-Mapa-Procesos-Caracterizacion]]).

**Hitos y líneas base:**
- La línea base de requisitos se fija en H2.
- La línea base de alcance, EDT y ciclo de vida se fija con este PMP.
- La línea base de cronograma y costos se fija en H1.
- La de riesgos se fija en H1.
- Cada incremento cierra con una revisión del cliente.
- El proyecto inicia con ACT-01 y termina con ACT-29 (acta de cierre).

**Tailoring:** documentado para requisitos (02a), planificación (04a), riesgos (05a), estimación (06a) y los tres procesos críticos del Paso 7.

### 4.2 Plan de mejora de procesos

Al cerrar cada hito, el equipo hace una retrospectiva corta. Revisa las desviaciones de cronograma y costo, los defectos que escaparon de la verificación y los riesgos materializados, analiza la causa raíz de los que se repitan y registra una acción de mejora como issue. Los procesos que más se vigilan son los tres críticos del Paso 7: Diseño y Arquitectura, Verificación y Pruebas, y Construcción.

Cada proceso crítico tiene sus KPI con meta y umbral de alerta: [[E2-03b-KPI-Diseno-Arquitectura]], [[E2-03c-KPI-Verificacion-Pruebas]] y [[E2-03d-KPI-Construccion]]. **Cuando un KPI cruza su umbral se abre un ciclo PDCA** (disparo, Ishikawa, cinco porqués, plan, ejecución a pequeña escala, verificación contra la línea base y estandarización). El primer ciclo ([[E2-04a-Ciclo-PDCA]]) atacó el KPI-3 de Verificación y Pruebas, que bajó a 0,85 al cerrar el incremento 2; tras el ciclo llegó a 0,98 y sus cambios se estandarizaron en las secciones 8.4 y 8.9 de este plan. Entre ciclos, el equipo aplica cuatro prácticas de mejora continua ([[E2-05a-Practicas-Mejora-Continua]]): contratos de interfaz con pruebas en la integración continua, pruebas automáticas de conciliación contable, revisión cruzada con lista de chequeo y retrospectiva cuantitativa por incremento.

### 4.3 Plan de infraestructura

| Recurso | Uso | Cuándo |
|---|---|---|
| Portátiles personales de los cinco integrantes | Desarrollo y gestión | Todo el proyecto |
| GitHub: repositorio, wiki, issues, Project y Actions | Gestión, control de versiones e integración continua | Todo el proyecto |
| Nube con entornos de desarrollo, pruebas y producción, base de datos SQL gestionada, respaldos y monitoreo | Ejecución de AuditTrack | Desde la semana 5 (ACT-10) |
| Servicios de 2FA y de correo | RF-17 y notificaciones | Desde la semana 6 |
| Entorno de pruebas del software contable | Integración RF-10 | Semanas 5 a 11 |

El equipo trabaja en remoto; no se requieren oficinas. La seguridad física se reemplaza por el control de acceso a GitHub y a la nube con 2FA.

### 4.4 Métodos, herramientas y técnicas

- **Requisitos:** historias de usuario con criterios Dado/Cuando/Entonces y RNF con métrica y umbral (BABOK v3).
- **Construcción:** Python en el backend, JavaScript en el frontend, SQL y una biblioteca de gráficos accesible.
- **Pruebas:** PyTest y Jest para pruebas unitarias, una herramienta de carga para RNF-01 y RNF-02, revisión automática de WCAG y prueba de penetración externa.
- **Gestión:** FPA, Planning Poker, PERT/CPM, Gantt en la vista Roadmap y valor ganado.
- **Calidad:** revisión de código entre pares en cada cambio.

### 4.5 Plan de aceptación del producto

| Producto | Criterio objetivo | Método |
|---|---|---|
| Cada RF | Sus criterios de aceptación Dado/Cuando/Entonces | Prueba y demostración al cierre de cada incremento |
| RNF-01, RNF-02, RNF-07 | 10.000 transacciones en menos de 5 s; informes en 3 s o menos en el 95 % de los casos | Prueba de carga (ACT-22) |
| RNF-03, RNF-10 | 99,9 % de disponibilidad; menos de 1 % de errores críticos | Monitoreo durante el piloto |
| RNF-04, RNF-05, RNF-06 | Aprendizaje en 2 h o menos; SUS de 80 o más; WCAG 2.1 AA | Pruebas con usuarios y revisión automática (ACT-24) |
| RNF-08, RNF-09, RNF-14 | Cifrado, 2FA en el 100 % de las cuentas, bitácora inalterable | Prueba de penetración (ACT-23) e inspección |
| Extensión (RF-20, RF-21) | Bloqueo en 10 s o menos en el 100 % de los casos | Prueba de acceso por rol |
| Metas de negocio | -30 % de tiempo y -20 % de errores | Piloto frente a línea base (ACT-28) |

Los criterios de los RNF se miden con el plan de medición de producto (issues `[MED-XX]`, #109 a #118, agrupados en la vista **Plan de Medición**) y con las medidas de calidad en uso de [[E2-02a-Calidad-En-Uso]]: tareas completadas sin ayuda (90 % o más), tiempo de la tarea del auditor (70 % o menos del proceso manual) y SUS (80 o más).

El cliente y la consultora firman el acta de aceptación al cerrar H8. El contrato establece el contenido del acta y el procedimiento de rechazo. La disponibilidad mensual requiere observación durante un mes completo; un piloto más corto no la demuestra por sí solo.

### 4.6 Organización del proyecto

#### 4.6.1 Interfaces externas

- **Empresa cliente (adquirente):** aporta auditores, contadores y gerentes para talleres, pruebas y piloto, y aprueba los hitos. En el contexto académico, el docente o monitor actúa como comité evaluador.
- **Proveedor del software contable:** API y entorno de pruebas.
- **Proveedores de nube, 2FA y correo:** con acuerdos de nivel de servicio.
- **Empresa de pruebas de penetración:** subcontratada para una evaluación independiente.
- **Asesoría legal y contable:** datos personales, conservación de documentos y normas de auditoría.

#### 4.6.2 Interfaces internas

Equipo plano de cinco personas, coordinado por DP. En construcción se forman dos subequipos: DS y FU construyen el incremento 1, y AB el incremento 2. QA trabaja con ambos y es independiente en la verificación final. La comunicación interna pasa por los issues y el Project; las decisiones quedan registradas como comentarios.

#### 4.6.3 Autoridades y responsabilidades

| Proceso / actividad | DP | AB | FU | QA | DS |
|---|---|---|---|---|---|
| Gestión del proyecto y riesgos | **R** | C | C | C | C |
| Requisitos | **R** | C | C | A | — |
| Arquitectura y prueba técnica | A | **R** | C | — | C |
| Seguridad e infraestructura | A | C | — | — | **R** |
| Incremento 1 | A | — | **R** | C | **R** |
| Incremento 2 | A | **R** | — | C | — |
| Incremento 3 | A | **R** | **R** | C | — |
| Verificación y validación | A | C | C | **R** | C |
| Transición y cierre | **R** | C | C | C | **R** |

R = responsable, A = aprueba, C = consultado. Responsables de los riesgos: ver *Assignees* en la vista **Registro de Riesgos**.

---

## 5. Planificación del proyecto

### 5.1 Inicio del proyecto

#### 5.1.1 Plan de estimación

El tamaño se estimó con tres técnicas ([[06a-Intro-Estimacion]]):
- **FPA:** 278 PF sin ajustar y 314,14 ajustados, equivalentes a 2.513 h con un supuesto de 8 h/PF.
- **Planning Poker:** 167 puntos, aprobados por consenso del equipo el 07/12/2026 a partir de una referencia por analogía, y una velocidad pronosticada de 36 puntos por sprint, es decir, 4,64 sprints de construcción.
- **PERT:** 2.392 h en 103,83 días hábiles.

Las tres coinciden con diferencias de 5 % a 14 %. **Confianza:** P80 = 107 días y P95 = 110 días.

**Reestimación:** al cerrar el primer sprint se reemplaza la velocidad pronosticada por la observada, y después en cada hito.

#### 5.1.2 Plan de personal

Cinco personas durante todo el proyecto, sin contrataciones adicionales. La dedicación por rol y actividad está en la hoja `PERT_CPM`; ningún rol supera el 100 %. El pico de esfuerzo está entre las semanas 6 y 15 (construcción). Cada rol tiene un suplente designado (RSG-19).

| Rol | Horas | Fases de mayor carga |
|---|---|---|
| DP | 368 | Inicio, requisitos, piloto y cierre |
| AB | 613 | Diseño e incrementos 2 y 3 |
| FU | 509 | Diseño UX e incrementos 1 y 3 |
| QA | 432 | Planificación y verificación |
| DS | 471 | Infraestructura e incremento 1 |

#### 5.1.3 Plan de adquisición de recursos

DP adquiere los servicios en la semana anterior a su uso y los libera al cierre: nube y servicios desde las semanas 5 y 6; entorno del software contable entre las semanas 5 y 11; prueba de penetración en la semana 18; póliza en la semana 1. Restricción: la API contable depende de que el proveedor habilite el entorno de pruebas antes de la semana 5.

#### 5.1.4 Plan de capacitación del personal

- **Antes de estimar:** repaso de Planning Poker.
- **En la semana 1:** sesión de dominio sobre auditoría contable, materialidad y normas de aseguramiento con el asesor contable.
- **Antes de ACT-07:** sesión sobre la Ley 1581 con el asesor legal.

No se prevé formación técnica adicional, porque los roles coinciden con los conocimientos del equipo. **Brecha:** no hay criterios formales de entrada y salida para estas sesiones.

### 5.2 Planes de trabajo

#### 5.2.1 Actividades de trabajo

La EDT tiene 8 entregables de nivel 1 (hitos H1 a H8) y 29 paquetes de trabajo (`[ACT-01]` a `[ACT-29]`). Cada paquete define recursos, duración PERT, predecesoras y producto ([[04b-Declaracion-Alcance]] y los issues con label `actividad`). La descomposición es más fina en los módulos de mayor riesgo, como la importación y la API.

#### 5.2.2 Asignación del cronograma

Inicio el 18/01/2027 y cierre planeado el 18/06/2027 (22 semanas). Ruta crítica: ACT-01 → 03 → 05 → 06 → 09 → 14 → 15 → 16 → 18 → 21 → 24 → 25 → 27 → 28 → 29. Actividades casi críticas: ACT-10, 11, 12, 19, 22 y 23. Restricciones externas: disponibilidad de usuarios por el cierre contable y entorno de pruebas del software contable. Gantt: vista **Roadmap** del Project y [[06a-Intro-Estimacion]].

#### 5.2.3 Asignación de recursos

Cada actividad tiene roles con su porcentaje de dedicación en el cuerpo de su issue y en la hoja `PERT_CPM`. Los recursos no humanos se asignan así: la nube a ACT-10 en adelante, el entorno contable a ACT-09, ACT-14 y ACT-15, y la prueba de penetración a ACT-23.

#### 5.2.4 Asignación del presupuesto

Mano de obra por hito y otros costos directos por concepto, como en la sección 1.1.4. El detalle por actividad está en la hoja `Presupuesto` ([[06b-Presupuesto-Curva-S]]).

#### 5.2.5 Plan de adquisiciones

| Bien o servicio | Tipo de contrato | Responsable | Fecha límite |
|---|---|---|---|
| Nube, 2FA y correo | Suscripción con acuerdo de nivel de servicio | DS | Semana 5 |
| Entorno del software contable | Licencia temporal | AB | Semana 4 |
| Prueba de penetración | Precio fijo por servicio | DS | Contratar en la semana 14 para la semana 18 |
| Participantes de pruebas de usabilidad | Incentivo por sesión | FU | Semana 16 |
| Asesoría legal y contable | Honorarios por entregable | DP | Semana 1 |
| Póliza de cumplimiento | Póliza | DP | Antes de firmar |

---

## 6. Evaluación y control del proyecto

### 6.1 Plan de gestión de requisitos

Los requisitos viven como issues hijos de su módulo, con trazabilidad a las necesidades (N-1 a N-8). Todo cambio después de H2 se solicita con un comentario en el issue. DP evalúa su impacto en alcance, puntos de función, cronograma, costo y riesgos, y lo aprueba o rechaza. Un ejemplo ya aplicado: la corrección de RNF-03, de 90 % a 99,9 %, quedó registrada y justificada en su issue.

### 6.2 Plan de control de cambios de alcance

Una solicitud está fuera de alcance si no se rastrea a un RF o RNF aprobado o si figura en la lista de exclusiones de [[04b-Declaracion-Alcance]]. Se registra, se dimensiona en puntos de función y se decide: se rechaza, se intercambia por alcance de igual tamaño o se aprueba con ajuste de plazo y costo mediante un otrosí. El caso más probable es un segundo conector contable (RSG-15).

### 6.3 Plan de control del cronograma

Cada semana se compara el avance real de las actividades con la vista Roadmap. Al cerrar cada sprint se calcula la velocidad observada. Se usa valor ganado: el índice de desempeño del cronograma (SPI) se calcula en cada hito contra el valor planeado de la curva S. Si el SPI baja de 0,9, o si una actividad crítica se retrasa más de 2 días, se analiza la causa y se aplica una acción correctiva: reasignar un rol con holgura, consumir colchón o proponer al cliente posponer historias de menor valor.

### 6.4 Plan de control del presupuesto

El costo real se reporta cada dos semanas (horas registradas por tarifa más facturas de terceros). Se calculan el índice de desempeño del costo (CPI) y la estimación al cierre (EAC = BAC / CPI). Con un CPI menor que 0,95 se revisa la causa. La reserva de contingencia la libera DP para riesgos identificados; la reserva de gestión requiere autorización del nivel directivo.

### 6.5 Plan de aseguramiento de la calidad

QA lidera el proceso de Gestión de Calidad. Incluye revisión de código entre pares, verificación de cada RNF con su método (ver 4.5), revisión cruzada de los artefactos antes de cada línea base, y evaluación de proveedores antes de contratar (nube, 2FA, prueba de penetración).

La calidad se controla desde tres perspectivas:

| Perspectiva | Qué se mide | Dónde |
|---|---|---|
| Producto | 5 características de la ISO/IEC 25010 (adecuación funcional, eficiencia de desempeño, fiabilidad, seguridad y usabilidad) con 10 medidas de la ISO/IEC 25023, 3 de ellas necesidades implícitas del dominio | [[E2-01a-Seleccion-Caracteristicas]] e issues #104 a #118 |
| Uso | Efectividad, eficiencia y satisfacción en 3 escenarios con actores reales del proyecto, con 4 medidas de la ISO/IEC 25022 | [[E2-02a-Calidad-En-Uso]] |
| Proceso | 13 KPI de los tres procesos críticos, con meta y umbral de alerta | Páginas E2-03b, E2-03c y E2-03d |

### 6.6 Plan de gestión de subcontratistas

El único subcontrato que aporta un producto de trabajo es la **prueba de penetración**. Criterios de selección: experiencia en aplicaciones financieras, metodología reconocida y acuerdo de confidencialidad. Su plan es una versión reducida de este PMP: alcance (RNF-08, RNF-09, RNF-14 y aislamiento entre auditorías), fecha (semana 18), criterio de aceptación (informe con hallazgos clasificados por severidad) y punto de contacto (DS). Los demás proveedores entregan servicios, no productos de trabajo, y se gestionan con su acuerdo de nivel de servicio.

### 6.7 Plan de cierre del proyecto

ACT-29 incluye:
- Acta de aceptación firmada.
- Transferencia del código, la documentación y las credenciales al cliente.
- Archivo del repositorio y de la wiki en modo de solo lectura.
- Reunión de lecciones aprendidas.
- Informe final con el cumplimiento de los objetivos O1 a O5, contrastando lo planeado con lo real.

Los integrantes se liberan al firmarse el acta.

---

## 7. Entrega del producto

AuditTrack se entrega desplegado en la nube del cliente (ACT-27), después de pruebas de humo y con un plan de reversión. La información fluye así: QA certifica la verificación (H7), DS despliega, DP comunica al cliente y FU entrega los manuales por rol (ACT-26). El cliente recibe el código fuente en el repositorio, el manual de usuario por rol, la guía de administración, la guía de integración con el software contable y el material de capacitación. Como la entrega es digital, no hay empaque físico.

---

## 8. Planes de procesos de soporte

### 8.1 Supervisión del proyecto y entorno de trabajo

DP coordina con una reunión corta dos veces por semana y una revisión al cierre de cada hito. Cada persona decide dentro de su rol y de su actividad, y escala a DP lo que afecte la ruta crítica o el presupuesto. Las metas del equipo son los hitos; las individuales, las actividades asignadas. Los desacuerdos técnicos se discuten en el issue correspondiente.

### 8.2 Gestión de decisiones

| Categoría | Ejemplo | Quién decide | Cómo |
|---|---|---|---|
| Técnica de arquitectura | Modelo canónico de transacción | AB, con revisión de DS | Comparación de alternativas en un issue |
| Riesgo por encima del umbral | Activar una contingencia | Responsable del riesgo | Según el plan del issue `[RSG-XX]` |
| Cambio de alcance | Segundo conector | DP con el cliente | Plan de control de cambios (6.2) |
| Paso de etapa | Cierre de un hito | Todo el equipo y el cliente | Criterio de logro del hito |

Toda decisión queda como comentario en el issue, con su resultado. **Brecha:** no se definieron criterios de éxito medibles para cada tipo de decisión.

### 8.3 Gestión de riesgos

La estrategia, las categorías, las escalas, los umbrales y el *tailoring* de la ISO/IEC/IEEE 12207 §6.3.4 y de CMMI RSKM están en [[05a-Intro-Gestion-Riesgos]]. La línea base tiene 22 riesgos (12 altos, 9 medios y 1 bajo), cada uno con su responsable, disparador, plan preventivo y de contingencia. Se revisa en cada hito y, para los riesgos altos, cada semana. Los riesgos de mayor exposición son la API contable (RSG-01), la disponibilidad contradictoria (RSG-04, ya tratado) y los montos alterados al importar (RSG-17).

### 8.4 Gestión de la configuración

- **Identificación:** git en el repositorio (código y documentos) y en la wiki.
- **Líneas base:** requisitos (H2), alcance y PMP (H1) y cada versión liberada, que se etiqueta.
- **Control de cambios:** cada cambio a una línea base se hace por pull request o commit con un mensaje que nombra el paso y el artefacto, y lo revisa una persona distinta del autor.
- **Comité de cambios:** DP y el responsable del área afectada.
- **Estado:** el historial de git y de los issues. Los interesados se notifican con un comentario en el issue del hito.
- **Elementos de configuración agregados en la versión 2.0** (estandarizados por el primer ciclo PDCA): el catálogo de errores sembrados y los lotes contables sintéticos. Tienen versión y control de cambios, y se actualizan con cada historia que incorpore o cambie una fuente o un formato de datos.

### 8.5 Gestión de la información

#### 8.5.1 Documentación

| Información | Forma | Responsable |
|---|---|---|
| Planes y narrativas | Páginas de la wiki | Autor de cada paso |
| Requisitos, riesgos y actividades | Issues con formulario | Responsable de cada issue |
| Estimación y presupuesto | Hoja de cálculo en `docs/entrega-1` | DP |
| Código y documentación técnica | Repositorio | AB y DS |

#### 8.5.2 Comunicación y publicidad

- **Con el cliente:** revisión en cada hito e informe de avance quincenal con PV, EV y riesgos altos.
- **Interna:** los issues y el Project.

No se prevé publicidad externa del proyecto; cualquier comunicación pública la aprueba el cliente, por la confidencialidad de sus datos financieros.

### 8.6 Aseguramiento de la calidad

Ver 6.5. QA tiene autoridad para detener la liberación de un incremento si un RNF no tiene evidencia de cumplimiento, o si un KPI de Verificación y Pruebas está por debajo de su umbral de alerta.

### 8.7 Medición

Todas las medidas se definen con GQM: cada una parte de un objetivo con la plantilla de Basili, se responde con una pregunta y se calcula con una métrica que indica qué se cuenta, de dónde sale el dato, cuándo se recolecta, su escala y su umbral justificado.

| Qué se mide | Cuándo | Responsable |
|---|---|---|
| Medidas de producto (#109 a #118) | En cada integración continua, al cerrar cada incremento y en ACT-22 a ACT-24 | Responsable de cada característica (*Assignee* del issue `[CAR-XX]`) |
| Medidas de calidad en uso | En la prueba de usabilidad (ACT-24) y en el piloto (ACT-28) | FU y QA |
| KPI de los procesos críticos | En cada sprint, cada semana del tramo crítico o al cerrar cada incremento, según el KPI | Líder de cada proceso |
| Velocidad, SPI y CPI | Al cerrar cada sprint y cada hito | DP |

Los resultados se publican en las vistas **Plan de Medición** y **Roadmap** del Project y se revisan en la retrospectiva de cada incremento.

### 8.8 Revisiones y auditorías

| Revisión | Cuándo | Participantes |
|---|---|---|
| Revisión cruzada de artefactos | Antes de cada línea base | Un integrante distinto del autor |
| Revisión de hito con el cliente | H1 a H8 | Equipo y cliente |
| Revisión de código | En cada cambio | Un par del autor |
| Auditoría de seguridad externa | Semana 18 | Subcontratista |
| Revisión con lista de chequeo y análisis de causa raíz | Antes de cada línea base y ante defectos recurrentes | Un integrante distinto del autor, con la lista que mantiene QA |
| Retrospectiva cuantitativa | Al cerrar cada incremento (H4, H5 y H6) | Todo el equipo, coordinado por DP |

### 8.9 Verificación y validación

- **Verificación:** pruebas unitarias en cada incremento, integración y regresión (ACT-21), rendimiento (ACT-22), seguridad (ACT-23) y usabilidad y accesibilidad (ACT-24).
- **Validación:** el piloto con una auditoría real (ACT-28) contra las metas de negocio y las medidas de calidad en uso.
- **Estandarizado por el primer ciclo PDCA:** el KPI-3 (detección de errores sembrados) se calcula en cada integración y se desagrega por fuente de datos (CSV, Excel y API), y toda fuente nueva exige muestras reales anonimizadas para alimentar el catálogo de errores.

Verificación y Pruebas es uno de los tres procesos críticos seleccionados en [[07a-Aplicacion-Normativa]]; su *tailoring* detallado está en [[07d-Proceso-Verificacion-Pruebas]].

---

## 9. Planes adicionales

- **Plan de protección de datos personales** (Ley 1581): solo datos sintéticos o anonimizados en desarrollo y pruebas (RSG-08).
- **Plan de conservación de evidencias:** diez años, según la política que se fije en ACT-03 (RSG-10).
- **Plan de continuidad del equipo:** suplentes por rol (RSG-19).
- **Plan de calidad (Entrega 2):** las páginas E2-01a a E2-05a y la vista **Plan de Medición** forman el plan de calidad del proyecto; este PMP lo integra en las secciones 4.2, 4.5, 6.5, 8.7 y 8.9.

---

## Anexos

| Anexo | Ubicación |
|---|---|
| Extensión del modelo verbal | [[01-Extension-Modelo-Verbal]] |
| Requisitos | Vista **Registro de Requisitos** |
| Registro de riesgos | Vista **Registro de Riesgos** |
| Cronograma | Vista **Roadmap** |
| Hoja de estimación | `docs/entrega-1/AuditTrack_Paso6_Estimacion.xlsx` |
| Aplicación normativa | [[07a-Aplicacion-Normativa]] y páginas 07c a 07e |

## Resumen de brechas

| Sección | Brecha | Cuándo se cierra |
|---|---|---|
| 4.5 | La comprobación de disponibilidad mensual requiere un periodo de observación de un mes completo | Durante la operación |
| 5.1.4 | Sin criterios formales de entrada y salida de la capacitación | Revisión del PMP 3.0 |
| 8.2 | Sin criterios de éxito medibles por tipo de decisión | Revisión del PMP 3.0 |
| 6.5 | Las descripciones de 6 medidas de producto (RAv-1-G, RRe-1-G, SCo-1-G, SAc-1-G, UAc-1-G y ULe-1-G) se reconstruyeron de fuentes secundarias porque la ISO/IEC 25023 no está disponible para el equipo | Al contrastarlas con el texto de la norma |
| 8.7 | La medida de capacidad (RNF-07) queda pendiente hasta que el cliente acuerde el volumen objetivo (RSG-21) | Al acordar el volumen en ACT-03 |

**Brechas cerradas en esta versión:** plan de medición de la calidad (antes en 6.5 y 8.7) y KPI de proceso (antes en 4.2), cubiertos por la Entrega 2; y caracterización de los tres procesos críticos del Paso 7 (antes en 8.9), con sus 172 citas cotejadas contra el texto oficial de la ISO/IEC/IEEE 12207:2017 y de CMMI-DEV v1.3 (issue #120).
