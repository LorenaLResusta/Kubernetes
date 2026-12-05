---
title: "Preparar el entorno"
weight: 20
bookToc: true
---

# Preparar el entorno

Necesitas tres cosas: **Docker** (ya lo tienes del curso anterior), **`kubectl`** (el mando a distancia del clúster) y **k3d** (que crea un clúster Kubernetes completo dentro de contenedores Docker).

```mermaid
flowchart LR
    T["Tu terminal<br/>kubectl"] -- "API (6443)" --> S
    subgraph D ["Docker en tu equipo"]
      S["k3d-curso-server-0<br/>(plano de control + nodo)"]
      A1["k3d-curso-agent-0<br/>(nodo)"]
      A2["k3d-curso-agent-1<br/>(nodo)"]
      LB["k3d-curso-serverlb<br/>(puertos 8080 y 8443)"]
    end
    N((Navegador)) --> LB --> S & A1 & A2
```

## ¿Por qué k3d?

| Herramienta | Qué es | Por qué la usamos o no |
|---|---|---|
| **k3d** | k3s (Kubernetes ligero y certificado) dentro de Docker | **La usamos.** Arranca en segundos, permite varios nodos y trae ya un balanceador, un controlador de Ingress (Traefik), almacenamiento dinámico y métricas |
| kind | Kubernetes dentro de Docker | Muy parecido. Es la que usa el curso de especialización de Despliegue; lo que aprendas aquí sirve igual allí |
| minikube | Clúster de un nodo en una máquina virtual o en Docker | Bueno para empezar, pero más pesado y con complementos propios |
| kubeadm | Instalación «de verdad» en varias máquinas | Para cuando ya sabes: la verás en la especialización |

> [!NOTE]
> Las órdenes `kubectl` y los ficheros YAML son **los mismos** en cualquier clúster. Solo cambia cómo se crea el clúster y cómo se accede desde fuera.

## Requisitos

- Debian 13 (máquina virtual o real) con **4 GB de RAM** como mínimo (mejor 6 – 8) y 20 GB libres.
- Docker Engine funcionando sin `sudo` ([cómo se instala](https://lorenalresusta.github.io/Docker/guia/entorno/)).

## Instalar kubectl

```bash
curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

## Instalar k3d

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d version
```

> [!WARNING]
> Ejecutar un script descargado con `| bash` es cómodo pero exige confiar en el origen. Si prefieres revisarlo antes, descárgalo, léelo y ejecútalo después: `curl -sO https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh && less install.sh && bash install.sh`.

## Crear el clúster del curso

Un servidor y dos nodos de trabajo, y el balanceador de k3d publicando los puertos 80 y 443 del clúster en el **8080** y **8443** de tu equipo:

```bash
k3d cluster create curso --agents 2 \
  -p "8080:80@loadbalancer" -p "8443:443@loadbalancer"
```

```text
INFO[0000] Prep: Network
INFO[0000] Created network 'k3d-curso'
INFO[0001] Created image volume k3d-curso-images
...
INFO[0021] Cluster 'curso' created successfully!
INFO[0021] You can now use it like this:
kubectl cluster-info
```

```bash
kubectl get nodes
```

```text
NAME                 STATUS   ROLES                  AGE   VERSION
k3d-curso-agent-0    Ready    <none>                 30s   v1.33.4+k3s1
k3d-curso-agent-1    Ready    <none>                 30s   v1.33.4+k3s1
k3d-curso-server-0   Ready    control-plane,master   36s   v1.33.4+k3s1
```

Si ves tres nodos `Ready`, **ya tienes Kubernetes**.

## Parar, arrancar y borrar

| Orden | Qué hace |
|---|---|
| `k3d cluster stop curso` | Para el clúster (conserva todo) |
| `k3d cluster start curso` | Lo vuelve a arrancar |
| `k3d cluster list` | Lista los clústeres |
| `k3d cluster delete curso` | Lo borra entero |
| `k3d image import <imagen> -c curso` | Copia al clúster una imagen que has construido con Docker |

> [!TIP]
> Al apagar la máquina virtual, el clúster se para con Docker. Al volver, si `kubectl get nodes` no responde, `k3d cluster start curso`.

## Ayudas opcionales

```bash
# Autocompletado de kubectl con el tabulador (muy recomendable)
echo 'source <(kubectl completion bash)' >> ~/.bashrc
echo 'alias k=kubectl' >> ~/.bashrc
echo 'complete -o default -F __start_kubectl k' >> ~/.bashrc
source ~/.bashrc
```

- **k9s**: una interfaz de texto para ver el clúster en directo (`k9s`). Muy útil, pero aprende primero `kubectl`.
- **Helm**: lo instalarás en la unidad 9.
- **Visual Studio Code** con la extensión *Kubernetes* de Microsoft y *YAML* de Red Hat: avisa de errores en los manifiestos mientras escribes.

## Windows o macOS

Con **Docker Desktop** instalado, k3d y kubectl funcionan igual (`winget install k3d Kubernetes.kubectl` en Windows, `brew install k3d kubectl` en macOS). Docker Desktop trae también su propio Kubernetes de un nodo (*Settings → Kubernetes*), que sirve para casi todo el curso salvo lo que use varios nodos.
