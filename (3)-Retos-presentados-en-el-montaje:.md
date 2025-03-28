El primer reto se presentó cuando se estaban configurando las VLANs y el servicio DHCP. Cuando solo se habían hecho las VLANs para probar que funcionaran se usaron IPs estáticos y no funcionaba el mandar paquetes, pero esto era a causa de que no se había configurado el default gateway. Cuando se puso el servidor DHCP tampoco funcionaba, pero esto es porque no se había configurado el router para que pudiera direccionar las solicitudes DHCP al servidor, esto se realizó con el comando: “ip helper-address [direccion ip del servidor]”. 

Otro de los retos que aparecieron fue cuando realizamos el comando telnet y no podíamos entrar a el modo privilegiado, entonces tuvimos que volver a cada dispositivo que le configuramos el comando telnet y escribimos los siguientes comandos para poder usar el modo privilegiado remotamente: 

SW1>enable 

SW1#config terminal 

SW1(config)#enable secret cisco123 

SW1(config)#exit 

SW1#write memory 

Ya con eso pudimos usar el modo privilegiado remotamente ya que antes nos pedía la contraseña y no estaba configurada 