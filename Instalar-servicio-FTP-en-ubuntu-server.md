
Instalar servicio FTP en ubuntu server

Reiniciar el servidor
```bash 
$ sudo /etc/init.d/vsftpd restart
$ sudo service vsftpd restart # si no funciona el anterior

$ sudo apt-get install vsftpd
$ sudo cp /etc/vsftpd.conf /etc/vsftpd.old   # copia de seguridad
Editar   /etc/vsftpd.conf y cambiar las siguientes lineas:

# desconectar usuario  anónimo
anonymous_user=NO
# los usuarios pueden escribir
write_enable=YES
# los usuarios solo ven su carpeta
local_umask=022 
# solo accede a su carpeta personal
chroot_local_user=NO
# permiso para conectar a los usuarios locales
local_enable=YES
```

Instalar HTML



restablecer contraseña de MySQL 

Para el servidor mysqld con:
sudo /etc/init.d/mysql stop
Inicia el servidor mysql, en background, con la opción –skip-grant-tables. Esto activa Mysql sin cargar las tablas de privilegios.
sudo mysqld --skip-grant-tables &
Abre el cliente mysql con estos datos:<
mysql -uroot mysql
Con esta orden entras al cliente con la cuenta root y seleccionas la base de datos mysql, donde se guarda toda la configuración del servidor. Los siguientes dos pasos se realizan dentro de este cliente.

Cambia la contraseña usando este comando SQL:
mysql> UPDATE user SET Password=PASSWORD('nuevacontraseña')
                 WHERE User='root';
Refresca los privilegios con el siguiente comando SQL y cierra el cliente:
mysql> FLUSH PRIVILEGES; .. 
mysql> exit
Reinicia el servidor con
 /etc/init.d/mysql restart
Los pasos 1,2 y 6 funcionan en UBUNTU.