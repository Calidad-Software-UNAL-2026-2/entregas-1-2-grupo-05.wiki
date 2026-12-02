# Paso 6.4 — Presupuesto y Curva S

Valores en pesos colombianos (COP) y antes de IVA. El cálculo completo está en las hojas `Presupuesto`, `Riesgos_contingencia` y `Curva_S` del archivo [AuditTrack_Paso6_Estimacion.xlsx](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/blob/main/docs/entrega-1/AuditTrack_Paso6_Estimacion.xlsx).

## Presupuesto

| Concepto | Valor (COP) | Base |
|---|---|---|
| H1 Proyecto iniciado y planificado | $ 6.523.333 | Mano de obra: TE × 8 h × dedicación × tarifa |
| H2 Línea base de requisitos aprobada | $ 10.770.000 | Mano de obra: TE × 8 h × dedicación × tarifa |
| H3 Arquitectura y diseño aprobados | $ 20.433.333 | Mano de obra: TE × 8 h × dedicación × tarifa |
| H4 Incremento 1: usuarios, roles y auditorías | $ 30.666.667 | Mano de obra: TE × 8 h × dedicación × tarifa |
| H5 Incremento 2: importación y gestión de datos financieros | $ 17.353.333 | Mano de obra: TE × 8 h × dedicación × tarifa |
| H6 Incremento 3: análisis, hallazgos e informes | $ 26.286.667 | Mano de obra: TE × 8 h × dedicación × tarifa |
| H7 Sistema verificado y validado | $ 31.073.333 | Mano de obra: TE × 8 h × dedicación × tarifa |
| H8 AuditTrack en producción y cierre | $ 13.843.333 | Mano de obra: TE × 8 h × dedicación × tarifa |
| Gestión continua del proyecto | $ 17.651.667 | 25 % de dedicación de DP durante todo el proyecto |
| **Subtotal mano de obra** | **$ 174.601.667** | 2.392 horas-persona |
| Infraestructura en la nube (desarrollo, pruebas, producción y piloto) | $ 9.000.000 | Entornos y base de datos gestionada. |
| Licencias y herramientas (pruebas, diseño, análisis estático) | $ 4.500.000 | Herramientas de equipo durante todo el proyecto. |
| Servicios de 2FA y correo | $ 1.800.000 | RF-17 y notificaciones de RF-27. |
| Entorno de pruebas del software contable | $ 6.000.000 | Licencia o sandbox para RF-10. |
| Prueba de penetración externa | $ 9.000.000 | Verificación independiente de RNF-08 y RNF-09. |
| Participantes de SUS, aprendizaje y accesibilidad | $ 3.000.000 | Usuarios reales para RNF-04, RNF-05 y RNF-06. |
| Asesoría legal y contable (datos personales, conservación, NIA) | $ 5.000.000 | Entregable de apoyo a ACT-02 y ACT-03. |
| Póliza de cumplimiento y responsabilidad | $ 4.000.000 | Transferencia de RSG-08. |
| **Subtotal otros costos directos** | **$ 42.300.000** | |
| **Costo directo del trabajo** | **$ 216.901.667** | |
| Reserva de contingencia | $ 23.208.478 | 10,7 % del costo directo |
| **Línea base de costos (BAC)** | **$ 240.110.145** | |
| Reserva de gestión | $ 19.208.812 | 8 % de la línea base |
| **Presupuesto total** | **$ 259.318.957** | |

Las tarifas y los precios de terceros son supuestos del equipo y deben confirmarse con cotizaciones antes de firmar el contrato.

## Reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | $ 23.208.478 | Cubre los 22 riesgos **identificados**. Forma parte de la línea base y la administra DP. Cada nivel cualitativo tiene un ancla (probabilidad 10 %, 30 % o 50 %; impacto 0,5 %, 1 % o 2 % del costo directo) y la reserva es la suma de sus productos: **10,7 %**. Las anclas solo dimensionan la reserva; no constituyen un análisis cuantitativo |
| Reserva de gestión | $ 19.208.812 | Cubre riesgos **no identificados**. Está fuera de la línea base y solo se usa con autorización del nivel directivo. Se fija en 8 % porque el equipo no tiene históricos y depende de un sistema externo |
| Colchón de cronograma | 19,17 días hábiles | Diferencia entre el cierre planeado (18/06/2027) y el límite de seis meses (16/07/2027). Hasta el P95 son 6,1 días de contingencia; los 13,0 restantes son reserva de gestión |

**Riesgos que más aportan a la contingencia:** RSG-01 (1,00 %), RSG-04 (1,00 %), RSG-17 (1,00 %). Son los mismos tres de exposición 9 en el Paso 5.

**Costo del retraso.** Cada día adicional en la ruta crítica de ACT-15 cuesta al menos $ 930.000 en dedicación directa y gestión, sin contar las demás personas que esperan.

## Curva S

![Curva S del costo planeado acumulado](https://raw.githubusercontent.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-05/main/docs/entrega-1/img/curva-s.png)

| Semana | Inicio | Costo semanal | Acumulado directo | Acumulado línea base | Avance planeado |
|---|---|---|---|---|---|
| S1 | 18/01/2027 | $ 12.362.879 | $ 12.362.879 | $ 13.685.707 | 5,7 % |
| S2 | 25/01/2027 | $ 10.601.212 | $ 22.964.091 | $ 25.421.249 | 10,6 % |
| S3 | 01/02/2027 | $ 9.852.879 | $ 32.816.970 | $ 36.328.385 | 15,1 % |
| S4 | 08/02/2027 | $ 11.294.545 | $ 44.111.515 | $ 48.831.447 | 20,3 % |
| S5 | 15/02/2027 | $ 8.378.355 | $ 52.489.870 | $ 58.106.286 | 24,2 % |
| S6 | 22/02/2027 | $ 10.217.571 | $ 62.707.441 | $ 69.417.137 | 28,9 % |
| S7 | 01/03/2027 | $ 12.517.571 | $ 75.225.011 | $ 83.274.088 | 34,7 % |
| S8 | 08/03/2027 | $ 12.517.571 | $ 87.742.582 | $ 97.131.038 | 40,5 % |
| S9 | 15/03/2027 | $ 12.517.571 | $ 100.260.153 | $ 110.987.989 | 46,2 % |
| S10 | 22/03/2027 | $ 6.007.571 | $ 106.267.723 | $ 117.638.370 | 49,0 % |
| S11 | 29/03/2027 | $ 12.517.571 | $ 118.785.294 | $ 131.495.321 | 54,8 % |
| S12 | 05/04/2027 | $ 11.060.428 | $ 129.845.722 | $ 143.739.214 | 59,9 % |
| S13 | 12/04/2027 | $ 5.993.761 | $ 135.839.483 | $ 150.374.308 | 62,6 % |
| S14 | 19/04/2027 | $ 7.700.428 | $ 143.539.911 | $ 158.898.681 | 66,2 % |
| S15 | 26/04/2027 | $ 8.528.761 | $ 152.068.672 | $ 168.340.020 | 70,1 % |
| S16 | 03/05/2027 | $ 7.910.428 | $ 159.979.100 | $ 177.096.864 | 73,8 % |
| S17 | 10/05/2027 | $ 6.872.094 | $ 166.851.194 | $ 184.704.272 | 76,9 % |
| S18 | 17/05/2027 | $ 22.083.761 | $ 188.934.955 | $ 209.150.996 | 87,1 % |
| S19 | 24/05/2027 | $ 11.360.428 | $ 200.295.383 | $ 221.726.989 | 92,3 % |
| S20 | 31/05/2027 | $ 5.673.761 | $ 205.969.144 | $ 228.007.843 | 95,0 % |
| S21 | 07/06/2027 | $ 5.090.428 | $ 211.059.572 | $ 233.642.946 | 97,3 % |
| S22 | 14/06/2027 | $ 5.842.094 | $ 216.901.667 | $ 240.110.145 | 100,0 % |

**Lectura.** El gasto es moderado durante requisitos y diseño, crece entre las semanas 7 y 12, cuando se construyen en paralelo los dos primeros incrementos, y se aplana al final. La semana 10 baja por Semana Santa. El salto de la semana 18 corresponde a la prueba de penetración externa, a los participantes de usabilidad y a las pruebas especializadas simultáneas. Este acumulado es el valor planeado (PV) con el que se compararán el valor ganado y el costo real durante la ejecución.

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

- **Estructura:** 8 Milestones (H1 a H8) y 29 actividades `[ACT-01]` a `[ACT-29]`.
- **PERT:** duración esperada de 103,83 días hábiles con σ = 3,74; P95 de 110,0 días.
- **Ruta crítica:** 15 actividades con label `ruta-critica`. Pasa por la prueba técnica, la importación, la API contable y el motor de análisis.
- **Calendario:** del 18/01/2027 al 18/06/2027 (22 semanas), con 19,17 días hábiles de colchón frente al límite de seis meses.
- **Presupuesto:** línea base de $ 240.110.145 y total de $ 259.318.957.
- **Conclusión:** el mayor riesgo de tiempo y costo no está en las pantallas, sino en obtener datos financieros íntegros desde sistemas ajenos. Por eso la prueba técnica ACT-09 se ejecuta antes de construir y los mayores aportes a la contingencia provienen de RSG-01, RSG-04 y RSG-17.
