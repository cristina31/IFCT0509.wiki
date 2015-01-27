INSTALAR SERVIDOR LINUX CON NOMBRE DE EQUIPO Y USUARIO SERVIDOR-1

INSTALAR LOS SERVICIOS SSH, APACHE, MYSQL, PHP,PHPMYADMIN, FTP E INSTALAR WORDPRESS.


 1.-Entramos en VirtualBox y creo nueva máquina. instalo Ubuntu 14.10  

Nombre Servidor Ubuntu, usuario servidor-1, contraseña la misma.
No cifrar, zona Si, Guiado Aceptar, Proxy se deja en blanco, sin actualizaciones.


 Programas a instalar. Open SSHserver y LAMP Server.


Cómo me da error, voy a instalar paquetes manualmente.
Pulsar Q, seleccionar Yes. Arranque Si. Continuar.

**Primero** instalamos** Apache2**


hacer un update y un upgrade para que nos actualice el programa

```bash 
$sudo apt-get update

$sudo apt-get upgrade

$sudo apt-get install apache2

(No olvidar poner la máquina en modo (Bridge) adaptador puente, en lugar de NAT) 

y reiniciamos la máquina 

$sudo reboot para que acepte los cambios.
```

Ponemos ifconfig en el servidor para ver la ip  y la ponemos en nuestro navegador, aparecerá la página de Apache, así sabemos que está bien instalado 

Ahora instalaremos **MySQL**

sudo apt-get install mysql-server php5-mysql
nos pide contraseña (he puesto la misma en mayúsculas) 
```bash 
$sudo mysql_install_db
Esto nos instalará la base de datos
$sudo mysql_secure_installation
Esto nos asegura la instalación y hay que responder lo siguiente
¿Cambiar la contraseña root?  N
¿Quitar a los usuarios anónimos? S
¿Prohibir el login remoto del root? S
¿Quitar la base test y su acceso? S
¿Recargar los privilegios? S
 mysql -u root -p
Para comprobar que esta correcto, nos pedirá la contraseña de mysql y saldremos escribiendo "quit"
```

Vamos a instalar** OpenSSH**

primero hacemos apt-get update y apt-get upgrade para actualizar la máquina.

sudo apt-get install openssh-server

ahora instalamos  **PHP.**
sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt

modificamos el archivo dir.conf que se encuentra en etc/apache2/mods-enabled/  con 
sudo nano /etc/apache2/mods-enabled/dir.conf 
para pasar index.php al principio delante de index.html

Reiniciamos apache con sudo service apache2 restart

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

Ahora vamos a ejecutar** Putty **que nos permite conectarnos a través de SSH al servidor.
Introducimos la IP, ponemos clave y contraseña.

Instalo **vsftpd** con el comando sudo apt-get install vsftpd 
me pide password, lo pongo y ahora voy a configurarlo.
cd / 
los archivos de configuración están en etc, asi que con cd etc voy y con ls veo el archivo vsftpd.conf
Para tener una copia de seguridad del archivo antes de modificarlo, ejecuto el comando 
sudo cp vsftpd.conf vsftpd.old
ls y compruebo que se ha realizado la copia 
ahora edito la configuración con sudo nano vsftpd.conf

Modificamos las siguientes lineas
anonimous_enable=NO Hay que decir NO para deshabilitar usuarios anónimos 
write_enable=YES Decir SI para que los usuarios puedan subir y descargar archivos
local_umask=022 los usuarios verán solo su carpeta y no podrán navegar libremente por el sistema.
chroot_local_user=NO Ayuda a que cada usuario acceda solo a su carpeta personal
Guardamos el nuevo archivo con Ctr-X, le decimos que SI y pulsamos intro.
A continuación reiniciamos la máquina con sudo service vsftpd restart.

Ahora voy a utilizar **FILEZILLA **
instalo, pongo la ip, nombre servidor y contraseña y no me deja conectarme

Voy a Putty y dentro de etc hago sudo nano vsftpd.conf

tengo que descomentar la línea  local_enable=NO
Grabo con Ctr O y salgo con Ctr X
Hay que reiniciar.
sudo service vsftpd restart

Sale otro error, vuelvo a editar y desactivar la línea de login 
#Chroot_list_enable =Yes

Vuelvo a reiniciar. 
Crear en Filezilla prueba.txt dentro del FTP

En Putty en etc $ cd /home/servidor-1
luego hago ls
y aparece el archivo prueba.txt

Ahora vamos a instalar Wordpress pero necesitamos bases de datos así que necesitamos
**phpMyAdmin ** Descargamos la aplicación (en este caso ya la tengo en el escritorio). Hay que subirla al servidor. 
En la derecha creamos un directorio en Servidor-1 llamado phpMyAdmin. Seleccionamos los archivos de la carpeta descargada de la izquierda y los arrastramos a la derecha.

Vuelvo a Putty y desde el origen hacemos sudo cp -r home/servidor-1/phpMyAdmin  /var/www/phpMyAdmin  para copiarlo.
Ahora vamos a cd /var/www 
ls
y comprobamos que tenemos la carpeta phpMyAdmin.
Desde el navegador 192.168.183/phpMyAdmin nos dan la bienvenida 
Ponemos el usuario root y la contraseña  
Continuamos
Hacemos click en base de datos y creamos wordpres1
Agregamos usuario wordpres1
servidor localhost
contraseña servidor-1










