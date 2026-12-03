# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| Interesado (ver [[02b-Actores]]) | Necesidad | Relacionada con (necesidad de negocio) |
|---|---|---|
| AC4 - Administrador | Crear y administrar cuentas, asignar roles y supervisar el historial de acciones sin permitir operaciones fuera de los permisos definidos. | N-4, N-3 |
| AC1 - Auditor | Configurar auditorías, definir alcance y criterios, cargar datos, ejecutar análisis y documentar hallazgos. | N-1, N-2, N-3 |
| AC5 - Auditor principal | Decidir quién participa en su auditoría y retirar de inmediato a quien deje de participar, sin perder lo que esa persona ya aportó. | N-4, N-3 |
| AC6 - Usuario retirado | Saber en el momento que perdió el acceso a una auditoría y por qué, conservar la autoría de lo que ya guardó y seguir trabajando en sus demás auditorías. | N-3, N-4 |
| AC2 - Contador | Registrar o importar información contable, revisar observaciones y colaborar en la resolución de hallazgos. | N-2, N-3 |
| AC3 - Gerente financiero | Consultar resultados, generar informes y visualizar gráficos útiles para tomar decisiones. | N-5, N-6 |
| AC8 - Propietario y AC9 - Director | Conocer resultados ejecutivos, tendencias y riesgos sin intervenir en el detalle operativo de cada auditoría. | N-5, N-6, N-7 |
| AC10 - Inversores y AC11 - Interesados | Contar con estados financieros auditados de forma trazable, que respalden su confianza en la empresa, aunque no usen el sistema. | N-3, N-7 |
| AC12 - Empresa usuaria | Integrar AuditTrack con sus herramientas contables sin afectar la operación ni la integridad de los datos. | N-8, N-7 |
| AC13 - Equipo de soporte o TI | Diagnosticar problemas y mantener disponible la plataforma mediante registros y documentación comprensible. | N-7 |

> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
