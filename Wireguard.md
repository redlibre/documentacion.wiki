Instalación y Configuración

Wireguard Linux
-----------

Este pagina indica los pasos para conectar a nuestro servicio de IP Publica Fija via cliente Wireguard desde una maquina con Debian 11 Bullseye

**_apt-get update_**

**_apt-get install wireguard_**

Ingresar al directorio

**_/etc/wireguard_**

en este momento se va a crear la llave privada con el siguiente comando (preferentemente como usuario root)

_**wg genkey | tee /etc/wireguard/private.key**_

_**chmod go= /etc/wireguard/private.key**_

El comando anterior elimina cualquier permiso en el archivo para usuarios y grupos que no sean el usuario raíz para garantizar que solo él pueda acceder a la clave privada.


Luego ya existiendo la clave privada se procede a crear la clave publica

_**cat /etc/wireguard/private.key | wg pubkey | tee /etc/wireguard/public.key**_

Luego para ver los archivos creados hacer un ls -la en el directorio /etc/wireguard

_**cd /etc/wireguard**_
_**ls -al**_

-rw-------   1 root root    45 jun 19 20:54 private

-rw-------   1 root root    45 jun 19 20:54 public


Crear un archivo con este nombre en el siguiente directorio

_**/etc/wireguard**_

con el siguiente contenido