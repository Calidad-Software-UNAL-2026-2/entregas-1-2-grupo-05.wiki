# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

## Funcionalidad adicional propuesta por el equipo

**Nombre:** Bloqueo automático de acceso a una auditoría al retirar a un usuario.

**Descripción:** Cuando el auditor principal de una auditoría o un administrador retira a un usuario de ella, el sistema bloquea automáticamente el acceso de ese usuario a esa auditoría. Para retirarlo, quien lo hace elige el motivo de su retiro de una lista de justificaciones predeterminada.

El bloqueo afecta exclusivamente a la auditoría en la cual el usuario halla sido retirado. Si está asignado a otras auditorías su acceso a estas no se verá afectado.

Si  el usuario tiene una sesión activa al momento de su retiro, el sistema le mostrará una ventana de aviso que difumina el fondo e impide que siga manipulando el entorno de trabajo. La ventana le informará que su acceso ha sido bloqueado y le indicará el motivo elegido. Lo que no hubiera guardado hasta ese instante quedará descartado, solo se conserva lo ya guardado.

El bloqueo revoca el acceso, pero no borra los aportes hechos por el usuario. Sus contribuciones ya guardadas se conservarán en la auditoría y en el historial, atribuidas a el, de forma parecida a como en un repositorio se conservan los cambios que alguien ya subió aunque deje de participar en el proyecto.

## Requisito de calidad asociado

Tras retirar a un usuario de una auditoría, su acceso a esa auditoría debe bloquearse en al menos 10 segundos en el 100 % de los casos, incluso si tiene una sesión abierta, sin afectar su acceso a las demás auditorías en las que sigue asignado. Se verificará con pruebas de acceso por rol, coprobando que el usuario retirado no pueda consultar ni modificar la auditoría, que el aviso en pantalla se muestre difuminando el fondo en los mismos 10 segundos desde que se solicite el retiro, y que los cambios guardados antes del bloqueo se conservan mientras que los no guardados se descartan.

## Justificación de la decisión

El enunciado exige seguridad (cifrado y autenticación de dos factores) y contempla la asignación de roles, pero no dice el que ocurre con el acceso de una persona cuando deja de participar en una auditoría. Los datos financieros de una empresa utilizados en una auditoría son confidenciales, y dejar que una persona que ya no trabaje en la auditoría siga viéndola o modificándola es un riesgo para la integridad de la información, que es parte importante de lo que el proyecto busca proteger.

Esta funcionalidad cierra ese vacío sin sacrificar la trazabilidad, debido a que conserva lo que el usuario ya aportó y su registro en el historial. Además, permite que una misma persona participe en múltiples auditorías, que es lo habitual en la realidad.    
