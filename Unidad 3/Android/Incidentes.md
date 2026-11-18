# Incidentes de Android

Problemas que se presentaron durante el desarrollo de la app Android en la Unidad 3, cómo afectaron y qué se hizo con cada uno.

| Número | Incidente | Gravedad | Estado |
| --- | --- | --- | --- |
| 1 | Se descompuso la laptop de desarrollo | Alta | Atendido, el retraso sigue |
| 2 | Recursos limitados del nuevo entorno | Media | Atendido |
| 3 | No se puede usar el emulador | Media | Atendido |
| 4 | Conflicto de firma al instalar la app | Baja | Resuelto |
| 5 | `gradlew` sin permiso de ejecución | Baja | Resuelto |
| 6 | Token de notificaciones registrado dos veces | Media | Resuelto en la app, falta en la API |
| 7 | Firebase sin configurar | Media | Resuelto |
| 8 | El proveedor por aprobar entra al inicio normal | Media | Abierto |
| 9 | ANDROID-8 bloqueada por la API | Media | Abierto |
| 10 | Plane y pull requests desactualizados | Baja | Abierto |

## 1. Se descompuso la laptop de desarrollo

Fecha: después del 3 de noviembre de 2026, que fue el último día con avance antes de la falla.

Se descompuso la laptop con la que se desarrollaba la app. Como el desarrollo de Android está a cargo de una sola persona, la app se quedó detenida.

Efectos:

- Entre el 4 y el 16 de noviembre no hubo ningún commit en el repositorio de Android.
- Se atrasaron las tareas que faltaban del sprint 2 (ANDROID-4, 5 y 6) y las del sprint 3 (ANDROID-7 a 12). Las del sprint 4 (ANDROID-13 a 20) no se pudieron empezar.
- Al corte van 7 de 39 tareas terminadas, cuando para el sprint 3 se tenían planeadas 12. El retraso es de unos dos sprints.

Lo que se hizo:

1. El 16 y 17 de noviembre se armó un entorno nuevo desde cero en una máquina virtual con Ubuntu 26.04: Git, Node.js 26 con pnpm 10.27, Android Studio, VS Code, PostgreSQL 18 y Redis 8.
2. Se levantó la API en local, con sus migraciones y datos iniciales, para probar la app contra el back real.
3. Se recuperó parte del avance en dos pull requests: [#16](https://github.com/Polo-MTP/Fixora-Android/pull/16) (Mi cuenta y recuperar contraseña) y [#17](https://github.com/Polo-MTP/Fixora-Android/pull/17) (perfil del proveedor, notificaciones y En línea). Entre los dos se cerraron cinco tareas.

Aprendizajes: no se perdió código porque todo estaba en GitHub, así que hay que seguir subiendo los cambios al terminar cada día aunque la tarea no esté lista. Tener documentado el entorno permitió rehacerlo en un día. Y conviene que alguien más del equipo sepa compilar y correr la app, para que una falla así no detenga toda el área.

## 2. Recursos limitados del nuevo entorno

Fecha: 17 de noviembre de 2026.

La máquina virtual nueva tiene 5.3 GB de RAM y 2 núcleos. Al darle Run, Android Studio se congeló y el sistema mostró que no respondía. Al abrirlo de nuevo, el botón de Run se quedó deshabilitado varios minutos.

La causa fue la falta de memoria: Android Studio, Gradle y Kotlin juntos no cabían, el sistema estaba usando 3.1 GB de memoria de intercambio y la carga llegó a 8 o 10 con solo 2 núcleos. Además, la primera vez Android Studio tiene que sincronizar Gradle (tardó 4 minutos y medio) e indexar alrededor de 179 mil archivos, y mientras tanto deshabilita el botón de Run.

Se esperó a que terminara la indexación, que solo pasa la primera vez, y para no depender de Android Studio la app se compila e instala desde la terminal con `./gradlew installDevDebug`, que gasta mucha menos memoria. Lo recomendable es darle a la máquina virtual al menos 8 GB de RAM y 4 núcleos.

## 3. No se puede usar el emulador

Fecha: 17 de noviembre de 2026.

El emulador de Android no funciona dentro de la máquina virtual porque no tiene virtualización anidada (no existe `/dev/kvm`).

Las pruebas se hacen en un celular físico conectado por USB. Para que el celular llegue a la API local se usa `adb reverse tcp:3001 tcp:3001`, y la variante de desarrollo de la app apunta a `http://localhost:3001/api/`. Este reenvío se pierde al desconectar el cable o reiniciar, y hay que volver a ejecutarlo. Para poder usar el emulador habría que activar la opción "Virtualize Intel VT-x/EPT or AMD-V/RVI" en VMware.

## 4. Conflicto de firma al instalar la app

Fecha: 17 de noviembre de 2026.

Al darle Run en Android Studio salió el error "The device already has an application with the same package but a different signature". Pasó porque antes se había instalado una versión desde la terminal, firmada con otra llave de depuración, y Android no deja reemplazar una app firmada con una llave distinta.

Se desinstaló la versión anterior (solo tenía datos de prueba) y desde entonces se instala siempre con la misma llave.

## 5. `gradlew` sin permiso de ejecución

Fecha: 16 de noviembre de 2026.

En Linux no se podía ejecutar `./gradlew` desde la terminal, porque el archivo estaba guardado en Git sin permiso de ejecución. En Windows no se nota, pero en Linux y macOS sí. Se corrigió en el pull request [#16](https://github.com/Polo-MTP/Fixora-Android/pull/16).

## 6. Token de notificaciones registrado dos veces

Fecha: 17 de noviembre de 2026.

En la primera prueba de notificaciones, la tabla `device_tokens` de la API tenía el mismo token dos veces. Al cerrar sesión solo se desactivó uno, y el otro se quedó activo aunque ya no servía.

La primera vez que Firebase genera el token, casi al mismo tiempo llegan el inicio de sesión y el aviso de token nuevo (`onNewToken`). La app mandaba los dos registros con 30 milisegundos de diferencia, y la API, que primero busca el token y luego lo inserta, guardaba los dos.

Se corrigió en la app para que registre una sola vez por usuario y token, usando un candado (`Mutex`) que evita mandar dos registros al mismo tiempo. Se agregaron dos pruebas para este caso y se limpió el registro repetido de la base local. Del lado de la API falta poner un índice único en el token (ver el incidente 4 de los [incidentes del back](<../Back/Incidentes.md>)).

## 7. Firebase sin configurar

Fecha: 17 de noviembre de 2026.

El código de notificaciones ya estaba hecho, pero no se podía probar porque no había credenciales de Firebase ni en la app ni en la API.

Se consiguieron el archivo `google-services.json` y la cuenta de servicio del proyecto `fixora-f1ae5`. La app lee los datos de Firebase desde `local.properties` en lugar de usar el plugin `google-services`, para evitar problemas con Android Gradle Plugin 9 y para que la app compile aunque alguien no tenga Firebase configurado (en ese caso solo no le llegan notificaciones). En Firebase solo está registrada la app `com.fixora.app`, pero la variante de desarrollo (`com.fixora.app.dev`) también recibió notificaciones sin problema.

La cuenta de servicio tiene una llave privada, así que solo va en el `.env` de la API y no se sube a ningún repositorio.

## 8. El proveedor por aprobar entra al inicio normal

Fecha: detectado el 17 de noviembre de 2026.

La app daba por hecho que la API no deja iniciar sesión a un proveedor cuya solicitud sigue por aprobar. Desde el 16 de noviembre la API sí lo deja entrar, con un token limitado que solo sirve para consultar su solicitud y reemplazar documentos. La app lo manda al inicio normal del proveedor, donde las demás funciones le marcan error.

Falta revisar el estado al iniciar sesión y, si es `por_aprobar`, mostrar una pantalla que diga que la app todavía no está disponible para él, con el estado de su solicitud. Es parte de ANDROID-4.

## 9. ANDROID-8 bloqueada por la API

Fecha: 17 de noviembre de 2026.

ANDROID-8 pide que el proveedor pueda subir certificados desde la app, pero la API solo permite subir documentos al registrarse en el portal o cuando el administrador pide correcciones. Un proveedor que ya está aprobado no tiene forma de subir un certificado nuevo.

Falta un endpoint en la API (tarea API-20) para que el proveedor aprobado suba certificados. El certificado quedaría pendiente hasta que el administrador lo revise, y ya aprobado el proveedor decide si se muestra en su ficha. La parte de trabajos con título, descripción y fotos sí se puede hacer con lo que ya tiene la API.

## 10. Plane y pull requests desactualizados

Fecha: corte del 18 de noviembre de 2026.

- En Plane, ANDROID-6, 7 y 9 siguen en Backlog y ANDROID-4 y 5 en In Progress, aunque ya están integradas.
- Varios pull requests (#9, #10, #13, #14, #15 y #17) se integraron con la plantilla vacía, sin descripción, sin enlace a la tarea y sin marcar las pruebas.
- Para recuperar el retraso, los pull requests #16 y #17 juntaron varias tareas, lo que hace más difícil revisarlos.

Por esto el tablero no refleja el avance real y cuesta más saber qué cambió en cada tarea. Hay que mover la tarea en Plane cuando se integre su pull request, llenar siempre la plantilla y, si se juntan varias tareas, dejar un commit por cada una.
