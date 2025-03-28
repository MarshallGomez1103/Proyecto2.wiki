 Después de experimentar se pudo evidenciar que la red SOHO funciona correctamente, las interfaces se pueden mandar mensajes a dispositivos de su misma VLAN y a aquellas interfaces pertenecientes a otras VLANs. 
 
Para asegurarse que la VLANs estén configuradas correctamente se puede usar el comando “show vlan brief” en cualquiera de los routers, lo que muestra lo siguiente: 

![Screenshot 2025-03-27 233409](https://github.com/user-attachments/assets/e413afe7-5067-40c4-9368-5cd24e458bc1)

Lo que es el resultado esperado, ya que así es como se configuraron las VLANs. Mientras que para verificar la dirección IP de los nodos terminales se puede usar el comando “ipconfig”. SI se usa ese comando en el pc 1, el cual está conectado a la VLAN 30, cuya dirección es: 172.22.0.0/22, y además esta interfaz está usando servicios DHCP para obtener su dirección IP. Se puede evidenciar que da el resultado deseado: 

![Screenshot 2025-03-27 233523](https://github.com/user-attachments/assets/98eec7c2-081f-41ea-8777-482c7cea595e)

Al enviar un paquete del pc1 (172.22.0.4), al pc2 (172.22.4.3) los cuales pertenecen a dos VLANs diferentes, se puede ver que se mandan los paquetes con éxito:

![Screenshot 2025-03-27 233603](https://github.com/user-attachments/assets/a4836be0-76f5-440c-97e3-1bdcb0ac2172)
