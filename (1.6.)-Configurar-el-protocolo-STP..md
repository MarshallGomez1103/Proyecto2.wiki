El protocolo STP fue realizado correctamente siguiendo estos comandos: 

[Configuración y Verificación del STP.txt](https://github.com/user-attachments/files/19498843/Configuracion.y.Verificacion.del.STP.txt)

Al finalizar esto se verifico que los 3 switches tuvieran bien configurados sus puertos y sus prioridades con el comando (show spanning-tree) además al final de cada configuración dentro del switch se guardaron los cambios con el comando (write memory) 

Finalmente, el switch que se seleccionó como root fue el SW1 ya que para seleccionar el root se comparan las direcciones MAC de cada switch, el que tenga la menor dirección se convierte en el root y entre los otros 2 que queden se bloquea un puerto que evita que se creen bucles infinitos de mensajes. 

