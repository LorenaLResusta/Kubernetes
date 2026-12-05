---
title: "Para qué te sirve"
weight: 30
---

# Para qué te sirve en cada asignatura

| Asignatura | Para qué usa Kubernetes | Unidades del curso que necesitas |
|---|---|---|
| [Despliegue de contenedores](https://lorenalresusta.github.io/Despliegue-Contenedores/) (especialización) | UD03 Kubernetes, UD04 redes y almacenamiento, UD05 seguridad, monitorización y alta disponibilidad | Todo el curso |
| [Mantenimiento de contenedores](https://lorenalresusta.github.io/Mantenimiento-Contenedores/) (especialización) | Monitorizar el clúster (Prometheus), registros centralizados, copias con Velero, actualizaciones sin perder datos, dar de baja un servicio | 1 – 6, 8 y 9 |
| [Implantación de aplicaciones web](https://lorenalresusta.github.io/IAW/) (2.º ASIR) | No es obligatorio, pero desplegar WordPress con Helm es una buena ampliación | 1 – 7 y 9 |
| [Administración de bases de datos en la nube](https://lorenalresusta.github.io/BBDD-Nube/) (especialización) | Bases de datos en un clúster, StatefulSets y operadores | 1 – 6 |

## Unidad a unidad con la especialización

| Este curso | Despliegue de contenedores | Mantenimiento de contenedores |
|---|---|---|
| 1 · Qué es Kubernetes | [UD03 · 1 – 4](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#1-por-qué-orquestar) | — |
| 2 · Pods | [UD03 · 5. Pods](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#5-pods) | — |
| 3 · Deployments | [UD03 · 6 y 9](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#6-controladores-de-cargas-de-trabajo) | [UD04 · 8. Actualizar sin perder datos](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#8-actualizar-sin-perder-datos) |
| 4 · Services | [UD04 · 2 y 3](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#3-services) | — |
| 5 · ConfigMaps y Secrets | [UD03 · 7](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#7-configuración-configmaps-y-secrets), [UD05 · 7](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#7-gestión-de-secretos) | — |
| 6 · Almacenamiento | [UD04 · 6](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#6-almacenamiento-en-kubernetes) | [UD04 · 2 y 5 (Velero)](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#2-qué-hay-que-copiar-en-un-sistema-de-contenedores) |
| 7 · Ingress | [UD04 · 4. Ingress y Gateway API](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#4-entrada-http-ingress-y-gateway-api) | — |
| 8 · Salud, recursos y escalado | [UD03 · 8 y 10](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#8-salud-y-recursos), [UD05 · 5](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#5-políticas-de-admisión-y-cuotas) | [UD01. Monitorización](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud01-monitorizacion-alarmas/ud01-teoria/), [UD03 · 5](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud03-extraccion-datos/ud03-teoria/#5-fallos-y-reinicios-de-la-aplicación) |
| 9 · Helm y buenas prácticas | [UD03 · 11](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#11-empaquetado-helm-y-kustomize), [UD05 · 3 – 6](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#4-control-de-acceso-autenticación-y-rbac) | [UD05. Terminación](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud05-terminacion/ud05-teoria/) |
| 10 · Proyecto final | [Práctica 3.10 · BiciAlacant en Kubernetes](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-practicas/#práctica-310--bicialacant-en-kubernetes) | [UD04 · 6. Prueba de restauración](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#6-mantenimiento-preventivo-la-prueba-de-restauración) |

```mermaid
flowchart LR
    DK["Curso de Docker"] --> K["Curso de Kubernetes"]
    K --> DES["Despliegue de contenedores<br/>UD03 – UD05"]
    K --> MAN["Mantenimiento de contenedores<br/>UD01 – UD05"]
```

> [!TIP]
> Si solo tienes dos semanas antes de la UD03 de Despliegue, haz las unidades **1 a 4 y 8**: con eso entenderás cualquier manifiesto de las prácticas.
