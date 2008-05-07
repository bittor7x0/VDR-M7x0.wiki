<p><b>Versi&oacute;n RootFS</b>: <a href="http://www.todopvr.com/foro/viewtopic.php?f=54&amp;t=5106">Manual realizado por GenaroL que sigue siendo v&aacute;lido para &eacute;sta versi&oacute;n</a> (requiere registro).</p>
<p><b><br />
Versi&oacute;n Firmware</b>: El firmware puede generarse de dos formas distintas seg&uacute;n el sistema operativo que usemos.</p>
<p><span style="color: rgb(128, 0, 0);"><u>Windows</u></span>: Antes de nada, dar las gracias a gambler del foro <a href="http://www.open7x0.org/arena">open7x0.org</a> que nos ha dado permiso para re-distribuir los binarios de su builder en esta versi&oacute;n bajo la <a href="http://en.wikipedia.org/wiki/ISC_license">licencia ISC</a>.<br />
<br />
1. Descargar los ficheros:<br />
<br />
* El instalador para windows <a href="http://www.assembla.com/spaces/files/duJCj4MTur3kiaabIlDkbG">FW_VDR-NG-EM_Builder.zip</a><br />
* Los logos del skin enigma para las cadenas espa&ntilde;olas, <a href="http://www.assembla.com/spaces/files/duJCj4MTur3kiaabIlDkbG">Logos_Skin_Enigma_(v0.x).rar</a><br />
<br />
2. Descomprimir FW_VDR-NG-EM_Builder.zip en una carpeta<br />
<br />
3. Ejecutar el archivo .bat m7x0-vdr-EM-fwbuilder-0.0.5.bat<br />
<br />
4. Responder a las preguntas que realiza:<br />
.<br />
Choose firmware type.<br />
Firmware type (1=ofi 2=wsw):2 (en este caso yo he puesto 2, para instalar desde el men&uacute; de los cuatro enchufazos)<br />
Choose version type.<br />
Version type (1=pro 2=lite):<br />
Download orig firmware.<br />
...... Con ello comienza la descarga del firmware, y vienen m&aacute;s preguntas:<br />
Basic configuration.<br />
En el caso de haber seleccionado la versi&oacute;n pro, hace varias preguntas relacionadas con la configuraci&oacute;n de red:<br />
Use DHCP (Y / N): responder seg&uacute;n sea el caso<br />
... m&aacute;s preguntas seg&uacute;n el caso<br />
Set video dir<br />
/var/media/:disk-volume-0 (en mi caso, el nombre que le asigna al disco duro es disk-volume-0, no s&eacute; si es as&iacute; en general o no). No obstante, una vez est&aacute; instalado se puede revisar este par&aacute;metro)<br />
<br />
5. Despu&eacute;s aparece el mensaje<br />
<br />
Now, you have the time to edit additional files in:<br />
temp/rootfs_dir_m740_pro/etc  (o temp/rootfs_dir_m740_lite/etc si has seleccionado la versi&oacute;n lite)<br />
Please use a unix compatible editor, don't use notepad!<br />
<br />
Este es el momento en el que pod&eacute;is utilizar para modificar algunas cosas de la configuraci&oacute;n. No obstante, el firm es tan completo, que no es necesario realizar ninguna acci&oacute;n en este punto. De hecho, contiene un <a href="http://www.assembla.com/wiki/show/VDR-M7x0/Plugins_para_el_VDR-NG-EM">plugin de setup</a> que permite configurar todos los par&aacute;metros del firmware VDR a traves de men&uacute;s en pantalla.<br />
Sin embargo, yo tengo debilidad en disponer de los logos de las cadenas en el skin enigmaNG. Para ello, basta con descomprimir el contenido del archivo Logos_Skin_Enigma en la carpeta  /etc/vdr/plugins/skinenigmang/. Se crear&aacute; una carpeta denominada hqlogos/ con los logos de las cadenas nacionales.<br />
<br />
6. En el caso de que dispongas de una versi&oacute;n anterior de vdr, en este momento puedes copiar los ficheros channels.conf y timers.conf que se encuentran en tu gigaset en la carpeta /etc/vdr/ (para ello necesitas tener conectado el giga a la red, y disponer de un cliente ftp para windows, como por ejemplo <a href="http://filezilla-project.org/">FileZilla</a>) a la carpeta temp/rootfs_dir_m740_pro/etc/vdr. Con ello, mantendr&aacute;s la configuraci&oacute;n de canales que ten&iacute;as, y las grabaciones programadas.<br />
No obstante, el VDR-NG-EM dispone de una selecci&oacute;n de canales ya &quot;pre-sintonizados&quot; para varias zonas geogr&aacute;ficas.<br />
<br />
7. <u>Instalaci&oacute;n del firmware en un M750 T EPG</u><br />
Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo<br />
temp/rootfs_dir_m740_pro/etc/rc.conf (o temp/rootfs_dir_m740_lite/etc/rc.conf para la versi&oacute;n lite)<br />
y eliminar el texto check-flash.<br />
Un ejemplo de c&oacute;mo est&aacute; por defecto:<br />
pic_tool_flags=&quot;-s time pictosys reset-boot check-flash led middle off&quot;<br />
y c&oacute;mo tiene que quedar:<br />
pic_tool_flags=&quot;-s time pictosys reset-boot led middle off&quot;<br />
<br />
8. Ahora tienes que volver al instalador, pulsar una tecla, y te crear&aacute; el fichero vdr-fw-m740.wsw, listo para instalar mediante el men&uacute; de los 4 enchufazos. Cuando lo instales, en primer lugar, realiza un Factory Reset, y despu&eacute;s instala el fw.<br />
<br />
9. Si has instalados los logos de las cadenas del Skin EnigmaNG, para activarlos tienes que ir a Men&uacute; -&gt; Configuraci&oacute;n -&gt; Plugins -&gt; Skinenigma -&gt; Logos y s&iacute;mbolos -&gt; y estableces el valor &quot;Si&quot; en Mostrar S&iacute;mbolos y Mostrar logos de los canales.<br />
<br />
<span style="color: rgb(128, 0, 0);"><u>Linux</u></span>: Para generar el firmware es necesario compilarlo y los comandos a ejecutar son<br />
svn checkout -q http://svn2.assembla.com/svn/VDR-M7x0/stable ./VDR-NG-EM<br />
cd ./VDR-NG-EM<br />
./make-fw<br />
cd VDR-NG-FW <br />
make<br />
<br />
Si queremos compilar la versi&oacute;n de desarrollo, simplemente hay que cambiar el par&aacute;metro svn y bajarse la rama unstable:<br />
svn checkout -q http://svn2.assembla.com/svn/VDR-M7x0/unstable ./VDR-NG-EM<br />
<br />
Para generar una versi&oacute;n Lite, antes de ejecutar el script make-fw hay que editar ese archivo y establecer el parametro vdr_version a lite en lugar de pro:<br />
<i>vdr_version=&quot;lite&quot;<br />
</i><br />
El script make-fw prepara el entorno de desarrollo alem&aacute;n pero con todos los a&ntilde;adidos de la Edici&oacute;n Mejorada, as&iacute; que antes de ejecutar el make de compilaci&oacute;n podemos cambiar el .config y dem&aacute;s configuraciones.</p>