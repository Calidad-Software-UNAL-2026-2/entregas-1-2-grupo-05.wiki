# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3 (ver [[03a-Mapa-Procesos-Caracterizacion]] y `docs/mapa-procesos.md`)._

## Modelo seleccionado

**Modelo incremental**, con una etapa común de requisitos y diseño, tres incrementos de construcción (los dos primeros en paralelo), una etapa de verificación y validación del sistema completo, y una etapa de transición con piloto.

![Modelo de ciclo de vida de AuditTrack](https://raw.githubusercontent.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/main/docs/entrega-1/img/ciclo-vida.png)

## Orden y relación entre los procesos seleccionados

Los cinco procesos clave del mapa (Análisis de Requisitos, Diseño y Arquitectura, Construcción y Desarrollo, Verificación y Pruebas, y Transición y Despliegue) se ejecutan en ese orden, como en el workflow de flujo único del Paso 3. Lo que define el modelo es cómo se reparte la Construcción:

1. **Requisitos (H1 y H2, semanas 1 a 3).** Se refinan los 30 RF y 14 RNF con auditores y contadores, se mide el proceso manual de auditoría y se aprueba la línea base. Ningún incremento empieza sin ella, porque los umbrales de los RNF condicionan la arquitectura.
2. **Diseño y arquitectura (H3, semanas 3 a 6).** Se diseña una sola vez para todo el sistema: modelo de datos SQL, modelo canónico de transacción contable, permisos por auditoría y bitácora inalterable. Al final se ejecuta una prueba técnica de la API contable y del rendimiento con 10.000 transacciones, para reducir los dos riesgos técnicos mayores (RSG-01 y RSG-02) antes de construir.
3. **Incrementos de construcción (H4 a H6, semanas 6 a 15).** Cada incremento recorre construir, verificar con pruebas unitarias e integrar, y termina con un hito que el cliente revisa.
   - **Incremento 1 — usuarios, roles y auditorías (MOD-01, MOD-02 y la extensión).** Lo construyen DS y FU.
   - **Incremento 2 — importación y datos financieros (MOD-03 y la API).** Lo construye AB **en paralelo** con el incremento 1, porque solo depende del diseño y de la prueba técnica.
   - **Incremento 3 — análisis, hallazgos e informes (MOD-04 y MOD-05).** Empieza cuando terminan los dos anteriores: analiza datos importados (incremento 2) dentro de auditorías con permisos (incremento 1).
4. **Verificación y validación del sistema (H7, semanas 15 a 20).** Pruebas de integración y regresión, y luego, en paralelo, rendimiento, seguridad y usabilidad. Los defectos vuelven a Construcción (ACT-25).
5. **Transición (H8, semanas 20 a 22).** Despliegue, piloto con una auditoría real medida contra el proceso manual, y cierre.

Los procesos estratégicos (Gestión de Proyectos y Gestión de Calidad) y de apoyo (Seguridad, Infraestructura y Documentación) acompañan a todas las etapas: por ejemplo, la infraestructura y CI/CD se preparan en el diseño (ACT-10) y los manuales se escriben al cerrar el incremento 3 (ACT-26).

## Justificación

- **Por qué incremental y no cascada.** En cascada, la importación de datos y la integración con el software contable se probarían juntas al final. Ese es justamente el punto más incierto del proyecto: la ruta crítica pasa por la prueba técnica, la importación, la API y el motor de análisis (ACT-09, ACT-14, ACT-15 y ACT-16). Con incrementos, cada módulo se verifica al construirse y el cliente puede revisar resultados desde la semana 11.
- **Por qué no iterativo puro (por ejemplo, Scrum sin plan de entregas).** El proyecto responde a una licitación con alcance, plazo de seis meses y presupuesto fijos, y el contrato necesita hitos verificables. Los incrementos dan esos hitos sin renunciar a la retroalimentación. Dentro de cada incremento el equipo puede trabajar en sprints de dos semanas, que es como se pronosticó la velocidad en el Paso 6.
- **Por qué este orden de incrementos.** Los permisos por auditoría (incremento 1) y los datos financieros normalizados (incremento 2) son la base de todo lo demás: sin ellos no hay qué analizar ni a quién mostrarlo. Hacerlos en paralelo ahorra cerca de un mes (los 23 días hábiles del incremento 2) frente a construirlos en serie.
- **Por qué el diseño es común.** Los RNF de rendimiento, disponibilidad, seguridad y trazabilidad son transversales; resolverlos incremento por incremento produciría tres arquitecturas distintas.
- **Por qué hay un piloto al final.** Las metas de -30 % de tiempo y -20 % de errores solo se demuestran midiendo una auditoría real con el sistema (RSG-11).
