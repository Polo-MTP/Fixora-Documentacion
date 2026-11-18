# Front

- Responsables: María Fernanda De la Cruz González ([@Ferydlc](https://github.com/Ferydlc)) y Juan Víctor Solís Hernández ([@ZOK75](https://github.com/ZOK75))
- Repositorio: [Fixora-Frontend](https://github.com/Polo-MTP/Fixora-Frontend)
- Corte: 18 de noviembre de 2026

El portal web es donde los proveedores se registran y revisan el estado de su solicitud, y donde trabajan el administrador y soporte. Los clientes y los técnicos usan la app Android.

## 1. Avance

| Tarea | Sprint | Contenido | Pull request | Estado |
| --- | :---: | --- | --- | --- |
| FRONTENDAN-1 Configurar proyecto Angular | 1 | Rutas, guards por rol, interceptor de sesión y reglas del repositorio | [#1](https://github.com/Polo-MTP/Fixora-Frontend/pull/1), [#2](https://github.com/Polo-MTP/Fixora-Frontend/pull/2), [#5](https://github.com/Polo-MTP/Fixora-Frontend/pull/5) | Terminada |
| FRONTENDAN-2 Landing pública | 1 | Página pública con servicios, pasos y acceso al registro de proveedores | [#6](https://github.com/Polo-MTP/Fixora-Frontend/pull/6) | Terminada |
| FRONTENDAN-3 Login web | 1 | Login con redirección según el rol | [#7](https://github.com/Polo-MTP/Fixora-Frontend/pull/7) | Terminada |
| FRONTENDAN-4 Registro: encargado y negocio | 2 | Asistente de registro en tres pasos | [#8](https://github.com/Polo-MTP/Fixora-Frontend/pull/8) | Parcial |
| FRONTENDAN-5 Registro: documentos | 2 | | | Pendiente |
| FRONTENDAN-6 Registro: locales, horarios y categorías | 2 | | | Pendiente |
| FRONTENDAN-7 Panel admin: listado de solicitudes | 2 | Dashboard y bandeja de solicitudes con búsqueda y filtro | [#10](https://github.com/Polo-MTP/Fixora-Frontend/pull/10) | Terminada |
| FRONTENDAN-8 Registro: empleados y pantalla final | 3 | | | Pendiente |
| FRONTENDAN-9 Estado de la solicitud | 3 | La pantalla existe, pero no está conectada a la API | | Parcial |
| FRONTENDAN-10 Panel admin: detalle y resolución | 3 | Detalle, revisión de documentos y resolución | [#10](https://github.com/Polo-MTP/Fixora-Frontend/pull/10) | Terminada |
| FRONTENDAN-11 a 22 | 3 a 7 | Alta de personal, categorías, usuarios, pagos, reportes, estadísticas y despliegue | | Pendiente |

Van 5 de 22 tareas terminadas y 2 parciales.

En Plane, FRONTENDAN-5 y 6 aparecen como Done, pero en `develop` el registro solo tiene los pasos del encargado y del negocio y todavía no manda la solicitud a la API. Al revés, FRONTENDAN-10 sigue en Backlog aunque el detalle y la resolución ya entraron con el pull request #10. Conviene revisar esas tareas.

## 2. Funciones del portal

### 2.1 Sesión y rutas (FRONTENDAN-1 y 3)

- El login usa `POST /api/auth/login` y, según el rol, lleva a la sección del administrador o de soporte.
- Si el proveedor todavía está por aprobar, lo manda a `/estado-solicitud`.
- Las rutas `/cliente`, `/proveedor`, `/gerente`, `/empleado`, `/administrador` y `/soporte` solo se pueden abrir con el rol correcto, que se revisa con `GET /api/me`.
- Un interceptor agrega el token a cada petición a `/api` y, si recibe un 401, renueva los tokens una vez con `POST /api/auth/refresh`.
- Los tokens se guardan en `sessionStorage`, así que la sesión se termina al cerrar la pestaña.
- Ya está preparado el lugar donde se va a agregar el tercer factor de autenticación.

### 2.2 Landing (FRONTENDAN-2)

Página pública en la ruta principal con los servicios de Fixora, los pasos para pedir uno y el acceso al registro de proveedores.

### 2.3 Registro de proveedores (FRONTENDAN-4)

El asistente está en `/registro-proveedor` y tiene tres pasos: datos del encargado, datos del negocio y confirmación. Valida los datos y guarda el avance mientras dure la sesión, sin guardar la contraseña.

Para terminarlo faltan los pasos de documentos (FRONTENDAN-5), locales con mapa, horarios y categorías (FRONTENDAN-6) y empleados (FRONTENDAN-8), además de mandar la solicitud a `POST /api/supplier-applications`, que ya existe en la API.

### 2.4 Panel de administración (FRONTENDAN-7 y 10)

- Dashboard del administrador.
- Bandeja de solicitudes de proveedor con búsqueda y filtro por estado (`GET /api/admin/supplier-applications`).
- Detalle de cada solicitud. Los documentos se abren con enlaces firmados (`POST /api/files/signed-url`).
- Revisión de los documentos uno por uno y resolución de la solicitud: aprobada, rechazada o documentación incompleta.

Los filtros por tipo de proveedor y por fecha quedaron pendientes porque la API todavía no los tiene.

## 3. Cómo está hecho

| Parte | Herramienta |
| --- | --- |
| Framework | Angular 22, con componentes standalone y rutas que se cargan por separado |
| Pruebas | Vitest, 20 pruebas en 6 archivos |
| Paquetes | pnpm 10.27 y Node.js 22.22.3 o superior |
| Conexión con la API | `proxy.conf.json` reenvía `/api` a `http://localhost:3001` mientras se desarrolla |

Para levantarlo en local, con la API corriendo:

```bash
pnpm install
pnpm start
```

## 4. Pendientes

| Pendiente | Qué falta |
| --- | --- |
| Terminar el registro de proveedores | Documentos, locales con mapa, horarios, categorías, empleados y el envío a la API |
| Estado de la solicitud | Conectar `/estado-solicitud` con `GET /api/supplier-applications/me` y permitir reemplazar documentos observados |
| Panel de administración | Alta de administradores y soporte, catálogo de categorías y gestión de usuarios, que ya existen en la API |
| Sprints 5 a 7 | Pagos y comisiones, reportes de soporte, sanciones, estadísticas y despliegue |
