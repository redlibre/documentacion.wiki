Instalación y Configuración

Wireguard Linux
-----------

Este pagina indica los pasos para conectar a nuestro servicio de IP Publica Fija via cliente Wireguard desde una maquina con Debian 11 Bullseye

**_apt-get update_**

**_apt-get install wireguard_**

Ingresar al directorio

/etc/wireguard

en este momento se va a crear la llave privada con el siguiente comando (preferentemente como usuario root)

wg genkey | tee /etc/wireguard/private.key

chmod go= /etc/wireguard/private.key

El comando anterior elimina cualquier permiso en el archivo para usuarios y grupos que no sean el usuario raíz para garantizar que solo él pueda acceder a la clave privada.


Luego ya existiendo la clave privada se procede a crear la clave publica

cat /etc/wireguard/private.key | wg pubkey | tee /etc/wireguard/public.key

Luego para ver los archivos creados hacer un ls -la en el directorio /etc/wireguard

cd /etc/wireguard
ls -al

-rw-------   1 root root    45 jun 19 20:54 private
-rw-------   1 root root    45 jun 19 20:54 public




Crear un archivo con este nombre en el siguiente directorio

/etc/wireguard

con el siguiente contenido