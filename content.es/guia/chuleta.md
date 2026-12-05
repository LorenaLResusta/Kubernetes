---
title: "Chuleta de kubectl"
weight: 40
bookToc: true
---

# Chuleta de `kubectl`

Entre `< >` lo que tienes que cambiar. Con el alias `k=kubectl` todo se escribe más rápido.

## Ver

| Orden | Qué hace |
|---|---|
| `kubectl get nodes` | Nodos del clúster |
| `kubectl get pods` · `get po -o wide` | Pods (con nodo e IP) |
| `kubectl get deploy,rs,po,svc` | Varios tipos a la vez |
| `kubectl get all -n <ns>` | Casi todo de un espacio de nombres |
| `kubectl get pods -A` | Pods de todos los espacios de nombres |
| `kubectl get pods -l app=web` | Filtrar por etiqueta |
| `kubectl get pods -w` | Seguir los cambios en directo (Ctrl+C para salir) |
| `kubectl get <obj> <nombre> -o yaml` | El objeto completo en YAML |
| `kubectl describe <obj> <nombre>` | Detalle y **Events** |
| `kubectl get events --sort-by=.lastTimestamp` | Últimos eventos |
| `kubectl top nodes` · `top pods` | Consumo de CPU y memoria |

## Crear y cambiar

| Orden | Qué hace |
|---|---|
| `kubectl apply -f <fichero o carpeta>` | Crea o actualiza lo que describe el YAML |
| `kubectl delete -f <fichero>` | Borra lo que describe el YAML |
| `kubectl diff -f <fichero>` | Qué cambiaría antes de aplicarlo |
| `kubectl create deployment web --image=nginx:1.31-alpine --dry-run=client -o yaml > web.yaml` | Generar un YAML de partida |
| `kubectl scale deploy/<nombre> --replicas=3` | Cambiar el número de réplicas |
| `kubectl set image deploy/<nombre> <contenedor>=<imagen>` | Cambiar la imagen |
| `kubectl rollout status · history · undo deploy/<nombre>` | Seguir, ver historial y deshacer una actualización |
| `kubectl rollout restart deploy/<nombre>` | Recrear todos los pods |
| `kubectl edit <obj> <nombre>` | Editar en el clúster (mejor cambia el YAML y `apply`) |
| `kubectl label` · `annotate` | Poner etiquetas y anotaciones |

## Depurar

| Orden | Qué hace |
|---|---|
| `kubectl logs <pod>` · `-f` · `--previous` | Registros · seguirlos · los del contenedor anterior |
| `kubectl logs deploy/<nombre>` | Registros de un pod del Deployment |
| `kubectl exec -it <pod> -- sh` | Terminal dentro del pod |
| `kubectl port-forward svc/<nombre> 8080:80` | Acceder a un Service desde tu equipo sin publicarlo |
| `kubectl run tmp --rm -it --image=busybox:1.37 -- sh` | Pod de usar y tirar para probar la red y el DNS |
| `kubectl debug -it <pod> --image=busybox:1.37` | Contenedor de depuración junto a uno que no tiene shell |

## Espacios de nombres y contexto

| Orden | Qué hace |
|---|---|
| `kubectl get ns` · `create ns <nombre>` | Ver y crear espacios de nombres |
| `kubectl config set-context --current --namespace=<ns>` | Trabajar por defecto en otro espacio de nombres |
| `kubectl config get-contexts` · `use-context <ctx>` | Ver y cambiar de clúster |
| `kubectl explain deployment.spec.template.spec.containers` | Documentación de cualquier campo, sin salir de la terminal |
| `kubectl api-resources` | Todos los tipos de objetos y sus abreviaturas |

## Abreviaturas

`po` pods · `deploy` deployments · `rs` replicasets · `svc` services · `ing` ingresses · `cm` configmaps · `pv` · `pvc` · `sc` storageclasses · `sts` statefulsets · `ns` namespaces · `hpa` · `cj` cronjobs · `sa` serviceaccounts · `netpol` networkpolicies

## k3d y Helm

| Orden | Qué hace |
|---|---|
| `k3d cluster create curso --agents 2 -p "8080:80@loadbalancer" -p "8443:443@loadbalancer"` | Crear el clúster del curso |
| `k3d cluster stop · start · delete curso` | Parar, arrancar, borrar |
| `k3d image import <imagen> -c curso` | Llevar una imagen local al clúster |
| `helm repo add <nombre> <url>` · `helm repo update` | Añadir y actualizar repositorios de charts |
| `helm install <release> <chart> -f valores.yaml -n <ns> --create-namespace` | Instalar |
| `helm upgrade` · `helm rollback` · `helm uninstall <release>` | Actualizar, deshacer, desinstalar |
| `helm list -A` · `helm show values <chart>` | Ver lo instalado · ver los valores configurables |
