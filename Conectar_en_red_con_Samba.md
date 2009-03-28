<p>Dado que es un tema, que considero de importancia, para que no se pierda el contenido del trabajo de Posix entre los contenidos del foro, voy a dejar reflejado la forma de conectar los gigas con VDR en una red que se indic&oacute; en el post correspondiente.</p>
<p>Samba es una utilidad de linux, que permite la conexi&oacute;n por red de los ordenadores donde est&aacute; instalado, de forma que puedan ser accesibles tanto desde ordenadores con linux, como desde ordenadores con windows.</p>
<p><span style="font-size: small;"><strong>&iquest;Para qu&eacute;?</strong></span></p>
<p>Las utilidades de la conexi&oacute;n por red son entre otras:</p>
<p style="padding-left: 30px;">- Acceso al contenido del VDR y a los discos duros conectados al mismo de forma transparete en nuestra red local.</p>
<p style="padding-left: 30px;">- Acceso desde un VDR a otro para poder reproducir grabaciones. Al tratarlas como grabaciones locales tambi&eacute;n se podr&aacute;n borrar, renombrar (con la tecla del n&uacute;m. 8) y todas las operaciones admitidas desde el men&uacute; de grabaciones.</p>
<p><span style="font-size: small;"><strong>Instalaci&oacute;n de Samba.</strong></span></p>
<ol>
<li>Copiar <a href="/spaces/VDR-M7x0/documents/cb8Q7mdM0r3OcOeJe5aVNr/download/samba-VDR-NG-EM.tar.gz" title="Ficheros instalaci&oacute;n de Samba">samba-VDR-NG-EM.tar.gz</a> a un directorio accesible en el Gigaset.<br />Se puede usar un l&aacute;piz de memoria o conectar el disco duro a un PC, o por ftp, scp...</li>
<li>Conectar por telnet con el VDR donde se quiera instalar Samba.</li>
<li>Desde el directorio donde est&aacute; el archivo descargado, ejecutar la instrucci&oacute;n:<br />&nbsp;&nbsp;&nbsp;&nbsp; tar -xvf samba-VDR-NG-EM.tar.gz -C /etc samba</li>
<li>Despu&eacute;s ejecutar:<br />&nbsp;&nbsp;&nbsp;&nbsp; /etc/samba/install</li>
<li>Confirmar en la configuraci&oacute;n del firmware que los servicios inet est&aacute;n activados:<br />&nbsp;&nbsp;&nbsp;&nbsp; Configuraci&oacute;n/Configuraci&oacute;n Firmware/Servicios --&gt; Iniciar servicio inetd: s&iacute;</li>
<li>Corfirmar que la configuraci&oacute;n de red es correcta para que el Giga se vea en nuestra red local:<br />&nbsp;&nbsp;&nbsp;&nbsp; Configuraci&oacute;n/Configuraci&oacute;n Firmware/Configuraci&oacute;n de red</li>
<li>Reiniciar el Gigaset.</li>
</ol>
<p>Siguiendo uno a uno los pasos anteriores y tras reiniciar el Gigaset nuestro Gigaset, si navegamos desde cualquier ordenador por nuestra red, observaremos que aparece un nuevo equipo denominado "m7x0" y si entramos dentro del mismo, nos aparecen una serie de carpetas compartidas:</p>
<ul>
<li>La carpeta "media", es el acceso directo al los discos duros conectados al VDR.</li>
<li>La carpeta "Root", es el acceso directo al contenido interno de nuestro Giga.</li>
</ul>
<p><span style="font-size: small;"><strong>Conectar dos VDR's</strong></span></p>
<ol>
<li>Para poder acceder a los contenidos de un Giga desde otro o desde un ordenador, en primer lugar tendremos que editar el fichero de configuraci&oacute;n de al menos uno de ellos para as&iacute; cambiar el nombre de red del mismo, y as&iacute; poder saber a que equipo estamos enlazando. LLamemos "remoto" al equipo en el que vamos a cambiar la configuraci&oacute;n, y "local" al que no.<br />Por telnet o fpt, editamos el fichero "/etc/samba/smb.conf" del giga remoto y modificamos el par&aacute;metro:<br />&nbsp;&nbsp;&nbsp;&nbsp; netbios name=Gigaremoto</li>
<li>Aunque por defecto ya hay dos carpetas compartidas en el remoto, vamos a compartir expresamente la carpeta de grabaciones para luego poder acceder y montar esa misma carpeta en el Giga local. Hay que tener en cuenta que esa carpeta de grabaciones es suficiente con que sea la primera de ellas ya que es la que se utilizar&aacute; para realizar las reproducciones desde el giga local.<br />Para ello, igual que antes, desde telnet o ftp editamos el fichero "/etc/samba/smb.conf" y a&ntilde;adimos:<br />&nbsp;&nbsp;&nbsp;&nbsp; [GrabacionesGigaRemoto]<br />&nbsp;&nbsp;&nbsp;&nbsp; path=/var/media/carpetaDeGrabacionesGigaRemoto<br />&nbsp;&nbsp;&nbsp;&nbsp; comment=Carpeta1<br />&nbsp;&nbsp;&nbsp;&nbsp; writable=yes<br />&nbsp;&nbsp;&nbsp;&nbsp; printable=no<br />&nbsp;&nbsp;&nbsp;&nbsp; browseable=yes<br />&nbsp;&nbsp;&nbsp;&nbsp; public=yes<br />Donde "carpetaDeGrabacionesGigaRemoto" es la carpeta principal de grabaciones del giga remoto, y "GrabacionesGigaRemoto" es el nombre que va a recibir el recurso compartido.</li>
<li>En el giga local, hay que crear una carpeta, dentro de la carpeta primaria de grabaciones, que se utilizar&aacute; para montar la carpeta compartida del giga remoto. En esta carpeta tiene que haber como m&iacute;nimo un fichero, aunque sea de tama&ntilde;o nulo, para evitar que al apagar y encender de nuevo el giga, borre autom&aacute;ticamente la misma.<br />Para hacer esto, conectamos por telnet al giga local, y creamos la carpeta donde montaremos todo el contenido del giga remoto, con la orden:<br />&nbsp;&nbsp;&nbsp;&nbsp; mkdir /media/carpetaDeGrabacionesGigalocal/Grabacionesremotas<br />Como se ha indicado, en esta carpeta ha de existir como m&iacute;nimo un archivo, que puede no tener contenido alguno. Para crearlo ejecutamos:<br />&nbsp;&nbsp;&nbsp;&nbsp; touch /media/carpetaDeGrabacionesGigalocal/Grabacionesremotas/noborrar</li>
<li>A partir de aqu&iacute; tenemos dos opciones para conectar el giga local a la carpeta de grabaciones del giga remoto:<br /> 
<ul>
<li>Conectarlo temporalmente para la sesi&oacute;n abierta: Para realizarlo, desde el giga local y conectados por telnet ejecutamos la instrucci&oacute;n:<br />&nbsp;&nbsp;&nbsp;&nbsp; mount -t cifs '\\IP_giga_remoto\GrabacionesGigaRemoto'&nbsp;/media/carpetaDeGrabacionesGigalocal/Grabacionesremotas -o user=root,pass=password_giga_remoto</li>
<li>Conectarlo permanentemente para que monte la carpeta del giga remota al arrancar el ordenador: Para hacerlo &uacute;nicamente hay que conectarse por telnet &oacute; ftp al giga local y modificar el contenido del fichero /etc/fstab y a&ntilde;adir la l&iacute;nea:<br />&nbsp;&nbsp;&nbsp;&nbsp; \\\\IP_giga_remoto\\GrabacionesGigaRemoto 	/var/media/carpetaDeGrabacionesGigalocal/Grabacionesremotas 	cifs 	user=root,pass=password_giga_remoto	0	0<br /><br />Este &uacute;ltimo punto, de la conexi&oacute;n permanente, a mi particularmente no me ha funcionado, aunque ha habido usuarios a los que les funciona correctamente, por lo que si alguno de los usuarios de este procedimiento lee este contenido, lo ha probado y le funciona, ser&iacute;a interesante que borrase este p&aacute;rrafo y modificase el contenido del mismo que pueda ser incorrecto.</li>
</ul>
</li>
</ol>
<p>&nbsp; <span style="font-size: small;"><strong>Rendimiento del VDR con Samba instalado.</strong></span></p>
<p>&nbsp;</p>
<ol> </ol>
<p>&nbsp;</p>