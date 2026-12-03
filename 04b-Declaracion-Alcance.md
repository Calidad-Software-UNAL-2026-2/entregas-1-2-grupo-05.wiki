# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

## 1. Objetivos del proyecto

| Objetivo | Descripción |
| -------- | ----------- |
| **O1. Beneficio de negocio** | Reducir al menos un 30 % el tiempo de una auditoría y al menos un 20 % los errores reportados, frente a la medición del proceso manual (ACT-04) repetida en el piloto (ACT-28). Origen: modelo verbal, sección 3, y N-1. |
| **O2. Alcance funcional** | Entregar los 30 requisitos funcionales de los módulos MOD-01 a MOD-05, incluida la extensión del Paso 1 (retiro de usuarios con bloqueo automático). |
| **O3. Calidad** | Cumplir los 14 RNF aprobados, en especial 10.000 transacciones en menos de 5 s, informes en 3 s o menos en el 95 % de los casos, disponibilidad del 99,9 %, SUS de 80 o más, aprendizaje en 2 h o menos, WCAG 2.1 AA y 2FA en el 100 % de las cuentas. |
| **O4. Plazo** | Poner AuditTrack en producción y cerrar el proyecto dentro de seis meses: del 18/01/2027 al 16/07/2027 (cierre planeado el 18/06/2027; ver [[06a-Intro-Estimacion]]). |
| **O5. Costo** | Ejecutar dentro de la línea base de costos de $ 240.110.145; el presupuesto total, con reserva de gestión, es de $ 259.318.957 (ver [[06b-Presupuesto-Curva-S]]). |

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Gestión — plazo | Duración máxima de seis meses, fijada por el modelo verbal. |
| Gestión — equipo | Cinco integrantes, cada uno con un rol (DP, AB, FU, QA y DS) y carga académica paralela. |
| Gestión — presupuesto | El proyecto no puede superar la línea base de costos sin usar la reserva de gestión, que autoriza el nivel directivo. |
| Tecnológica | Python y JavaScript, bases de datos SQL y herramientas de visualización de datos, según el modelo verbal. Aplicación web para navegadores comunes. |
| Tecnológica — integración | Un único software contable integrado por API; para los demás, importación de archivos CSV y Excel. |
| Normativa | Tratamiento de datos personales según la Ley 1581 de 2012; conservación de papeles de trabajo por diez años (Ley 962 de 2005, art. 28); accesibilidad WCAG 2.1. |
| Seguridad | Cifrado en tránsito y en reposo, y autenticación de dos factores obligatoria, según el modelo verbal. |
| Herramienta de gestión | GitHub como sistema habilitante: wiki, issues, Project y Actions. |

## 3. Qué entra en el alcance

- **MOD-00 Transversal y MOD-01 a MOD-05**: usuarios y roles, gestión de auditorías, importación y gestión de datos financieros, análisis de auditoría, e informes y visualización (30 RF y 14 RNF).
- **Extensión del Paso 1:** retiro de un usuario de una auditoría con bloqueo automático en 10 s o menos, aviso en la sesión activa y conservación de sus aportes (RF-20 y RF-21).
- **Integración** con un software contable por API, más importación de CSV y Excel con mapeo de columnas y validación.
- **Seguridad:** 2FA, cifrado, permisos por auditoría y bitácora inalterable.
- **Infraestructura** en la nube con entornos de desarrollo, pruebas y producción, copias de respaldo y monitoreo.
- **Verificación y validación** de todos los RNF, incluida una prueba de penetración externa.
- **Manuales por rol, capacitación y un piloto** con una auditoría real medida contra el proceso manual.
- **Transferencia** del código, la documentación y el acta de cierre.

## 4. Qué NO entra en el alcance

- Más de un conector por API con software contable. Los demás se tramitan como cambio de alcance (RSG-15).
- Llevar la contabilidad: AuditTrack audita información contable, no la registra ni reemplaza al software contable.
- Facturación electrónica, declaraciones tributarias o cualquier integración con la DIAN.
- Emitir automáticamente la opinión o el dictamen del auditor: el sistema apoya el juicio profesional, no lo sustituye.
- Migrar auditorías o papeles de trabajo históricos anteriores al piloto.
- Aplicaciones móviles nativas: el acceso es por navegador web adaptable.
- Modelos predictivos o de inteligencia artificial para detectar fraude.
- Operación, soporte y mantenimiento después del cierre, que se contratarían por separado.

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

La EDT se organiza por los entregables del ciclo de vida definido en [[04c-Modelo-Ciclo-Vida]]. Cada elemento del nivel 1 es un hito (Milestone H1 a H8) y cada paquete de trabajo del nivel 2 es una actividad del cronograma (`[ACT-01]` a `[ACT-29]`).

![EDT de AuditTrack](https://raw.githubusercontent.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/main/docs/entrega-1/img/edt.png)

| Nivel 1 (entregable) | Paquetes de trabajo (nivel 2) | Producto que se entrega |
|---|---|---|
| 1. Gestión del proyecto (H1) | 1.1 Plan base · 1.2 Plan de calidad, seguridad y riesgos | PMP, línea base de riesgos |
| 2. Requisitos (H2) | 2.1 Refinamiento de RF y RNF · 2.2 Medición del proceso manual · 2.3 Línea base de requisitos | Especificación aprobada y medición de referencia |
| 3. Diseño y arquitectura (H3) | 3.1 Arquitectura y modelo SQL · 3.2 Seguridad y cumplimiento · 3.3 UX/UI accesible · 3.4 Prueba técnica de API y 10.000 transacciones · 3.5 Nube y CI/CD | Documento de arquitectura, prototipos y entornos |
| 4. Incremento 1 (H4) | 4.1 MOD-01 usuarios, roles y 2FA · 4.2 MOD-02 auditorías · 4.3 Retiro y bloqueo | Incremento 1 verificado |
| 5. Incremento 2 (H5) | 5.1 Importación CSV/Excel · 5.2 Integración por API | Incremento 2 verificado |
| 6. Incremento 3 (H6) | 6.1 Motor de análisis · 6.2 Hallazgos · 6.3 Informes y Excel · 6.4 Paneles y comparativas | Incremento 3 verificado |
| 7. Verificación y validación (H7) | 7.1 Casos y datos de prueba · 7.2 Integración y regresión · 7.3 Rendimiento y carga · 7.4 Seguridad y penetración · 7.5 Usabilidad y accesibilidad · 7.6 Corrección y regresión final | Informe de verificación de los 14 RNF |
| 8. Transición y cierre (H8) | 8.1 Manuales y capacitación · 8.2 Despliegue a producción · 8.3 Piloto y medición · 8.4 Cierre y transferencia | Sistema en producción, resultado del piloto y acta |

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
