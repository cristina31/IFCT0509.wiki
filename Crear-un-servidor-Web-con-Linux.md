Vamos a crear un servidor Web con Apache en una máquina virtual con  Linux Ubuntu. Si estamos virtualizando con vmare o virtualbox debemos poner la red en modo bridge o modo puente respectivamente.
Seguiremos los siguientes pasos: 

#refrescar listados de paquetes

sudo apt-get update


cat/etc/apt/sources.list

#actualizar paquetes 

sudo apt-get upgrade

#instalar apache

sudo apt-get install apache2

#comprobar nuestra ip

ifconfig