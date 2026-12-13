# Paso 8.3 — Contrato de suministro de software AuditTrack

Entre **[nombre e identificación del cliente]**, representado por **[representante]**, en adelante el CLIENTE, y **[nombre e identificación del proveedor]**, representado por **[representante]**, en adelante el PROVEEDOR, se celebra el presente contrato de suministro de software:

## Primera. Objeto

El PROVEEDOR diseñará, construirá, integrará, verificará y entregará AuditTrack, una aplicación web de apoyo a auditorías contables, conforme a la línea base de requisitos y al PMP [[08a-PMP]]. La herramienta apoya el juicio del auditor, pero no emite automáticamente su dictamen.

## Segunda. Alcance y entregables

El alcance comprende los módulos de usuarios y roles, auditorías, importación de datos financieros, análisis y hallazgos, e informes y visualización, con los requisitos transversales y la extensión de retiro de usuarios. Incluye un conector por API con un software contable y la importación de CSV y Excel.

Se entregarán el código fuente y sus instrucciones de despliegue, diseño y documentación técnica, manuales por rol, resultados de verificación, capacitación, piloto y acta de cierre, según los hitos H1 a H8 de [[04b-Declaracion-Alcance]] y [[06a-Intro-Estimacion]].

No se incluyen conectores adicionales, llevar la contabilidad, facturación electrónica o integración con la DIAN, emisión automática del dictamen, migración de auditorías históricas, aplicaciones móviles nativas, modelos predictivos, ni operación, soporte o mantenimiento posteriores al cierre. Las correcciones de garantía de la cláusula novena no amplían estos servicios.

## Tercera. Plazo y dependencias

El proyecto inicia el 18/01/2027 y tiene cierre planeado el 18/06/2027; el límite del proyecto es el 16/07/2027. Las fechas dependen de la firma y de la disponibilidad oportuna de usuarios, datos autorizados y acceso al entorno de pruebas del software contable. Si una dependencia se retrasa, las partes registrarán el impacto y acordarán por escrito el ajuste aplicable; no se modifica automáticamente el plazo.

## Cuarta. Precio y forma de pago

El precio del contrato es **$259.318.957 COP antes de IVA**. Incluye los costos y reservas establecidos en [[06b-Presupuesto-Curva-S]]; la reserva de gestión está incluida en el precio y no constituye un cobro adicional.

| Desembolso | Porcentaje | Condición |
|---|---|---|
| 1 | 15 % | Firma del contrato |
| 2 | 20 % | Aprobación de H3: arquitectura y diseño |
| 3 | 25 % | Aprobación de H6: análisis, hallazgos e informes |
| 4 | 25 % | Aprobación de H7: verificación y validación |
| 5 | 15 % | Acta de aceptación final de H8 |

El PROVEEDOR facturará cada desembolso al cumplirse la condición correspondiente, de conformidad con la normativa tributaria aplicable. Los porcentajes suman el 100 % del precio; ningún cambio de alcance supone pago adicional sin un acuerdo escrito.

## Quinta. Aceptación y rechazo

El PROVEEDOR presentará cada entregable con evidencia de verificación. El CLIENTE revisará los criterios aplicables de la línea base, incluidos los 30 RF y 14 RNF; entre ellos, procesamiento de 10.000 transacciones en menos de 5 s, informes en 3 s o menos en el 95 % de los casos, disponibilidad mensual de al menos 99,9 %, 2FA, y bloqueo de acceso por retiro en máximo 10 s. Las condiciones y métodos de prueba se documentarán antes de ejecutar la aceptación.

El CLIENTE dispondrá de **10 días hábiles** desde la entrega completa para aceptar o comunicar por escrito los incumplimientos y sus evidencias. El PROVEEDOR presentará un plan y un plazo de corrección acordados y entregará nuevamente el producto para revisión. El silencio no equivale a aceptación. El acta final identificará la versión aceptada, evidencias, observaciones y firmas de ambas partes.

La disponibilidad mensual se medirá en operación durante un mes completo; una prueba breve de carga o un piloto más corto no la demuestra por sí solo. Las metas de reducción de tiempo y errores se evaluarán en el piloto frente a la medición del proceso manual, con datos y método acordados.

## Sexta. Obligaciones de las partes

El PROVEEDOR asignará personal, protegerá la información, ejecutará las pruebas previstas y comunicará riesgos y desviaciones. El CLIENTE designará un responsable para decisiones y aceptación, facilitará auditores y contadores para talleres y piloto y gestionará los permisos y accesos necesarios al software contable. Ambas partes revisarán las decisiones de seguridad, integración y tratamiento de datos antes de su ejecución.

## Séptima. Cambios y terceros

Un cambio se documentará con su impacto en requisitos, riesgos, plazo y precio. DP y el CLIENTE decidirán si se rechaza, intercambia por alcance de igual tamaño o aprueba mediante otrosí firmado. Un segundo conector por API es un ejemplo de cambio fuera de alcance.

El PROVEEDOR coordinará los servicios de nube, 2FA y prueba de penetración previstos. El CLIENTE gestionará con el proveedor contable el acceso necesario para la integración. Una caída de un tercero se registrará y gestionará según el plan de riesgos; sus efectos contractuales se determinarán según la responsabilidad y los acuerdos aplicables.

## Octava. Confidencialidad y datos

Las partes usarán los datos financieros y personales únicamente para el objeto acordado, restringirán su acceso por funciones y aplicarán cifrado en tránsito y en reposo, 2FA y trazabilidad conforme a los requisitos aprobados. En desarrollo y pruebas se usarán datos sintéticos o anonimizados; cualquier excepción requerirá autorización y controles acordados.

El tratamiento de datos se ajustará a la normativa aplicable y a las instrucciones del CLIENTE. Las evidencias se conservarán durante diez años conforme a la política del proyecto y las obligaciones aplicables. La confidencialidad continuará durante cinco años después de terminado el contrato, sin perjuicio de plazos legales superiores. Al cierre, el PROVEEDOR devolverá al CLIENTE la información recibida y eliminará sus copias, salvo las que deba conservar por obligación legal.

## Novena. Propiedad intelectual y garantía

Los derechos patrimoniales sobre los desarrollos realizados específicamente para AuditTrack se transferirán al CLIENTE una vez pagado el precio completo, respetando las licencias y derechos de componentes de terceros. El detalle de licencias y excepciones se documentará en la entrega.

El PROVEEDOR otorga una garantía de **tres meses desde la aceptación final** para corregir defectos reproducibles frente a la línea base aceptada. La garantía no incluye nuevas funcionalidades ni operación continua.

## Décima. Incumplimientos y controversias

Ante un incumplimiento, la parte afectada notificará por escrito los hechos y las partes acordarán un plazo razonable de subsanación. Por retraso imputable al PROVEEDOR se aplicará una penalización del **0,5 % del precio por semana completa de retraso**, hasta un máximo del **10 %**. No se aplica automáticamente a retrasos atribuibles al CLIENTE o a terceros: primero se documentarán su causa e impacto.

Si el incumplimiento grave no se subsana en el plazo acordado o se alcanza el límite de penalización, cualquiera de las partes podrá solicitar la terminación y la liquidación de las prestaciones ejecutadas, conforme a la normativa aplicable. Las controversias se atenderán primero mediante negociación directa y, si no hay acuerdo, mediante conciliación. Si esta no resuelve la controversia, las partes acudirán a las autoridades competentes.

## Undécima. Vigencia y firmas

La vigencia comenzará con la firma y comprenderá la ejecución, aceptación y garantía acordadas. Todo cambio requerirá acuerdo escrito.

| CLIENTE | PROVEEDOR |
|---|---|
| Nombre y cargo: __________________ | Nombre y cargo: __________________ |
| Firma: __________________________ | Firma: __________________________ |
| Fecha: __________________________ | Fecha: __________________________ |