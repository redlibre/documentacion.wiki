## Recomendaciones de Seguridad

Queremos entregar algunas recomendaciones de seguridad en los accesos via wireguard u openvpn de ENTRADA en donde existen 
3 modalidades de conexion:

1. Acceso VPN todos los puertos TCP/UDP abiertos de entrada/Salida hacia el host que gestiona la VPN (Windows, Linux, Router).
2. Acceso VPN de entrada: solo algunos abiertos TCP/UDP y todos los demas cerrados- de salida: todos abiertos.
3. Acceso VPN de entrada: todos los puertos TCP/UDP cerrados y de salida todos abiertos.

El Modo 2 esta con una seguridad aceptable desde el punto de vista que solo algunos puertos conocidos tales como 80/443 u otros que se definieron al principio de la conexion fueron abiertos 
hacia el host que termina la VPN, se considera aceptable dado que no es posible conocer el estado del software que soporta esos puertos ej. servidor web no se encuentra actualizado ; entre o
tros.

El Modo 3 no deberia suponer problema de seguridad hacia el host que termina la VPN dado que estan todos los puertos cerrados de entrada, obviamente si el PC baja un archivo con algun malwar
e y si no cuenta con una proteccion de AV o antimalware puede correr algun tipo de riesgo pero que no sera atribuible a que la causa fue por tener puertos abiertos en el host VPN. 

El modo 1 es al que se debe poner atencion dada la naturaleza de la conexion y por el cual estamos gestionado este comunicado; debido a que todos los puertos se encuentran abiertos de entrada; cualquiera desde Internet puede comprometer la seguridad del host que termina la VPN teniendo en cuenta que puede explotar una vulnerabilidad no conocida, ademas existe la posibilidad de que algun atacante puede explotar el ancho de banda contratado conduciendo un ataque al port vulnerado, eso pasa mucho con los computadores o host que usan alguna version de Windows no actualizado y/o en donde los puertos:

* TCP port 25 (SMTP)
* TCP & UDP port 137 (NetBIOS Name Service)
* TCP & UDP port 138 (NetBIOS Datagram)
* TCP & UDP port 139 (NetBIOS Session)
* TCP & UDP port 445 (SMB over TCP)
* TCP port 1688 

se encuentran abiertos, por lo tanto se recomiendo cerrarlos en el host que termina la VPN si no se estan utilizando o solicitarnos al email info@redlibre.cl que los cerremos desde el lado Internet hacia el host en cuestion.

Lo ideal seria cerrar todo de entrada y permitir solo los puertos que necesiten utilizar como se hace en el modo 2, para esto ultimo tambien los invitamos a enviarnos un email con el listado de puertos que desean habilitar.

Tambien queremos contarles que dentro de las mejoras que estamos proyectando se encuentra:

- Habilitacion de "Host Security Service": tendra por objetivo scanear posibles vulnerabilidades con una frecuencia trimestral en los hosts con ip publica fija a solicitud de clientes.
- Servicio de envio y recepcion de correo electronico mediante Mail-Gateway AntiSpam/Antivirus para quienes posean una infraestructura de email dentro de su organizacion y que utilizen nuestras IP publicas.

Lo anterior con un descuento del 50% por sobre le precio publicado en la pagina para nuestros clientes y asociados.

Por favor cualquier duda o consulta al email info@redlibre.cl 
