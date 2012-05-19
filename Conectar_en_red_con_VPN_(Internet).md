
      <p>La red privada virtual (VPN, Virtual Private Network) entre otras cosas, se usa para poder conectarse desde internet a la red de nuestro giga (que hará de servidor VPN) y por lo tanto a cualquier ordenador con carpetas compartidas de la red local en la que está ubicado. La navegación por la red es totalmente transparente, igual que si estuviésemos ubicados en la red original.</p>
<p><span style="font-size: large;">Configurar el Giga.</span></p>
<p style="padding-left: 30px;"><strong>1.- </strong>Para poder instalar VPN, hay que preparar el firmware del VDR&nbsp; durante el proceso de generación del mismo. Justo antes de compilar el firm con la instrucción "make", tendremos que editar dos ficheros de configuración:</p>
<p style="padding-left: 60px;"><strong><span style="color: #ffffff;">.</span>- Fichero 1.-</strong> Editamos: "<span style="color: #0000ff;">.config</span>"</p>
<p style="padding-left: 60px;">En este archivo modificamos las siguientes líneas (<span style="background-color: #ffff99;">dejando espacios a los lados del "="</span>):</p>
<table style="background-color: #ffffff; width: 655px; height: 69px; border: #f82d06 0pt solid;" border="0">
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
<p>&nbsp;</p>
<p style="padding-left: 60px;"><strong>- Fichero 2.</strong>- Editamos: "<span style="color: #0000ff;">configs/siemens-linux-kernel/m740.config</span>" (ó <span style="color: #0000ff;">m750s.config</span>&nbsp;si nuestro equipo es un M750S).</p>
<p style="padding-left: 60px;">En este archivo modificamos las líneas (<span style="background-color: #ffff99;">ATENCIÓN!!! NO DEJANDO espacios a los lados del "="</span>):</p>
<table style="border-color: #ff3300; border-width: 0px;" border="0">
<tbody>
<tr>
<td style="border: 1px solid #ff0000; background-color: #ffff66;"><strong>&nbsp;Valor Original<br></strong></td>
<td style="border: 1px solid #ff0000; background-color: #ffff66;"><strong>&nbsp;Valor Modificado<br></strong></td>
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
<td style="border: 1px solid #ff0000;">#CONFIG_PPP_MPPE is not set <br></td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_PPP_MPPE=m</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_CRYPTO is not set <br></td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_CRYPTO=y</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_CRYPTO_SHA1 is not set</td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_CRYPTO_SHA1=m</td>
</tr>
<tr>
<td style="border: 1px solid #ff0000;">#CONFIG_CRYPTO_ARC4 is not set <br></td>
<td style="border: 1px solid #ff0000;">&nbsp;CONFIG_CRYPTO_ARC4=m</td>
</tr>
</tbody>
</table>
<p style="padding-left: 30px;"><strong>2.-</strong> Mientras dejamos compilando el firmware, en el router hay que redirigir el puerto TCP 1723 a la IP del Gigaset donde instalaremos la VPN.</p>
<p style="padding-left: 30px;"><strong>3.-</strong> Tras haber acabado la compilación, instalamos el firmware que se ha generado, y después de la instalación en nuestro giga, hay que modificar un par de ficheros del mismo:</p>
<p style="padding-left: 60px;"><strong>- Fichero 1:</strong> Editamos "<span style="color: #0000ff;">/etc/ppp/chap-secrets</span>" para cambiar el usuario y el password de acceso VPN por otros más complejos (serán los utilizados para conetar a nuestra VPN).</p>
<p style="padding-left: 60px;"><strong>- Fichero 2:</strong> Editamos "<span style="color: #0000ff;">/etc/ppp/options</span>" para sustituir la IP que aparece en la última línea por la que queremos asignar a la máquina cliente (cuidado con los dos puntos anteriores a la IP, ¡no hay que borrarlos!)</p>
<p style="padding-left: 30px;"><strong>4.-</strong> Reiniciamos el giga para que tome los valores correctos de la nueva configuración.</p>
<p style="padding-left: 30px;">A partir de este momento, únicamente queda conectarse desde cualquier punto externo de internet a nuestra red local.</p>
<p><span style="font-size: large;">Configurar la conexión del ordenador remoto.</span></p>
<p style="padding-left: 30px;"><strong>1.- Conexión desde Windows:</strong></p>
<p style="padding-left: 60px;">Vamos a "Panel de Control/Conexiones de Red" y hacemos doble click en "Asistente para conexión nueva". Hacemos click en siguiente y elegimos "Conectarse a la red de mi lugar de trabajo" y volvemos a hacer click en siguiente. En la ventana nueva que nos aparece, elegimos "Conexión de Red Privada Virtual" y click en siguiente. En el apartado de "Nombre de la organización" ponemos un nombre para nuestra conexión, pulsamos siguiente y elegimos "no usar la conexión inicial".</p>
<p style="padding-left: 60px;">A continuación ya nos empieza a pedir datos concretos para configurar la conexión, el primero es el "Nombre del host o dirección IP", aquí le ponemos la IP del router que da servicio a nuestro giga con VPN , aceptamos dándole a siguiente y luego a finalizar.</p>
<p style="padding-left: 60px;">Para conectar tendremos que pulsar el botón "inicio" de Windows, y seleccionar "Conectar a.../Nuestro_nombre_conexión_VPN".</p>
<p style="padding-left: 60px;">Nos aparece la ventana de conexión, ponemos el usuario y la contraseña en el caso de que no aparezcan, y pulsamos conectar. La configuración de conexión de cifrado por defecto que trae Windows ya debería servir para establecer una conexión correcta, por lo que no habrá que modificar nada con el botón de "propiedades".</p>
<p style="padding-left: 60px;">En el momento en el que la conexión se haya establecido, ya podremos navegar por la red de nuestro giga como si estuviésemos allí mismo.</p>
<p style="padding-left: 30px;"><strong>2.- Conexión desde Linux (Ubuntu):</strong></p>
<p style="padding-left: 60px;">Hay que tener instalado el programa (protocolo) para poder acceder a la VPN del giga. El que he usado en Ubuntu es el "Protocolo de túnel punto a punto (PPTP)". También hay que crear una conexión nueva, por ejemplo desde la "Miniaplicación NetworkManager" que tiene Ubuntu en su barra de tareas.</p>
<p style="padding-left: 60px;">Sobre el icono de la conexión que aparece en la barra de tareas, se pulsa el botón derecho del ratón y se selecciona "Editar Conexiones". Seguidamente se selecciona la pestaña "VPN" y se pulsa el botón añadir. A continuación se selecciona "Protocolo de túnel punto a punto (PPTP)" y se acepta.</p>
<p style="padding-left: 60px;">Sobre la ventana que aparece para configurar, hay que darle un nombre a la conexión, luego marcar la opción "Conectar automáticamente" y en "Pasarela" poner la Ip del router que da servicio a nuestro giga. Se añade también el usuario que hemos configurado anteriormente y la correspondiente contraseña.</p>
<p style="padding-left: 60px;">Pulsamos el botón "Avanzado" en la misma ventana de configuración de la conexión y marcamos todas las casillas del apartado "Seguridad y compresión". Aceptamos todo y ya tendremos la conexión configurada para cuando la queramos usar desde el icono de la barra de tareas de Ubuntu ("Miniaplicación NetworkManager"/Conexiones VPN).</p>
<p style="padding-left: 60px;">El único problema que he tenido con la conexión desde Ubuntu 8.10, es que en la red se ven todos los ordenadores menos el que hace de servidor VPN. La solución pasa por editar la conexión vpn en ubuntu con el botón "editar" para hacer una conexión manual en lugar de automática. Seleccionar la pestaña "ajustes ipv4", en la opción "método", cambiar automático por manual. Pulsar el botón "añadir" y poner en dirección, la ip que da el servidor vpn al conectarse (misma ip que la configurada en "<span style="color: #0000ff;">/etc/ppp/options</span>"), poner la correspondiente máscara de subred y en puerta de enlace, escribir la de la red externa. A funcionar.</p>
<p><span style="font-size: large;">Errores posibles</span></p>
<p style="padding-left: 30px;"><strong>a)</strong> Al intentar la conexión, aparecen en el log más de una línea diciendo "GRE: packet dropped waiting peer". Nuestro router no redirige los paquetes GRE. No conozco ninguna solución.</p>
<p style="padding-left: 30px;"><strong>b)</strong> Al intentar la conexión, aparece una línea diciendo "Could not determine local IP addres". Para resolverlo, añadir en el archivo <span style="color: #0000ff;">/etc/hosts</span> del giga con VPN, una nueva línea con la dirección IP local del Giga y el nombre que tenemos en <span style="color: #0000ff;">/etc/hostname</span>.</p>
<p style="padding-left: 30px;">&nbsp;</p>
<p><a href="/wiki/show/VDR-M7x0/Indice_General" title="Wiki - Indice General">Wiki - Indice General</a></p>
    