# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

| Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|
|AC1 - Auditor|Crea auditorías, define alcance y criterios e importa datos. Puede ser interno o externo a la empresa, sin que el sistema distinga funciones entre ambos.|Explícito (sección 4; la sección 3 habla de auditorías internas y externas).|
|AC2 - Contador|Colabora junto a los auditores en el proceso de auditoría.|Explícito (secciones 2 y 3; sin explicar funciones definidas en la sección 4).|
|AC3 - Gerente financiero|Genera informes personalizados que resumen los hallazgos y consulta gráficos y métricas para la toma de decisiones.|Explícito (sección 4).|
|AC4 - Administrador|Gestiona usuarios, asigna roles y revisa el historial de auditorías.|Explícito (sección 4).|
|AC5 - Auditor principal|Auditor responsable de una auditoría en específico; puede retirar usuarios de ella.|Inferido (extensión del modelo verbal).|
|AC6 - Usuario retirado|Miembro de una auditoría al que se le bloquea el acceso a ella; conserva el acceso a las demás auditorías en las que esté asignado.|Inferido (extensión del modelo verbal).|
|AC7 - Software contable externo|Sistema del cual se importan datos financieros.|Explícito (secciones 3 y 4).|
|AC8 - Propietario|Se beneficia de la mejora en el proceso contable. Consulta en modo de solo lectura el panel ejecutivo y las comparativas entre auditorías (RF-29 y RF-30); no opera auditorías.|Explícito (sección 2); su acceso de consulta se infiere de RF-29 y RF-30.|
|AC9 - Director|Se beneficia de la mejora en el proceso contable. Consulta en modo de solo lectura el panel ejecutivo (RF-29); no opera auditorías.|Explícito (sección 2); su acceso de consulta se infiere de RF-29.|
|AC10 - Inversores|Ganan confianza en la empresa gracias a la mayor integridad de sus datos financieros y a la mejora de sus procesos de auditoría; no usan el sistema.|Explícito (sección 2).|
|AC11 - Interesados|Partes interesadas que se benefician de la transparencia en la gestión financiera de la empresa; no usan el sistema.|Explícito (sección 2).|
|AC12 - Empresa usuaria|Organización cliente que contrata AuditTrack, aporta sus datos financieros y su software contable, y define políticas como la conservación de evidencias.|Inferido (sección 3: «permitir a las empresas llevar a cabo auditorías internas y externas»).|
|AC13 - Equipo de soporte o TI|Personal técnico de la empresa usuaria que mantiene la integración con el software contable, atiende incidentes y vigila la disponibilidad.|Inferido (secciones 5 y 6: disponibilidad del 99,9 % y mantenibilidad).|

> AC7 es un sistema, no una persona: sus necesidades se expresan como requisitos de interfaz en [[02e-Requisitos-Interfaz]]. Los demás actores tienen sus necesidades en [[02d-Necesidades-Interesados]].
