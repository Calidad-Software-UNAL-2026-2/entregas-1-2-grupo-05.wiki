# Paso 7e — Caracterización del proceso: Construcción y Desarrollo

> **Líder del ejercicio de *tailoring*:** `andresaris1` (ver [[Home]]). Esta página se creó a partir de [[07b-Molde-Caracterizacion-Proceso]]; las secciones 2 a 4 desarrollan la caracterización normativa y la narrativa de implementación del proceso.

---

## 1. Identificación del proceso

- **Nombre del proceso:** Construcción y Desarrollo
- **Procesos de la ISO/IEC/IEEE 12207:2017 que lo representan:** 6.4.7 *Implementation* y 6.4.8 *Integration*
- **Relacionado con (de la tabla de selección de 07a):** Calidad / Riesgos / Ruta crítica
- **Justificación de la selección:** Concentra el 42 % de la duración de la ruta crítica (`ACT-14`, `ACT-15`, `ACT-16` y `ACT-18`, sumando 43,7 de los 103,8 días hábiles) y los riesgos técnicos de mayor exposición (`RSG-01` y `RSG-17`). Un retraso en la API o en el motor de análisis desplaza el cierre del proyecto. Incidencias: 7 RNF (`RNF-01`, `RNF-02`, `RNF-06`, `RNF-09`, `RNF-11`, `RNF-12`, `RNF-13`), 7 riesgos (`RSG-01`, `RSG-02`, `RSG-03`, `RSG-07`, `RSG-14`, `RSG-17`, `RSG-22`) y 4 actividades de la ruta crítica.

---

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

De acuerdo con el modelo de ciclo de vida incremental ([[04c-Modelo-Ciclo-Vida]]), la construcción se ejecuta entre las semanas 6 y 15 en **tres incrementos** (`H4`, `H5` y `H6`), construyendo los dos primeros en paralelo (`MOD-01`/`MOD-02` junto con `MOD-03`) y convergiendo en el tercero (`MOD-04`/`MOD-05`). Por ello se integran los procesos técnicos **6.4.7 Implementación** (codificación, pruebas unitarias y cumplimiento de estándares) y **6.4.8 Integración** (ensamblaje progresivo de módulos, interfaz con el software contable y verificación de interfaces).

### 2.1 Proceso 6.4.7 *Implementation*

**Propósito citado (6.4.7.1):** "The purpose of the Implementation process is to realize a specified system element."

| Actividad y tarea de 6.4.7.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **a) Prepare for implementation.** 1) "Define an implementation strategy." | **Se aplica** | Se adopta una estrategia incremental en sprints de dos semanas dentro de cada hito (`H4`–`H6`), partiendo del diseño común de `H3`: el subequipo `DS` + `FU` construye el Incremento 1 (`ACT-11` a `ACT-13`) en paralelo con `AB`, que construye el Incremento 2 (`ACT-14` y `ACT-15`), para converger en el Incremento 3 (`ACT-16` a `ACT-19`). |
| a) 2) "Identify and plan for necessary enabling systems or services needed to support implementation." | **Se aplica** | En `ACT-10` (semana 5) se aprovisionan los entornos de desarrollo y pruebas en la nube, la base de datos SQL gestionada, los *pipelines* de integración continua en GitHub Actions y el acceso al *sandbox* del software contable. |
| **b) Perform implementation.** 1) "Realize or adapt system elements according to the strategy, defined implementation procedures, and design." | **Se aplica** | Se codifican los 30 RF en Python (backend), JavaScript (frontend) y SQL siguiendo el esquema físico y los contratos OpenAPI aprobados en `H3`, respetando tipos `NUMERIC(18,2)` (`RSG-17`), bloqueo de sesión en ≤ 10 s (`RF-21`) y accesibilidad WCAG 2.1 AA (`RNF-06`). |
| b) 2) "Develop initial training documentation and update user documentation, as needed." | **Se aplica** | Cada cambio que altera modelos, API o flujos actualiza la documentación técnica en el mismo commit/PR (`RNF-11`), preparando la base para los manuales de usuario por rol de `ACT-26`. |
| b) 3) "Verify that the realized system elements conform to design and implementation standards." | **Se aplica** | Todo cambio pasa por revisión de código entre pares, análisis estático y ejecución automática de pruebas unitarias (PyTest y Jest) antes de integrarse a la rama principal. |
| **c) Manage results of implementation.** 1) "Record implementation results, including anomalies and non-conformances." | **Se aplica** | El avance de cada historia y actividad (`ACT-11` a `ACT-19`) se registra en los issues y el Roadmap de GitHub, y cualquier fallo unitario se corrige antes de cerrar la historia. |
| c) 2) "Capture and maintain implementation artifacts in a repository." | **Se aplica** | El código fuente, las migraciones SQL, las pruebas automatizadas y la documentación técnica se almacenan versionados en el repositorio GitHub. |

### 2.2 Proceso 6.4.8 *Integration*

**Propósito citado (6.4.8.1):** "The purpose of the Integration process is to synthesize a set of system elements into a realized system (product or service) that satisfies system requirements, architecture, and design."

| Actividad y tarea de 6.4.8.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **a) Prepare for integration.** 1) "Define an integration strategy consistent with the architecture and design." | **Se aplica** | Integración continua por *pull request* dentro de cada incremento, seguida de tres puntos formales de ensamblaje y demostración al cliente: cierre de **H5** (importación y API contable, 01/04/2027), cierre de **H4** (usuarios, auditorías y bloqueo por retiro, 08/04/2027) y cierre de **H6** (sistema funcional completo con análisis e informes, 30/04/2027). |
| a) 2) "Identify and plan for necessary enabling systems or services needed to support integration." | **Se aplica** | Se utilizan GitHub Actions para compilación y pruebas automáticas de integración, el entorno de pruebas en la nube y el *sandbox* del software contable para validar `ACT-15`. |
| a) 3) "Identify and define the sequence of integration and assembly of system elements." | **Se aplica** | La secuencia respeta las dependencias de datos y permisos: primero se integran autenticación/auditorías (`MOD-01`/`MOD-02`) e ingestión de datos normalizados (`MOD-03`), y sobre esa base se integran el motor de reglas (`MOD-04`) y los informes/paneles (`MOD-05`). |
| **b) Perform integration.** 1) "Obtain system elements to be integrated according to the defined sequence." | **Parcial** | La ejecución ocurre en los hitos `H4`–`H6`; en esta planificación quedan definidas las predecesoras exactas en el cronograma PERT (`ACT-11` → `ACT-12` → `ACT-13`; `ACT-14` → `ACT-15`; (`ACT-12`, `ACT-15`) → `ACT-16` → `ACT-18`/`ACT-19`). |
| b) 2) "Verify that the interfaces between system elements and external entities conform to interface definitions." | **Se aplica** | Se verifican los contratos de las 7 interfaces externas ([[02e-Requisitos-Interfaz]]): adaptador de API contable (`RF-10`), carga CSV/Excel (`RF-07`, `RF-08`), proveedor 2FA (`RF-17`), correo SMTP (`RF-27`) y exportación a Excel sin fórmulas activas (`RF-14`, `RSG-22`). |
| b) 3) "Assemble the system elements into the integrated system." | **Parcial** | El ensamblaje incremental culmina al cerrar `ACT-18` y `ACT-19` en **H6**, entregando el sistema completo a verificación integral (`ACT-21`). |
| **c) Manage results of integration.** 1) "Record integration results, including anomalies and non-conformances." | **Se aplica** | Los fallos de integración (incompatibilidades de esquema de API contable o errores de formato en archivos) se registran en los issues correspondientes y activan los planes de contingencia del Registro de Riesgos. |
| c) 2) "Capture and maintain integration artifacts in a repository." | **Se aplica** | Cada cierre de incremento (`H4`, `H5`, `H6`) se etiqueta como versión candidata en GitHub con su registro de cambios y evidencia de pruebas superadas. |

---

## 3. Caracterización según CMMI

Se persigue **GG 2 Institucionalizar un proceso gestionado** para asegurar que la codificación y la integración progresiva mantengan el ritmo del cronograma sin sacrificar la integridad de los datos financieros ni la cobertura de pruebas automáticas.

> Se cita la traducción oficial de CMMI-DEV v1.3 (`CMU/SEI-2010-TR-033`), donde «gestionado» equivale a «administrado» y «meta» a «objetivo».

### 3.1 Meta y prácticas genéricas (GG 2)

| Práctica genérica (cita textual) | Decisión | Cómo se cumple en el proyecto |
|---|---|---|
| **GG 2 Institucionalizar un proceso gestionado:** "El proceso está institucionalizado como un proceso gestionado." | **Se aplica** | Ningún módulo se considera terminado sin revisión de código entre pares, pruebas unitarias automatizadas y cumplimiento de los criterios de aceptación del issue. |
| **GP 2.2 Planificar el proceso:** "Establecer y mantener el plan para realizar el proceso." | **Se aplica** | Planificado en los hitos `H4`, `H5` y `H6` (`ACT-11` a `ACT-19`, semanas 6 a 15) y controlado mediante sprints de dos semanas con velocidad pronosticada de 36 puntos ([[06a-Intro-Estimacion]]). |
| **GP 2.3 Proporcionar recursos:** "Proporcionar recursos adecuados para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | Dedicación al 100 % de `AB` (`Jolrueda`), `FU` (`ssaldarriagas-crypto`) y `DS` (`andresaris1`), más 25 % de `QA` (`saestradac-design`), entornos en la nube, servicios de 2FA/correo y licencia del entorno contable. |
| **GP 2.4 Asignar responsabilidad:** "Asignar la responsabilidad y la autoridad para realizar el proceso, desarrollar los productos de trabajo y proporcionar los servicios del proceso." | **Se aplica** | `DS` y `FU` lideran el Incremento 1 (`ACT-11`–`ACT-13`); `AB` lidera el Incremento 2 (`ACT-14`–`ACT-15`) y el motor de análisis (`ACT-16`); `AB` y `FU` construyen hallazgos e informes (`ACT-17`–`ACT-19`); `DP` aprueba los hitos. |
| **GP 2.6 Controlar los productos de trabajo:** "Poner los productos de trabajo seleccionados del proceso bajo los niveles de control apropiados." | **Se aplica** | Control de versiones en GitHub con ramas por funcionalidad, *pull requests* revisados y etiquetas por incremento (`H4`, `H5`, `H6`). |
| **GP 2.7 Identificar e involucrar a las partes interesadas relevantes:** "Identificar e involucrar a las partes interesadas relevantes del proceso, según lo planificado." | **Se aplica** | Auditores, contadores y gerentes financieros participan en la demostración y revisión de cada incremento (`H4`, `H5` y `H6`) para validar flujos reales de auditoría y formatos contables. |
| **GP 2.10 Revisar el estado con el nivel directivo:** "Revisar con el nivel directivo las actividades, el estado y los resultados del proceso y resolver las cuestiones." | **Se aplica** | Al cierre de cada incremento y en el seguimiento quincenal, `DP` reporta avance (SPI/CPI) y desviaciones de velocidad al cliente y al comité evaluador. |

*No seleccionadas:* **GP 2.1** (no existe una organización externa con políticas corporativas), **GP 2.5** (los integrantes ya poseen las competencias técnicas en Python, JavaScript y SQL asignadas a su rol), **GP 2.8** (el control operativo ocurre en ejecución mediante los KPI de [[E2-03d-KPI-Construccion]]) y **GP 2.9** (sustituida por la revisión cruzada de código y artefactos).

### 3.2 Áreas de proceso Solución Técnica (TS — SG 3) e Integración del Producto (PI)

**Propósito citado de TS (SG 3):** "El propósito de la Solución Técnica (TS) es seleccionar, diseñar e implementar soluciones para los requisitos." (Se retoma **SG 3**, pospuesta en [[07c-Proceso-Diseno-Arquitectura]]).

**Propósito citado de PI:** "El propósito de la Integración del Producto (PI) es ensamblar el producto a partir de los componentes del producto, asegurar que el producto, una vez integrado, funciona correctamente y entregar el producto."

| Meta / práctica específica (cita textual) | Decisión | Justificación |
|---|---|---|
| **TS SG 3 Implementar el diseño del producto:** "Se implementan los diseños de producto y se desarrolla la documentación de soporte asociada." | **Se aplica** | Traduce las especificaciones aprobadas en **H3** en código funcional y verificable a lo largo de los tres incrementos. |
| **TS SP 3.1 Implementar el diseño:** "Implementar los diseños de los componentes de producto." | **Se aplica** | Codificación de `MOD-01` a `MOD-05` y de la extensión de retiro/bloqueo en Python, JavaScript y SQL, incorporando pruebas unitarias e integración continua en cada historia. |
| **TS SP 3.2 Desarrollar la documentación de soporte:** "Desarrollar y mantener la documentación que se usará para instalar, operar y mantener el producto." | **Se aplica** | Actualización continua de la documentación técnica en cada cambio (`RNF-11`) y elaboración de guías de administración, integración y manuales por rol (`ACT-26`). |
| **PI SG 1 Preparar la integración del producto:** "La preparación para la integración del producto se lleva a cabo." | **Se aplica** | Define el orden de ensamblaje incremental para evitar bloqueos entre módulos y asegurar entornos listos antes de cada integración. |
| **PI SP 1.1 Determinar la secuencia de integración:** "Determinar la secuencia de integración de los componentes de producto." | **Se aplica** | Secuencia en tres pasos: (1) Incremento 1 (usuarios, roles, auditorías y retiro) e Incremento 2 (importación CSV/Excel y API contable) en paralelo; (2) convergencia en el Incremento 3 (motor de análisis, hallazgos, informes y paneles). |
| **PI SP 1.2 Establecer el entorno de integración del producto:** "Establecer y mantener el entorno necesario para dar soporte a la integración de los componentes de producto." | **Se aplica** | Entorno de integración en la nube (`ACT-10`) con *pipeline* automatizado en GitHub Actions y acceso al entorno de pruebas del software contable. |
| **PI SP 1.3 Establecer los procedimientos y criterios de integración del producto:** "Establecer y mantener los procedimientos y criterios para la integración de los componentes de producto." | **Se aplica** | Criterios de integración por *pull request* (compilación limpia, pruebas unitarias en verde, revisión de un par y actualización documental) y criterios de logro de los hitos `H4`, `H5` y `H6`. |
| **PI SG 2 Asegurar la compatibilidad de las interfaces:** "Las interfaces de los componentes de producto, tanto internas como externas, son compatibles." | **Se aplica** | Evita que el acoplamiento entre módulos o el formato de datos del software contable provoque fallos en cascada. |
| **PI SP 2.1 Revisar las descripciones de las interfaces para comprobar su completitud:** "Revisar las descripciones de las interfaces para comprobar su cobertura y completitud." | **Se aplica** | Antes de codificar cada conector (`ACT-14`, `ACT-15`, `ACT-18`), se revisan los esquemas OpenAPI y el modelo canónico de transacción definidos en `H3`. |
| **PI SP 2.2 Gestionar las interfaces:** "Gestionar las definiciones, diseños y cambios de las interfaces internas y externas de los componentes de producto." | **Se aplica** | Todo cambio en un contrato de API o formato de importación se versiona y notifica a los responsables de los módulos dependientes (`AB`, `FU`, `DS`). |
| **PI SG 3 Ensamblar los componentes del producto y entregar el producto:** "Los componentes de producto verificados se ensamblan y se entrega el producto integrado, verificado y validado." | **Se aplica** | Consolida los tres incrementos en **H6** para entregar un sistema coherente a la etapa de pruebas integrales (**H7**). |
| **PI SP 3.1 Confirmar la disponibilidad de los componentes de producto para la integración:** "Confirmar, antes del ensamblaje, que cada componente de producto necesario para ensamblar el producto se ha identificado adecuadamente, funciona de acuerdo con su descripción y que las interfaces cumplen sus descripciones." | **Se aplica** | Antes de integrar el Incremento 3 (`ACT-16`), se verifica que los componentes de `H4` (permisos por auditoría) y `H5` (datos conciliados) cumplan sus criterios de aceptación. |
| **PI SP 3.2 Ensamblar los componentes del producto:** "Ensamblar los componentes de producto verificados de acuerdo con la secuencia de integración y los procedimientos establecidos." | **Se aplica** | Integración progresiva en el entorno de pruebas hasta completar `ACT-18` y `ACT-19` al cierre de **H6**. |
| **PI SP 3.3 Evaluar los componentes de producto ensamblados:** "Evaluar los componentes de producto ensamblados en términos de compatibilidad de interfaces." | **Se aplica** | Ejecución de pruebas de integración end-to-end y demostración funcional al cliente en cada hito incremental (`H5`, `H4` y `H6`). |
| **PI SP 3.4 Empaquetar y entregar el producto o componente de producto:** "Empaquetar el producto o componente de producto ensamblado y entregarlo al cliente apropiado." | **Parcial** | El empaquetado de cada incremento se libera en el entorno de pruebas (`H4`–`H6`); la entrega definitiva en producción ocurre en Transición (`ACT-27`, **H8**). |

### 3.3 Limitaciones y adaptaciones al contexto académico

- **PI pertenece al nivel de madurez 3 de CMMI**, mientras que el equipo institucionaliza el proceso con prácticas genéricas de nivel 2 (**GG 2**). Se adopta PI junto con TS SG 3 porque la arquitectura incremental en paralelo exige controlar estrictamente las interfaces entre subequipos y con el software contable; no se afirma madurez organizacional de nivel 3.
- **Unificación de Implementación e Integración en un solo proceso del mapa.** En [[03a-Mapa-Procesos-Caracterizacion]], ambos procesos técnicos de ISO 12207 se integran en **Construcción y Desarrollo** porque los mismos desarrolladores (`AB`, `FU`, `DS`) implementan los módulos e integran continuamente mediante GitHub Actions sin un equipo separado de integración.
- **Cobertura del atributo de mantenibilidad desde el proceso.** Dado que la mantenibilidad (`RNF-11`) no se mide como característica aislada de producto en la Entrega 2, se garantiza directamente en este proceso mediante revisiones entre pares y la exigencia de actualizar la documentación técnica en el mismo cambio.

---

## 4. Narrativa de implementación consolidada

Una vez aprobada la línea base arquitectónica en **H3** (25/02/2027), el equipo inicia el proceso de **Construcción y Desarrollo** durante las semanas 6 a 15 (`H4` a `H6`), siguiendo el plan de trabajo por incrementos y sprints de dos semanas (**GP 2.2**). Para sostener el ritmo sin sobrecargar a ningún integrante, `AB` (`Jolrueda`), `FU` (`ssaldarriagas-crypto`) y `DS` (`andresaris1`) trabajan al 100 % con el apoyo de `QA` (`saestradac-design`) al 25 %, utilizando los entornos en la nube, la base de datos SQL y el *sandbox* del software contable aprovisionados en `ACT-10` (**GP 2.3; ISO 6.4.7.3 a.1–a.2; 6.4.8.3 a.1–a.2; PI SP 1.2**).

La responsabilidad se divide en dos frentes paralelos para ahorrar cerca de un mes frente a un desarrollo secuencial (**GP 2.4; 6.4.8.3 a.3; PI SG 1, SP 1.1**): `DS` y `FU` construyen el Incremento 1 (`ACT-11` usuarios, roles y 2FA; `ACT-12` gestión de auditorías; y `ACT-13` retiro de usuarios con bloqueo en ≤ 10 s), mientras que `AB` construye en paralelo el Incremento 2 (`ACT-14` importación CSV/Excel y `ACT-15` integración por API contable). Ambos frentes trabajan sobre los contratos OpenAPI y el modelo canónico de transacción definidos en `H3`, revisando las descripciones de interfaz antes de codificar (**PI SG 2, SP 2.1, SP 2.2**).

**Ejemplo práctico de construcción e integración incremental en la ruta crítica.** Al comenzar `ACT-14` y `ACT-15` (semanas 6 a 11), `AB` implementa el adaptador de API contable y el importador de archivos respetando los criterios de integridad: conversión controlada del formato numérico colombiano (`1.234.567,89`), verificación de cuadre entre débitos y créditos antes de confirmar la transacción en SQL (`RNF-13`, `RSG-17`) y reversión atómica ante cualquier fila inválida (**6.4.7.3 b.1; TS SG 3, SP 3.1**). Cada historia incluye pruebas unitarias con PyTest y actualización inmediata de la documentación técnica en el mismo *pull request* (`RNF-11`) (**6.4.7.3 b.2–b.3; TS SP 3.2; PI SP 1.3**), quedando versionada en GitHub bajo control de configuración (**GP 2.6; 6.4.7.3 c.1–c.2**). Al cerrar **H5** (01/04/2027) y **H4** (08/04/2027), el equipo verifica las interfaces externas contra el *sandbox* contable y el proveedor 2FA (**6.4.8.3 b.2**) y demuestra ambos incrementos a auditores y contadores (**GP 2.7**).

Confirmado que los módulos de permisos (`H4`) y de ingestión financiera (`H5`) cumplen sus criterios de aceptación (**PI SG 3, SP 3.1**), ambos subequipos convergen en el Incremento 3 (**H6**, semanas 11 a 15) para ensamblar el motor de análisis de reglas (`ACT-16`), la gestión de hallazgos (`ACT-17`), la generación de informes con exportación protegida a Excel (`ACT-18`) y los paneles gráficos accesibles (`ACT-19`) (**6.4.8.3 b.1, b.3; PI SP 3.2, SP 3.3**). Durante toda la construcción, `DP` monitorea la velocidad observada frente a los 36 puntos pronosticados por sprint y el avance de las actividades críticas (`ACT-14`, `ACT-15`, `ACT-16`, `ACT-18`), reportando el estado al cliente y al comité evaluador al cierre de cada hito (**GP 2.10**). Al aprobarse **H6** (30/04/2027), el sistema integrado y etiquetado en el repositorio (**6.4.8.3 c.1–c.2; PI SP 3.4**) pasa a la etapa de verificación integral (**H7**).