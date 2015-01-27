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
cd html
y comprobamos que existe index.html
con el comando sudo nano index.html podemos editar el archivo html

Ahora vamos a ejecutar Putty que nos permite conectarnos a través de SSH al servidor.
Introducimos la IP, ponemos clave y contraseña.

Instalo vsftpd con el comando sudo apt-get install vsftpd 
me pide password, lo pongo y ahora voy a configurarlo.
cd / 
los archivos de configuración están en etc, asi que con cd etc voy y con ls veo el archivo vsftpd.conf
Para tener una copia de seguridad del archivo antes de modificarlo, ejecuto el comando 
sudo cp vsftpd.conf vsftpd.old
ls y compruebo que se ha realizado la copia 
ahora edito la configuración con sudo nano vsftpd.conf
A continuación reiniciamos la máquina con sudo /etc  init.d  vsftpd restart el comando no funciona y sustituyo init.d por service y así ya me funciona.

Ahora voy a utilizar FILEZILLA 
instalo, pongo la ip, nombre servidor y contraseña y no me deja conectarme

Voy a Putty y dentro de etc hago sudo nano vsftpd.conf

tengo que descomentar la línea  local_enable=NO
Grabo con Ctr O y salgo con Ctr X
Hay que reiniciar.
sudo service vsftpd restart

compruebo desde home con ls que esta servidor-1 


Desde filezilla voy a crear prueba.txt dentro de FTP 










