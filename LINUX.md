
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

Abrir una cuenta de usuario para usar el sistema. El usuario "root" solo se debe utilizar para tareas de administración del sistema
Hacer funcionar el sistema de ventanas X-windows. Mucho mas cómodo utilizar el sistema en modo gráfico que en modo texto, no?
Configurar tu conexión a Internet.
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

***


Antes de instalar un Sistema Operativo - conoce el disco duro y sus particiones.


Aunque durante la instalación de Ubuntu 12.04 el asistente de instalación te guiará durante el proceso y es muy probable que no necesites saber nada de lo que te indicamos a continuación nunca está de más conocer cómo Ubuntu nombra los discos duros de los equipos o las diferentes particiones que tengas configuradas en él.

Estos conceptos son imprescindibles si deseas preparar tú mismo el disco o discos duros que poseas para su particionado antes o durante la instalación y, sobre todo, son fundamentales si quieres instalar un segundo sistema operativo, o incluso más de dos, ya que tendrás que reajustar el tamaño de las particiones o incluso crearlas, si todavía no las tienes ya preparadas.

Gparted y QTParted (utilidades gráficas, tipo Partition Magic en Windows) son un par de aplicaciones en distribuciones GNU/Linux que permiten gestionar discos duros y particiones. Con ellas puedes ver las unidades de disco que tienes instaladas en tu ordenador, comprobar las particiones, acceder a información diversa sobre cada partición, como su sistema de archivos, el tamaño total o la disposición física del contenido en el disco. Asímismo, permite modificar el tamaño de las particiones de varios tipos, entre otros, NTFS, ReiserFS, JFS, Ext2 / Ext3, así como XFS. En definitiva, estas dos aplicaciones te permiten crear, formatear, redimensionar, mover y borrar cualquier partición instalada en tu disco.

http://gparted.sourceforge.net/livecd.php

http://gparted.sourceforge.net/liveusb.php

¿Qué son las particiones de un disco duro?

Las particiones de un disco duro son las diferentes divisiones llevadas a cabo en la unidad física. Su principal fin es albergar distintos sistemas de ficheros o distintos sistemas operativos, incompatibles entre sí, que no pueden convivir en la misma partición. Para que lo entiendas mejor... puedes dividir un disco duro en, por ejemplo, dos particiones, es decir, dos unidades lógicas dentro de una misma unidad física, y trabajar de la misma manera que si tuvieses dos discos duros independientes, es decir, una unidad lógica para cada unidad física. Cada partición tendrá su propio sistema de archivos de forma que el Sistema Operativo manipula a cada una como un disco físico independiente. Es decir, el Sistema Operativo cree que tiene varios discos duros cuando, en realidad, sólo hay un único disco físico dividido en varias partes. La gran ventaja de este particionado es que puedes modificar o borrar particiones sin afectar a los demás datos del disco.

Es, por tanto, aconsejable que tu disco duro tenga más de una partición. ¿Por qué motivo? Principalmente por cuestiones organizativas, todo bien ordenado, todo en su sitio, pero también si deseas acometer la instalación de más de un sistema operativo en tu disco duro o por razones de flexibilidad, seguridad, etc. Supón, por ejemplo, que tienes una partición exclusiva en tu disco duro para albergar todos tus documentos personales mientras que la instalación de sistemas operativos y aplicaciones están en otra partición. Puedes borrar, formatear, modificar estas particiones sin que eso afecte a tus documentos personales que se mantendrán intactos. ¿Vas comprendiendo?

Existen diferentes tipos de particiones según su funcionalidad:

Partición primaria. Son las divisiones primarias del disco. Estas son las particiones arrancables, es decir, desde las que al encender el ordenador arrancaría el Sistema Operativo que hubiera en esa partición primaria. Sólo puede haber una partición primaria activa a la vez y sólo puede haber cuatro como máximo de este tipo de particiones, o bien tres primarias y una extendida. En este tipo de particiones cualquier Sistema Operativo puede detectarlas y asignarlas una unidad siempre que sea compatible el sistema de archivos.
Partición extendida. Una partición extendida actúa como partición primaria y su función es la de guardar dentro de ella o contener múltiples unidades lógicas en sus interior con la idea de romper así la limitación de las cuatro particiones primarias en un solo disco. Sólo puede existir una única partición extendida por disco y sólo sirve para contener particiones lógicas, por lo que no soporta ningún sistema de archivos. Ahora bien dentro de la partición extendida puedes crear y configurar todas las particiones lógicas que quieras o precises (con un límite de 23 particiones lógicas en la partición extendida) aunque debes recordar que la diferencia entre una unidad o partición lógica con una partición primaria es que las unidades lógicas no pueden ser arrancables.
Partición lógica. Una partición lógica ocupa toda o una parte de una partición extendida habiendo sido formateado a un determinado sistema de archivos. Ya te hemos indicado que existe un límite de un máximo de 23 particiones lógicas en una partición extendida.
Aunque antiguamente sólo se utilizaban las particiones primarias para instalar en ella los sistemas operativos (Windows, Linux...) y las unidades o particiones lógicas sólo se utilizaban para datos (ya sean documentos, música...), en la actualidad los sistemas operativos como Windows o cualquier distribución Linux ya se pueden instalar en una unidad o partición lógica y, a continuación, es posible arrancarlos desde gestores de arranque.

Ubuntu 12.04 - disco duro y particiones

La situación ideal es que GNU/Linux tenga su propio espacio independiente en tu sistema. Esto no significa que tengas que dejar de tener Windows, todo lo contrario, puedes tener varios sistemas operativos instalados simultáneamente en el mismo equipo, como por ejemplo Windows 7, Windows XP y Ubuntu. Pero eso sí, cada Sistema Operativo estará alojado en una partición diferente del disco y existirá un gestor de arranque para que cuando inicies o arranques el sistema elijas qué sistema operativo quieres utilizar en cada momento. Por tanto, conocer cómo particionar el disco es fundamental si quieres tener instalado en tu ordenador varios Sistemas Operativos como puede ser la opción de mantener tu sistema Windows y acometer la instalación de una o varias distribuciones GNU/Linux en el mismo ordenador.

Los gestores de arranque

Si instalas diferentes Sistemas Operativos en un mismo ordenador, como puede ser el caso si no quieres prescindir de tu clásico Windows, tu equipo tendrá que utilizar un sistema para poder seleccionar qué Sistema Operativo deseas iniciar. El gestor de arranque es el pequeño programa que se ejecuta una vez completado el inicio normal de la BIOS y que permitirá seleccionar el Sistema Operativo en caso de disponer de un arranque múltiple.

Entre los principales gestores de arranque se encuentran:

NTLDR (NT Loader). Es el archivo encargado del arranque de los Sistemas Operativos Windows NT, Windows 2000, Windows XP y Windows Server 2003. Se encuentra, normalmente, en el directorio raíz del disco del sistema y requiere, como mínimo, que se encuentre en dicho directorio raíz el archivo boot.ini, que contiene el menú de opciones de inicio, y el archivo NTDETECT.COM que es el que se encarga de iniciar el sistema seleccionado.
El Administrador de arranque de Windows (Bootmgr). Es el archivo encargado del arranque de los Sistemas Operativos Windows Vista, Windows 7 y Windows Server 2008. Se encuentra, normalmente, en el directorio raíz del disco del sistema. Controla el proceso de arranque mostrando el menú multiarranque (si hubiera más de un Sistema Operativo) instalado en el disco). Después llama al archivo WinLoad.exe que es el cargador del Sistema Operativo Windows y dará paso al archivo ntoskrnl.exe, que se encargará del resto del arranque del sistema. Puedes localizar el archivo WinLoad.exe en el directorio \Windows\system32
Lilo (Linux Loader). Es un gestor de arranque de Linux que permite iniciar este Sistema Operativo junto con otras plataformas (como Windows) que haya en el mismo ordenador. Funciona en una gran variedad de sistemas de archivos y puede arrancar un Sistema Operativo desde el disco duro o desde un disco flexible externo.
Grub. Es un gestor de arranque más moderno y flexible que el anterior, ya que permite que el administrador ejecute cualquier comando desde la línea de comando de Grub. Entre todas sus características hay que destacar la posibilidad de incluir múltiples formatos de ejecutables, el arranque de Sistemas Operativos no-multiarranque, una agradable interfaz de usuario y una interfaz de línea de comando muy flexible.
Los sistemas de archivos

Los sistemas de archivos son algoritmos y estructuras lógicas utilizados para poder acceder a la información que tienes en el disco. Cada uno de los sistemas operativos crea estas estructuras y logaritmos de diferente manera, independientemente del hardware. El desempeño de tu disco duro, la confiabilidad, su seguridad, la capacidad de expansión y la compatibilidad, estarán en función de estas estructuras lógicas.

Los sistemas de archivos más populares son los siguientes:

FAT 32. Es, con mucha diferencia el sistema de archivos más sencillo. Un disco duro formateado con FAT se asigna en clústeres, cuyo tamaño está determinado por el tamaño del volumen. Cuando se crea un archivo se crea una entrada en el directorio y se establece el primer número del clúster que contiene datos. Se puede acceder a este sistema de ficheros desde Windows 98, Windows Xp, Windows Vista, Windows Server 2003 y Windows Server 2008. Permite trabajar con particiones de hasta 2 GB, las unidades de asignación son de 32 KB, el tamaño máximo de un archivo es de 2 GB, los volúmenes pueden llegar hasta 2 GB, no distingue entre mayúsculas y minúsculas en los nombres de archivos / directorios y no soporta dominios.
NTFS 5 (NT File System 5). Es el actual sistema de archivos que utilizan Windows XP y Windows 7. Es más complejo que los anteriores. No tiene limitaciones de tamaño clústers y, en general, en el disco. Una ventaja de este sistema de archivos es que tiene un sistema antifragmentación. NTFS proporciona una plataforma enriquecida y flexible que otros sistemas de archivos pueden utilizar. Además, NTFS es totalmente compatible con el nuevo modelo de seguridad establecido en los sistemas Windows a partir de Windows Vista y admite varias secuencias de datos. Permite nombres de archivo de hasta 256 caracteres, ordenación de directorios, atributos de acceso a archivos, reparto de unidades en varios discos duros, reflexión de discos duros y registro de actividades. Sus volúmenes pueden llegar hasta 16 TB menos 64 KB y el tamaño máximo de un archivo sólo está limitado por el tamaño del volumen. Distingue entre mayúsculas y minúsculas en los nombres de archivos / directorios.
Sistema de Archivos Extendido 3 (ext3fs). Es el sistema archivos más utilizado en distribuciones GNU/Linux. El espacio en ext3 está dividido en bloques, y los grupos organizados en bloques. Esto se hace para reducir la fragmentación externa y reducir en consecuencia, al mínimo el número de búsquedas de disco cuando se lee una gran cantidad de datos consecutivos. Es, por tanto, uno de los más eficientes y flexibles sistemas de archivos. Se puede acceder desde Linux, permite hasta 256 caracteres en los nombres de los archivos, el tamaño máximo de un volumen es de 32 TB y el tamaño máximo de un archivo es de 2 TB. Distingue entre mayúsculas y minúsculas en los nombres de archivos / directorios.
Sistema de Archivos Extendido 4 (ext4fs). Es uno de los más eficientes y flexibles sistemas de archivos como el anterior. Se puede acceder desde Linux, es compatible con ext3, permite hasta 256 caracteres en los nombres de los archivos, el tamaño máximo de un volumen es de 1 EB y el tamaño máximo de un archivo es de 16 TB. Distingue entre mayúsculas y minúsculas en los nombres de archivos / directorios.
Cada partición tendrá un sistema de archivos dependiente del sistema operativo que vas a instalar. Así Windows 98 utiliza FAT 16 o FAT32, Windows XP y 7 puede utilizar los anteriores y además NTFS, y GNU/Linux utiliza principalmente ext4, ext3, ext2, reiserfs, etc.


¿Cuál es el particionado recomendado?

Ubuntu 12.04 - disco duro y particiones. Todo va a depender de los sistemas operativos que vayas a instalar pero te indicamos el particionado recomendado para aquellos ordenadores que van a disponer de un sistema Windows además de un sistema GNU/Linux como puede ser Ubuntu 12.04.

Cuando deseas instalar varios sistemas operativos en un mismo disco duro no puedes hacerlo así sin más. Debes saber que cada sistema operativo tendrá que estar alojado en una partición del disco distinta y que existirá un gestor de arranque que se encargará de que puedas elegir qué sistema operativo deseas utilizar cuando inicies o arranques el equipo.

Por lo general, una configuración bastante habitual en los equipos actuales (sin contar a los equipos con Windows 7 que tienen una especial particularidad) y a pesar de su gran capacidad de espacio (discos de más de 500 GB) suele ser aquella que dispone de una partición que abarca prácticamente la totalidad del disco en la que se encuentra Windows instalado en él. Pero este particionado no es precisamente el más recomendable: al menos, deberías tener otra partición diferente en la que pudieras alojar tus documentos personales, tus archivos y tus directorios de trabajo (los documentos de Word, la música mp3, tus pelis...). Una gran ventaja de este sistema de particionado es que, si por algún motivo, falla o se muere el sistema, es decir, Windows, cosa por cierto bastante habitual (ya sabes... virus, troyanos, instalaciones de aplicaciones, etc.) siempre podrás solucionar el problema sin tocar la partición de tus datos, que seguirán a buen recaudo.

También has de recordar que cada partición puede tener un sistema de archivos diferente y dependiente del sistema operativo que vas a instalar. Por ejemplo Windows usa FAT16, FAT32 o NTFS. Windows XP, Vista y Windows 7 se instalan sobre particiones NTFS, algo que también puede ayudarte para identificar las particiones del disco que están ocupadas precisamente por sistemas Windows. Y, también has de considerar que, además, realizarás la instalación en un orden determinado: en primer lugar, debes instalar Windows en una partición NTFS (si no lo tienes ya instalado y deseas tener un arranque dual con este Sistema Operativo) y, a continuación, debes instalar la distribución GNU/Linux en otra partición.

Veamos...

Para Windows, necesitarás dos particiones diferentes. En la primera, con sistema de archivos NTFS, vas a instalar Windows XP o Windows 7 y todas las aplicaciones que precises. Debes crear una partición primaria para alojar este Sistema Operativo en ella. En la segunda, también con sistema de archivos NTFS (un sistema al que Linux también puede acceder), que te recomendamos denomines ALMACEN o DATOS, vas a guardar en ella todos los archivos y directorios de trabajo. Así te aseguras de que siempre tendrás disponibles tus carpetas y archivos personales tanto desde un sistema como desde el otro. ¡Compatibilidad total! Como es una partición que no va a contener ningún Sistema Operativo puede ser perfectamente una partición lógica, no tiene que ser una partición primaria.

Windows asignará una letra a cada partición. Por ejemplo, a la primera la llamará C mientras que la segunda será D. Y así sucesivamente. Esta es la denominación a la que estás acostumbrado en sistemas Windows cuando acudes a MI PC.

Este particionado del disco es mucho mejor que si no lo particionas en absoluto. Así en el caso de desastre total puedes formatear la unidad C, instalar de nuevo Windows y las aplicaciones que precises, dejando la partición D intacta y con ella tus datos.

Pero para instalar Ubuntu (o cualquier otra distribución GNU/Linux), precisarás de una organización algo diferente. De un modo equivalente a Windows, los sistemas GNU/Linux también precisan de sus propias particiones para instalar el sistema y con su propio formato. Y no es precisamente NTFS.

Además, tal y como hemos indicado recomendable para Windows, en los sistemas GNU/Linux lo ideal es disponer de tres particiones, dos de ellas obligatorias como verás:

Una partición para el sistema raíz (punto de montaje /). Sistema de archivos ext4. El sistema de archivos ext4 es el nuevo sistema de archivos de GNUT/Linux, que mejora al anterior ext3, entre otras cosas, en velocidad de escritura y menor uso de la CPU. Esta partición sería la equivalente al disco C de un sistema Windows – Obligatoria

Una partición para la carpeta personal de los usuarios (punto de montaje /home). Es la equivalente al disco D, que vas a utilizar para guardar tus archivos y documentos personales. Optativa, pero muy recomendable ya que para las distribuciones GNU/Linux el directorio home es la carpeta donde se alojan todas las carpetas personales de los usuarios del sistema con todos sus documentos y archivos personales.

Una partición de intercambio o swap, para la gestión de la memoria virtual. La memoria virtual es un mecanismo del sistema operativo, para tener una memoria aparentemente mayor de la que realmente tiene, usando almacenamiento secundario del disco duro. Aunque no entiendas muy bien qué es lo que realmente hace esta memoria de intercambio, quédate con la idea de que debes reservar el doble de tamaño de tu memoria principal para esta partición. Por ejemplo, si tienes 256 MB de memoria RAM, nuestra partición de intercambio será de 512 MB. Sin embargo esto únicamente es aplicable a tamaños de memoria de hasta 1GB. Si tienes más memoria (según Russell Coker) tienes que utilizar la siguiente regla: entre 2GB y 4GB, utiliza como tamaño del swap la mitad del valor de la RAM; mientras que si tienes más de 4 GB, utiliza una swap de sólo 2GB. Es obligatoria.

Este particionado ideal responde al mismo mecanismo de seguridad que ya has visto en el particionado en sistemas Windows. Si tienes que reinstalar GNU/Linux por cualquier motivo, no perderás tus datos personales que se hallarán perfectamente situados en la partición /home.

En resumen, puedes crear una partición primaria con el sistema de archivos NTFS para instalar en ella el sistema Windows de tu preferencia, considerando el espacio que quieras asignar en tu disco duro y puedes crear otra partición primaria con el mismo sistema de archivos NFTS, que puedes llamar DATOS, con el fin de contener en ella todos tus archivos y carpetas personales. Si lo precisas puedes acceder a esta partición, y a todos los datos contenidos en ella, directamente desde el sistema Ubuntu que tengas además instalado en el ordenador.

A continuación, sigue con el particionado preciso para la instalación de Ubuntu 12.04:

Crea una partición extendida y en ella:

Una partición lógica raíz, sistema de archivos ext4, punto de montaje /, donde instalarás Ubuntu 12.04

Una partición lógica, sistema de archivos ext4, punto de montaje /home, que será la que utilices para ubicar en ella todos tus documentos y archivos personales realizados en Ubuntu.

Una partición de intercambio SWAP (recuerda... el doble de la RAM del equipo)

El particionado final del disco duro quedaría así (tomemos como ejemplo un disco duro de 500 GB, cuyo Sistema Operativo principal será Ubuntu 12.04):

Partición primaria – 80 GB
Partición primaria – 70 GB
Partición extendida – 350 GB
Partición NTFS - Windows
Partición NTFS – DATOS o Almacén
Partición lógica ext4 (/home) – 250 GB
Partición SWAP – 2 GB (depende de la RAM)
Partición lógica ext4 (/) - 98 GB
Instala Windows en esta partición
Partición para documentos y carpetas personales
Partición para documentos y carpetas personas
Memoria de intercambio
Instala Ubuntu en esta partición. ¡98 GB es una cantidad de espacio increíble para Ubuntu, un sistema como Ubuntu con un listado considerable de aplicaciones apenas ocupa 10 GB! 
Establece la cantidad de espacio a cada partición en función del uso que vayas a dar al ordenador. Ten en cuenta que un sistema Ubuntu 12.04 completísimo, con numerosas aplicaciones instaladas en el sistema, apenas llega a ocupar entre 10 y 15 GB de espacio.

Observa la siguiente captura de pantalla con el particionado del disco duro presente en un equipo que tiene un arranque dual Windows 7 – Ubuntu 12.04:

Ubuntu 12.04 - disco duro y particiones

Y una nueva pregunta surge ¿qué es eso de sda1, sda2, y así sucesivamente?... Tiene que ver con el tipo de disco duro presente en el ordenador, con el número de discos duros presentes en tu equipo y con el número de particiones. Te lo explicaremos a continuación pero primero te indicamos que ves, resumidamente, en la anterior captura de pantalla:

Las tres primeras opciones del gráfico son tres particiones primarias NTFS. De ellas, la segunda, con sistema de archivos NTFS y etiqueta Windows incluye el Sistema Operativo Windows 7 y las aplicaciones instaladas en él. Apenas se utiliza este sistema ni tiene aplicaciones instaladas que no sean las propias de un equipo recién comprado y ya ves... ¡41 GB ya en uso! La partición Data se corresponde con esa partición que te indicábamos es recomendable para guardar en ella tus archivos personales.

Las particiones sda5, sda6 y sda7 son respectivamente la memoria de intercambio, la partición en la que se encuentra instalada el Sistema Operativo Ubuntu 12.04 y la partición home que aloja las carpetas personales de todos los usuarios que utilizan este sistema. La segunda de las anteriores incluye no sólo el sistema sino un amplísimo listado de aplicaciones instaladas de gráficos, audio, vídeo, internet, etc. y sólo tiene ¡5,80 GB en uso!