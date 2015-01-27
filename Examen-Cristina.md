INSTALAR SERVIDOR LINUX CON NOMBRE DE EQUIPO Y USUARIO SERVIDOR-1

INSTALAR LOS SERVICIOS SSH, APACHE, MYSQL, PHP,PHPMYADMIN, FTP E INSTALAR WORDPRESS.

Entramos en VirtualBox y creo nueva máquina. instalo Ubuntu 14.10  


Nombre Servidor Ubuntu, usuario servidor-1, contraseña la misma.
No cifrar, zona Si, Guiado Aceptar, Proxy se deja en blanco, sin actualizaciones.
Programas a instalar. Open SSHserver y LAMP Server.

Cómo me da error, voy a instalar paquetes manualmente.
Pulsar Q, seleccionar Yes. Arranque Si. Continuar.

(No olvidar poner la máquina en modo Bridge)

Vamos a instalar OpenSSH

sudo apt-get install openssh-server

Vamos a instalar LAMP
Primero instalaremos Apache 
sudo apt-get update
sudo apt-get install apache2
hacemos ifconfig para ver la IP y confirmamos en el navegador que Apache está bien instalado.

Ahora instalaremos MySQL

sudo apt-get install mysql-server
nos pide contraseña (he puesto la misma en mayúsculas) 

Y por último instalamos  PHP.
sudo apt-get install php5

actualizamos con sudo apt-get update y reiniciamos la máquina.

Vamos a comprobar que existe el archivo index.html
cd / para ir a la raiz
cd var
ls
y vemos www que es la raiz del servidor
cd www
ls
y comprobamos que existe index.html





