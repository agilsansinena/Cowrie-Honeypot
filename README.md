# 🍯 High Interaction Honeypot Deployment (Cowrie)

![Status](https://img.shields.io/badge/Status-Completado-brightgreen?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Cybersecurity-red?style=for-the-badge)
![Tool](https://img.shields.io/badge/Tool-Cowrie-orange?style=for-the-badge)
![Environment](https://img.shields.io/badge/Environment-Docker-blue?style=for-the-badge)

Proyecto de defensa activa consistente en la implementación de un HoneyPot para la captura de logs de red, análisis de payloads maliciosos y geolocalización de atacantes globales en tiempo real sobre un entorno VPS.

---

## 📝 Descripción del Proyecto
Este proyecto despliega una instancia de Cowrie dentro de un entorno aislado mediante contenedores. El objetivo principal es atraer tráfico malicioso para analizar:
* **Tácticas de fuerza bruta** y diccionarios de contraseñas.
* **Comandos post-explotación** ejecutados en la sesión.
* **Descarga de archivos** (malware) para su posterior análisis.

## 🛠️ Tecnologías Utilizadas
* **Cowrie:** El núcleo del honeypot que emula el sistema de archivos.
* **Docker & Docker Compose:** Para un despliegue rápido, aislado y replicable.
* **ELK Stack (Elasticsearch, Logstash, Kibana):** Para la visualización de CTI.

## 📊 Resultados y Visualización
Para que el análisis sea efectivo, se procesan los logs en tiempo real. Aquí es donde se genera la inteligencia de amenazas (CTI):

### Dashboard de Monitorización
> [!IMPORTANT]
> Aquí puedes ver el mapa de calor de los ataques y las estadísticas de fuerza bruta.

<img width="1343" height="894" alt="image" src="https://github.com/user-attachments/assets/8bbfe09d-e913-4fb6-93c7-7b278da43954" />

### 🔍 Hallazgos y IoCs (Indicadores de Compromiso)
Durante el tiempo de exposición del VPS, se han recolectado los siguientes datos:
* **Top Passwords:** `Other`, `password`, `admin`, `LeitboGiOro`.
* **Payloads detectados:** Scripts automatizados para la descarga de mineros de criptomonedas y troyanos.
* **Geolocalización:** Mayor volumen de ataques procedentes de EEUU.

## 🚀 Despliegue en VPS (Detalle Técnico)

El despliegue se ha realizado optimizando la seguridad del host:
* **Redirección de Puertos:** Se configuró el puerto 22 para Cowrie, moviendo el acceso SSH legítimo del administrador a un puerto alto y seguro.
* **Persistencia:** Uso de **Docker Volumes** para que los logs y las grabaciones de sesiones (`tty`) no se pierdan al reiniciar los contenedores.
* **Aislamiento:** El contenedor corre en una red bridge aislada, impidiendo que un atacante salte del honeypot al resto de servicios del VPS.

## 🏁 Conclusión y Aprendizajes
Este proyecto ha permitido observar de primera mano la persistencia de las botnets y la velocidad con la que los activos expuestos en internet son detectados y atacados. 

* **Volumen de datos:** Se han registrado más de **266,000 atacantes únicos**, lo que subraya la importancia de mover servicios críticos (como el SSH real) a puertos no convencionales.
* **CTI Aplicada:** El análisis de los diccionarios de contraseñas (`LeitboGi0ro`, `admin123`, etc.) permite entender qué vectores de acceso inicial son los más explotados actualmente.
* **Análisis Forense:** La capacidad de reproducir sesiones TTY ha sido fundamental para entender el comportamiento de los atacantes una vez logran el acceso.

## 👨‍💻 Autor
**Alvaro Gil Sansinena** - Estudiante de Especialización en Ciberseguridad
* Portfolio: (https://alvarogilsansinena.com)
* GitHub: [@agilsansinena](https://github.com/agilsansinena)
* Villamediana de Iregua, España
