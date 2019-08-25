# Descripción

<div class=text-justify>

K-9 Mail es un cliente de correo electrónico de código abierto centrado en facilitar la tarea de analizar grandes volúmenes de correo electrónico.

El cliente de correo electrónico convencional de Google para Android siempre se ha sentido como un ciudadano de segunda clase en comparación con la aplicación GMail de la compañía. Tiene una interfaz de usuario muy limitada, carece de funciones básicas como soporte para mover mensajes entre carpetas y no es particularmente confiable. Google ha tardado en abordar las debilidades del programa y no parece notar la mayoría de las quejas.

Afortunadamente, hay una buena bifurcación de terceros llamada K-9. No es particularmente bonito, pero es altamente funcional y está bien mantenido. K-9 se basa en el cliente de correo original Android de Google y se distribuye de manera similar bajo la licencia Apache de código abierto, pero tiene un montón de características adicionales.

K-9 admite IMAP IDLE para mensajes push. También le da al usuario un control detallado sobre el comportamiento de recuperación de mensajes push y de sondeo, con varias opciones de configuración que se pueden configurar por cuenta y por carpeta. También le da un poco más de control sobre las notificaciones, incluida la opción de tener un tono de notificación separado para cada cuenta. También puede configurar un rango de "tiempo de silencio" durante el cual no desea ninguna notificación intrusiva.

</div>

![Imagen 1][1]  ![Imagen 2][2] ![Imagen 3][3]

 [1]: https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9%20Mail1.png?raw=true
 [2]: https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9%20Mail2.png?raw=true "scaphandre"
 [3]: https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9%20Mail3.png?raw=true "scaphandre"

## Arquitectura

<div class=text-justify>

La estructura general de K-9 es la siguiente:

**Módulos**

* k9mail - Módulo principal - incluye código para actividades, notificación, interacción con la base de datos, configuraciones y cifrado

* k9mail-library - Código de fondo para contactar proveedores de correo y decodificar correos electrónicos de MIME
* Biblioteca Android-PullToRefresh : biblioteca para implementar listas de 'extracción para actualizar'
* openpgp-api - Biblioteca para interactuar con proveedores de OpenPGP (por ejemplo, OpenKeychain)
* HoloColorPicker : un selector de color para el tema Holo de Android

**Diseño central**
Hay muchas partes en K-9. Esta lista ofrece un resumen de algunos de ellos.

* Tiendas ( .mail.store.*): cada protocolo de recepción (IMAP, POP3 y WebDAV) se implementa como una tienda (por ejemplo, ImapStore). Esta tienda mantiene conexiones (por ejemplo, ImapConnection) y proporciona acceso a carpetas (por ejemplo, ImapFolder). que corresponden a carpetas de correo electrónico que almacenan mensajes (ImapMessage).
* Transports ( .mail.transport.*): cada protocolo de envío (SMTP, WebDAV) se implementa como transporte que debe establecer una conexión para enviar correo electrónico.
* Mensajes ( .mail.Message, .mail.internet.*): un mensaje se compone de partes. El tipo de parte realmente utilizada depende de si el mensaje es un mensaje remoto, esperando la descarga, descarga media (MemoryParts) o almacenado en la base de datos (LocalPart).
* MessagingController ( .controller.MessagingController): esta clase de clave es responsable de sincronizar y manejar las acciones del usuario. Por ejemplo, tiene métodos para poner en cola la sincronización de mensajes.
* Actividades y fragmentos ( .activity, .fragments): respaldan los diversos archivos de diseño para reaccionar y mostrar información al usuario.
* Notificaciones ( .notification): comprende el manejo de notificaciones de Android.

**Diseños de actividad**
Esta sección resalta algunos de los archivos de diseño en uso.

* account_setup_* - Vistas relacionadas con la configuración de la cuenta
* accounts - La vista Cuentas
* message_list- Dibuja en pantalla la vista de la lista de mensajes. Delega a message_list_fragment y message según la configuración y los requisitos.
* message_list_fragment- Representa la lista de mensajes (la ListView de message_list_items)
* message- Renderiza un mensaje, delega a message_view_header y message_container
* message_compose- Renderiza la pantalla al redactar un mensaje. Delega a message_compose_recipients y proporciona una lista de message_compose_attachments. Utiliza una combinación de EditText y MessageWebView para enviar el mensaje.
* message_container- Renderiza el contenido de un mensaje, delega  a MessageWebView y muestra el message_view_attachments
* message_list_item - Muestra un resumen de un mensaje para la vista de lista.

**Programación e intenciones del sistema**
K-9 actualmente usa la AlarmManagerAPI para programar tareas relacionadas con la obtención de correo electrónico

Clases
* K9AlarmManagerproporciona una ligera abstracción sobre el AlarmManageruso setAndAllowWhereIdlecuando esté disponible
* BootReceivery CoreReceiverson responsables de recibir Intentcorreos electrónicos de Android
* BootReceiver programa y recibe intenciones programadas con el K9AlarmManager
* Los MailServicedespachos se envían Intental BootReceiver para reprogramar las encuestas y actualizar las conexiones de recibos push
* Para crear conexiones de correo electrónico IMAP PUSH, el MailServiceservicio inicia PushServicey luego le indica MessagingControllerque comience a impulsar
* El PushServicehace muy poco. Su propósito es asegurar que K-9 siga funcionando mientras se establecen las conexiones push
* Los PollServicelleva a cabo una encuesta en el relato - de nuevo hace como un servicio para asegurar K-9 se mantiene en funcionamiento durante este período, independientemente de si la interfaz de usuario es visible.
* Los RemoteControlServicetambién distribuye Intents para refrescar empujar y de votación según lo exigido por la aplicación remota.
* Se SleepServiceutiliza para retrasar la reconexión de inserción en caso de error.

Intenciones
* SCHEDULE_INTENT- Indica que una aplicación quiere que el ALARMED_INTENTextra dado ocurra AT_TIMEen el futuro
* FIRE_INTENT- Enviado por el K9AlarmManagermomento en que ALARMED_INTENTdebe ocurrir un programado
* CANCEL_INTENT- Cancela un ALARMED_INTENTdisparo programado previamente.

**Base de datos**
Cada uno LocalStoretiene un separado LockableDatabaseque controla el acceso a una base de datos SQLite. Por lo tanto, consultar varias cuentas requiere acceder a archivos de base de datos separados. La base de datos es almacenada por un StorageProvider (de los cuales hay varios tipos con soporte específico para dispositivos Samsung Galaxy y HTC).

</div>

<div style="text-align:center">
<img src="https://github.com/mlopez8621/pruebasAutomaticasBitacora/blob/master/imagesBitacora/K-9-Architecture.jpg" alt="Arquitectura K-9 Mail"/>
</div>

# Contexto de ejecución del proceso de pruebas

## Horas persona

La dedicación de horas por persona para esta aplicación esta distribuida cómo indica la siguiente tabla. 

|      Persona      | Horas |
|:-----------------:|:-----:|
| Cristian Martinez |   2H  |
|    Michel López   |   2H  |
|  Miller Trujillo  |   2H  |
|    Steven Erira   |   2H  |
|       Total       |   8H  |

## Horas máquina

Ahora bien, el equipo cuenta con tan solo cuatro máquinas, donde se espera que cada máquina trabaje el doble de las horas de la persona.

|        Máquina       | Horas |
|:--------------------:|:-----:|
| Pc Cristian Martinez |   4H  |
|    Pc Michel López   |   4H  |
|  Pc Miller Trujillo  |   4H  |
|    Pc Steven Erira   |   4H  |
|         Total        |  16H  |

## Infraestructura disponible

|        Máquina       |    Marcar   | Procesador | RAM  | Almacenamiento |
|:--------------------:|:-----------:|------------|------|----------------|
| Pc Cristian Martinez | Macbook Pro |     i5     | 12GB |       1TB      |
|    Pc Michel López   |     Asus    |     i5     |  6GB |      700GB     |
|  Pc Miller Trujillo  | Macbook Pro |     i7     | 16GB |      256GB     |
|    Pc Steven Erira   |     Asus    |     i7     |  8GB |       1TB      |

## Herramientas a usar

- Cypress
- Google Lighthouse
- JMeter
- Pruebas de unidad ya escritas en los repositorios

## Dinero disponible

Sin presupuesto.

# Objetivos del proceso de pruebas

- Probar aspectos funcionales de la aplicación.
- Probar aspectos no funcionales de la aplicación. 
- Encontrar defectos sobre la aplicación bajo pruebas.
- Realizar pruebas exploratorias.

# Funcionalidades a probar

- Agregar un producto
- Buscar un producto
- Agregar un producto al carrito

# Tipos y niveles de pruebas a realizar

- Pruebas unitarias
    - Unidad
- Pruebas E2E
    - Sistema
    - Aceptación
- Pruebas de carga
    - Sistema
    - Aceptación