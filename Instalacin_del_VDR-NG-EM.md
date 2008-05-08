<p>El firmware puede generarse de dos formas distintas según el sistema operativo que usemos.</p>
<p><span style="color: rgb(128, 0, 0);"><u>Windows</u></span>: Antes de nada, dar las gracias a gambler del foro <a href="http://www.open7x0.org/arena">open7x0.org</a> que nos ha dado permiso para re-distribuir los binarios de su builder en esta versión bajo la <a href="http://en.wikipedia.org/wiki/ISC_license">licencia ISC</a>.<br />
<br />
1. Descargar los ficheros:<br />
<br />
* El instalador para windows <a href="http://www.assembla.com/spaces/files/duJCj4MTur3kiaabIlDkbG">FW_VDR-NG-EM_Builder.zip</a><br />
* Los logos del skin enigma para las cadenas españolas, <a href="http://www.assembla.com/spaces/files/duJCj4MTur3kiaabIlDkbG">Logos_Skin_Enigma_(v0.x).rar</a><br />
<br />
2. Descomprimir FW_VDR-NG-EM_Builder.zip en una carpeta<br />
<br />
3. Ejecutar el archivo .bat m7x0-vdr-EM-fwbuilder-0.0.5.bat<br />
<br />
4. Responder a las preguntas que realiza:<br />
.<br />
Choose firmware type.<br />
Firmware type (1=ofi 2=wsw):2 (en este caso yo he puesto 2, para instalar desde el menú de los cuatro enchufazos)<br />
Choose version type.<br />
Version type (1=pro 2=lite):<br />
Download orig firmware.<br />
...... Con ello comienza la descarga del firmware, y vienen más preguntas:<br />
Basic configuration.<br />
En el caso de haber seleccionado la versión pro, hace varias preguntas relacionadas con la configuración de red:<br />
Use DHCP (Y / N): responder según sea el caso<br />
... más preguntas según el caso<br />
Set video dir<br />
/var/media/:disk-volume-0 (en mi caso, el nombre que le asigna al disco duro es disk-volume-0, no sé si es así en general o no). No obstante, una vez está instalado se puede revisar este parámetro)<br />
<br />
5. Después aparece el mensaje<br />
<br />
Now, you have the time to edit additional files in:<br />
temp/rootfs_dir_m740_pro/etc  (o temp/rootfs_dir_m740_lite/etc si has seleccionado la versión lite)<br />
Please use a unix compatible editor, don't use notepad!<br />
<br />
Este es el momento en el que podéis utilizar para modificar algunas cosas de la configuración. No obstante, el firm es tan completo, que no es necesario realizar ninguna acción en este punto. De hecho, contiene un <a href="http://www.assembla.com/wiki/show/VDR-M7x0/Plugins_para_el_VDR-NG-EM">plugin de setup</a> que permite configurar todos los parámetros del firmware VDR a traves de menús en pantalla.<br />
Sin embargo, yo tengo debilidad en disponer de los logos de las cadenas en el skin enigmaNG. Para ello, basta con descomprimir el contenido del archivo Logos_Skin_Enigma en la carpeta  /etc/vdr/plugins/skinenigmang/. Se creará una carpeta denominada hqlogos/ con los logos de las cadenas nacionales.<br />
<br />
6. En el caso de que dispongas de una versión anterior de vdr, en este momento puedes copiar los ficheros channels.conf y timers.conf que se encuentran en tu gigaset en la carpeta /etc/vdr/ (para ello necesitas tener conectado el giga a la red, y disponer de un cliente ftp para windows, como por ejemplo <a href="http://filezilla-project.org/">FileZilla</a>) a la carpeta temp/rootfs_dir_m740_pro/etc/vdr. Con ello, mantendrás la configuración de canales que tenías, y las grabaciones programadas.<br />
No obstante, el VDR-NG-EM dispone de una selección de canales ya "pre-sintonizados" para varias zonas geográficas.<br />
<br />
7. <u>Instalación del firmware en un M750 T EPG</u><br />
Para poder seguir instalando posteriormente versiones para este equipo es necesario editar el archivo<br />
temp/rootfs_dir_m740_pro/etc/rc.conf (o temp/rootfs_dir_m740_lite/etc/rc.conf para la versión lite)<br />
y eliminar el texto check-flash.<br />
Un ejemplo de cómo está por defecto:<br />
pic_tool_flags="-s time pictosys reset-boot check-flash led middle off"<br />
y cómo tiene que quedar:<br />
pic_tool_flags="-s time pictosys reset-boot led middle off"<br />
<br />
8. Ahora tienes que volver al instalador, pulsar una tecla, y te creará el fichero vdr-fw-m740.wsw, listo para instalar mediante el menú de los 4 enchufazos. Cuando lo instales, en primer lugar, realiza un Factory Reset, y después instala el fw.<br />
<br />
9. Si has instalados los logos de las cadenas del Skin EnigmaNG, para activarlos tienes que ir a Menú -> Configuración -> Plugins -> Skinenigma -> Logos y símbolos -> y estableces el valor "Si" en Mostrar Símbolos y Mostrar logos de los canales.<br />
<br />
<span style="color: rgb(128, 0, 0);"><u>Linux</u></span>: Para generar el firmware es necesario compilarlo y los comandos a ejecutar son<br />
svn checkout -q http://svn2.assembla.com/svn/VDR-M7x0/stable ./VDR-NG-EM<br />
cd ./VDR-NG-EM<br />
./make-fw<br />
cd VDR-NG-FW <br />
make<br />
<br />
Si queremos compilar la versión de desarrollo, simplemente hay que cambiar el parámetro svn y bajarse la rama unstable:<br />
svn checkout -q http://svn2.assembla.com/svn/VDR-M7x0/unstable ./VDR-NG-EM<br />
<br />
Para generar una versión Lite, antes de ejecutar el script make-fw hay que editar ese archivo y establecer el parametro vdr_version a lite en lugar de pro:<br />
<i>vdr_version="lite"<br />
</i><br />
El script make-fw prepara el entorno de desarrollo alemán pero con todos los añadidos de la Edición Mejorada, así que antes de ejecutar el make de compilación podemos cambiar el .config y demás configuraciones.</p>