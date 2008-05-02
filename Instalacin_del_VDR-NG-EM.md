<p><b>Versi&oacute;n RootFS</b>: <a href="http://www.todopvr.com/foro/viewtopic.php?f=54&amp;t=5106">Manual realizado por GenaroL que sigue siendo v&aacute;lido para &eacute;sta versi&oacute;n</a> (requiere registro).</p>
<p><b><br />
Versi&oacute;n Firmware</b>: El firmware puede generarse de dos formas distintas seg&uacute;n el sistema operativo que usemos.</p>
<p><u>Windows</u>: Antes de nada, dar las gracias a gambler del foro <a href="http://www.open7x0.org/arena">open7x0.org</a> que nos ha dado permiso para re-distribuir los binarios de su builder en esta versi&oacute;n bajo la <a href="http://en.wikipedia.org/wiki/ISC_license">licencia ICS</a>.<br />
<br />
Simplemente hay que ejecutar el bat incluido en el zip del builder y contestar varias preguntas para configurar el firmware y al final tendremos un firmware listo para instalar.<br />
<br />
<u>Linux</u>: Para generar el firmware es necesario compilarlo y los comandos a ejecutar son<br />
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