# Android

- Responsable: Misael Trejo Pérez ([@Polo-MTP](https://github.com/Polo-MTP))
- Repositorio: [Fixora-Android](https://github.com/Polo-MTP/Fixora-Android)
- Corte: 18 de noviembre de 2026

La app es la misma para clientes y proveedores. Después de iniciar sesión, el cliente entra a su inicio y el proveedor (encargado, gerente o técnico) entra al suyo. Las cuentas de administrador y soporte no pueden entrar, porque trabajan en el portal web.

## 1. Avance

| Tarea | Sprint | Contenido | Pull request | Estado |
| --- | :---: | --- | --- | --- |
| ANDROID-1 Configurar proyecto Kotlin | 1 | Arquitectura, Hilt, cliente HTTP, tema, ícono y reglas del repositorio | [#1](https://github.com/Polo-MTP/Fixora-Android/pull/1), [#8](https://github.com/Polo-MTP/Fixora-Android/pull/8), [#10](https://github.com/Polo-MTP/Fixora-Android/pull/10), [#12](https://github.com/Polo-MTP/Fixora-Android/pull/12), [#15](https://github.com/Polo-MTP/Fixora-Android/pull/15) | Terminada |
| ANDROID-2 Sesión y aviso sin conexión | 1 | Sesión cifrada, renovación de tokens y aviso cuando no hay internet | [#13](https://github.com/Polo-MTP/Fixora-Android/pull/13) | Terminada |
| ANDROID-3 Landing, registro y verificación | 1 | Animación de entrada, landing y registro del cliente en tres pasos | [#1](https://github.com/Polo-MTP/Fixora-Android/pull/1), [#9](https://github.com/Polo-MTP/Fixora-Android/pull/9) | Terminada |
| ANDROID-4 Login y recuperar contraseña | 2 | Login de cliente y proveedor, inicio por rol y recuperación con código | [#11](https://github.com/Polo-MTP/Fixora-Android/pull/11), [#14](https://github.com/Polo-MTP/Fixora-Android/pull/14), [#16](https://github.com/Polo-MTP/Fixora-Android/pull/16) | Parcial |
| ANDROID-5 Mi cuenta | 2 | Datos personales, direcciones y cambio de contraseña | [#16](https://github.com/Polo-MTP/Fixora-Android/pull/16) | Terminada |
| ANDROID-6 Firebase Cloud Messaging | 2 | Notificaciones push y registro del token del celular | [#17](https://github.com/Polo-MTP/Fixora-Android/pull/17) | Terminada |
| ANDROID-7 Perfil del proveedor | 3 | Foto, biografía y vehículo del técnico | [#17](https://github.com/Polo-MTP/Fixora-Android/pull/17) | Terminada |
| ANDROID-8 Evidencias y certificados | 3 | | | Pendiente |
| ANDROID-9 Interruptor En línea | 3 | Disponibilidad del técnico y envío de su ubicación | [#17](https://github.com/Polo-MTP/Fixora-Android/pull/17) | Terminada |
| ANDROID-10 a 12 Mapa, ficha pública y búsqueda | 3 | | | Pendiente |
| ANDROID-13 a 39 | 4 a 7 | Solicitudes, seguimiento, pagos, reseñas, reportes y entrega | | Pendiente |

Van 7 de 39 tareas terminadas y 1 parcial. Hasta el sprint 3 se tenían planeadas 12, así que la app lleva unos dos sprints de retraso. La razón principal fue que se descompuso la laptop de desarrollo (ver [incidentes](<Incidentes.md>)).

En Plane, ANDROID-6, 7 y 9 siguen en Backlog y ANDROID-4 y 5 en In Progress, aunque ya están integradas en `develop`. Falta moverlas.

## 2. Funciones de la app

### 2.1 Entrada y registro (ANDROID-3)

La app abre con una animación y después muestra la landing hecha según el diseño de Figma, con el botón "Comenzar" y un enlace al registro de proveedores del portal web.

El registro del cliente tiene tres pasos: cuenta (correo y contraseña, con los requisitos visibles mientras se escribe), datos personales y verificación del correo con un código de 6 dígitos que manda la API. El código se puede volver a pedir después de 60 segundos.

### 2.2 Sesión (ANDROID-2 y ANDROID-4)

- Un solo login con correo y contraseña; según el rol, la app abre el inicio del cliente o el del proveedor.
- Los tokens se guardan cifrados con AES-GCM usando una llave del Android Keystore, que no se puede sacar del celular.
- Cuando el token de acceso vence, la app pide uno nuevo y repite la petición sin que el usuario se dé cuenta.
- Si el celular se queda sin internet aparece un aviso en la parte de abajo.
- Para recuperar la contraseña se pide un código al correo y con él se pone la nueva. Se manejan los casos de código incorrecto, código vencido (10 minutos) e intentos agotados.

### 2.3 Mi cuenta (ANDROID-5)

- Consultar y editar nombre, apellidos, fecha de nacimiento y teléfono.
- Crear, editar y borrar direcciones, con alias como Casa o Trabajo, y marcar una como principal.
- Cambiar la contraseña escribiendo la actual. Al hacerlo, la API cierra las demás sesiones de la cuenta.

### 2.4 Notificaciones push (ANDROID-6)

- Llegan tanto con la app abierta como en segundo plano.
- Al iniciar sesión se registra el token del celular en la API, y al cerrar sesión se desactiva y se borra del celular, para que no sigan llegando avisos de esa cuenta.
- Al tocar una notificación se abre la app en el inicio. Ya está preparada la función `notificationRoute`, donde más adelante se va a leer el tipo de notificación para abrir la pantalla que corresponda.
- Se probó el 17 de noviembre en un celular real, con la API local configurada con Firebase.

### 2.5 Perfil del proveedor (ANDROID-7)

En la pestaña Perfil, el técnico arma lo que va a ver el cliente antes de que llegue:

- Foto tomada con la cámara o elegida de la galería.
- Biografía, con contador de caracteres.
- Vehículo: placas, marca, modelo y color. Se puede editar y quitar.

Las cuentas que no atienden servicios, como un gerente sin perfil de técnico, ven un aviso en lugar de estas opciones.

### 2.6 Interruptor En línea (ANDROID-9)

- En la pestaña Inicio del proveedor hay un interruptor para ponerse en línea o fuera de línea. Solo aparece si la cuenta atiende servicios.
- Al conectarse, la app pide permiso de ubicación y manda la ubicación actual a la API. Después, un servicio en primer plano la sigue mandando cada minuto, aunque la app esté minimizada.
- La API guarda la posición durante 5 minutos, así que si el celular deja de mandarla el técnico sale solo del mapa.
- Mientras está en línea se ve una notificación fija con el botón "Desconectarme".
- Si la sucursal está cerrada o no acepta solicitudes, se muestra el mensaje que manda la API.
- Al cerrar sesión, primero se pone fuera de línea.
- En la prueba del 17 de noviembre, con la app minimizada, la ubicación se actualizó cada 61 segundos.

## 3. Cómo está hecha

| Parte | Herramienta |
| --- | --- |
| Lenguaje e interfaz | Kotlin y Jetpack Compose con Material 3 |
| Inyección de dependencias | Hilt |
| Conexión con la API | Retrofit, OkHttp y kotlinx.serialization |
| Navegación | Navigation Compose |
| Sesión | DataStore cifrado con el Android Keystore |
| Imágenes | Coil |
| Notificaciones | Firebase Cloud Messaging |
| Ubicación | Fused Location Provider de Google Play Services |
| Compilación | Gradle 9.6, Android Gradle Plugin 9.4, minSdk 26 y targetSdk 37 |

El código está organizado por funcionalidad dentro de `feature/` (auth, home, account, profile, availability) y lo que comparten todas las pantallas está en `core/` (red, sesión, notificaciones y componentes de diseño).

La app tiene dos variantes: `dev`, que se conecta a la API local y se instala como `com.fixora.app.dev`, y `prod`, que solo acepta HTTPS y se instala como `com.fixora.app`. La configuración de cada una está en `app/env/<variante>.properties`, y cada desarrollador puede cambiar valores en su `local.properties`, que no se sube al repositorio (ahí van, por ejemplo, la dirección de la API local y los datos de Firebase).

### 3.1 Pruebas

Hay 79 pruebas unitarias en 15 archivos, que se corren con `./gradlew testDevDebugUnitTest`. Revisan las validaciones de los formularios, el manejo de errores de red, la renovación de tokens, los repositorios contra un servidor simulado y la lógica de recuperar contraseña, notificaciones y En línea.

Lo que depende del celular (cámara, ubicación y notificaciones) se probó a mano en un dispositivo conectado por USB.

## 4. Pendientes

| Pendiente | Qué falta | Depende de |
| --- | --- | --- |
| ANDROID-4, proveedor por aprobar | Mostrar que la app todavía no está disponible para él, en lugar de mandarlo al inicio | Nada |
| ANDROID-8, evidencias y certificados | Subir trabajos con fotos y certificados, y elegir cuáles se ven en la ficha | Que la API permita subir certificados (API-20) |
| ANDROID-10, mapa de proveedores | Mapa con filtros por servicio, disponibilidad, calificación y precio | Llave de Google Maps y filtros en la API |
| ANDROID-11 y 12 | Ficha pública del proveedor y búsqueda por categoría | Nada |
| Sprint 4 en adelante | Solicitudes, emergencia, seguimiento, chat, pagos y reseñas | Ya está en la API |

La parte de solicitudes, emergencia y temporizador ya existe en la API, así que esas pantallas se pueden empezar sin esperar al back.
