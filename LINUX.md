
# Sobre Linux
**Introdución**
Linux es un sistema operativo, compatible Unix. 

Dos características muy peculiares lo diferencian del resto de sistemas que podemos encontrar en el mercado, la primera, es que es libre, esto significa que no tenemos que pagar ningún tipo de licencia a ninguna casa desarrolladora de software por el uso del mismo, la segunda, es que el sistema viene acompañado del código fuente.

El sistema lo forman el núcleo del sistema (kernel) más un gran número de programas / bibliotecas que hacen posible su utilización. Muchos de estos programas y bibliotecas han sido posibles gracias al proyecto GNU, por esto mismo, muchos llaman a Linux, GNU/Linux, para resaltar que el sistema lo forman tanto el núcleo como gran parte del software producido por el proyecto GNU.

Linux se distribuye bajo la GNU General Public License por lo tanto, el código fuente tiene que estar siempre accesible y cualquier modificación ó trabajo derivado tiene que tener esta licencia.

El sistema ha sido diseñado y programado por multitud de programadores alrededor del mundo. El núcleo del sistema sigue en continuo desarrollo bajo la coordinación de Linus Torvalds, la persona de la que partió la idea de este proyecto, a principios de la década de los noventa. Hoy en día, grandes compañías, como IBM, SUN, HP, Novell y RedHat, entre otras muchas, aportan a Linux grandes ayudas tanto económicas como de código.

Día a día, más y más programas y aplicaciones están disponibles para este sistema, y la calidad de los mismos aumenta de versión a versión. La gran mayoría de los mismos vienen acompañados del código fuente y se distribuyen generalmente bajo los términos de licencia de la GNU General Public License.

Más y más casas de software comercial distribuyen sus productos para Linux y la presencia del mismo en empresas aumenta constantemente por la excelente relación calidad-precio que se consigue con Linux.

Las arquitecturas en las que en un principio se puede utilizar Linux son Intel 386-, 486-, Pentium, Pentium Pro, Pentium II/III/IV, IA-64, Amd 5x86, Amd64, Cyrix y Motorola 68020,IBM S/390, zSeries, DEC Alpha, ARM, MIPS, PowerPC, SPARC y UltraSPARC. Además no es dificil encontrar nuevos proyectos portando Linux a nuevas arquitexturas.


***

# Características
Aquí teneis una lista con las características más importantes de GNU/LINUX:
[Fuente: Infosheet-Como. Autor: IvanCasado]

Multitarea: La palabra multitarea describe la habilidad de ejecutar varios programas al mismo tiempo. LINUX utiliza la llamada multitarea preeventiva,la cual asegura que todos los programas que se estan utilizando en un momento dado seran ejecutados, siendo el sistema operativo el encargado de ceder tiempo de microprocesador a cada programa.

Multiusuario:Muchos usuarios usando la misma maquina al mismo tiempo.

Multiplataforma: Las plataformas en las que en un principio se puede utilizar Linux son 386-, 486-. Pentium, Pentium Pro, Pentium II,Amiga y Atari, tambien existen versiones para su utilizacion en otras plataformas, como amd64, Alpha, ARM, MIPS, PowerPC y SPARC.

Multiprocesador: Soporte para sistemas con mas de un procesador esta disponible para Intel, AMD y SPARC.

Funciona en modo protegido 386.

Protección de la memoria entre procesos, de manera que uno de ellos no pueda colgar el sistema.

Carga de ejecutables por demanda: Linux sólo lee del disco aquellas partes de un programa que están siendo usadas actualmente.

Política de copia en escritura para la compartición de páginas entre ejecutables: esto significa que varios procesos pueden usar la misma zona de memoria para ejecutarse. Cuando alguno intenta escribir en esa memoria, la página (4Kb de memoria) se copia a otro lugar. Esta política de copia en escritura tiene dos beneficios: aumenta la velocidad y reduce el uso de memoria.

Memoria virtual usando agrupación (sin intercambio de procesos completos) a disco: A una partición en el sistema de archivos, con la posibilidad de añadir más áreas de intercambio sobre la marcha.

La memoria se gestiona como un recurso unificado para los programas de usuario y para el caché de disco, de tal forma que toda la memoria libre puede ser usada para caché y ésta puede a su vez ser reducida cuando se ejecuten grandes programas.

Librerías compartidas de carga dinámica (DLL's) y librerías estáticas.

Se realizan volcados de estado (core dumps) para posibilitar los análisis post-mortem, permitiendo el uso de depuradores sobre los programas no sólo en ejecución sino también tras abortar éstos por cualquier motivo.

Compatible con POSIX, System V y BSD a nivel fuente.

Emulación de iBCS2, casi completamente compatible con SCO, SVR3 y SVR4 a nivel binario.

Todo el código fuente está disponible, incluyendo el núcleo completo y todos los drivers, las herramientas de desarrollo y todos los programas de usuario; además todo ello se puede distribuir libremente. Hay algunos programas comerciales que están siendo ofrecidos para Linux actualmente sin código fuente, pero todo lo que ha sido gratuito sigue siendo gratuito.

Control de tareas POSIX.

Pseudo-terminales (pty's).

Emulación de 387 en el núcleo, de tal forma que los programas no tengan que hacer su propia emulación matemática. Cualquier máquina que ejecute Linux parecerá dotada de coprocesador matemático. Por supuesto, si el ordenador ya tiene una FPU (unidad de coma flotante), esta será usada en lugar de la emulación, pudiendo incluso compilar tu propio kernel sin la emulación matemática y conseguir un pequeño ahorro de memoria.

Soporte para muchos teclados nacionales o adaptados y es bastante fácil añadir nuevos dinámicamente.

Consolas virtuales múltiples: varias sesiones de login a través de la consola entre las que se puede cambiar con las combinaciones adecuadas de teclas (totalmente independiente del hardware de video). Se crean dinámicamente y puedes tener hasta 64.

Soporte para varios sistemas de archivo comunes, incluyendo minix-1, Xenix y todos los sistemas de archivo típicos de System V, y tiene un avanzado sistema de archivos propio con una capacidad de hasta 4 Tb y nombres de archivos de hasta 255 caracteres de longitud.

Acceso transparente a particiones MS-DOS (o a particiones OS/2 FAT) mediante un sistema de archivos especial: no es necesario ningún comando especial para usar la partición MS-DOS, esta parece un sistema de archivos normal de Unix (excepto por algunas restricciones en los nombres de archivo, permisos, y esas cosas). Las particiones comprimidas de MS-DOS 6 no son accesibles en este momento, y no se espera que lo sean en el futuro. El soporte para VFAT, FAT32 (WNT, Windows 95/98) se encuentra soportado desde la version 2.0 del nucleo y el NTFS de WNT desde la version 2.2 (Este ultimo solo en modo lectura).

Soporte en sólo lectura de HPFS-2 del OS/2 2.1

Sistema de archivos de CD-ROM que lee todos los formatos estándar de CD-ROM.

TCP/IP, incluyendo ssh, ftp, telnet, NFS, etc.

Appletalk.

Software cliente y servidor Netware.

Lan Manager / Windows Native (SMB), software cliente y servidor.

Diversos protocolos de red incluidos en el kernel: TCP, IPv4, IPv6, AX.25, X.25, IPX, DDP, Netrom, etc.



***
**Instalación**

Una vez que sabemos lo esencial sobre el sistema operativo que vamos a instalar, es una buena idea comprobar que el hardware que tenemos está soportado por Linux. La mayoría de los problemas de instalación del sistema son causa del hardware que tenemos, el cual puede no estar soportado o necesita un tratamiento "especial" para funcionar. Existe un documento con información en inglés sobre El hardware soportado en Linux http://docs.linux-es.org/HOWTO//Hardware-HOWTO  aunque hace tiempo que no se actualiza. La mayoria de distribuciones tiene documentación sobre lo que soportan.

La posibilidad de que el hardware que tienes no esté soportado es remota. Para seguir suponemos que esta soportado. Si no lo está puedes buscar ayuda en la sección de 'Documentación' o en los foros del servidor .

(Documentación: El que Linux sea un sistema de libre distribución no significa que no exista documentación sobre el mismo. Es más, es tal la cantidad de documentos de ayuda que se encuentran para este sistema operativo, que a veces es difícil tenerlos organizados.

En esta página tenéis una lista con los principales sitios donde podéis encontrar ayuda y documentación sobre Linux.

Documentos HOWTOS: [Ingles ] [Castellano ]
Documentos de ayuda sobre el funcionamiento, instalación y configuración de Linux y temas relacionados.

Manuales: Documentación de las principales distribuciones de Linux

Libros sobre Linux/Unix:
Libros sobre estos sistemas operativos y temas relacionados.

Grupos de noticias:
Sobre Linux/Unix y temas relacionados

Canales de ayuda en IRC (Internet Relay Chat):
Canales de IRC sobre Linux y temas relacionados.

Faq sobre linux para principiantes:
Documento de ayuda para principiantes de Linux. Este documento no se ha actualizado en los últimos años pero sigue conteniendo mucha información válida.
Directorios de documentación : 
Si sois de los que os gusta navegar de subdirectorio en subdirectorio, podéis acceder directamente al árbol de directorios de documentación de este servidor. Todos los ficheros contenidos aquí, los podéis acceder de forma organizada en los enlaces de mas arriba.
Estos directorios son una copia espejo (mirror) de SUNSITE, y son actualizados una vez a la semana. Todos los documentos de TLDP-es, asi como los documentos del proyecto de documentación de Linux se encuentran aquí.)

Una buena idea para instalar Linux por primera vez, es hacerte con una distribución. Información sobre las diferentes distribuciones que puedes instalar se encuentra en la seccion 'Distribuciones' de este servidor.

(Distribuciones de Linux. Linux es un sistema de libre distribución por lo que podéis encontrar todos los ficheros y programas necesarios para su funcionamiento en multitud de servidores conectados a Internet. La tarea de reunir todos los ficheros y programas necesarios, así como instalarlos en tu sistema y configurarlo, puede ser una tarea bastante complicada y no apta para muchos. Por esto mismo, nacieron las llamadas distribuciones de Linux, empresas y organizaciones que se dedican a hacer el trabajo "sucio" para nuestro beneficio y comodidad.
Una distribución no es otra cosa, que una recopilación de programas y ficheros, organizados y preparados para su instalación. Estas distribuciones se pueden obtener a través de Internet, o comprando los CDs de las mismas, los cuales contendrán todo lo necesario para instalar un sistema Linux bastante completo y en la mayoría de los casos un programa de instalación que nos ayudara en la tarea de una primera instalación. Casi todos los principales distribuidores de Linux, ofrecen la posibilidad de bajarse sus distribuciones, vía FTP .
Existen muchas y variadas distribuciones creadas por diferentes empresas y organizaciones a unos precios bastantes asequibles (si se compran los CDs, en vez de bajársela via FTP), las cuales deberíais poder encontrar en tiendas de informática o librerías. En el peor de los casos siempre podéis encargarlas directamente por Internet a las empresas y organizaciones que las crean. A veces, las revistas de informática sacan una edición bastante aceptable de alguna distribución.

Si vais a instalar el sistema por primera vez, os recomendamos que probéis una distribución LiveCD. Con una de ellas podréis probar Linux sin necesidad de instalarlo.
A continuación podéis encontrar información sobre las distribuciones más importantes de Linux (aunque no las únicas).
ubuntu-logo	UBUNTU
Distribución basada en Debian, con lo que esto conlleva y centrada en el usuario final y facilidad de uso. Muy popular y con mucho soporte en la comunidad. El entorno de escritorio por defecto es GNOME.
Pagina Web de Ubuntu)

Ya que sabes que es una distribución y donde conseguirla, te tienes que decidir por una. No voy a decir que una es mejor que otra, todo es cuestion de gustos. Te puedo dar un consejo, Suse y Ubuntu son muy buenas distribuciones para usuarios que no quieran complicarse la vida sin perder la potencia y versatilidad de Linux.


Vas a instalar Linux como unico sistema operativo en tu ordenador? Si es asi, mas fácil la instalacion. Si no, si vas a tener varios sistemas operativos instalados, pasate por las subsecciones de documentos HOWTOS en la seccion de 'Documentacion', existen diversos documentos que explican como instalar / tener varios sistemas operativos en tu ordenador junto con Linux.

Bueno, se supone que te has decidido por una distribución. Dependiendo de la distribucion que hayas escogido, esta vendra con un manual de instalación. Deberias leerte este manual, antes de empezar.

Te has leido el manual? Tienes una pequeña idea de lo que te espera? Antes de empezar con la instalación, sientate y planifica un poco lo que vas a hacer.

Lo tienes todo planificado? Que sistemas operativos vas a instalar? Donde? Como hacerlo?

Tienes la informacion tecnica de tu ordenador a mano? (tarjeta grafica, monitor, ...)

Sigues dispuesto a instalar Linux? Si es asi, adelante y suerte.

Sigue las instrucciones del manual de instalación. No deberias tener ningun problema para instalar Linux, siempre que tu hardware este soportado. Es, en el proceso de planificación y en los ajustes posteriores a la instalación, donde quizás necesites mas ayuda.

Una vez que hayas terminado la instalación y el sistema arranque sin problemas, hay una serie de pasos que deberias seguir. Dependiendo de la distribución que hayas instalado, algunos de estos pasos ya los habras hecho en el proceso de instalación y existen programas gráficos que simplifican muchisimo todo esto:

Abrir una cuenta de usuario para usar el sistema. El usuario "root" solo se debe utilizar para tareas de adminstracion del sistema
Hacer funcionar el sistema de ventanas X-windows. Mucho mas comodo utilizar el sistema en modo grafico que en modo texto, no?
Configurar tu conexion a Internet.
Instalar programas que no vengan con la distribucion
Bueno, bienvenido al mundo de Linux. Ya solo te queda aprender sobre este sistema, como funciona, como utilizarlo, que puedes hacer con el, etc, etc. Casi nada.

***
Ahora, instalar Linux podría decirse que es más fácil que instalar Windows. Aquí, voy a explicarte la forma más simple de instalar Linux Ubuntu utilizando un programa llamado "Wubi". Wubi te permite instalar Linux de la misma forma que instalas cualquier otro programa de Windows. Si vas a querer seguir utilizando Linux y Windows, no hay razón para hacerlo de otro modo.

Instrucciones

1
Descarga Wubi a tu escritorio (desde el enlace de abajo) y ejecuta el programa ejecutable.

2
Elige la unidad en la que quieres que se almacene la instalación. Al contrario que otros métodos de instalación, Wubi no volverá a hacer particiones de la unidad, sino que almacenará un archivo en la unidad local que usará como disco duro virtual. En la mayoría de las instalaciones de Windows, la unidad C es el disco duro local, por lo que debes elegirla en el menú desplegable como unidad de instalación. Una vez más, no te preocupes: esto no afectará a los datos que tengas guardados en el ordenador.


3
Elige un tamaño de instalación. La instalación basa requiere alrededor de cuatro gigabytes. Ya que querrás tener algo de espacio para instalar programas y almacenar datos, elige un tamaño mayor que ese.

4
Selecciona uno de los cuatro entornos de escritorio para la instalación. Wubi puede instalar Ubuntu, Kubuntu, Xubuntu y Edubuntu. Éstas son todas las variantes de Ubuntu que están cortadas con la misma tijera, pero todas tienen algo de diferente. La instalación predeterminada de Ubuntu utiliza el entorno de escritorio Gnome, que es relativamente ligero (hay quienes dicen que es muy similar a OS X). Kubuntu utiliza KDE para su escritorio y es más parecido a Windows. El escritorio de Xubuntu es Xfce, que es muy parecido a una versión ligera de Gnome. Es el mejor para el hardware antiguo. Edubuntu también usa el escritorio Gnome, pero también instala docenas de programas educacionales especialmente útiles para estudiantes de hasta 12 años. Aquí, vamos a tratar la instalación predeterminada de Ubuntu (Gnome).

5
Selecciona tu lengua.

6
Introduce un nombre de usuario y una contraseña para la instalación. No olvides que, al contrario que Windows, Linux utiliza el nombre de usuario y la contraseña muy a menudo: los necesitarás para iniciar sesión en el ordenador, instalar programas, y realizar cambios en el sistema. Esto se hace así por razones de seguridad.

7
Haz clic en "Instalar" y Wubi comenzará a descargar los archivos de instalación. La descarga es de aproximadamente 600 megabytes, por lo que mejor prepárate una taza de café o déjalo funcionar durante la noche.

8
Una vez que los archivos se hayan descargado, se te pedirá que reinicies el sistema. Cuando lo hagas, el ordenador se reiniciará pero, en vez de acceder directamente al sistema operativo, verás una pantalla que te pedirá que elijas si quieres iniciar Windows o Ubuntu. Elige Ubuntu para completar la instalación.

9
Una vez que la instalación haya finalizado, tendrás una versión de Linux Ubuntu completamente funcional instalada en tu ordenador. Ubuntu hace un gran trabajo detectando e instalando hardware, pero si notas que algo no funciona correctamente, visita los foros de Ubuntu y descubre si se trata de un problema conocido. En estos foros hay cientos de personas encantadas de que estés usando Ubuntu y te ayudarán gustosamente. Si tienes alguna pregunta, ¡no dudes en hacerla!