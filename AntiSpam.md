## Servicio AntiSPAM

El principio de funcionamiento es el siguiente:

1.- El cliente debe configurar su registro MX de correo de su dominio ej. @example.cl apuntando hacia nuestro Mail GateWay AntiSPAM a esta direccion Ip

- 190.97.170.254 (mgw1.redlibre.cl)

2.-Una vez hecho el paso 1.- todos los email's que sean enviados hacia @example.cl ingresaran en nuestro sistema de antiVirus AntiSPAM, si se detecta Spam o Virus en estos email entrantes seran notificados a los destinatarios mediante una advertencia en el Subject: con el nombre SPAM:SPAM para que posteriormente sean separados y aislados por el recipiente o destinatario.

3.-Luego el cliente que contrate el servicio debe especificar a que direccion IP debemos despachar los "Good Emails" ya procesados y filtrados libres de SPAM o Virus ademas tambien debe especificar en su SMTP permitir relay de correo desde la direccion IP origen:

- 190.97.170.254 o mgw1.redlibre.cl (en postfix archivo main.cf seccion networks.)


Este servicio solo es de entrada, es decir- los servicios de recepcion de correo electronico ya sea mediante IMAP o POP3 siguen funcionando de la misma manera como estaban configurados con anterioridad a la contratacion de nuestro AntiSPAM cloud, los email's salientes seguiran manejados y administrados por el SMTP o el servicio Submissions original del cliente.

