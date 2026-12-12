# Evidencia GA10-220501097-AA4-EV01: Conceptos y principios acerca de configuración de servicios

Repositorio de entrega correspondiente a la evidencia **GA10-220501097-AA4-EV01** del programa **Tecnólogo en Análisis y Desarrollo de Software** del **Servicio Nacional de Aprendizaje (SENA)**.

## Información académica

| Campo | Detalle |
| :--- | :--- |
| **Evidencia** | GA10-220501097-AA4-EV01 — Conceptos y principios acerca de configuración de servicios |
| **Aprendices** | Ronald Fabian Mendoza Rodríguez <br> Juan Sebastián Ávila |
| **Institución** | Servicio Nacional de Aprendizaje (SENA) |
| **Programa** | Tecnólogo en Análisis y Desarrollo de Software |
| **Ficha** | 3235898 |
| **Año** | 2026 |

---

## Contenido del repositorio

- `GA10-220501097-AA4-EV01_Informe_Configuracion_Servicios.pdf` — **Documento informe principal en formato PDF** listo para entrega en plataforma. Incluye portada institucional, tabla de contenido, introducción, objetivos, desarrollo completo de la temática, conclusiones y referencias bibliográficas bajo normas APA (7.ª edición).
- `docs/informe_GA10-220501097-AA4-EV01.html` — Código fuente HTML/CSS utilizado para maquetar el informe con diagramas vectoriales SVG y tablas comparativas.
- `ejemplos/docker-cluster/` — Archivos ilustrativos complementarios que conectan los conceptos de virtualización y contenedores (Docker) del material formativo SENA con el despliegue en clúster:
  - `Dockerfile`: Construcción automatizada de imagen con sistema operativo Ubuntu y servidor web Apache escuchando en el puerto `80`.
  - `docker-compose.yml`: Definición declarativa de servicio replicado para orquestación en modo clúster (Docker Swarm) con 3 réplicas, políticas de reinicio y verificación de estado (*healthcheck*).

---

## Temáticas desarrolladas en el informe

1. **Arquitectura de clústeres:** concepto, características, herramientas y tecnologías (Kubernetes, Docker Swarm, Pacemaker/Corosync, HAProxy/MetalLB, Ceph, Slurm, hipervisores y contenedores), tipos de clústeres (HA, balanceo de carga, HPC, almacenamiento), tipos de procesamiento (paralelo, distribuido, por lotes y transaccional/tiempo real), ventajas y desventajas.
2. **Gestión de riesgos e impacto:** análisis de riesgo, análisis de impacto en el negocio (BIA) y gestión de prioridad.
3. **Recuperación ante desastres:** plan de recuperación de desastres (DRP), estrategias de recuperación y métricas **RPO** (*Recovery Point Objective*) y **RTO** (*Recovery Time Objective*).
4. **Continuidad del negocio y operación:** planes de continuidad del negocio (BCP), gestión de crisis y pruebas de operación bajo lineamientos de **ISO 22301:2019** y **NIST SP 800-34 Rev. 1**.
