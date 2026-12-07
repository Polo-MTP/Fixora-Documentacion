# Metodología y riesgos por sprint

Cómo aplicó el equipo Scrum en cada sprint (roles, ceremonias y definición de terminado) y cómo cambiaron los riesgos del proyecto sprint por sprint (rúbrica de la Unidad 3, «Revisión del uso de la metodología y análisis de riesgos por sprint»).

**Corte:** 6 de diciembre de 2026 · **Riesgos de partida:** [análisis de riesgos de la Unidad 1](<../Unidad 1/09-analisis-de-riesgos.md>) (R1 a R15)

## 1. Scrum en Fixora

### Roles

| Rol | Quién | Qué hace |
| --- | --- | --- |
| **Product Owner** | María Fernanda De la Cruz González, líder del proyecto | Prioriza el backlog con el docente asesor, decide el alcance de cada sprint y acepta lo terminado |
| **Scrum Master** | Misael Trejo Pérez | Organiza los sprints, mantiene Plane al día, quita bloqueos, revisa y aprueba los pull requests |
| **Equipo de desarrollo** | Android: Misael Trejo · Web: María Fernanda De la Cruz y Juan Solís · API: Jesús Ramírez y Leonardo Méndez | Toma las tareas del sprint, las programa, las prueba y abre sus pull requests |
| **Interesado** | Jesús Del Toro Robledo, docente asesor | Valida los requisitos y evalúa los entregables de cada unidad |

### Artefactos

- **Product backlog:** las tareas de Plane, un proyecto por área (`API`, `ANDROID` y `FRONTENDAN`), con su prioridad.
- **Sprint backlog:** las tareas con fecha dentro del sprint, en estado *Todo* o *In Progress*.
- **Incremento:** lo que se une a `develop` en el sprint. Al cerrar varios sprints se libera una versión a `main` (v1.0.0 a v1.3.0 en la API; v1.0.0 a v1.1.0 en el portal y en Android).

### Ceremonias

| Ceremonia | Cuándo | Cómo | Resultado |
| --- | --- | --- | --- |
| **Planeación del sprint** | Al inicio de cada sprint semanal | Llamada en Discord; se eligen las tareas del backlog y se asignan en Plane | Tareas del sprint con responsable |
| **Seguimiento diario** | Todos los días, asíncrono | Canal de Discord: qué hice, qué haré y qué me bloquea | Bloqueos detectados el mismo día |
| **Revisión del sprint** | Al final de cada sprint | Llamada en Discord; se revisan los pull requests unidos y se prueba lo nuevo | Incremento aceptado o tareas regresadas al backlog |
| **Retrospectiva** | Junto con la revisión | Qué salió bien, qué no y qué se cambia | Acuerdos para el siguiente sprint (sección 3) |
| **Refinamiento** | Cuando hace falta | Se parten tareas grandes y se aclaran con el docente | Tareas listas para tomarse |

Los acuerdos de cada reunión quedan en las minutas del documento de administración del proyecto.

### Definición de terminado

Una tarea está terminada solo si cumple todo esto:

1. El código está en una rama con el ID de la tarea de Plane, y sus commits siguen Conventional Commits con ese ID.
2. Tiene pruebas nuevas o actualizadas, y pasan todas las del repositorio.
3. Pasan el lint y la compilación; en Android lo revisa el CI y es obligatorio.
4. Se probó en local: contra la base de datos (API), en el navegador (web) o en el celular (Android).
5. El pull request usa la plantilla, tiene una aprobación con el checklist de revisión marcado y está en verde.
6. Si cambió un endpoint, se actualizó `openapi.yaml`; si cambió la base de datos, hay migración.
7. Se unió a `develop` con squash y la tarea pasó a *Done* en Plane.

La definición se fue endureciendo: los puntos 3 y 5 se volvieron obligatorios en el sprint 7 (ver retrospectiva).

## 2. Calendario y avance por sprint

| Sprint | Fechas | Objetivo | PRs API | PRs Web | PRs Android | Total |
| :---: | --- | --- | :---: | :---: | :---: | :---: |
| 1 | 21 – 27 oct | Base de cada proyecto, sesión, registro y verificación de correo | 2 | 2 | 7 | 11 |
| 2 | 28 oct – 3 nov | Login, Mi cuenta, proveedores, documentos y notificaciones | 5 | 0 | 3 | 8 |
| 3 | 4 – 10 nov | Perfil del proveedor, disponibilidad, búsqueda y mapa | 6 | 1 | 1 | 8 |
| 4 | 11 – 17 nov | Solicitudes, emergencia, temporizador y seguimiento | 8 | 4 | 1 | 13 |
| 5 | 18 – 24 nov | Chat, ajustes de precio, pagos y reseñas; primeras versiones | 15 | 13 | 19 | 47 |
| 6 | 25 nov – 1 dic | Reportes, agenda, estadísticas, despliegue y simulación completa | 10 | 6 | 7 | 23 |
| 7 | 2 – 6 dic | Correcciones de la simulación, citas, rediseños, pruebas y documentación de cierre | 16 | 1 | 24 | 41 |
| | | **Total** | **62** | **27** | **62** | **151** |

Los PRs del sprint 1 incluyen los que se unieron antes del 21 de octubre, al preparar los repositorios.

## 3. Riesgos y retrospectiva por sprint

Cada riesgo usa el ID del análisis de la Unidad 1. **P** = probabilidad e **I** = impacto, de 1 a 5; la puntuación es P × I (20 a 25 crítico, 12 a 16 alto, 8 a 10 medio, 1 a 6 bajo). La tendencia compara con el sprint anterior.

### Sprint 1 · 21 – 27 de octubre

**Logrado:** los tres repositorios con su estructura, el workflow de formato de commits y PRs, la base de Express y PostgreSQL, el login con JWT, el registro con verificación de correo y la base de la app Android.

| Riesgo | P | I | P×I | Tendencia | Qué pasó | Mitigación aplicada |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| R6 · Integración front/back | 4 | 5 | 20 | — | Tres equipos arrancando en paralelo sin contrato de API | Documentación OpenAPI desde el primer endpoint |
| R3 · Comunicación | 3 | 4 | 12 | — | Primeros PRs con nombres de rama distintos a la convención | Canal único en Discord y la convención publicada en la documentación |
| R7 · Pérdida del código | 2 | 5 | 10 | — | Ninguno | Ramas protegidas, PR obligatorio y push frecuente |

**Retrospectiva:** la revisión automática detectó ramas mal nombradas. **Acuerdo:** copiar el nombre de la rama desde la tarea de Plane.

### Sprint 2 · 28 de octubre – 3 de noviembre

**Logrado:** login, Mi cuenta y direcciones, catálogo de categorías, registro de proveedores con documentos y el patrón Observer para los eventos de la API.

| Riesgo | P | I | P×I | Tendencia | Qué pasó | Mitigación aplicada |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| R2 · Retrasos | 4 | 4 | 16 | = | La web no unió ningún PR en el sprint | Seguimiento diario de bloqueos en Discord |
| R3 · Comunicación | 3 | 4 | 12 | = | Siete PRs de la API se cerraron y rehicieron por el nombre de la rama (BCK-01) | Regla de ramas reforzada en el hook local y en el workflow |
| R6 · Integración front/back | 4 | 5 | 20 | = | Las pantallas empezaron a consumir endpoints nuevos | Probar cada endpoint contra la API local antes de integrarlo |

**Retrospectiva:** demasiado retrabajo por formato. **Acuerdo:** activar el hook `commit-msg` en cada repositorio para que el error se vea antes del push.

### Sprint 3 · 4 – 10 de noviembre

**Logrado:** perfil y disponibilidad del proveedor, búsqueda y emparejamiento en la API, y rutas, roles e interceptor de sesión en la web.

| Riesgo | P | I | P×I | Tendencia | Qué pasó | Mitigación aplicada |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| **R4 · Indisponibilidad de un integrante** | **5** | **5** | **25** | ↑ | **Materializado:** se descompuso la laptop del desarrollador Android; sin avance del 4 al 16 de noviembre | El código estaba en GitHub; se planeó reconstruir el entorno |
| R2 · Retrasos | 5 | 4 | 20 | ↑ | Android solo unió 1 PR | Se priorizaron las tareas de API que la app necesitaría después |
| R11 · Geolocalización | 3 | 5 | 15 | = | Se integró el mapa con búsqueda por radio | Validar coordenadas y permisos de ubicación |

**Retrospectiva:** la app dependía de una sola persona y de una sola computadora. **Acuerdo:** documentar el entorno completo para poder reconstruirlo y hacer push al terminar cada sesión.

### Sprint 4 · 11 – 17 de noviembre

**Logrado:** solicitudes, emergencia con temporizador de 5 minutos y alarma, WebSocket y notificaciones en la API; landing, login por rol y asistente de registro en la web; el 17 de noviembre se reconstruyó el entorno de Android.

| Riesgo | P | I | P×I | Tendencia | Qué pasó | Mitigación aplicada |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| R4 · Indisponibilidad de un integrante | 4 | 5 | 20 | ↓ | Entorno nuevo armado en un día gracias a la documentación | Máquina virtual nueva y compilación desde la terminal |
| R2 · Retrasos | 5 | 4 | 20 | = | Android con dos sprints de retraso | Plan de recuperación en los sprints 5 a 7 |
| **R6 · Integración front/back** | 4 | 5 | 20 | = | **Materializado:** el proveedor independiente no tenía perfil de técnico (BCK-02) | Corregido en la API; casos de integración probados en local |
| **R9 · Seguridad** | 4 | 5 | 20 | = | **Materializado:** la foto de perfil podía exponer documentos de otros usuarios (BCK-03) | Validar el dueño de cada archivo; corregido antes de liberar |

**Retrospectiva:** los defectos de integración y seguridad aparecieron al conectar la app con la API real. **Acuerdo:** registrar cada incidente con causa y solución, y revisar permisos en cada endpoint de archivos.

### Sprint 5 · 18 – 24 de noviembre

**Logrado:** chat, ajustes de precio, pagos, adeudos y reseñas; **primeras versiones en `main`** (API v1.0.0 a v1.2.0, portal v1.0.0 y v1.1.0, app v1.0.0 y v1.0.1); Android recuperó el retraso con 19 PRs.

| Riesgo | P | I | P×I | Tendencia | Qué pasó | Mitigación aplicada |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| R2 · Retrasos | 3 | 4 | 12 | ↓ | Android se puso al día | Se mantuvo una tarea por PR para revisar rápido |
| **R10 · APIs externas** | 3 | 4 | 12 | = | Las rutas con un servicio de pago tenían cuota y costo | **Se decidió un servidor de rutas propio (OSRM)** para Coahuila y Durango |
| R5 · Errores de programación | 4 | 5 | 20 | = | Mucho código nuevo en pocos días | Pruebas unitarias en cada PR y revisión obligatoria |
| R13 · Rendimiento | 3 | 5 | 15 | = | Tiempo real con varias conexiones a la vez | Redis para la disponibilidad y la posición de los técnicos |

**Retrospectiva:** liberar a `main` funcionó, pero el número de versión se quedó en `main` y no regresó a `develop`. **Acuerdo:** documentar el proceso de liberación (se completó en el sprint 7).

### Sprint 6 · 25 de noviembre – 1 de diciembre

**Logrado:** reportes, soporte y sanciones; agenda, ingresos, empleados e historial; pagos y comisiones en el portal; despliegue en el servidor con HTTPS; **simulación completa del sistema** el 30 de noviembre.

| Riesgo | P | I | P×I | Tendencia | Qué pasó | Mitigación aplicada |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| **R14 · Falta de pruebas** | 4 | 4 | 16 | = | **Materializado:** la simulación encontró fallas que las pruebas unitarias no veían | Cada observación se convirtió en una tarea en Plane |
| **R5 · Errores de programación** | 4 | 5 | 20 | = | **Materializado:** el técnico no se enteraba de cancelaciones, la alarma seguía sonando, las citas llegaban como alarma | Correcciones priorizadas por severidad en el sprint 7 |
| R1 · Cambios de requisitos | 4 | 4 | 16 | = | **Materializado:** la simulación pidió rediseñar el flujo de citas | Plan de citas en seis partes aprobado por el equipo |
| R8 · Datos | 3 | 5 | 15 | = | Migraciones nuevas para desplegar | Migraciones escritas a mano y probadas en la base local antes del servidor |

**Retrospectiva:** probar el sistema completo con dos personas encontró más fallas que semanas de pruebas aisladas. **Acuerdo:** simular el flujo completo antes de cada liberación y registrar los defectos con severidad.

### Sprint 7 · 2 – 6 de diciembre

**Logrado:** las correcciones de la simulación, el flujo de citas completo, los rediseños de la app, y la documentación de pruebas y liberación (casos de prueba, cobertura, registro de defectos, CI, changelog, manual).

| Riesgo | P | I | P×I | Tendencia | Qué pasó | Mitigación aplicada |
| --- | :---: | :---: | :---: | :---: | --- | --- |
| **R15 · Incumplimiento del alcance** | 3 | 5 | 15 | = | Quedaban tareas grandes a una semana de la entrega | **Se descartaron** el cobro con Stripe y el horario desde la app; se priorizaron citas y rediseños |
| R6 · Integración front/back | 3 | 5 | 15 | ↓ | PRs encadenados chocaron al unirse con squash | `git rebase --onto` y resolución documentada en las políticas de PR |
| R14 · Falta de pruebas | 2 | 4 | 8 | ↓ | Se agregaron pruebas automáticas al CI | CI obligatorio en Android con pruebas, lint y cobertura |
| R9 · Seguridad | 3 | 5 | 15 | ↓ | Dependencias con vulnerabilidades en la API | Dependencias actualizadas y cabeceras de seguridad |

**Retrospectiva:** los PRs que salían de la rama de otro PR causaron conflictos repetidos. **Acuerdos:** unir cada cadena en orden y rebasar el siguiente PR en cuanto se une el anterior; volver obligatorio el CI y el checklist de revisión.

## 4. Evolución de los riesgos principales

| Riesgo | S1 | S2 | S3 | S4 | S5 | S6 | S7 | Estado al cierre |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| R1 · Cambios de requisitos | 16 | 16 | 16 | 16 | 16 | 16 | 16 | Controlado: cambios aprobados y alcance ajustado |
| R2 · Retrasos | 16 | 16 | 20 | 20 | 12 | 12 | 12 | Recuperado |
| R4 · Indisponibilidad de un integrante | 15 | 15 | **25** | 20 | 15 | 15 | 15 | Mitigado: entorno documentado |
| R5 · Errores de programación | 20 | 20 | 20 | 20 | 20 | 20 | 15 | Controlado con pruebas y CI |
| R6 · Integración front/back | 20 | 20 | 20 | 20 | 20 | 20 | 15 | Controlado con OpenAPI y pruebas de integración |
| R9 · Seguridad | 20 | 20 | 20 | 20 | 20 | 20 | 15 | Controlado: defectos corregidos y dependencias al día |
| R14 · Falta de pruebas | 16 | 16 | 16 | 16 | 16 | 16 | 8 | Reducido con CI y cobertura |
| R15 · Incumplimiento del alcance | 15 | 15 | 15 | 15 | 15 | 15 | 15 | Controlado: el MVP está completo |

Los riesgos que no aparecen en la tabla (R3, R7, R8, R10 a R13) se mantuvieron en su valor de la Unidad 1 o bajaron sin materializarse.
