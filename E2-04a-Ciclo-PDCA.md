# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** Verificación y Pruebas ([[E2-03c-KPI-Verificacion-Pruebas]]). Fue el proceso con más incidencias en el Pareto de la Entrega 1 (23) y es la única barrera entre un error de importación y el informe del auditor. Su falla se conecta con el riesgo de mayor exposición del proyecto: #69 [RSG-17], importación de montos o fechas alterados sin error visible (exposición 9).
- **Momento del cronograma en que ocurre:** revisión del cliente al cerrar el incremento 2 (hito H5, 01/04/2027, semana 11), al terminar #89 [ACT-15].
- **KPI que cruzó su umbral de alerta:** KPI-3 Detección de errores sembrados.
- **Qué pasó:** en la revisión del hito, el contador del cliente cargó un libro de movimientos exportado a Excel desde su software contable. Un débito de «1.234.567,89» quedó registrado como 1.234,57 y la conciliación pasó, porque el mismo error afectaba al total del lote. QA reprodujo el caso y agregó al catálogo de errores sembrados las 6 variantes de ese tipo de error que encontró (montos con coma decimal guardados como texto y fechas dd/mm leídas como mm/dd). Con ellas, el catálogo pasó de 34 a 40 errores. La suite solo detectó 34: los 6 nuevos pasaron sin alerta. Hasta ese día, el KPI-3 marcaba 1,0 (34 de 34), pero ese valor era una ilusión: el catálogo no contenía ningún error de formato de Excel.
- **Valor observado del KPI (línea base del ciclo):** X = 34/40 = **0,85**
- **Umbral de alerta del KPI:** < 0,95 (meta: 1,0)
- **Por qué es una señal real de desviación y no una variación normal:**
  1. Los lotes sintéticos son deterministas: la misma suite sobre los mismos lotes da siempre el mismo resultado, así que no hay ruido de muestreo que explique la caída.
  2. Los 6 errores no detectados no están dispersos: todos son de **formato de Excel**, la fuente de datos agregada en el incremento 2 (#16 [RF-08]). Es un patrón sistemático.
  3. El error ya ocurrió con un archivo real del cliente, no solo en el laboratorio.
  4. Cada error no detectado es un monto falso que llegaría al análisis y al informe sin que nadie lo note, justo lo que describe #69 [RSG-17].

## 1. Planificar

### 1.1 Diagrama de Ishikawa

![Diagrama de Ishikawa del KPI-3](https://raw.githubusercontent.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/main/docs/entrega-2/img/ishikawa-kpi3-verificacion.png)

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Los casos se diseñaron con el CSV como referencia | QA y AB pensaron los errores a partir del formato CSV, que fue el primero en construirse; los formatos de Excel se asumieron equivalentes. |
| Personas | Nadie del equipo conoce los formatos contables reales de Excel en Colombia | Los integrantes son ingenieros, no contadores: no sabían que los software contables locales exportan montos como texto con punto de miles y coma decimal, ni que los negativos se escriben entre paréntesis. |
| Proceso | **El catálogo de errores se trató como entregable único de ACT-20** | El catálogo y los lotes se produjeron una sola vez en la semana 4 (#94 [ACT-20]), antes de que existiera la importación de Excel, y nadie volvió a revisarlos. |
| Proceso | **Ningún disparador obliga a actualizarlo al agregar una fuente de datos** | La definición de terminado de una historia exige pruebas unitarias, pero no exige agregar errores sembrados cuando la historia incorpora un formato o una fuente nueva (#16 [RF-08], #45 [RF-23]). |
| Herramientas | El generador crea celdas numéricas nativas | El generador de lotes escribía los montos como números de Excel. Por eso los lotes nunca contenían el caso real: texto con configuración regional es-CO. |
| Herramientas | La biblioteca de lectura convierte sin avisar | La biblioteca que lee archivos Excel interpreta números y fechas según la configuración del servidor y no reporta la conversión, así que el error es silencioso. |
| Datos de prueba | **Sin archivos reales anonimizados de clientes** | Por la política de datos personales (#60 [RSG-08]) se decidió usar solo datos sintéticos, pero no se pidió ninguna muestra real anonimizada para conocer los formatos. |
| Datos de prueba | Errores sembrados tomados de la literatura | Los 34 errores originales venían de textos de auditoría (duplicados, desbalances); ninguno salía de errores reales de contadores colombianos. |
| Medición | El KPI se calcula solo al cerrar el incremento | La suite corre en cada integración, pero el KPI se revisaba al cierre del hito, así que la falta de casos de Excel no se notó durante el incremento. |
| Medición | El reporte de la integración continua es agregado | El reporte mostraba «todas las pruebas pasan», sin desagregar por formato ni por categoría de error, lo que ocultaba que no había ninguna prueba de Excel. |
| Entorno | Excel guarda solo 15 dígitos significativos | Los montos de más de 15 dígitos se guardan en notación científica y pierden precisión antes de llegar a AuditTrack. |
| Entorno | Cada software contable exporta un formato distinto | No hay un formato estándar de exportación; cada cliente trae variaciones propias. |

### 1.2 Cinco porqués

Causa o causas seleccionadas del Ishikawa: las dos de **Proceso** y la de **Datos de prueba**, porque las demás (personas, herramientas y medición) son consecuencias de ellas y el equipo puede controlarlas directamente.

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué la suite no detectó los 6 errores? | Porque los lotes de prueba no tenían archivos Excel con montos y fechas guardados como texto en formato colombiano. |
| 2 | ¿Por qué no los tenían? | Porque el catálogo de errores sembrados se definió en la semana 4 (#94 [ACT-20]), antes de que existiera la importación de Excel, y el generador solo producía celdas numéricas. |
| 3 | ¿Por qué no se actualizó cuando se construyó la importación de Excel? | Porque el proceso de verificación no tiene ningún disparador que obligue a revisar el catálogo cuando se agrega una fuente o un formato de datos. |
| 4 | ¿Por qué no existe ese disparador? | Porque el catálogo se planificó como un entregable único de ACT-20 y no como un artefacto vivo bajo control de configuración. |
| 5 | ¿Por qué se planificó así? | Porque al planificar no se reconoció que la variedad de formatos contables es la principal fuente de error del dominio, y no se previó obtener muestras reales anonimizadas para conocerla. |

### 1.3 Hipótesis de causa raíz

**El catálogo de errores sembrados se gestiona como un entregable único, desconectado de las fuentes de datos que el sistema va incorporando y de los formatos reales de los clientes.** Agrupa las dos causas de proceso y la de datos de prueba: cuando se agrega una fuente de datos nadie actualiza el catálogo, y aunque se quisiera, no hay muestras reales de las cuales sacar los casos. Se elige porque explica los 6 errores no detectados (todos de la fuente nueva), porque explica por qué el KPI marcaba 1,0 sin serlo, y porque el equipo puede cambiarla sin depender de terceros.

### 1.4 Plan de acción

Se aplica primero **a pequeña escala**: solo a la importación de Excel (MOD-03). Si funciona, se extiende a la integración por API.

| Acción | Responsable | Plazo |
|---|---|---|
| A1. Agregar a la definición de terminado de toda historia que incorpore o cambie una fuente o un formato de datos (#15 [RF-07], #16 [RF-08], #18 [RF-10], #45 [RF-23]) la actualización del catálogo de errores sembrados y de los lotes | QA (`saestradac-design`) | 09/04/2027 (semana 12) |
| A2. Pedir al asesor contable, con el presupuesto de asesoría ya aprobado, tres exportaciones reales anonimizadas de software contables usados por el cliente, y derivar de ellas una lista de errores de formato | DP (`AbrahaMD1010`) | 07/04/2027 (semana 12) |
| A3. Modificar el generador de lotes para que produzca Excel con celdas de texto en configuración es-CO, fechas dd/mm/aaaa, negativos entre paréntesis y montos de más de 15 dígitos | AB (`Jolrueda`) | 09/04/2027 (semana 12) |
| A4. Desagregar el reporte de la integración continua por formato de archivo y categoría de error, y calcular el KPI-3 en cada integración | DS (`andresaris1`) | 09/04/2027 (semana 12) |
| A5. Volver a medir el KPI-3 con el catálogo ampliado | QA (`saestradac-design`) | 14/04/2027 (semana 13) |

- **Valor del KPI que se espera alcanzar:** X ≥ 0,95 (umbral) en la nueva medición, con la meta de 1,0 al cerrar el incremento 3 (H6).

## 2. Hacer

El plan se ejecutó en las semanas 12 y 13, en paralelo con la construcción del motor de análisis (#90 [ACT-16]), y solo sobre la importación de Excel.

- **A2:** el asesor entregó **dos** de las tres exportaciones pedidas; el tercer cliente no autorizó compartir su archivo, ni siquiera anonimizado. El equipo construyó un tercer archivo imitando la estructura de uno de los software contables más usados. De los archivos reales salieron **12 errores de formato nuevos**: montos como texto con punto de miles, negativos entre paréntesis (convención contable), fechas dd/mm, celdas combinadas en los encabezados, filas de subtotal intercaladas y montos de más de 15 dígitos en notación científica.
- **A3:** el generador quedó listo el 09/04. El catálogo pasó de 40 a **52 errores sembrados**.
- **A4:** tomó un día más de lo previsto (terminó el 12/04), porque el reporte agregado venía de la configuración por defecto de la herramienta de integración continua.
- **A1:** la definición de terminado se actualizó y se aplicó de inmediato a una historia en curso del incremento 3.
- **Desviación positiva:** al correr la suite ampliada aparecieron **3 defectos reales** en el código de importación. El más grave: los negativos entre paréntesis se leían como positivos, lo que invierte el signo de un crédito. Se corrigieron dentro de la misma semana.
- **Costo:** unas 28 horas-persona, cubiertas con la dedicación de QA ya asignada al incremento 3 y con la holgura de #91 [ACT-17] (5,67 días), sin tocar la ruta crítica.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 0,85 (34 de 40) | 1,0 (umbral de alerta: < 0,95) | **0,98 (51 de 52)**, medido el 14/04/2027 |

- **Comparación con la línea base y con la meta:** el KPI subió 13 puntos (de 0,85 a 0,98) y quedó por encima del umbral de alerta, aunque **no alcanzó la meta de 1,0**. Además, el catálogo creció de 40 a 52 errores, así que el valor nuevo se mide con una exigencia mayor que la de la línea base. Los 6 errores que dispararon el ciclo y los 11 restantes de formato ahora se detectan.
- **¿Se confirma la hipótesis?** **Sí, para los errores de formato:** en cuanto el catálogo se conectó con las fuentes de datos reales, las pruebas los detectaron y además revelaron 3 defectos que nadie había visto. El único error que sigue sin detectarse (un monto de 17 dígitos en notación científica) tiene **otra causa**: Excel ya perdió la precisión antes de que AuditTrack lea el archivo, así que ninguna prueba sobre el archivo puede recuperarla. Ese caso no invalida la hipótesis; abre un problema distinto.

## 4. Actuar

**La mejora es suficiente para el proceso (supera el umbral y la hipótesis se confirma)**, así que se **estandariza**:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| Definición del proceso Verificación y Pruebas ([[07d-Proceso-Verificacion-Pruebas]] y [[03a-Mapa-Procesos-Caracterizacion]]) | El catálogo de errores sembrados pasa a ser una salida **viva** del proceso, con una entrada nueva: «muestras reales anonimizadas de cada fuente de datos». |
| PMP, sección 8.4 Gestión de la configuración ([[08a-PMP]]) | El catálogo de errores sembrados y los lotes sintéticos se agregan como elementos de configuración, con versión y control de cambios. |
| PMP, sección 8.9 Verificación y validación | El KPI-3 se calcula en cada integración y se desagrega por fuente de datos. |
| Definición de terminado del equipo | Toda historia que incorpore o cambie una fuente o un formato de datos incluye la actualización del catálogo y de los lotes. |
| Riesgo #69 [RSG-17] | Se agrega como acción preventiva ejecutada; probabilidad residual revisada a baja. |

**Como la meta de 1,0 no se alcanzó**, se registra también:

- **Lección aprendida:** un KPI de detección es tan bueno como el catálogo contra el que se mide. Un 1,0 sobre un catálogo incompleto da una seguridad falsa. En este dominio, los errores más peligrosos no están en la literatura, sino en los formatos reales que exportan los clientes.
- **Siguiente ciclo propuesto (no se simula):** atacar los montos de más de 15 dígitos. **Hipótesis:** el problema no se resuelve con pruebas, sino validando la entrada. **Acciones:** que la validación de importación (#17 [RF-09]) rechace los montos en notación científica y pida ese lote en CSV, y extender el catálogo ampliado a la integración por API (#18 [RF-10]). **KPI a seguir:** el mismo KPI-3, con la meta de 1,0 al cerrar el incremento 3 (H6).
