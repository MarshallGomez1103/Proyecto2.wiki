## 1.) Guía de diseño estructurado: 
Este proceso se realizó 3 veces, una por cada red (SOHO, Internet, Servers), así que se mostrara el proceso de cada una de estas redes con la siguiente estructura: Guía de diseño estructurado, VLSM, tabla de subneteo y tabla de direccionamiento. 
# 
 

### Red SOHO: 

Guía de diseño estructurado: 

* How many subnets do you need? 
> Se requieren 4, una por cada VLAN. 

* How many devices/hosts does a given subnet require? 
> 2 de ellas necesitan 1022 usuarios mientras que las otras dos VLANs requieren 254 usuarios. 

* What devices/interfaces are part of the subnet? 
> Hay nodos terminales (PCs, impresoras, laptops, etc.), hay switches y routers, tenemos un servidor DHCP y por último tenemos un LAP y WLC. 

* Which parts of your network use private addresses and which use public? 
> Todas las IPs son públicas. 

* Where should the addresses be conserved? 
> En el servidor DHCP 

* How devices/interfaces addresses will be assigned? 
> Al router, WLC y al servidor DHCP se le asignaran manualmente las direcciones IP, mientras que a los demas dispositivos se les asignaran las direcciones por medio del servicio DHCP. 

VLSM: 

![1](https://github.com/user-attachments/assets/21de902d-55cf-447b-99b4-2ef60f68d165)

## Tabla de subneteo:

![Screenshot 2025-03-28 000241](https://github.com/user-attachments/assets/f184fd7f-66a2-409b-b054-404e96ff84d4)

## Tabla de direccionamiento: 

![Screenshot 2025-03-28 000339](https://github.com/user-attachments/assets/3edd8430-8871-4292-87fc-08bb63bbb464)


