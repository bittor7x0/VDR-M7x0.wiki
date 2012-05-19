
      
      <p>Dado que es un tema que considero de importancia, para que no se pierda el contenido del trabajo de Posix con Samba entre los contenidos del foro, voy a dejar reflejado la forma de conectar los gigas con VDR en una red, tal y como se indicó en el post correspondiente.</p>
<p>Samba es una utilidad de linux, que permite la conexión por red de los ordenadores donde está instalado, de forma que puedan ser accesibles tanto desde ordenadores con linux, como desde ordenadores con windows.</p>
<p><span style="font-size: small;"><strong>¿Para qué?</strong></span></p>
<p>Las utilidades de la conexión por red son entre otras:</p>
<p style="padding-left: 30px;">- Acceso al contenido del VDR y a los discos duros conectados al mismo, de forma transparente en nuestra red local.</p>
<p style="padding-left: 30px;">- Acceso desde un VDR a otro para poder reproducir grabaciones. Al tratarlas como grabaciones locales también se podrán borrar, renombrar (con la tecla del núm. 8) y todas las operaciones admitidas desde el menú de grabaciones.</p>
<p><span style="font-size: small;"><strong>Instalación de Samba.</strong></span></p>
<ol>
<li>Copiar <a href="http://www.assembla.com/spaces/VDR-M7x0/documents/dNZFQ0OD4r4zVkacwqjQWU/download/dNZFQ0OD4r4zVkacwqjQWU">samba-VDR-NG-EM-0.7.tar.gz</a> a un directorio accesible en el Gigaset.<br>Se puede usar un lápiz de memoria o conectar el disco duro a un PC, o por ftp, scp...<br><span style="color: #ffffff;">.</span></li>
<li>Conectar por telnet con el VDR donde se quiera instalar Samba.<br>.</li>
<li>Desde el directorio donde está el archivo descargado, ejecutar la instrucción:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; tar -xvf samba-VDR-NG-EM-0.7.tar.gz -C /etc samba<br><span style="color: #ffffff;">.</span></li>
<li>Después ejecutar:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; /etc/samba/install<br><span style="color: #ffffff;">.</span></li>
<li>Confirmar en la configuración del firmware que los servicios inet están activados:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; Configuración/Configuración Firmware/Servicios --&gt; Iniciar servicio inetd: sí<br><span style="color: #ffffff;">.</span></li>
<li>Corfirmar que la configuración de red es correcta para que el Giga se vea en nuestra red local:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; Configuración/Configuración Firmware/Configuración de red<br><span style="color: #ffffff;"><span style="background-color: #ffffff;">.</span></span></li>
<li>Reiniciar el Gigaset.</li>
</ol>
<p>Siguiendo uno a uno los pasos anteriores y tras reiniciar el Gigaset, si navegamos desde cualquier ordenador por nuestra red, observaremos que aparece un nuevo equipo denominado "m7x0" y si entramos dentro del mismo, nos aparecen una serie de carpetas compartidas:</p>
<ul>
<li>La carpeta "media", es el acceso directo al los discos duros conectados al VDR.</li>
<li>La carpeta "Root", es el acceso directo al contenido interno de nuestro Giga.</li>
</ul>
<p><span style="font-size: small;"><strong>Conectar dos VDR's</strong></span></p>
<ol>
<li>Para poder acceder a los contenidos de un Giga desde otro o desde un ordenador, en primer lugar, tendremos que editar el fichero de configuración de al menos uno de ellos para así cambiar el nombre de red del mismo. De esta forma se podrá saber el equipo con el que estamos enlazando. Llamemos "remoto" al equipo en el que vamos a cambiar la configuración, y "local" al que no.<br><br>Por telnet o fpt, editamos el fichero "/etc/samba/smb.conf" del giga remoto y modificamos el parámetro:<br><span style="color: #ffffff;">.</span><br>&nbsp;&nbsp;&nbsp;&nbsp; netbios name=Gigaremoto<br><span style="color: #ffffff;">.</span><br>Donde "Gigaremoto" será el nombre que le queramos dar al mismo.<br><span style="color: #ffffff;">.</span></li>
<li>Aunque por defecto ya hay dos carpetas compartidas en el remoto, vamos a compartir expresamente la carpeta de grabaciones para luego poder acceder y montar esa misma carpeta en el Giga local. Es suficiente con que sea la primera de ellas ya que es la que se utilizará para realizar las reproducciones desde el giga local y la que tiene los accesos directos al resto de particiones del disco en el giga remoto.<br><br>Para ello, al igual que antes, desde telnet o ftp editamos el fichero "/etc/samba/smb.conf" y añadimos:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; [GrabacionesGigaRemoto]<br>&nbsp;&nbsp;&nbsp;&nbsp; path=/var/media/carpetaDeGrabacionesGigaRemoto<br>&nbsp;&nbsp;&nbsp;&nbsp; comment=Carpeta1<br>&nbsp;&nbsp;&nbsp;&nbsp; writable=yes<br>&nbsp;&nbsp;&nbsp;&nbsp; printable=no<br>&nbsp;&nbsp;&nbsp;&nbsp; browseable=yes<br>&nbsp;&nbsp;&nbsp;&nbsp; public=yes<br><br>Donde "carpetaDeGrabacionesGigaRemoto" es la carpeta principal de grabaciones del giga remoto, y "GrabacionesGigaRemoto" es el nombre que va a recibir el recurso compartido.<br><span style="color: #ffffff;">.</span></li>
<li>En el giga local, hay que crear una carpeta, dentro de la carpeta primaria de grabaciones, que se utilizará para montar la carpeta compartida del giga remoto. En esta carpeta tiene que haber como mínimo un fichero, aunque sea de tamaño nulo, para evitar que al apagar y encender de nuevo el giga, borre automáticamente la misma, puesto que se suele hacer un borrado automático de las carpetas vacías.<br><br>Para hacer esto, conectamos por telnet al giga local, y creamos la carpeta donde montaremos todo el contenido del giga remoto, con la orden:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; mkdir /media/carpetaDeGrabacionesGigalocal/Grabacionesremotas<br><span style="color: #ffffff;">.</span><br>Siendo "carpetaDeGrabacionesGigalocal" la carpeta principal de grabaciones del mismo, y "Grabacionesremotas" el directorio del giga local donde se montará la carpeta de grabaciones del giga remoto.<br><span style="color: #ffffff;">.</span><br>Como se ha indicado, en esta carpeta ha de existir como mínimo un archivo, que puede no tener contenido alguno. Para crearlo ejecutamos:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; touch /media/carpetaDeGrabacionesGigalocal/Grabacionesremotas/noborrar<br><span style="color: #ffffff;">.</span></li>
<li>A partir de aquí tenemos dos opciones para conectar el giga local a la carpeta de grabaciones del giga remoto:<br><br> 
<ul>
</ul>
<ol>
<li>Conectarlo temporalmente para la sesión abierta:<br>Para realizarlo, desde el giga local y conectados por telnet ejecutamos la instrucción:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; mount -t cifs '\\IP_giga_remoto\GrabacionesGigaRemoto'&nbsp;/media/carpetaDeGrabacionesGigalocal/Grabacionesremotas -o user=root,pass=password_giga_remoto<br><br>Después de haber montado hay que decirle al VDR que vuelva a cargar completamente la carpeta de grabaciones, para que nos aparezcan las del giga remoto. Para ello ejecutamos:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; touch /var/media/carpetaDeGrabacionesGigalocal/.update<br><span style="color: #ffffff;">.</span></li>
<li>Conectarlo permanentemente para que monte la carpeta del giga remoto al arrancar el ordenador:<br>Para hacerlo únicamente hay que conectarse por telnet ó ftp al giga local y modificar el contenido del fichero /etc/fstab y añadir la línea:<br><br>&nbsp;&nbsp;&nbsp;&nbsp; \\\\IP_giga_remoto\\GrabacionesGigaRemoto 	/var/media/carpetaDeGrabacionesGigalocal/Grabacionesremotas 	cifs 	user=root,pass=password_giga_remoto	0	0<br><br>Este último punto de la conexión permanente, a mi particularmente no me ha funcionado, aunque ha habido usuarios a los que les funciona correctamente, por lo que si alguno de los afortunados lee este contenido, lo ha probado y le funciona, sería interesante que borrase este párrafo y modificase el contenido del mismo que pueda ser incorrecto.<span style="color: #ffffff;">d</span></li>
</ol> 
<ul>
</ul>
</li>
</ol>
<p><span style="font-size: small;"><strong>Rendimiento del VDR con Samba instalado.</strong></span></p>
<p>Una de las cosas que nos podrían preocupar cuando se instala samba en el VDR, es si esto puede afectar al rendimiento de nuestro equipo a la hora de realizar varias grabaciones a la vez.</p>
<p>El responsable de que arranque Samba cuando se recibe alguna petición es "inetd", como Samba permanece inactivo siempre que no haya ninguna solicitud de acceso, el rendimiento de nuestro VDR no va a verse afectado simplemente por el hecho de tener Samba instalado. Únicamente se vería afectado si nos conectamos para operar por red con el Giga, pero claro, también afectará si nos conectamos por ftp o si hacemos cualquier otra operación, por lo que, el tema del rendimiento a causa de Samba, no parece algo de lo que haya que preocuparse.</p>
<p>Para reducir todavía más el consumo de recursos de Samba, si queremos que nuestro Giga esté conectado en red, pero no aparezca como equipo en el explorador de red de nuestro sistema operativo, podemos comentar una de las líneas del archivo "/etc/inetd.conf". La línea se comenta añadiendo el símbolo "#" delante de la misma, así que, conectamos por telnet o ftp, y modificamos la línea correspondiente quedando como se indica a continuación:</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp; #netbios-ns dgram udp wait root /etc/samba/nmbd nmbd</p>
<p>En este caso, Samba únicamente consumirá memoria cuando haya algún cliente conectado. Nuestro equipo no será visible en red, pero si que será accesible conociendo la dirección IP del mismo.</p>
<p><span style="font-size: small;"><strong>Redes inalámbricas</strong></span></p>
<p>Cuando nuestra red local cuenta con dispositivos inalámbricos, el problema que podemos tener al intentar reproducir las grabaciones del giga remoto en el local es, que si el nivel de señal no es suficiente, podamos ver la reproducción a saltos. Esto lógicamente no ocurrirá si nuestra red es cableada, pero no muchos pueden disponer de ese recurso en su propia casa.</p>
<p>Para mejorar la transmisión de datos entre los puntos de acceso inalámbrico (caso de que estén lejos entre sí y la conexión sea mejorable), se pueden seguir los siguientes consejos:</p>
<ul>
<li>Activar exclusivamente 2.4G desactivando la opción 2.4B. Esto solo se puede hacer si no tienes ningún dispositivo de los antiguos (2.4B a 11Mbps)</li>
</ul>
<ul>
<li>Fijar el bitrate a 48Mbps. Cuando aumenta el tráfico, se producen colisiones que se intentan solventar renegociando el bitrate entre los dispositivos. Perdemos la opción de 54Mbps pero evitamos un corte con cada negociación.</li>
</ul>
<ul>
<li>Posicionar las antenas adecuadamente. Muchas veces, mover el router 10 centímetros a la derecha o a la izquierda mejora sensiblemente la calidad.Una forma muy sencilla de evitar los saltos en la inalámbrica que acabo de probar.</li>
</ul>
<p>Una forma sencilla, de reproducir una carpeta del giga remoto sin que nos aparezcan saltos en la reproducción, es la siguiente:</p>
<p style="text-align: justify;">Primero conectamos los dos gigas por red, montamos la carpeta de grabaciones del giga remoto, tal y como está explicado anteriormente, y una vez montado, con el filebrowser, copiamos la carpeta que queremos reproducir en nuestra carpeta principal de grabaciones del giga local.</p>
<p>Lo dejamos un rato, al menos hasta que haya copiado el primer fichero de grabación 001.vdr y los ficheros index.vdr, info.vdr y resume.vdr.<br>Una vez tengamos esos primeros ficheros, ejecutamos por telnet sobre el giga local un:</p>
<p>touch /media/vdr1/.update</p>
<p>Con esto ya podremos ver en nuestra carpeta de grabaciones local la carpeta de grabaciones que estamos copiando y ya podemos empezar a reproducir. Como a medida que estemos reproduciendo se estarán copiando el resto de ficheros, "teóricamente" podremos ver todo sin saltos aunque tengamos una inalámbrica no muy buena.</p>
<p>De todos modos siempre habrá que dejar suficiente margen de tiempo como para que no comience la reproducción del fichero que esté copiando en ese momento, sobre todo si vamos a saltar los anuncios.</p>
<p>En la prueba que he hecho en mi red, más o menos la velocidad de copiado es parecida a la de reproducción, por lo que si la grabación es de 2 horas, más o menos es lo que tardará en copiarse. Cada uno puede comprobar como va en su propia red para saber el margen de ficheros vdr que tiene que dejar antes de empezar a reproducir la grabación.</p>
<ul>
</ul>
<p>Lógicamente después de terminar de ver esta grabación habrá que borrarla tanto del giga local como del remoto.</p>
<p>Espero que el manual pueda servir de ayuda. Mi agradecimiento a Posix por el trabajo realizado en la implementación de Samba y en la resolución de todas mis dudas, cuyas contestaciones están transcritas a mi manera en este manual.</p>
<p>&nbsp;</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General" title="Wiki - Indice General">Wiki - Indice General</a></p>
<p>&nbsp;</p>
    
    