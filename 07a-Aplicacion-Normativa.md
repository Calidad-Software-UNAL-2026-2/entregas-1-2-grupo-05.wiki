# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Se analizan los diez procesos caracterizados en [[03a-Mapa-Procesos-Caracterizacion]] frente a los 14 RNF, los 22 riesgos de [[05a-Intro-Gestion-Riesgos]] y las 15 actividades de la ruta crítica de [[06a-Intro-Estimacion]].

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra |
|---|---|---|
| Gestión de Proyectos | No directamente | Asigna recursos y plazos a los procesos que sí los gestionan |
| Gestión de Calidad y Cumplimiento Normativo | Sí: RNF-05, RNF-06, RNF-10 | Define y vigila las métricas de satisfacción (SUS), accesibilidad y tasa de errores críticos |
| Gestión de Seguridad de la Información | Sí: RNF-08, RNF-09, RNF-14 | Define cifrado, 2FA y trazabilidad |
| Gestión de Infraestructura (DevOps / Cloud) | Sí: RNF-03, RNF-07, RNF-10 | Provee la disponibilidad del 99,9 %, la escalabilidad y la operación estable |
| Documentación y Capacitación | Sí: RNF-04, RNF-11 | Permite la curva de aprendizaje de 2 h y mantiene la documentación técnica |
| Análisis de Requisitos | Sí: RNF-03, RNF-07, RNF-14 | Fija los umbrales; en la línea base hubo un umbral contradictorio (RNF-03) y dos sin cifra (RNF-07 y RNF-14) |
| Diseño y Arquitectura | Sí: RNF-01, RNF-02, RNF-03, RNF-07, RNF-08, RNF-11, RNF-13, RNF-14 | Toma las decisiones que hacen posibles o imposibles los umbrales de rendimiento, disponibilidad, seguridad e integridad |
| Construcción y Desarrollo | Sí: RNF-01, RNF-02, RNF-06, RNF-09, RNF-11, RNF-12, RNF-13 | Implementa las consultas, la reversión de lotes, el 2FA y la interfaz accesible |
| Verificación y Pruebas | Sí: RNF-01 a RNF-14 | Es el único proceso que demuestra el cumplimiento de los 14 RNF |
| Transición y Despliegue | Sí: RNF-03, RNF-10 | Lleva a producción la configuración que sostiene la disponibilidad y la estabilidad |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra |
|---|---|---|
| Gestión de Proyectos | Sí: RSG-12, RSG-15, RSG-18, RSG-19, RSG-20 | Gestiona alcance, plazo, equipo y disponibilidad de los usuarios |
| Gestión de Calidad y Cumplimiento Normativo | Sí: RSG-04, RSG-10, RSG-11 | Verifica la coherencia de los RNF, la conservación de evidencias y la medición de las metas |
| Gestión de Seguridad de la Información | Sí: RSG-05, RSG-06, RSG-08, RSG-09, RSG-22 | Responde por la confidencialidad, la segregación de funciones y los datos personales |
| Gestión de Infraestructura (DevOps / Cloud) | Sí: RSG-16 | Gestiona la disponibilidad compuesta de terceros |
| Documentación y Capacitación | Sí: RSG-13 | Reduce el riesgo de no alcanzar el SUS y la curva de aprendizaje |
| Análisis de Requisitos | Sí: RSG-04, RSG-06, RSG-10, RSG-11, RSG-12, RSG-15, RSG-21 | Es donde nacen los riesgos de umbrales mal definidos y de alcance abierto |
| Diseño y Arquitectura | Sí: RSG-01, RSG-02, RSG-05, RSG-06, RSG-09, RSG-16, RSG-21 | Sus decisiones determinan la integración, el rendimiento y el aislamiento de datos |
| Construcción y Desarrollo | Sí: RSG-01, RSG-02, RSG-03, RSG-07, RSG-14, RSG-17, RSG-22 | Implementa la API, el motor de análisis y la importación, donde se materializan los riesgos técnicos mayores |
| Verificación y Pruebas | Sí: RSG-02, RSG-03, RSG-07, RSG-13, RSG-14, RSG-17 | Detecta a tiempo los riesgos materializados (rendimiento, hallazgos omitidos, datos alterados) |
| Transición y Despliegue | Sí: RSG-11, RSG-16 | Ejecuta el piloto que mide las metas y depende de servicios de terceros |

### 1.3 Procesos vs. ruta crítica del cronograma

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra |
|---|---|---|
| Gestión de Proyectos | Sí: ACT-01 | Inicio del proyecto |
| Gestión de Calidad y Cumplimiento Normativo | No | ACT-02 tiene 4 días de holgura |
| Gestión de Seguridad de la Información | No | ACT-07 tiene 4,5 días de holgura |
| Gestión de Infraestructura (DevOps / Cloud) | No, pero casi | ACT-10 tiene solo 1,33 días de holgura |
| Documentación y Capacitación | No | ACT-26 tiene 16,83 días de holgura |
| Análisis de Requisitos | Sí: ACT-03, ACT-05 | Sin línea base no empieza el diseño |
| Diseño y Arquitectura | Sí: ACT-06, ACT-09 | La prueba técnica abre la construcción de la importación |
| Construcción y Desarrollo | Sí: ACT-14, ACT-15, ACT-16, ACT-18 | Concentra 43,7 de los 103,8 días de la ruta crítica |
| Verificación y Pruebas | Sí: ACT-21, ACT-24, ACT-25 | Cierra el sistema antes del despliegue; ACT-22 y ACT-23 son casi críticas |
| Transición y Despliegue | Sí: ACT-27, ACT-28, ACT-29 | Último tramo antes del cierre |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

Se cuentan las incidencias de cada proceso en las tres tablas (RNF + riesgos + actividades críticas):

| Proceso | RNF | Riesgos | Ruta crítica | Total | % acumulado |
|---|---|---|---|---|---|
| Verificación y Pruebas | 14 | 6 | 3 | **23** | 22,1 % |
| Construcción y Desarrollo | 7 | 7 | 4 | **18** | 39,4 % |
| Diseño y Arquitectura | 8 | 7 | 2 | **17** | 55,8 % |
| Análisis de Requisitos | 3 | 7 | 2 | 12 | 67,3 % |
| Gestión de Seguridad de la Información | 3 | 5 | 0 | 8 | 75,0 % |
| Transición y Despliegue | 2 | 2 | 3 | 7 | 81,7 % |
| Gestión de Calidad y Cumplimiento Normativo | 3 | 3 | 0 | 6 | 87,5 % |
| Gestión de Proyectos | 0 | 5 | 1 | 6 | 93,3 % |
| Gestión de Infraestructura | 3 | 1 | 0 | 4 | 97,1 % |
| Documentación y Capacitación | 2 | 1 | 0 | 3 | 100,0 % |
| **Total** | | | | **104** | |

Tres de diez procesos (30 %) concentran el 56 % de las incidencias (58 de 104). Se seleccionan esos tres:

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección | Página | Líder |
|---|---|---|---|---|
| Diseño y Arquitectura | Calidad, riesgos y ruta crítica | Es la causa raíz más temprana de los fallos de rendimiento, disponibilidad y aislamiento de datos: un modelo de datos o de permisos equivocado no se corrige en pruebas, se rediseña. Contiene la prueba técnica (ACT-09) que reduce RSG-01 y RSG-02 | [[07c-Proceso-Diseno-Arquitectura]] | `Jolrueda` |
| Verificación y Pruebas | Calidad, riesgos y ruta crítica | Es el único proceso que demuestra los 14 RNF. Si falla, los defectos llegan a producción sin ser vistos, como un monto alterado al importar (RSG-17) o un hallazgo omitido (RSG-03). Tiene tres actividades críticas y dos casi críticas | [[07d-Proceso-Verificacion-Pruebas]] | `saestradac-design` |
| Construcción y Desarrollo | Calidad, riesgos y ruta crítica | Concentra el 42 % de la duración de la ruta crítica y los riesgos técnicos de mayor exposición (RSG-01 y RSG-17). Un retraso en la API o en el motor de análisis desplaza el cierre del proyecto | [[07e-Proceso-Construccion]] | `andresaris1` |

**Proceso evaluado y no seleccionado: Análisis de Requisitos** (12 incidencias). Fue la causa raíz de tres defectos de la línea base: el umbral contradictorio de RNF-03, la historia duplicada de RF-02 y los criterios faltantes de RF-01. Los tres ya se corrigieron durante la revisión cruzada (ver los comentarios en #27, #10 y #9), así que su riesgo remanente es menor que el de los tres procesos seleccionados.

> Por cada proceso de esta tabla, cree una página de caracterización a partir del molde [[07b-Molde-Caracterizacion-Proceso]] — cree una página nueva (Wiki → New Page) con el nombre `07c-Proceso-<Nombre>` (luego `07d-Proceso-<Nombre>`, y así sucesivamente) y copie en ella el contenido del molde y enlácela desde esta tabla y desde `_Sidebar.md`.
