---
title: "1 · Practica"
weight: 2
bookToc: true
---

# 1 · Practica

---

## Ejercicio 1.1 · Tu clúster por dentro

{{< practica num="1.1" tipo="Guiada" duracion="30 min" nivel="1" ra="Despliegue (UD03)" entorno="k8s-lab · k3d" entrega="no" >}}

1. Crea el clúster del curso si no lo tienes y comprueba que hay tres nodos `Ready`.
2. Averigua con `kubectl describe node k3d-curso-agent-0`: cuánta CPU y memoria tiene (`Capacity`), qué versión de containerd usa y qué pods se están ejecutando en él.
3. Lista los pods de `kube-system` mostrando en qué nodo está cada uno.
4. Entra en el contenedor del nodo servidor y lista los contenedores que gestiona containerd **dentro** de él.

{{% details "Solución" %}}
```bash
kubectl get nodes
kubectl describe node k3d-curso-agent-0 | grep -A6 -E '^Capacity|Container Runtime|Non-terminated'
kubectl get pods -n kube-system -o wide
docker exec -it k3d-curso-server-0 crictl ps
```

`crictl` es el «`docker ps`» de containerd. Fíjate: tus pods son contenedores dentro de un contenedor Docker que hace de nodo. En un clúster real, el nodo sería una máquina y `crictl ps` se ejecutaría directamente en ella.
{{% /details %}}

---

## Ejercicio 1.2 · Autocuración en directo

{{< practica num="1.2" tipo="Guiada" duracion="20 min" nivel="1" ra="Despliegue (UD03)" entorno="k8s-lab · k3d" entrega="no" >}}

1. Crea un Deployment `foguera` con la imagen `nginx:1.31-alpine` y **3** réplicas.
2. En otra terminal, deja `kubectl get pods -w` en marcha.
3. Borra **dos** pods a la vez. ¿Cuánto tarda en volver a haber 3?
4. Cambia el número de réplicas a 5 con `kubectl scale` y después a 1. ¿Qué pods se eliminan?
5. Borra el Deployment. ¿Vuelven a aparecer los pods?

{{% details "Solución" %}}
```bash
kubectl create deployment foguera --image=nginx:1.31-alpine --replicas=3
kubectl get pods                                   # copia dos nombres
kubectl delete pod <pod1> <pod2>
kubectl scale deployment foguera --replicas=5
kubectl scale deployment foguera --replicas=1
kubectl delete deployment foguera
```

Los pods nuevos aparecen en uno o dos segundos (la imagen ya está descargada en los nodos). Al bajar a 1 réplica se eliminan primero los pods más nuevos. Al borrar el **Deployment** desaparecen sus pods y ya no vuelven: has cambiado el estado deseado.
{{% /details %}}

---

## Ejercicio 1.3 · Aprende a preguntar

{{< practica num="1.3" tipo="Autónoma" duracion="20 min" nivel="1" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

Sin buscar en Internet, solo con `kubectl`, responde:

1. ¿Cuál es la abreviatura de `deployments`, de `services` y de `persistentvolumeclaims`?
2. ¿Qué tipo de valor espera el campo `spec.replicas` de un Deployment?
3. ¿Qué significa el campo `imagePullPolicy` de un contenedor y qué valores admite?
4. ¿Cuántos tipos de objetos distintos conoce tu clúster?

{{% details "Solución" %}}
```bash
kubectl api-resources | grep -E '^(deployments|services|persistentvolumeclaims) '
kubectl explain deployment.spec.replicas
kubectl explain pod.spec.containers.imagePullPolicy
kubectl api-resources --no-headers | wc -l
```

1. `deploy`, `svc`, `pvc`. 2. Un entero (`<integer>`). 3. Cuándo descargar la imagen: `Always`, `IfNotPresent` o `Never`. 4. Unos 60, según la versión (k3s añade los de Traefik).
{{% /details %}}

---

## Reto 1.4 · Se apaga un nodo

{{< practica num="1.4" tipo="Reto" duracion="30 min" nivel="3" ra="Despliegue (UD05)" entorno="k8s-lab · k3d" entrega="no" >}}

Crea un Deployment con 4 réplicas y comprueba en qué nodos están. Después «apaga» un nodo de trabajo con `docker stop k3d-curso-agent-1` y observa con `kubectl get nodes` y `kubectl get pods -o wide -w` qué pasa durante los siguientes 6 minutos. Explica lo que ves. Al terminar, `docker start k3d-curso-agent-1`.

{{% details "Pistas y explicación" %}}
- Al cabo de unos 40 segundos el nodo pasa a `NotReady`: el kubelet ha dejado de informar.
- Los pods de ese nodo **no se mueven enseguida**: Kubernetes espera **5 minutos** (por si es un corte breve) antes de darlos por perdidos.
- Pasado ese tiempo, los pods del nodo caído quedan en `Terminating` y el Deployment crea otros en los nodos sanos.
- Al volver el nodo, los pods ya recolocados **no** vuelven a su nodo original: Kubernetes no mueve lo que funciona.

Esa espera de 5 minutos se puede ajustar (tolerancias `node.kubernetes.io/unreachable`). Es un buen ejemplo de que la alta disponibilidad hay que diseñarla: lo verás en Despliegue · UD05 · 9.
{{% /details %}}
