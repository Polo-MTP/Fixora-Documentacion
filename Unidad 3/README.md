# Unidad 3 - Desarrollo

Avance del desarrollo de Fixora al 18 de noviembre de 2026, separado por área: app Android, portal web (front) y API (back).

## 1. Avance por área

Cada área trabaja en su propio repositorio. Las tareas se manejan en Plane y cada cambio entra a `develop` por medio de un pull request revisado, como se definió en el [flujo de trabajo](<../Unidad 2/Definición y diseño del flujo de trabajo.md>).

| Área | Repositorio | Tareas planeadas | Terminadas | Parciales |
| --- | --- | :---: | :---: | :---: |
| App móvil (Android) | [Fixora-Android](https://github.com/Polo-MTP/Fixora-Android) | 39 | 7 | 1 |
| Portal web (Angular) | [Fixora-Frontend](https://github.com/Polo-MTP/Fixora-Frontend) | 22 | 5 | 2 |
| API (Node.js) | [Fixora-Api](https://github.com/Polo-MTP/Fixora-Api) | 52 | 30 | 1 |

Los números se sacaron revisando el código que ya está en `develop` de cada repositorio, no solo el estado de las tareas en Plane, porque en varias tareas no coinciden. En la API hay además tres tareas en revisión en el pull request [#29](https://github.com/Polo-MTP/Fixora-Api/pull/29).

## 2. Sprints

Los sprints son de una semana y siguen las fechas de las tareas en Plane.

| Sprint | Fechas | Enfoque |
| :---: | --- | --- |
| 1 | 21 al 27 de octubre | Base de cada proyecto, sesión, registro y verificación de correo |
| 2 | 28 de octubre al 3 de noviembre | Login, Mi cuenta, proveedores, documentos y notificaciones |
| 3 | 4 al 10 de noviembre | Perfil del proveedor, disponibilidad, búsqueda y mapa |
| 4 | 11 al 17 de noviembre | Solicitudes, emergencia, temporizador y seguimiento |
| 5 | 18 al 24 de noviembre | Chat, ajustes de precio, pagos y reseñas |
| 6 | 25 de noviembre al 1 de diciembre | Reportes, agenda, estadísticas y despliegue |
| 7 | 2 al 6 de diciembre | Pruebas, corrección de errores y entrega |

## 3. Situación actual

La API va al día hasta el sprint 4. Ya están integrados los módulos de cuentas, proveedores, notificaciones, solicitudes, emergencia y emparejamiento; solo falta integrar el seguimiento en tiempo real.

El portal web tiene la sesión, la landing, el login por rol y la revisión de solicitudes del administrador. El registro de proveedores tiene la interfaz, pero todavía no manda la solicitud a la API.

La app Android va retrasada unos dos sprints. Entre el 4 y el 16 de noviembre no hubo avance porque se descompuso la laptop con la que se desarrollaba. El 17 de noviembre se armó un entorno nuevo y se integraron cinco tareas que estaban pendientes. Los detalles están en los [incidentes de Android](<Android/Incidentes.md>).

## 4. Contenido

- [Android](<Android/README.md>): lo que tiene la app del cliente y del proveedor, cómo está hecha y qué falta.
- [Incidentes de Android](<Android/Incidentes.md>)
- [Patrones de diseño de Android](<Android/Patrones de diseño.md>): MVVM, Repository, Observer, Singleton con Hilt y Chain of Responsibility, con su justificación.
- [Políticas de pull request](<Políticas de pull request.md>): plantilla, checklist de revisión, aprobación, protección de ramas, revisiones automáticas y resolución de conflictos, para los tres repositorios.
- [Metodología y riesgos por sprint](<Metodología y riesgos por sprint.md>): roles, ceremonias y definición de terminado de Scrum, avance de cada sprint y sus riesgos con probabilidad, impacto y mitigación.
- [Front](<Front/README.md>): landing, sesión por rol, registro de proveedores y panel de administración.
- [Back](<Back/README.md>): módulos de la API, cómo se levanta y qué falta.
- [Incidentes del back](<Back/Incidentes.md>)
