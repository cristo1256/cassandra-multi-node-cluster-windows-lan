# cassandra-multi-node-cluster-windows-lan
# Cassandra Multi-Node Cluster on Windows with LAN

Este proyecto grupal fue desarrollado como parte de la asignatura **Base de Datos 2** en la Universidad Ecotec.  
El objetivo fue configurar un **clúster multi-nodo de Apache Cassandra** en un entorno Windows, conectando nuestras computadoras mediante **cables LAN a un switch dedicado**, para simular un sistema distribuido real.

## 🚀 Descripción del proyecto
- **Tecnología principal:** Apache Cassandra, una base de datos distribuida diseñada para manejar grandes volúmenes de datos con alta disponibilidad y escalabilidad horizontal.  
- **Infraestructura:** 4 nodos conectados por LAN a través de un switch.  
- **Entorno:** Windows, lo que añadió un nivel extra de dificultad debido a que Cassandra está más optimizada para Linux.  
- **Configuraciones clave:**  
  - Ajustes en `cassandra.yaml` para definir cluster_name, seeds y racks.  
  - Configuración de servicios en `services.msc`.  
  - Habilitación de puertos en el firewall (9042, 7000, 7001, 7199).  
  - Variables de entorno (`CASSANDRA_HOME`, `CLASSPATH`).  
