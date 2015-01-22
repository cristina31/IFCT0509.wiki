
Reiniciar el servidor

$ sudo /etc/init.d/vsftpd restart
$ sudo service vsftpd restart # si no funciona el anterior

$ sudo apt-get install vsftpd
$ sudo cp /etc/vsftpd.conf /etc/vsftpd.old   # copia de seguridad
Editar /etc/vsftpd.conf y cambiar las siguientes lineas:

# desconectar usuario  anónimo
anonymous_user=NO
# los usuarios pueden escribir
write_enable=YES
# los usuarios solo ven su carpeta
local_umask=022 
# solo accede a su carpeta personal
chroot_local_user=YES
Reiniciar el servidor

$ sudo /etc/init.d/vsftpd restart
$ sudo service vsftpd restart # si no funciona el anterior