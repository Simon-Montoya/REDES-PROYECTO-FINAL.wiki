
# **PROYECTO FINAL DE REDES**

## **OBJETIVO**

El objetivo del proyecto es establecer tres redes simuladas, representando un hospital cuya página web está administrada por servidores externos al hospital. Se plantea la necesidad de que los médicos puedan monitorear a uno de sus pacientes a través de una aplicación móvil a la que tanto el médico como el paciente tienen acceso.

## **PROCEDIMIENTO**

### **TOPOLOGÍA**

El primer paso fue determinar la topología lógica y física de la red. Se identificaron los nodos intermedios y finales de la red siguiendo las indicaciones del archivo de especificaciones.

**Nodos intermedios:**

- 4 switches
- 4 routers
- Nube
- Home Gateway

**Nodos finales:**

- 4 servidores
- 5 computadoras
- 3 laptops
- 2 smartphones
- 2 impresoras
- 1 teléfono IP
- 1 puerta, lámpara y ventana inteligente

![Captura de pantalla 2024-05-14 171239](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/79d7249c-161c-4d69-8126-d3c248827e7a)



![Captura de pantalla 2024-05-14 171107](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/b9f6839d-e60a-4ccd-ac6a-a13e5b0271db)

![ROUTER CLARO](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/603423bc-72db-40bd-afc9-3fa5d158645c)

![ROUTER MOVISTAR](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/073ca349-a168-4609-8763-7ebb50352d27)

![ROUTER INTERNET](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/665f7b2d-373c-4972-b270-ab2d40a8de67)


### **ESQUEMA DE DIRECCIONAMIENTO Y SUBNETEO**

Se llevó a cabo el Subneteo necesario para cada una de las VLAN dentro del hospital, así como para las redes intermedias de las conexiones seriales, los servidores y la red SOHO.

![Captura de pantalla 2024-05-14 170321](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/fb0df0b1-a668-4df4-97f9-a3f429c78456)


### **SERVICIOS REQUERIDOS**

Se habilitaron varios servicios para el funcionamiento óptimo de la red:

- DNS: Para que tanto el personal del hospital como los pacientes pudieran acceder a la página web sin necesidad de conocer su dirección lógica.
![DNS FINAL REDES](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/35817fbc-3521-4b43-a235-5fef3e2282b2)

- DHCP: Se generó un pool de direcciones IP para cada una de las VLAN de la red del hospital. El servicio DHCP asignaba automáticamente una dirección IP a cada nodo terminal según la VLAN a la que perteneciera.
![DHCP REDES](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/01b3e78d-3690-4114-9165-ddc2834d4f7d)

- HTTP: Se utilizó el servicio web HTTP para almacenar la información de la página web y entregarla cuando fuera solicitada por el servidor DNS.
![WEB REDES](https://github.com/Simon-Montoya/REDES-PROYECTO-FINAL/assets/159563090/3f719056-8414-4632-a251-d2dbed9e190d)


### **PROTOCOLOS**

Se implementaron varios protocolos para mantener un estándar de red y minimizar posibles problemas o fallas, así como para mejorar el rendimiento de la comunicación y el flujo de información en la red hospitalaria y en las conexiones seriales que conectan las WAN.

- EIGRP: Este protocolo se empleó para el enrutamiento y el flujo de información a través de las redes WAN, en lugar de RIPV2, debido a su mayor confiabilidad, menor uso de ancho de banda y soporte para VLSM.
- PVRST: Se utilizó el protocolo PVRST (Per VLAN Rapid Spanning Tree Protocol) para administrar el flujo dentro de la red del hospital y evitar colisiones o fallas en la comunicación.
- Troncales: Se configuraron troncales para permitir el flujo de información entre los routers.

## **RESULTADOS Y ANÁLISIS**

El resultado del proyecto no cumplió con las expectativas debido a varios problemas encontrados durante su implementación, como el funcionamiento del servicio DHCP, las conexiones inalámbricas, parte del enrutamiento y la aplicación web utilizando Socket.

### **DOCUMENTACIÓN, ARCHIVOS .TXT Y LOG DE REUNIONES**