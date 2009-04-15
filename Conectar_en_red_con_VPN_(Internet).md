<p>La red privada virtual (VPN, Virtual Private Network) entre otras cosas, se usa para poder conectarse desde internet a la red de nuestro giga (que har&aacute; de servidor VPN) y por lo tanto a cualquier ordenador con carpetas compartidas de la red local en la que est&aacute; ubicado. La navegaci&oacute;n por la red es totalmente transparente, igual que si estuvi&eacute;semos ubicados en la red original.</p>
<p><span style="font-size: large;">Configurar el Giga.</span></p>
<p style="padding-left: 30px;"><strong>1.- </strong>Para poder instalar VPN, hay que preparar el firmware del VDR&nbsp; durante el proceso de generaci&oacute;n del mismo. Justo antes de compilar el firm con la instrucci&oacute;n "make", tendremos que editar dos ficheros de configuraci&oacute;n:</p>
<p style="padding-left: 60px;"><strong><span style="color: #ffffff;">.</span>- Fichero 1.-</strong> Editamos: "<span style="color: #0000ff;">/VDR-NG-EM/VDR-NG-FW/.config</span>"</p>
<p style="padding-left: 60px;">En este archivo modificamos las siguientes l&iacute;neas (<span style="background-color: #ffff99;">dejando espacios a los lados del "="</span>):</p>
<p>
<table style="border: 0pt solid #f82d06; background-color: #ffffff; height: 69px;" border="0" width="655">
<tbody>
<tr>
<td style="border: 1px solid #ff0000; background-color: #ffff66;"><strong>Valor Original</strong></td>
<td style="border: 1px solid #ff0000; background-color: #ffff66;"><strong>Valor Modificado</strong></td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_PPTPD is not set</td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_PPTPD = y</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_PPP is not set</td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_PPP = y</td>
</tr>
</tbody>
</table>
</p>
<p>&nbsp;</p>
<p style="padding-left: 60px;"><strong>- Fichero 2.</strong>- Editamos: "<span style="color: #0000ff;">/VDR-NG-EM/VDR-NG-FW/configs/siemens-linux-kernel/m740.config</span>"   (&oacute; <span style="color: #0000ff;">m750s.config</span>)--&gt; Particularmente editando &uacute;nicamente el m740.config a m&iacute; me ha funcionado.</p>
<p style="padding-left: 60px;">En este archivo modificamos las l&iacute;neas (<span style="background-color: #ffff99;">ATENCI&Oacute;N!!! NO DEJANDO espacios a los lados del "="</span>):</p>
<p>
<table style="border-color: #ff3300; border-width: 0px;" border="0">
<tbody>
<tr>
<td style="border: 1px solid #ff0000; background-color: #ffff66;"><strong>&nbsp;Valor Original<br /></strong></td>
<td style="border: 1px solid #ff0000; background-color: #ffff66;"><strong>&nbsp;Valor Modificado<br /></strong></td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_PPP is not set</td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_PPP=m</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_PPP_ASYNC is not set</td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_PPP_ASYNC=m</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_PPP_DEFLATE is not set</td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_PPP_DEFLATE=m</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_PPP_MPPE is not set <br /></td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_PPP_MPPE=m</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_CRYPTO is not set <br /></td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_CRYPTO=y</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_CRYPTO_SHA1 is not set</td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_CRYPTO_SHA1=m</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_CRYPTO_ARC4 is not set <br /></td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_CRYPTO_ARC4=m</td>
</tr>
</tbody>
</table>
</p>
<p style="padding-left: 30px;"><strong>2.-</strong> Mientras dejamos compilando el firmware, en el router hay que redirigir el puerto TCP 1723 a la IP del Gigaset donde instalaremos la VPN.</p>
<p style="padding-left: 30px;"><strong>3.-</strong> Tras haber acabado la compilaci&oacute;n, instalamos el firmware que se ha generado, y despu&eacute;s de la instalaci&oacute;n en nuestro giga, hay que modificar un par de ficheros del mismo:</p>
<p style="padding-left: 60px;"><strong>- Fichero 1:</strong> Editamos "<span style="color: #0000ff;">/etc/ppp/chap-secrets</span>" para cambiar el usuario y el password de acceso VPN por otros m&aacute;s complejos (ser&aacute;n los utilizados para conetar a nuestra VPN).</p>
<p style="padding-left: 60px;"><strong>- Fichero 2:</strong> Editamos  "<span style="color: #0000ff;">/etc/ppp/options</span>" para sustituir la IP que aparece en la &uacute;ltima l&iacute;nea por la que queremos asignar a la m&aacute;quina cliente (cuidado con los dos puntos anteriores a la IP, &iexcl;no hay que borrarlos!)</p>
<p style="padding-left: 30px;"><strong>4.-</strong> Reiniciamos el giga para que tome los valores correctos de la nueva configuraci&oacute;n.</p>
<p style="padding-left: 30px;">A partir de este momento, &uacute;nicamente queda conectarse desde cualquier punto externo de internet a nuestra red local.</p>
<p><span style="font-size: large;">Configurar la conexi&oacute;n del ordenador remoto.</span></p>
<p style="padding-left: 30px;"><strong>1.- Conexi&oacute;n desde Windows:</strong></p>
<p style="padding-left: 60px;">Vamos a "Panel de Control/Conexiones de Red" y hacemos doble click en "Asistente para conexi&oacute;n nueva". Hacemos click en siguiente y elegimos "Conectarse a la red de mi lugar de trabajo" y volvemos a hacer click en siguiente. En la ventana nueva que nos aparece, elegimos "Conexi&oacute;n de Red Privada Virtual" y click en siguiente. En el apartado de "Nombre de la organizaci&oacute;n" ponemos un nombre para nuestra conexi&oacute;n, pulsamos siguiente y elegimos "no usar la conexi&oacute;n inicial".</p>
<p style="padding-left: 60px;">A continuaci&oacute;n ya nos empieza a pedir datos concretos para configurar la conexi&oacute;n, el primero es el "Nombre del host o direcci&oacute;n IP", aqu&iacute; le ponemos la IP del router que da servicio a nuestro giga con VPN , aceptamos d&aacute;ndole a siguiente y luego a finalizar.</p>
<p style="padding-left: 60px;">Para conectar tendremos que pulsar el bot&oacute;n "inicio" de Windows, y seleccionar "Conectar a.../Nuestro_nombre_conexi&oacute;n_VPN".</p>
<p style="padding-left: 60px;">Nos aparece la ventana de conexi&oacute;n, ponemos el usuario y la contrase&ntilde;a en el caso de que no aparezcan, y pulsamos conectar. La configuraci&oacute;n de conexi&oacute;n de cifrado por defecto que trae Windows ya deber&iacute;a servir para establecer una conexi&oacute;n correcta, por lo que no habr&aacute; que modificar nada con el bot&oacute;n de "propiedades".</p>
<p style="padding-left: 60px;">En el momento en el que la conexi&oacute;n se haya establecido, ya podremos navegar por la red de nuestro giga como si estuvi&eacute;semos all&iacute; mismo.</p>
<p style="padding-left: 30px;"><strong>2.- Conexi&oacute;n desde Linux (Ubuntu):</strong></p>
<p style="padding-left: 60px;">Hay que tener instalado el programa (protocolo) para poder acceder a la VPN del giga. El que he usado en Ubuntu es el "Protocolo de t&uacute;nel punto a punto (PPTP)". Tambi&eacute;n hay que crear una conexi&oacute;n nueva, por ejemplo desde la "Miniaplicaci&oacute;n NetworkManager" que tiene Ubuntu en su barra de tareas.</p>
<p style="padding-left: 60px;">Sobre el icono de la conexi&oacute;n que aparece en la barra de tareas, se pulsa el bot&oacute;n derecho del rat&oacute;n y se selecciona "Editar Conexiones". Seguidamente se selecciona la pesta&ntilde;a "VPN" y se pulsa el bot&oacute;n a&ntilde;adir. A continuaci&oacute;n se selecciona "Protocolo de t&uacute;nel punto a punto (PPTP)" y se acepta.</p>
<p style="padding-left: 60px;">Sobre la ventana que aparece para configurar, hay que darle un nombre a la conexi&oacute;n, luego marcar la opci&oacute;n "Conectar autom&aacute;ticamente" y en "Pasarela" poner la Ip del router que da servicio a nuestro giga. Se a&ntilde;ade tambi&eacute;n el usuario que hemos configurado anteriormente y la correspondiente contrase&ntilde;a.</p>
<p style="padding-left: 60px;">Pulsamos el bot&oacute;n "Avanzado" en la misma ventana de configuraci&oacute;n de la conexi&oacute;n y marcamos todas las casillas del apartado "Seguridad y compresi&oacute;n". Aceptamos todo y ya tendremos la conexi&oacute;n configurada para cuando la queramos usar desde el icono de la barra de tareas de Ubuntu ("Miniaplicaci&oacute;n NetworkManager"/Conexiones VPN).</p>
<p style="padding-left: 60px;">El &uacute;nico problema que he tenido con la conexi&oacute;n desde Ubuntu 8.10, es que en la red se ven todos los ordenadores menos el que hace de servidor VPN. La soluci&oacute;n pasa por editar la conexi&oacute;n vpn en ubuntu con el bot&oacute;n "editar" para hacer una conexi&oacute;n manual en lugar de autom&aacute;tica. Seleccionar la pesta&ntilde;a "ajustes ipv4", en la opci&oacute;n "m&eacute;todo", cambiar autom&aacute;tico por manual. Pulsar el bot&oacute;n "a&ntilde;adir" y poner en direcci&oacute;n, la ip que da el servidor vpn al conectarse (misma ip que la configurada en "<span style="color: #0000ff;">/etc/ppp/options</span>"), poner la correspondiente m&aacute;scara de subred y en puerta de enlace, escribir la de la red externa. A funcionar.</p>
<p><span style="font-size: large;">Errores posibles</span></p>
<p style="padding-left: 30px;"><strong>a)</strong> Al intentar la conexi&oacute;n, aparecen en el log m&aacute;s de una l&iacute;nea diciendo "GRE: packet dropped waiting peer". Nuestro router no redirige los paquetes GRE. No conozco ninguna soluci&oacute;n.</p>
<p style="padding-left: 30px;"><strong>b)</strong> Al intentar la conexi&oacute;n, aparece una l&iacute;nea diciendo "Could not determine local IP addres". Para resolverlo, a&ntilde;adir en el archivo <span style="color: #0000ff;">/etc/hosts</span> del giga con VPN, una nueva l&iacute;nea con la direcci&oacute;n IP local del Giga y el nombre que tenemos en <span style="color: #0000ff;">/etc/hostname</span>.</p>
<p style="padding-left: 30px;">&nbsp;</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General" title="Wiki - Indice General">Wiki - Indice General</a></p>