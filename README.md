# 📊 Tracking & Efficiency Analysis: Procurement Cycle (SAP B1 + HANA)

## 🌎 Language / Idioma
- [English Version](#english-version)
- [Versión en Español](#versión-en-español)

---

## English Version

### 🎯 Project Overview
This project addresses the lack of visibility in the purchase order (PO) approval cycle for **4 real estate projects** managed in **SAP Business One**. 

Previously, management operated within a "black box" using manual Excel reports that only provided general averages. Today, this dashboard identifies exact bottlenecks, measuring each approver's efficiency in **net hours and business days**.

### 🛠️ Technical Stack & Architecture
* **Data Source:** SAP Business One (Service Layer / SQL Views).
* **Database Engine:** SAP HANA via ODBC connection.
* **ETL:** **Power Query** for homogenizing disparate logic across projects and data normalization.
* **Modeling:** **Star Schema** implementation for performance optimization.

### 📈 Key KPIs & Insights
1.  **SLA Compliance:** Monitoring the 48-hour threshold to detect critical delays.
2.  **Granularity Analysis:** Break down of the cycle into 4 stages: *Request → PO Creation → 1st Approval → 2nd Approval*.
3.  **Project Efficiency:** Comparative performance across CSE, BDJ, HLQ, and RDB projects.

### 🚀 Business Impact
* **Full Automation:** 100% elimination of manual data extraction and cleaning.
* **Strategic Decision Making:** Management can now align procurement times with financial goals and cash flow.
* **B2B Collaboration:** Secure report sharing with external stakeholders via B2B invitations.

---

## Versión en Español

### 🎯 Resumen del Proyecto
Este proyecto resuelve la falta de visibilidad en el ciclo de aprobaciones de órdenes de compra (OC) para **4 proyectos inmobiliarios** administrados en **SAP Business One**. 

Antes de esta solución, la gerencia operaba bajo una "caja negra" con reportes manuales en Excel que solo mostraban promedios generales. Hoy, el dashboard permite identificar cuellos de botella exactos, midiendo la eficiencia de cada aprobador en **horas y días hábiles**.

### 🛠️ Stack Técnico y Arquitectura
* **Origen de Datos:** SAP Business One (Service Layer / Vistas SQL).
* **Motor de Base de Datos:** SAP HANA vía conexión ODBC.
* **ETL:** **Power Query** para la homologación de lógicas dispares entre proyectos y normalización de datos.
* **Modelado:** Implementación de **Modelo en Estrella (Star Schema)** para optimización de rendimiento.


### 📈 KPIs e Insights Clave
1.  **Cumplimiento de SLA:** Monitoreo del umbral de 48 horas para detectar retrasos críticos.
2.  **Análisis de Granularidad:** Desglose del ciclo en 4 etapas: *Solicitud → Creación OC → 1ra Aprobación → 2da Aprobación*.
3.  **Eficiencia por Proyecto:** Comparativa de tiempos de respuesta entre los proyectos CSE, BDJ, HLQ y RDB.

### 🚀 Impacto en el Negocio
* **Automatización Total:** Eliminación del 100% de la carga operativa manual para la generación de reportes.
* **Toma de Decisiones:** La gerencia ahora puede alinear los tiempos de procura con las metas financieras y el flujo de caja.
* **Colaboración B2B:** Implementación de seguridad para compartir accesos con stakeholders externos mediante invitaciones B2B.

---

📄 **[View PDF / Ver PDF](trackingAprobaciones/Tracking%20y%20Análisis%20de%20Eficiencia%20en%20Aprobaciones%20de%20OC%20by%20Wilson%20Ixbalan.pdf)**

![Diagrama Preview](trackingAprobaciones/img/diagrama.png)
![DASHBOARD Preview 1](trackingAprobaciones/img/DASHBOARD1.png)
![DASHBOARD Preview 2](trackingAprobaciones/img/DASHBOARD2.png)


---

## 📁 Repository Content / Contenido del Repositorio
* `Tracking y Análisis de Eficiencia en Aprobaciones de OC by Wilson Ixbalan.pdf`
* `/Screenshots.`

## 👤 Contact / Contacto
**Wilson Ixbalan** *Data Analyst*
[LinkedIn](https://www.linkedin.com/in/wilsonixbalan?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BfQ3bz%2FMQTgSR81rP4H2yew%3D%3D)
