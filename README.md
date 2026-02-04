# Introducción a Diagramas de Infraestructura en AWS

Este repositorio tiene como objetivo ayudar a comprender **cómo leer e interpretar diagramas de infraestructura en la nube de AWS**, desde los más sencillos hasta arquitecturas progresivamente más complejas.

El enfoque es **didáctico y gradual**, pensado para personas que inician en la nube o que ya usan AWS pero desean entender mejor los diagramas técnicos.

---

## 📌 ¿Qué es un diagrama de infraestructura en AWS?

Un diagrama de infraestructura representa visualmente los servicios de AWS que componen una solución, cómo se conectan entre sí y en qué nivel de la nube operan (red, seguridad, cómputo, almacenamiento, etc.).

AWS utiliza **iconos oficiales** para cada servicio, lo que permite estandarizar la comunicación entre equipos técnicos.

---

## 🖼️ Imagen 1. Arquitectura básica de una aplicación web en AWS

![Icono Web Client](https://d2908q01vomqb2.cloudfront.net/4d134bc072212ace2df385dae143139da74ec0ef/2021/01/15/image009.jpg)

> **Imagen 1.1 – Diagrama general de una infraestructura web en AWS**

Este diagrama muestra una arquitectura típica para una aplicación web moderna.

A continuación, se explica cada elemento **de arriba hacia abajo**, tal como fluye una solicitud de un usuario.

---

## 🌐 Web Client (Cliente Web)

**Imagen 1.1.1 – Icono de Web Client**
![Icono Web Client](https://www.ibi-aws.net/Portals/1/adam/Content/4qStNVHI4EOoAIhfTPXqPA/Bild/WC414-1.png?w=600&mode=max&quality=99)

* Un navegador web
* Una aplicación móvil
* Cualquier cliente que consuma la aplicación

👉 Es el punto de entrada a la arquitectura.

---

## 🌍 Amazon Route 53
![Icono Web Client](https://files.svgcdn.io/logos/aws-route53.svg)

**Imagen 1.1.2 – Icono de Amazon Route 53**

Servicio de **DNS (Domain Name System)** de AWS.

Funciones principales:

* Traduce un dominio (ej. `www.ejemplo.com`) a una dirección IP
* Dirige el tráfico hacia los servicios correctos

👉 No procesa datos, solo enruta solicitudes.

---

## 🚀 Amazon CloudFront

![Icono Web Client](https://cdn.hashnode.com/res/hashnode/image/upload/v1677514983735/0d847348-c6d2-4a24-b494-e436430b30cd.png)

**Imagen 1.1.3 – Icono de Amazon CloudFront**

Servicio de **CDN (Content Delivery Network)**.

Funciones:

* Distribuye contenido de forma rápida
* Reduce la latencia
* Cachea archivos estáticos (HTML, CSS, imágenes)

👉 Se encuentra entre el usuario y los servicios internos.

---

## 🪣 Amazon S3 (Simple Storage Service)

**Imagen 1.1.4 – Icono de Amazon S3**

Almacenamiento de objetos.

En este diagrama se usa para:

* Contenido web estático
* Archivos públicos

Características clave:

* Alta durabilidad
* No requiere servidores

---

## 🔌 Amazon API Gateway

**Imagen 1.1.5 – Icono de Amazon API Gateway**

Servicio que expone **APIs HTTP/REST**.

Funciones:

* Recibe solicitudes del frontend
* Valida y enruta peticiones
* Controla seguridad y límites

👉 Actúa como la puerta de entrada al backend.

---

## ⚙️ AWS Lambda

**Imagen 1.1.6 – Icono de AWS Lambda**

Servicio de cómputo **serverless**.

Características:

* Ejecuta código sin administrar servidores
* Escala automáticamente
* Se paga solo por ejecución

👉 Procesa la lógica de negocio.

---

## ☁️ Región (Region)

**Imagen 1.1.7 – Etiqueta de Región**

Una **Región** es una ubicación geográfica donde AWS tiene centros de datos.

Ejemplos:

* us-east-1
* eu-west-1

👉 Todos los recursos dentro del recuadro pertenecen a la misma región.

---

## 🧱 VPC (Virtual Private Cloud)

**Imagen 1.1.8 – Límite de VPC**

Red virtual privada dentro de AWS.

Funciones:

* Aísla los recursos
* Controla tráfico de red
* Define subredes y reglas de acceso

👉 Es el contenedor de la red.

---

## 🧩 Availability Zone (Zona de Disponibilidad)

**Imagen 1.1.9 – Availability Zone**

Una región contiene múltiples zonas de disponibilidad.

Características:

* Centros de datos independientes
* Alta disponibilidad
* Tolerancia a fallos

👉 Se usan varias para evitar puntos únicos de falla.

---

## 🔒 Subred Privada (Private Subnet)

**Imagen 1.1.10 – Subred Privada**

Segmento de red sin acceso directo a internet.

Uso común:

* Bases de datos
* Servicios internos

👉 Aumenta la seguridad.

---

## 🗄️ Amazon RDS

**Imagen 1.1.11 – Icono de Amazon RDS**

Servicio administrado de bases de datos relacionales.

Características:

* Alta disponibilidad
* Backups automáticos
* Escalabilidad

👉 Los datos críticos viven aquí.

---

## 📘 Conclusión

Este primer diagrama presenta una **arquitectura simple pero realista**:

* Usuario → CDN → Backend → Base de datos

En futuras versiones del repositorio se introducirán:

* Arquitecturas más complejas
* Seguridad avanzada
* Microservicios
* Observabilidad y monitoreo

---

## 📚 Referencias

* AWS Architecture Icons
* AWS Well-Architected Framework

---

**Autor:** Tete
