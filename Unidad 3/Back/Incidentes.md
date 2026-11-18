# Incidentes del back

Problemas que se presentaron durante el desarrollo de la API en la Unidad 3, cómo afectaron y qué se hizo con cada uno.

| Número | Incidente | Gravedad | Estado |
| --- | --- | --- | --- |
| 1 | Pull requests cerrados y rehechos | Baja | Resuelto |
| 2 | El proveedor independiente no tenía perfil de técnico | Alta | Resuelto |
| 3 | La foto de perfil podía mostrar documentos de otros | Alta | Resuelto |
| 4 | Tokens de dispositivo duplicados | Media | Abierto |
| 5 | La ruta de pruebas imprime contraseñas | Media | Abierto |
| 6 | Notificaciones push en modo simulado | Media | Resuelto |
| 7 | Cambio en el login del proveedor por aprobar | Media | Resuelto en el portal, falta en Android |
| 8 | Funciones que le faltan a la API para la app | Media | Abierto |
| 9 | Plane no coincide con el código | Baja | Abierto |

## 1. Pull requests cerrados y rehechos

Fecha: del 28 de octubre al 17 de noviembre de 2026.

Siete pull requests se cerraron sin integrarse y se tuvieron que abrir de nuevo desde otra rama. En todos, el nombre de la rama no seguía la convención del equipo, y en la mayoría falló la revisión automática de formato.

| Pull request cerrado | Rama | Qué no cumplía | Revisión de formato | Se rehízo en |
| --- | --- | --- | --- | --- |
| [#4](https://github.com/Polo-MTP/Fixora-Api/pull/4) | `feature/API-2-Configuracion-y-migraciones-postgresSQL` | Mayúsculas en la descripción | No hay ejecuciones registradas | [#7](https://github.com/Polo-MTP/Fixora-Api/pull/7) |
| [#6](https://github.com/Polo-MTP/Fixora-Api/pull/6) | La misma que #4 | Mayúsculas en la descripción | Falló 2 veces y luego pasó | [#7](https://github.com/Polo-MTP/Fixora-Api/pull/7) |
| [#9](https://github.com/Polo-MTP/Fixora-Api/pull/9) | `feat/API-15-catalogo-categorias` | Usaba `feat/` en lugar de `feature/` | Falló | [#11](https://github.com/Polo-MTP/Fixora-Api/pull/11) |
| [#10](https://github.com/Polo-MTP/Fixora-Api/pull/10) | `feat/api-15-catalogo-categorias` | Usaba `feat/` y el ID en minúsculas | Falló | [#11](https://github.com/Polo-MTP/Fixora-Api/pull/11) |
| [#14](https://github.com/Polo-MTP/Fixora-Api/pull/14) | `feature/API-17-Archivo-Proveedores-Integracion` | Mayúsculas, y el ID (API-17) no era el de la tarea (API-4) | Falló 2 veces y luego pasó | [#15](https://github.com/Polo-MTP/Fixora-Api/pull/15) |
| [#16](https://github.com/Polo-MTP/Fixora-Api/pull/16) | `feat/API-10-mi-cuenta-direcciones` | Usaba `feat/` | Falló 2 veces y luego pasó | [#17](https://github.com/Polo-MTP/Fixora-Api/pull/17) |
| [#28](https://github.com/Polo-MTP/Fixora-Api/pull/28) | `feat/API-32-Rutas-estados` | Usaba `feat/` y mayúsculas | Falló | [#29](https://github.com/Polo-MTP/Fixora-Api/pull/29) |

El workflow de pull requests revisa que la rama se llame `feature/API-XX-descripcion-en-minusculas` (o `bugfix/` o `hotfix/`) y que el título y los commits sigan Conventional Commits. Como el nombre de una rama no se puede cambiar dentro de un pull request abierto, hubo que crear otra rama y otro pull request. Esto generó trabajo de más y pull requests repetidos, con días de diferencia entre el primer intento y la integración.

Para evitarlo hay que crear la rama con el nombre correcto desde el principio, copiando el ID de la tarea de Plane.

## 2. El proveedor independiente no tenía perfil de técnico

Fecha: detectado el 17 de noviembre de 2026. Se corrigió en el pull request [#27](https://github.com/Polo-MTP/Fixora-Api/pull/27).

Un proveedor independiente ya aprobado recibía un error 404 al consultar su perfil de técnico (`GET /api/me/employee-profile`). No podía tener foto, biografía ni vehículo, y tampoco salía en la búsqueda de técnicos. Esto bloqueaba ANDROID-7.

El perfil y la búsqueda usan la tabla `employees`, pero al aprobar a un proveedor independiente nunca se le creaba ese registro. En las empresas no pasaba, porque sus técnicos son los empleados que ellas dan de alta.

Ahora, al aprobar a un proveedor independiente se crea su registro en `employees`, en su sucursal y con permiso para atender. La migración `0009_api20_independent_supplier_employee` agregó ese registro a los que ya estaban aprobados. Se probó todo el flujo: registro, aprobación y consulta del perfil.

## 3. La foto de perfil podía mostrar documentos de otros

Fecha: detectado el 17 de noviembre de 2026. Se corrigió en el pull request [#27](https://github.com/Polo-MTP/Fixora-Api/pull/27).

`PUT /api/employees/:id/profile` aceptaba cualquier llave de archivo como foto y regresaba un enlace firmado para verla. Con la llave de un documento de verificación de otra persona, por ejemplo una identificación, cualquiera con perfil podía ver ese archivo, y además quedaba como foto en la ficha pública.

Ahora la llave tiene que ser de la categoría de fotos y la tuvo que haber subido el mismo empleado o quien edita su perfil (dueño, gerente o administrador). Si no, la API responde `400 INVALID_PHOTO_KEY`. Se agregaron dos pruebas para este caso.

## 4. Tokens de dispositivo duplicados

Fecha: detectado el 17 de noviembre de 2026.

En la primera prueba de notificaciones, la tabla `device_tokens` guardó el mismo token dos veces. Al cerrar sesión, la desactivación solo apagó uno y el otro se quedó activo, así que la API le seguía mandando notificaciones y Firebase las rechazaba con `registration-token-not-registered`.

El registro primero busca si el token existe y después lo inserta, y la tabla no tiene un índice único. Si llegan dos peticiones casi al mismo tiempo (la app mandaba dos con 30 milisegundos de diferencia), las dos pasan la búsqueda y las dos insertan.

En la app ya se corrigió para que registre una sola vez (ver el incidente 6 de los [incidentes de Android](<../Android/Incidentes.md>)). En la API falta:

- Poner un índice único en `device_tokens.token` y registrar con una sola operación (`INSERT ... ON CONFLICT DO UPDATE`).
- Que al desactivar se apaguen todas las filas de ese token, no solo la primera.

## 5. La ruta de pruebas imprime contraseñas

Fecha: detectado el 17 de noviembre de 2026.

`POST /api/dev/users`, que sirve para crear usuarios de prueba, imprime en la consola todo lo que recibe, incluida la contraseña en texto plano. En el código está marcado como un "diagnóstico temporal".

Esa ruta solo existe fuera de producción, pero las contraseñas quedan en los registros del servidor. Además, al arrancar, la API muestra "Usuarios de prueba: .../api/dev/users" como si se pudiera abrir en el navegador, y esa ruta solo acepta `POST`.

Falta quitar ese registro y corregir el mensaje de arranque.

## 6. Notificaciones push en modo simulado

Fecha: hasta el 17 de noviembre de 2026.

Si no están las variables `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL` y `FIREBASE_PRIVATE_KEY`, el servicio de notificaciones arranca en modo simulado: no marca error, pero tampoco manda nada. Por eso no se habían podido probar las notificaciones completas.

Se configuró la cuenta de servicio del proyecto `fixora-f1ae5` en el `.env` y se comprobó que Google acepta las credenciales. Después se mandaron notificaciones de prueba a un celular real, con la app abierta y en segundo plano.

`FIREBASE_PRIVATE_KEY` es una llave privada: solo va en el `.env`, que Git ignora, y se debe compartir por un medio privado, nunca por el chat del equipo ni en un repositorio.

## 7. Cambio en el login del proveedor por aprobar

Fecha: detectado el 17 de noviembre de 2026.

Al principio, el login no dejaba entrar a un proveedor cuya solicitud seguía por aprobar y respondía "La cuenta está pendiente de aprobación.". Con el pull request [#21](https://github.com/Polo-MTP/Fixora-Api/pull/21), del 16 de noviembre, se cambió para dejarlo entrar con un token limitado (`supplier_application`), que solo sirve para consultar su solicitud y reemplazar documentos.

El portal web ya lo manda a `/estado-solicitud`, pero la app Android seguía esperando que el login lo rechazara y lo deja entrar al inicio normal (ver el incidente 8 de los [incidentes de Android](<../Android/Incidentes.md>)).

Cuando cambia la respuesta de un endpoint que ya usan la app o el portal, hay que avisar en el pull request a los responsables y actualizar el contrato en OpenAPI.

## 8. Funciones que le faltan a la API para la app

Fecha: detectado el 17 y 18 de noviembre de 2026.

Al preparar las siguientes tareas de Android se encontró que a la API le faltan algunas cosas:

| Falta | Bloquea | Tarea de la API |
| --- | --- | --- |
| Un endpoint para que un proveedor ya aprobado suba un certificado nuevo. Ahora solo se pueden subir documentos al registrarse o cuando el administrador pide correcciones | ANDROID-8 | API-20 |
| Filtros de calificación mínima y precio máximo en la búsqueda. Ahora solo se puede ordenar por esos datos | ANDROID-10 | API-23 |
| Decidir qué se muestra en el mapa del cliente. La búsqueda regresa sucursales en su dirección fija, y la posición en vivo de los técnicos solo se usa en las emergencias | ANDROID-10 | API-23 |

## 9. Plane no coincide con el código

Fecha: corte del 18 de noviembre de 2026.

- API-20 a 24 siguen en In Progress, aunque su código entró con el pull request [#22](https://github.com/Polo-MTP/Fixora-Api/pull/22).
- API-32 a 34 están en Done, aunque su pull request [#29](https://github.com/Polo-MTP/Fixora-Api/pull/29) sigue abierto. La revisión de formato le falló tres veces antes de pasar.
- Varios pull requests juntan varias tareas: el #19 tiene API-11, 12, 16 y 17; el #22 tiene API-20 a 24, y el #26 tiene API-28 a 31. Así es más difícil seguir cada tarea.

Hay que mover la tarea en Plane cuando su pull request se integra, no cuando se abre, y de preferencia hacer un pull request por tarea o, al menos, un commit por tarea.
