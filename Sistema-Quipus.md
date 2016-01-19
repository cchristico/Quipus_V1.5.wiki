
**Bienvenidos al sistema QUIPUS**

![Quipus](http://www.fotomagix.net/wp-content/uploads/2010/10/quipuslogo_03.jpg)

El sistema Quipus es un servicio web disponible para cualquier tipo de persona natural, que permite el registro, control, circulación y organización de las facturas digitales y/o físicos. 


**¿QUE ES QUIPUS?**

QUIPUS es un sistema de gestión de facturas, disponible para personas naturales. Quipus esta liberado bajo licencia GPL utiliza tecnologías y estándares abiertos. 


**FUNCIONALIDADES**

* Las facturas son organizadas de acuerdo a los proveedores que emiten las facturas.
* Se puede hacer consulta de las facturas de acuerdo a años, meses o proveedores.
* Para poder acceder al Sistema Quipus, se requiere de una contraseña y un usuario válidos. Además, dependiendo del perfil del usuario se deshabilitarán opciones de manejo del Sistema para proteger información confidencial.


**VENTAJAS**

Este sistema facilita la gestión de facturas tanto digitales como físicas con las siguientes ventajas:

* Ahorro de espacio físico, ya que se podría eliminar las factura digitales porque ya se encuentran registrados, de igual forma espacio físico, debido a que las facturas físicas ya pueden ser desechadas.
* Disminución del riesgo de las pérdidas de facturas por incendios, robos, inundaciones, otros.
* Conservación intacta de los documentos a lo largo del tiempo.
* Acceso inmediato a las facturas independientemente del lugar geográfico
* Reproducción y envío de documentos obviando el traslado físico
* Minimización de tiempos de consulta


**ARQUITECTURA**

**Arquitectura Física**

![Arquitectura Fisica](https://scontent-mia1-1.xx.fbcdn.net/hphotos-xft1/v/t1.0-9/12417974_919208568157474_3504006280705752167_n.jpg?oh=16a5796786455d880f64bc427ebeab40&oe=57438F2A)


**Arquitectura Lógica**

Capa Presentación

Esta capa contiene el paquete Interfaz de  Usuario, el cual almacena todas las clases con las cuales el usuario puede interactuar como lo son las ventanas. El componente GUI maneja las clases que permiten la interacción del usuario con el sistema. 

Capa de reglas del Negocio

Esta capa contiene los paquetes de Servicios de Negocio y Entidades de Negocio.  Contiene la lógica para el manejo de las operaciones del negocio.
Este componente permite manejar la lógica del negocio de todas las áreas involucradas. Por ejemplo hacer validaciones de los datos ingresados por el usuario.
* Administración del Sistema
* Usuarios
* Privilegios
* Comparaciones

Capa de Acceso a Datos

Esta capa contiene el paquete de Objetos de Acceso de Datos, que brinda una interfaz transparente para la interacción con la Base de Datos. Este componente contiene toda la información que maneja el Sistema. Está formada por uno o más gestores de bases de datos que realizan todo el almacenamiento de datos, reciben solicitudes de almacenamiento o recuperación de información desde la capa de negocio.

Capa de Seguridad

La capa de seguridad va a garantizar la Disponibilidad del sistema en todo momento al usuario, el Recupero rápido y completo del sistema de información es decir si ocurre alguna falla rápidamente se solucionara, la Integridad de la información, que los datos ingresados por el usuario no pueda ser modificado por ningún otro usuario, la Confidencialidad de la información, es decir nadie más podrá visualizar la información de un usuario determinado solo el mismo.

Capa de Configuración

En la capa de configuración se establece las métricas y límites de las funcionalidades.


![Arquitectura Logica](https://fbcdn-sphotos-d-a.akamaihd.net/hphotos-ak-xft1/v/t1.0-9/12439499_919208558157475_8895068721495122888_n.jpg?oh=45a155aaf93fe57c8c496c17c1b84050&oe=5731A224&__gda__=1464242862_6b2a75c85855b27f8b5e5339945056b3)


**SITUACIÓN ACTUAL**

* Traspapeleo de documentos
* Confusión al momento de búsqueda de una factura

![Sin Quipus](http://previews.123rf.com/images/ginasanders/ginasanders1211/ginasanders121100221/16164907-una-mujer-con-facturas-sin-pagar-el-desempleo-tiene-muchas-deudas-y-la-quiebra-personal-Foto-de-archivo.jpg)


**SITUACIÓN CON QUIPUS**

* Acceso web 
* Tiempo de consulta inmediata
* Cero papeles

![Con Quipus](http://cdn.aarp.net/content/dam/aarp/money/budgeting_savings/2015-07/620-Downsizing-Ditch-these-10-items-debt-ESP.imgcache.rev1442607571323.web.jpg)

