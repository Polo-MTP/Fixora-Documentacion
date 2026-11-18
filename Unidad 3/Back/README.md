# Back

- Responsables: Jesús Alberto Ramírez González ([@JesusRamirez03](https://github.com/JesusRamirez03)) y Leonardo Antonio Méndez López ([@leoskic](https://github.com/leoskic))
- Repositorio: [Fixora-Api](https://github.com/Polo-MTP/Fixora-Api)
- Corte: 18 de noviembre de 2026

La API es la que usan tanto la app Android como el portal web. Tiene una API REST en `/api`, un servidor WebSocket en `/ws` para lo que pasa en tiempo real y la documentación de los endpoints en `/api/docs` (Swagger).

## 1. Avance

| Tareas | Sprint | Módulo | Pull request | Estado |
| --- | :---: | --- | --- | --- |
| API-1 Proyecto Express | 1 | Estructura por capas, entorno, manejo de errores y reglas del repositorio | [#1](https://github.com/Polo-MTP/Fixora-Api/pull/1), [#2](https://github.com/Polo-MTP/Fixora-Api/pull/2), [#3](https://github.com/Polo-MTP/Fixora-Api/pull/3) | Terminada |
| API-2 PostgreSQL y migraciones | 1 | Modelo de datos con Drizzle ORM | [#7](https://github.com/Polo-MTP/Fixora-Api/pull/7) | Terminada |
| API-3 Redis | 1 | Conexión, claves y temporizadores | [#12](https://github.com/Polo-MTP/Fixora-Api/pull/12) | Terminada |
| API-4 Patrón Observer | 1 | Bus de eventos y observadores | [#15](https://github.com/Polo-MTP/Fixora-Api/pull/15) | Terminada |
| API-5 Contratos OpenAPI | 1 | Contrato de los módulos 1 a 6 | [#13](https://github.com/Polo-MTP/Fixora-Api/pull/13) | Terminada |
| API-6 Registro de cliente | 1 | Registro y verificación de correo | [#8](https://github.com/Polo-MTP/Fixora-Api/pull/8) | Terminada |
| API-7 Login con JWT | 1 | Login, sesiones y control por rol | [#5](https://github.com/Polo-MTP/Fixora-Api/pull/5) | Terminada |
| API-8 Almacenamiento de archivos | 2 | Archivos en el servidor con enlaces firmados | [#15](https://github.com/Polo-MTP/Fixora-Api/pull/15) | Terminada |
| API-9 Recuperar contraseña | 2 | Código por correo y cambio de contraseña | [#18](https://github.com/Polo-MTP/Fixora-Api/pull/18) | Terminada |
| API-10 Mi cuenta | 2 | Datos personales y direcciones | [#17](https://github.com/Polo-MTP/Fixora-Api/pull/17) | Terminada |
| API-11, 12, 16 y 17 Proveedores | 2 | Registro de proveedores, documentos, Firebase y correos | [#19](https://github.com/Polo-MTP/Fixora-Api/pull/19) | Terminada |
| API-13 Revisión de solicitudes | 2 | Revisión y resolución por el administrador | [#21](https://github.com/Polo-MTP/Fixora-Api/pull/21) | Terminada |
| API-14 Alta de personal | 2 | Administrador principal, administradores y soporte | [#20](https://github.com/Polo-MTP/Fixora-Api/pull/20) | Terminada |
| API-15 Categorías | 2 | Catálogo de categorías | [#11](https://github.com/Polo-MTP/Fixora-Api/pull/11) | Terminada |
| API-18 WebSocket | 3 | Servidor autenticado y salas | [#24](https://github.com/Polo-MTP/Fixora-Api/pull/24) | Terminada |
| API-19, 26 y 27 Empleados y solicitudes | 3 | Empleados por sucursal, estados de la solicitud y solicitud normal o agendada | [#23](https://github.com/Polo-MTP/Fixora-Api/pull/23) | Terminada |
| API-20 Portafolio y certificados | 3 | Portafolio, perfil del técnico y visibilidad de certificados | [#22](https://github.com/Polo-MTP/Fixora-Api/pull/22), [#27](https://github.com/Polo-MTP/Fixora-Api/pull/27) | Parcial |
| API-21 a 24 Ficha, disponibilidad, búsqueda y emparejamiento | 3 | Ficha pública, En línea, búsqueda por radio y algoritmo de emparejamiento | [#22](https://github.com/Polo-MTP/Fixora-Api/pull/22) | Terminada |
| API-25 Notificaciones | 3 | Centro de notificaciones y envío push | [#25](https://github.com/Polo-MTP/Fixora-Api/pull/25) | Terminada |
| API-28 a 31 Emergencia | 4 | Solicitud de emergencia, temporizador, aceptar, rechazar y cancelar | [#26](https://github.com/Polo-MTP/Fixora-Api/pull/26) | Terminada |
| API-32 a 34 Seguimiento | 4 | Posiciones en tiempo real, ruta, tiempo de llegada y estados En camino y Llegado | [#29](https://github.com/Polo-MTP/Fixora-Api/pull/29) | En revisión |
| API-35 a 52 | 5 a 7 | Chat, ajustes de precio, pagos, reseñas, reportes, sanciones, seguridad, despliegue y pruebas | | Pendiente |

Van 30 de 52 tareas terminadas, 1 parcial y 3 en revisión. La API va al día hasta el sprint 4; solo falta integrar el seguimiento en tiempo real.

En Plane, API-20 a 24 siguen en In Progress aunque su código entró con el pull request #22, y API-32 a 34 están como Done aunque su pull request (#29) sigue abierto.

## 2. Funciones de la API

### 2.1 Cuentas y sesión

| Función | Endpoints |
| --- | --- |
| Registro de cliente con código de verificación al correo | `POST /api/auth/register`, `/verify-email`, `/resend-verification` |
| Login con JWT, renovación y cierre de sesión | `POST /api/auth/login`, `/refresh`, `/logout` |
| Recuperar contraseña con código de 6 dígitos (vale 10 minutos y tiene 5 intentos) | `POST /api/auth/forgot-password`, `/reset-password` |
| Mi cuenta: datos, direcciones y cambio de contraseña | `GET` y `PATCH /api/me`, `/api/me/addresses`, `PATCH /api/me/password` |
| Tokens de notificaciones del celular | `POST /api/me/devices`, `/api/me/devices/deactivate` |
| Alta de administradores y soporte | `POST /api/admin/staff` |

Las contraseñas se guardan con bcrypt, y los códigos de verificación y de recuperación con HMAC-SHA256. Al cambiar la contraseña se cierran las demás sesiones.

### 2.2 Proveedores

| Función | Endpoints |
| --- | --- |
| Registro de proveedor independiente o empresa: encargado, negocio, sucursales, horarios, categorías y documentos | `POST /api/supplier-applications`, `GET /api/document-types` |
| Consultar la solicitud y reemplazar documentos observados | `GET /api/supplier-applications/me`, `PUT /api/supplier-applications/me/documents/:tipo` |
| Revisión del administrador: documentos y resolución | `/api/admin/supplier-applications`, `/api/admin/supplier-documents/:id` |
| Empleados por sucursal y perfil del técnico (foto, biografía y vehículo) | `/api/branches/:id/employees`, `/api/employees/:id/profile`, `/api/employees/:id/vehicle` |
| Portafolio y certificados visibles en la ficha | `/api/branches/:id/portfolio`, `/api/supplier-documents/:id/visibility` |
| Ficha pública de la sucursal | `GET /api/branches/:id/public` |
| Catálogo de categorías | `/api/categories` |

Cuando se aprueba a un proveedor independiente se le crea también su registro de técnico, para que pueda tener perfil y recibir solicitudes.

### 2.3 Disponibilidad, búsqueda y emparejamiento

- El técnico se pone en línea o fuera de línea con su posición (`PUT /api/technicians/me/availability`). La posición se guarda en un índice geográfico de Redis y se borra a los 5 minutos si el celular deja de mandarla.
- La búsqueda de sucursales (`GET /api/search/branches`) filtra por radio (de 1 a 50 km), categoría y si están abiertas en ese momento, y ordena por recomendado, distancia, calificación o precio.
- El algoritmo de emparejamiento se usa para el orden "recomendado" y para las emergencias. Toma en cuenta la cercanía (35 %), la prioridad a independientes (30 %), la disponibilidad real (20 %), la calificación (10 %) y el precio (5 %).

### 2.4 Solicitudes de servicio

- Solicitud normal y agendada, con sus estados y el historial de cambios.
- Solicitud de emergencia, que se manda a los técnicos en línea más cercanos.
- Temporizador de 5 minutos en Redis: si nadie acepta, la solicitud vence y se le avisa al cliente. El temporizador se recupera si el servidor se reinicia.
- Aceptar, rechazar y cancelar, tanto del lado del cliente como del proveedor.

### 2.5 Notificaciones y tiempo real

- Con el patrón Observer, cada evento (cambio de estado de una solicitud, resolución de un proveedor, reportes) lo atienden observadores separados: uno guarda la notificación, otro el historial y otro lo manda en tiempo real.
- Centro de notificaciones para listarlas, ver las no leídas y marcarlas como leídas (`/api/me/notifications`).
- Notificaciones push con Firebase Cloud Messaging, con un canal de prioridad alta para las alarmas. Los tokens que Firebase reporta como inválidos se borran solos.
- WebSocket autenticado con JWT, con una sala por usuario y otra por solicitud.
- Correos con Resend.

### 2.6 Archivos

Los archivos se guardan en el servidor, en la carpeta `storage/`, ordenados por categoría y por dueño. Se consultan con enlaces firmados que vencen, y los documentos de verificación solo los puede ver un administrador.

## 3. Cómo está hecha

| Parte | Herramienta |
| --- | --- |
| Servidor | Node.js con Express 5 y TypeScript, ejecutado con `tsx` |
| Base de datos | PostgreSQL con Drizzle ORM; van 10 migraciones |
| Tiempo real y temporizadores | Redis |
| Seguridad | JWT, bcryptjs y HMAC-SHA256 |
| Archivos | Multer, con almacenamiento en el servidor y enlaces firmados |
| Correo | Resend |
| Notificaciones | Firebase Admin SDK |
| WebSocket | `ws` |
| Documentación | OpenAPI con Swagger UI en `/api/docs` |
| Pruebas | Pruebas unitarias con `tsx --test`; eran 133 en el pull request #27 |

El código está separado en capas: `routes` recibe la petición, `controllers` la valida, `services` tiene la lógica y `repositories` o Drizzle consultan la base de datos. Los eventos y observadores están en `src/events`.

### 3.1 Levantarla en local

Se necesitan Node.js, pnpm, PostgreSQL y Redis.

```bash
pnpm install
cp .env.example .env    # llenar base de datos, secretos, Resend y Firebase
pnpm db:migrate
pnpm db:seed            # roles, categorías, tipos de documento y administrador principal
pnpm dev
```

Sin las credenciales de Firebase la API arranca igual, pero las notificaciones push no se envían (quedan en modo simulado).

## 4. Pendientes

| Pendiente | Qué falta |
| --- | --- |
| Integrar el seguimiento (API-32 a 34) | Que se revise el pull request #29 |
| Certificados del proveedor aprobado (API-20) | Un endpoint para subir certificados nuevos; sin él no se puede hacer ANDROID-8 |
| Filtros del mapa (API-23) | Poder filtrar por calificación mínima y precio máximo, no solo ordenar; lo necesita ANDROID-10 |
| Tokens de dispositivo | Índice único en el token (ver [incidentes](<Incidentes.md>)) |
| Sprints 5 a 7 | Chat, ajustes de precio, pagos y comisiones, reseñas, reportes, sanciones, seguridad, despliegue y pruebas de integración |
