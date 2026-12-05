---
title: "Glosario"
weight: 50
---

# Glosario

| Término | En una línea |
|---|---|
| **Clúster** | Un grupo de máquinas (nodos) que Kubernetes gestiona como si fuera una sola |
| **Nodo** | Cada máquina del clúster. Los de trabajo ejecutan los pods |
| **Plano de control** | El «cerebro» del clúster: API, almacén de estado (etcd), planificador y controladores |
| **API server** | La puerta de entrada al clúster: `kubectl` solo habla con él |
| **etcd** | Base de datos donde se guarda el estado deseado y real de todos los objetos |
| **Planificador** (*scheduler*) | Decide en qué nodo va cada pod |
| **Controlador** | Bucle que compara el estado deseado con el real y actúa para igualarlos |
| **kubelet** | El agente de cada nodo que arranca y vigila los contenedores |
| **kubectl** | La herramienta de línea de órdenes para hablar con el clúster |
| **Manifiesto** | Fichero YAML que describe un objeto |
| **Objeto** / **recurso** | Cualquier cosa que existe en el clúster: pod, Service, Deployment… |
| **Pod** | Uno o varios contenedores que comparten red y volúmenes y se planifican juntos |
| **Etiqueta** (*label*) | Pareja clave=valor pegada a un objeto (`app=web`) para encontrarlo y agruparlo |
| **Selector** | Filtro por etiquetas que usan Services y Deployments para saber qué pods son «suyos» |
| **ReplicaSet** | Mantiene un número fijo de pods iguales. Lo crea el Deployment |
| **Deployment** | Gestiona ReplicaSets: réplicas, actualizaciones progresivas y vuelta atrás |
| **Rollout** | El proceso de actualizar un Deployment a una versión nueva |
| **Service** | Nombre y dirección estables que reparten el tráfico entre los pods de un selector |
| **ClusterIP** · **NodePort** · **LoadBalancer** | Service accesible solo dentro · en un puerto de cada nodo · con dirección externa |
| **Endpoint** | Cada dirección de pod a la que un Service envía tráfico |
| **Ingress** | Reglas HTTP/HTTPS (nombre de host y ruta) para entrar al clúster |
| **Controlador de Ingress** | El proxy que aplica esas reglas (Traefik en k3d) |
| **Gateway API** | El sucesor de Ingress, más completo |
| **Espacio de nombres** (*namespace*) | Una «carpeta» del clúster para separar proyectos, equipos o entornos |
| **ConfigMap** | Configuración no secreta, como variables o ficheros |
| **Secret** | Datos sensibles (contraseñas, certificados). Codificados en base64, **no cifrados** por defecto |
| **PersistentVolume (PV)** | Un trozo de almacenamiento del clúster |
| **PersistentVolumeClaim (PVC)** | La petición de almacenamiento que hace una aplicación |
| **StorageClass** | El «tipo» de almacenamiento y cómo se crea automáticamente |
| **StatefulSet** | Como un Deployment, pero con nombres e identidades fijas y un volumen por pod. Para bases de datos |
| **DaemonSet** | Un pod en cada nodo (agentes de registros o monitorización) |
| **Job** · **CronJob** | Tarea que se ejecuta hasta terminar · tarea programada |
| **Sonda** (*probe*) | Comprobación de salud: *liveness* (¿vivo?), *readiness* (¿listo para recibir tráfico?), *startup* (¿ha terminado de arrancar?) |
| **requests** · **limits** | Recursos reservados para planificar · máximo que puede usar |
| **HPA** | Escalado automático del número de réplicas según el consumo |
| **Helm** · **chart** · **release** | Gestor de paquetes · paquete · una instalación concreta de un chart |
| **Kustomize** | Herramienta para adaptar manifiestos por entorno sin plantillas |
| **RBAC** | Control de acceso basado en roles: quién puede hacer qué |
| **ServiceAccount** | La identidad con la que un pod habla con la API |
| **NetworkPolicy** | Cortafuegos entre pods |
| **k3s** · **k3d** | Kubernetes ligero · herramienta que ejecuta k3s dentro de Docker |
