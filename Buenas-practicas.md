A continuacion un registro de buenas practicas y como mantener sana una red de computadores y servidores


DNS
--------
Para detectar un servidor DNS abierto y recursivo, puedes seguir los siguientes pasos:

 Abre una ventana del símbolo del sistema en Windows o una terminal en Linux/Mac. Escribe el siguiente comando para realizar una consulta DNS en la direccion IP del servidores que deseas consultar si es un open resolver (ej, 1.2.3.4)) y en un nombre de dominio conocido (por ejemplo, [www.google.com](http://www.google.com/)):

>**nslookup - 1.2.3.4**

>**>www.google.com**

Observa la respuesta del comando. Si el servidor DNS que se muestra en la respuesta es diferente al servidor DNS del proveedor de Internet o de otra fuente confiable, es posible que estés utilizando un servidor DNS recursivo abierto.

Para confirmar si el servidor DNS es abierto y recursivo, intenta hacer una consulta DNS sobre un nombre de dominio inexistente, utilizando el siguiente comando:


>**nslookup nonexistentdomain.com <IP del servidor DNS>**

Si el servidor DNS responde con un mensaje de error indicando que el nombre de dominio no existe, entonces es un servidor DNS cerrado. Si, por el contrario, el servidor DNS responde con una lista de servidores de nombres autorizados, entonces es un servidor DNS abierto y recursivo.

Es importante tener en cuenta que los servidores DNS abiertos y recursivos pueden ser utilizados por ciberdelincuentes para realizar ataques de amplificación DNS, por lo que es recomendable asegurarse de que el servidor DNS utilizado esté correctamente configurado y no permita el acceso no autorizado. Si detectas que estás utilizando un servidor DNS abierto y recursivo, se recomienda tomar medidas para proteger la red y revisar la configuración del servidor DNS para asegurarse de que esté configurado correctamente.