## 2.1.) Guía de diseño estructurado: 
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





### Red internet:

Guía de diseño estructurado: 

* How many subnets do you need? 
> 2, una para cada conexion entre routers. 

* How many devices/hosts does a given subnet require? 
> 2, ya que son conexiones entre routers. 

* What devices/interfaces are part of the subnet? 
> Routers. 

* Which parts of your network use private addresses and which use public? 
> Es todo público. 

* Where should the addresses be conserved? 
> En las interfaces de los routers. 

* How devices/interfaces addresses will be assigned? 
> Manualmente. 


## VLSM:


![3](https://github.com/user-attachments/assets/5b80d36b-03f7-4370-b5fb-fb9421a2a662)

## Tabla de Subneteo:

![Screenshot 2025-03-28 002026](https://github.com/user-attachments/assets/f3e3f024-079c-47a8-aa64-6ee21a93f8b4)


## Tabla de direccionamiento:

![Screenshot 2025-03-28 002048](https://github.com/user-attachments/assets/dc820c6c-b459-4c29-bee3-61a9dfe8ea47)







### Red Servers

Guía de diseño estructurado: 

* How many subnets do you need? 
> 2, una para la conexion entre routers y otra para la red. 

* How many devices/hosts does a given subnet require? 
> Una sub red seria de 2 usuarios y la otra se quiere que sea de 10 usuarios. 

* What devices/interfaces are part of the subnet? 
> Se tienen routers, un switch y 2 servidores. 

* Which parts of your network use private addresses and which use public? 
> Todas son publicas. 

* Where should the addresses be conserved? 
> En las interfaces. 

* How devices/interfaces addresses will be assigned? 
> Manualmente. 

## VLSM:

![2](https://github.com/user-attachments/assets/3a3d2059-46d7-4c90-8732-0af41952ff52)

## Tabla de Subneteo:

![Screenshot 2025-03-28 000917](https://github.com/user-attachments/assets/7351390d-4fe8-4aae-abbe-7e57154df849)


## Tabla de direccionamiento:

![Screenshot 2025-03-28 000932](https://github.com/user-attachments/assets/6fa67e42-cfe6-42e0-861b-733fa4f557c9)

