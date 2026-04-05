# 🖧 Red-Empresarial-Alta-Disponibilidad
***
## **🌐 Resumen del Proyecto 🌐**

Infraestructura de red corporativa Full-Mesh con Alta Disponibilidad (HA) en todas sus capas. Diseñada en Cisco Packet Tracer.

La arquitectura está diseñada para eliminar puntos únicos de fallo (SPOF) y garantizar un flujo de tráfico mediante una topología Full-Mesh en las capas:

**✅Edge (2x Edge + 2x ISP):** Garantiza salida a Internet ininterrumpida. Si un router o un proveedor cae, el tráfico conmuta al segundo enlace automáticamente.

**✅Core (2x Core L3):** Cerebro de la red. Soporta el enrutamiento inter-VLAN y la alta disponibilidad mediante redundancia física y lógica.

**✅Access:** Segmentación por VLANs para aislar el tráfico, mejorar la seguridad y reducir la congestión.

El diseño se apoya en una segmentación avanzada de tráfico y la integración de protocolos críticos de Capa 2 y Capa 3, asegurando una red escalable, segura y preparada para entornos empresariales exigentes.

***

## **🖼️ Topología 🖼️**

![Topología de Red](./topology/Redundant-Enterprise-Network-Topology.png)

***

## **📋 Plan de Direccionamiento y Segmentación 📋**

### 1) Segmentación por VLANs (Capa de Acceso)

Para la gestión de las VLANs se ha utilizado la red privada: ***192.168.0.0/16***.

Asignando una subred de clase C (255.255.255.0) a cada segmento lógico:

| Departamento | VLAN | Red / Prefijo | Gateway Virtual (HSRP) |
| :--- | :---: | :--- | :--- |
| **Administración** | 10 | 192.168.10.0/24 | 192.168.10.1 |
| **RRHH** | 20 | 192.168.20.0/24 | 192.168.20.1 |
| **Marketing** | 30 | 192.168.30.0/24 | 192.168.30.1 |
| **Contabilidad** | 40 | 192.168.40.0/24 | 192.168.40.1 |
| **IT / Sistemas** | 50 | 192.168.50.0/24 | 192.168.50.1 |
| **Gestión (Mgmt)** | 99 | 192.168.99.0/24 | *N/A* |
| **Nativa** | 666 | 192.168.66.0/24 | *N/A* |


---

### 2) Redes de Interconexión (Core, Edge e ISP)

Se han empleado enlaces punto a punto con máscaras /30 **(2 hosts utilizables)**.

Utilizando el direccionamiento ***10.0.0.0/8*** para el tránsito interno, y redes ***200.0.0.0/24*** para simular la conectividad WAN/Internet.

| Enlace / Segmento | Red / Prefijo | IP Dispositivo A | IP Dispositivo B | Propósito |
| :--- | :--- | :--- | :--- | :--- |
| **Core 1 ↔ Core 2** | 10.0.0.0/30 | 10.0.0.1 (C1) | 10.0.0.2 (C2) | Enlace Keepalive/Tránsito |
| **Core 1 ↔ Edge 1** | 10.0.1.0/30 | 10.0.1.1 (C1) | 10.0.1.2 (E1) | Adyacencia OSPF Principal |
| **Core 2 ↔ Edge 2** | 10.0.2.0/30 | 10.0.2.1 (C2) | 10.0.2.2 (E2) | Adyacencia OSPF Backup |
| **Core 1 ↔ Edge 2** | 10.0.3.0/30 | 10.0.3.1 (C1) | 10.0.3.2 (E2) | Redundancia Full-Mesh |
| **Core 2 ↔ Edge 1** | 10.0.4.0/30 | 10.0.4.1 (C2) | 10.0.4.2 (E1) | Redundancia Full-Mesh |
| **Edge 1 ↔ ISP 1** | 200.0.1.0/30 | 200.0.1.2 (E1) | 200.0.1.1 (ISP) | Salida WAN Principal (NAT) |
| **Edge 2 ↔ ISP 2** | 200.0.2.0/30 | 200.0.2.2 (E2) | 200.0.2.1 (ISP) | Salida WAN Backup (NAT) |

---


## **🛠️ Stack de Protocolos Implementados 🛠️**

En esta sección se detallan los protocolos configurados para garantizar que la red sea inteligente, redundante y capaz de recuperarse de fallos de manera autónoma.

### **1. Capa 3: Enrutamiento y Conectividad Global**

#### **1. OSPF (Open Shortest Path First):**

- **Ubicación:** Configurado en el Área 0 (Backbone) conectando los nodos de Core y Edge.

- **Propósito:** Permite el enrutamiento dinámico de toda la infraestructura. Se aplicó manipulación de costes en las interfaces para asegurar que el tráfico         prefiera rutas específicas, evitando el enrutamiento asimétrico y optimizando el ancho de banda disponible.

#### **2. NAT Overload (PAT):**

- **Ubicación:** Configurado en los routers Edge.

- **Propósito:** Permite que las redes privadas accedan a la WAN mediante las IPs públicas de los ISPs.

#### **3. Enrutamiento Estático y Rutas Flotantes:**

Se ha implementado una estrategia de rutas estáticas en tres niveles para asegurar la salida a Internet y el retorno del tráfico, sirviendo como respaldo crítico al enrutamiento dinámico.

| Capa / Dispositivo | Ubicación | Configuración Clave | Propósito Técnico |
| :--- | :--- | :--- | :--- |
| **ISP (Routers)** | Interfaces hacia Edge | Ruta hacia `192.168.0.0/16` | **Retorno de tráfico:** Ruta principal + Ruta flotante (**AD 10**) para failover de entrada. |
| **Edge (Routers)** | Interfaces hacia ISP | Ruta por defecto `0.0.0.0/0` | **Salida Internet:** Punto final de salida donde se aplica **NAT** (PAT). |
| **Core (L3 Switches)**| Interfaces hacia Edge | Ruta por defecto `0.0.0.0/0` | **Gateway de último recurso:** Ruta principal + Flotante (**AD 5**) para evitar bucles si OSPF falla. |

#### **¿Por qué esta estructura?**
* **Determinismo:** Las **Distancias Administrativas (5 y 10)** garantizan que nosotros controlemos qué enlace es el primario, evitando decisiones inesperadas de los protocolos dinámicos.
* **Redundancia Total:** Si OSPF deja de propagar la ruta por defecto, las rutas estáticas actúan como un "seguro de vida" físico para que los paquetes nunca queden atrapados en el Core.
* **Seguridad:** Al usar rutas estáticas en el Borde e ISP, no exponemos la topología interna de la empresa (VLANs) hacia la red pública mediante protocolos dinámicos.

### **2. Capa 2: Alta Disponibilidad y Redundancia de Enlace**

**1. HSRP (Hot Standby Router Protocol):**
* **Ubicación:** Configurado en las interfaces virtuales de VLAN (SVI) de los switches Core 1 y Core 2.
* **Propósito:** Proporciona un **Gateway Virtual (.1)** redundante. Si el Core principal falla, el tráfico conmuta al Core de respaldo en milisegundos. Se configuró con `priority 110` y `preempt` en el Core 1 para asegurar su rol como primario.

**2. LACP / EtherChannel (802.3ad):**
* **Ubicación:** Enlaces troncales entre switches de Core y switches de Acceso.
* **Propósito:** Agrupa los interfaces físicos en un canal lógico de alta velocidad. Incrementa el ancho de banda disponible y proporciona **tolerancia a fallos**: si un cable se desconecta, el flujo de datos no se interrumpe.

**3. STP / Rapid-PVST+ (Spanning Tree Protocol):**
* **Ubicación:** En toda la infraestructura de conmutación.
* **Propósito:** Previene bucles de Capa 2. Se ajustaron las prioridades de **Root Bridge** para que el camino lógico coincida siempre con el Gateway activo de HSRP, evitando latencias innecesarias.


### **3. Seguridad y Gestión de Red**

* **VLAN 99 (Gestión):** Segmento aislado para el acceso administrativo vía SSH a todos los dispositivos, fuera del alcance de los usuarios comunes.
* **VLAN 666 (Nativa):** Configurada en todos los Trunks para mitigar ataques de **VLAN Hopping**, cumpliendo con los estándares de seguridad de Cisco.
* **Passive-Interface:** Configurado en OSPF para las interfaces de usuario, evitando que se envíen paquetes de enrutamiento innecesarios hacia los departamentos.
---

## **🚀 Escalabilidad y Futuras Mejoras**

Aunque la infraestructura actual es robusta, se han identificado las siguientes líneas de mejora para futuras fases del proyecto:

* **QoS (Quality of Service):** Priorización de tráfico crítico (Voz sobre IP y Video) frente al tráfico de datos convencional para garantizar la calidad en servicios en tiempo real.
* **Seguridad Avanzada:** Implementación de Listas de Acceso (ACLs) extendidas y servicios de Firewall dedicados en la capa de Edge para una inspección de tráfico más profunda.
* **Monitorización (SNMP):** Integración con herramientas de gestión para supervisar el estado de los enlaces y la carga de los dispositivos en tiempo real.

---

## **✅ Verificación y Pruebas de Fallo**

Para validar la **Alta Disponibilidad**, se realizaron las siguientes pruebas exitosas:

1.  **Corte de Enlace ISP:** Al apagar la interfaz del ISP 1, el tráfico conmutó automáticamente al ISP 2 gracias a las rutas flotantes (AD 10).
2.  **Caída del Core:** Al deshabilitar el Core 1, los hosts finales mantuvieron conexión con el servidor DNS externo a través del Core 2 mediante HSRP.
3.  **Simulación de Bucle:** Rapid-PVST+ bloqueó correctamente los enlaces redundantes evitando el colapso de la red.

---

## 📂 Estructura del Repositorio
* ` /configs `: Archivos de configuración `.txt` de cada dispositivo.
* ` /topology `: Archivo fuente de Cisco Packet Tracer `.pkt`.
---

## **✒️ Autor**

**Pol Tormo**

| 🌐 LinkedIn | 🖥️ GitHub |
| :--- | :--- |
| [linkedin.com/in/pol-tormo](https://linkedin.com/in/pol-tormo) | [github.com/PolNetworks](https://github.com/PolNetworks) |

---
