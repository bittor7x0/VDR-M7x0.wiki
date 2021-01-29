<h1>VDRAdmin-AM Conexión segura por internet</h1>
<p><span style="font-size: medium;"><strong>Configurar el acceso de VDRAdmin a traves de internet por conexi&oacute;n segura ssh</strong></span><br>(desde Windows se puede usar el programa Putty.exe para el acceso por ssh)</p>
<p><span style="font-size: large;"><strong>1.- </strong></span>Comenzamos con la configuraci&oacute;n del VDRAdmin: Cuando accedemos desde la red de casa, la direcci&oacute;n ip del VDRAdmin que se introduce es la ip de nuestro VDR, pero para acceder desde fuera, tendremos que configurarlo con la siguiente ip: 127.0.0.1 (localhost para los entendidos). <a href="VDRAdmin-AM" title="Configurar VDRAdmin">(Ver configuraci&oacute;n de VDRAdmin para proceder con el cambio de la misma)</a>.</p>
<p><span style="font-size: large;"><strong>2.a.- <span style="font-size: medium;">(Si nuestro router permite redireccionar a distinto puerto entrada-salida)</span></strong></span> El router de casa lo tendremos que configurar para que alg&uacute;n puerto externo, redirija la informaci&oacute;n al puerto 22 que es el que tiene como escucha el ssh de nuestro VDR. El n&uacute;mero del puerto externo es mejor que no coincida con un n&uacute;mero usado por los servicios del sistema, y a ser posible que tampoco lo usen sniffers, troyanos, virus etc. Aqu&iacute; os dejo un listado de puertos para que elij&aacute;is un n&uacute;mero diferente a los que aparecen en el.</p>
<p><a href="http://www.iana.org/assignments/port-numbers">http://www.iana.org/assignments/port-numbers</a><br><br><em>Hay otras p&aacute;ginas con la misma informaci&oacute;n accesibles googleando un poco.</em></p>
<p>En cuanto a la configuraci&oacute;n del router para hacer el redireccionamiento, tendr&eacute;is que mirar las instrucciones del mismo, pero normalmente se tiene que acceder a las opciones del NAT (Net Adress Translation) del router y redirigir el puerto, por ejemplo, la entrada externa por el puerto 17XXX que se redirija a la ip de nuestro VDR al puerto 22.</p>
<p><span style="font-size: large;"><strong>2.b.-</strong></span> <span style="font-size: medium;"><strong>(Si nuestro router no lo permite) </strong></span>Este punto es &uacute;nicamente necesario si no hemos podido realizar el redireccionamiento como indica en el punto 2.a. puesto que como he podido comprobar con mi propio router, puede que no permita la posibilidad de redireccionar un puerto externo con un determinado n&uacute;mero a otro interno con otro n&uacute;mero de puerto diferente.</p>
<p>De esta manera, en el caso de que tanto externamente como internamente tengamos que configurar el router con el mismo puerto, no hay problema, elegimos el n&uacute;mero deseado (17XXX) y cambiamos las opciones NAT del router. En este caso tendremos tambi&eacute;n que editar el fichero /etc/services y modificar lo n&uacute;meros asociados al ssh. Por defecto est&aacute; el puerto 22 y los tendr&iacute;amos que sustituir por el n&uacute;mero de puerto que hemos elegido (17XXX).</p>
<p>Para que el VDR tome el nuevo puerto, l&oacute;gicamente, hay que reiniciarlo.</p>
<p><span style="font-size: large;"><strong>3.-</strong></span> Antes de acceder con vdradmin, necesitamos hacer una conexi&oacute;n segura por ssh con la siguiente instrucci&oacute;n en linux (m&aacute;s abajo est&aacute; el procedimiento para Mico-soft Windows):</p>

```
ssh -p puertoacceso -l root -L 127.0.0.1:2001:127.0.0.1:2001 direccionipdeaccesoalVDRporinternetroutercasa
```


<p>Nos pedir&aacute; la contrase&ntilde;a de administrador, se la introducimos y le damos a enter.</p>
<p>Donde, puertoacceso ser&aacute; el 17XXX que hayamos configurado y que el router redirigir&aacute; al 22 del VDR o al que hayamos definido en /etc/services. direccionipdeaccesoalVDRporinternetroutercasa ser&aacute; la ip externa que tiene asignada el router de nuestra casa.</p>
<p>Desde windows se puede usar el programa putty.exe (lo descargamos por internet), configurando la conexi&oacute;n como ssh, en hostname poner direccionipdeaccesoalVDRporinternetroutercasa y en port poner el puertoacceso (17XXX). En el men&uacute; category de la izquierda, elegir y desplegar ssh y luego tunnels y dentro de la ventana que aparece, en source port poner 2001 y en destination escribir 127.0.0.1:2001 . A continuaci&oacute;n pulsar el bot&oacute;n add. Con esto veremos en la ventana forwarded ports algo as&iacute; como "L2001 127.0.0.1:2001". Pulsamos el bot&oacute;n OPEN para conectar, y nos pedir&aacute; la contrase&ntilde;a de root de nuestro VDR cuando acceda al mismo.</p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM-SSH_01.gif" border="0" /></p>
<p><img src="https://raw.githubusercontent.com/wiki/bittor7x0/VDR-M7x0/images/VDRAdmin-AM-SSH_02.gif" border="0" /></p>
<p>Como es interesante haber cambiado la contrase&ntilde;a de root antes de dejar los puertos abiertos del VDR y accesibles por internet os indico como hacerlo en este punto:</p>
<p><span style="font-size: large;"><strong>3.a.- </strong></span>Para cambiar la contrase&ntilde;a de root del VDR, podemos acceder por telnet y escribir:</p>

```
passwd root
```

<p>Y nos pedir&aacute; dos veces la nueva contrase&ntilde;a de root.</p>
<p><span style="font-size: large;"><strong>3.b.-</strong></span> Tambi&eacute;n es interesante haber eliminado el usuario ftp que tiene por defecto el VDR, para hacerlo editamos el archivo /etc/passwd y eliminamos la linea del usuario "ftp".</p>
<p><span style="font-size: large;"><strong>4.- </strong></span>Ya podemos acceder con VDRAdmin a nuestro VDR escribiendo en nuestro navegador de internet:</p>
<p><a href="http://localhost:8001/">http://localhost:8001/</a></p>
<p>No es necesario que pongamos la ip de internet de nuestro router ya que como bien indicaba Posix, mediante la conexi&oacute;n ssh que se ha realizado en el punto 3, el protocolo del ssh redirige la informaci&oacute;n del puerto 2001 desde nuestra ip hasta el VDR. Tampoco es necesario modificar ning&uacute;n fichero interno del VDR ya que con la instrucci&oacute;n ssh de conexi&oacute;n indicada, se supone que todo funciona correctamente sin mayor complicaci&oacute;n (como mucho, ya se ha visto que hay que modificar el /etc/services).</p>
