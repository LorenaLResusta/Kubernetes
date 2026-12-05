---
title: "De Docker a Kubernetes"
weight: 35
---

# De Docker a Kubernetes: equivalencias

Casi todo lo que sabes de Docker tiene un equivalente en Kubernetes. La gran diferencia es **cómo** se pide: en Docker das **órdenes** («arranca este contenedor»); en Kubernetes describes **el estado que quieres** («quiero tres copias de esta web») y el clúster se encarga de conseguirlo y mantenerlo.

| En Docker | En Kubernetes | Unidad |
|---|---|---|
| Contenedor | **Pod** (uno o varios contenedores que van juntos) | 2 |
| `docker run -d ...` | Un **Deployment** que crea y vigila los pods | 3 |
| `--restart unless-stopped` | Lo hace el Deployment siempre, y en cualquier nodo | 3 |
| `docker compose up --scale web=3` | `replicas: 3` o `kubectl scale` | 3 |
| Nombre de servicio en la red de Compose | **Service** (nombre DNS + dirección fija + reparto de carga) | 4 |
| `-p 8080:80` | Service `NodePort`/`LoadBalancer` o **Ingress** | 4, 7 |
| `-e CLAVE=valor`, `.env` | **ConfigMap** | 5 |
| Secretos de Compose | **Secret** | 5 |
| Volumen con nombre | **PersistentVolumeClaim** | 6 |
| Proxy inverso nginx/Traefik delante | **Ingress** (o Gateway API) | 7 |
| `healthcheck:` | **Sondas**: `livenessProbe`, `readinessProbe`, `startupProbe` | 8 |
| `--memory`, `--cpus` | `resources.requests` y `resources.limits` | 8 |
| `compose.yaml` | Varios **manifiestos** YAML, o un **chart de Helm** | 2 – 9 |
| `docker logs`, `exec`, `ps`, `inspect` | `kubectl logs`, `exec`, `get`, `describe` | 1, 2 |
| Un solo equipo | Un **clúster** de varios nodos | 1 |

```mermaid
flowchart TB
    subgraph Docker ["Docker Compose: lo que haces tú"]
      direction LR
      C1["docker compose up"] --> C2["contenedores<br/>en un equipo"]
      C2 -. "si el equipo cae…" .-> C3["se paran"]
    end
    subgraph K8s ["Kubernetes: lo que hace el clúster"]
      direction LR
      K1["kubectl apply<br/>(estado deseado)"] --> K2["controladores comparan<br/>deseado y real"]
      K2 --> K3["pods repartidos<br/>en varios nodos"]
      K3 -. "si un nodo cae…" .-> K2
    end
```

> [!IMPORTANT]
> En Kubernetes **casi nunca se crean pods a mano**: se crea un objeto que los gestiona (Deployment, StatefulSet, Job…). Si un pod muere, ese objeto crea otro. Es la idea que más cuesta al venir de Docker y la que más se usa.
