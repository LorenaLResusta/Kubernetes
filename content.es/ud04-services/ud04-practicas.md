---
title: "4 · Practica"
weight: 2
bookToc: true
---

# 4 · Practica

---

## Ejercicio 4.1 · Un Service para la web

{{< practica num="4.1" tipo="Guiada" duracion="30 min" nivel="1" ra="Despliegue (UD04)" entorno="k8s-lab · k3d" entrega="no" >}}

1. Añade a `web.yaml` (unidad 3) un Service ClusterIP `web` en el puerto 80.
2. Comprueba sus Endpoints. ¿Cuántas direcciones hay? Escala a 5 y vuelve a mirar.
3. Accede con `kubectl port-forward svc/web 8081:80`.
4. Desde un pod temporal, pide la página por nombre corto y por nombre completo.

{{% details "Solución" %}}
```yaml
---
apiVersion: v1
kind: Service
metadata:
  name: web
  labels: {app: foguera}
spec:
  selector: {app: foguera, capa: frontal}
  ports:
    - name: http
      port: 80
      targetPort: 80
```

```bash
kubectl apply -f web.yaml
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl scale deploy web --replicas=5 && kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl run tmp --rm -it --image=busybox:1.37 -- sh -c 'wget -qO- web | head -5; wget -qO- web.default.svc.cluster.local | head -5'
```
{{% /details %}}

---

## Ejercicio 4.2 · ¿Quién me contesta?

{{< practica num="4.2" tipo="Guiada" duracion="30 min" nivel="2" ra="Despliegue (UD04)" entorno="k8s-lab" entrega="no" >}}

Despliega 3 réplicas de `traefik/whoami:v1.11` (una web que responde con el nombre del pod que atiende) con su Service `quien`. Haz 10 peticiones seguidas desde un pod temporal y cuenta cuántas atiende cada pod.

{{% details "Solución" %}}
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: quien}
spec:
  replicas: 3
  selector: {matchLabels: {app: quien}}
  template:
    metadata: {labels: {app: quien}}
    spec:
      containers:
        - name: whoami
          image: traefik/whoami:v1.11
          ports: [{containerPort: 80}]
---
apiVersion: v1
kind: Service
metadata: {name: quien}
spec:
  selector: {app: quien}
  ports: [{port: 80, targetPort: 80}]
```

```bash
kubectl apply -f quien.yaml
kubectl run tmp --rm -it --image=busybox:1.37 -- sh -c \
  'for i in $(seq 10); do wget -qO- quien | grep Hostname; done' | sort | uniq -c
```

```text
      4 Hostname: quien-5b9d8f7c6-4kq8z
      3 Hostname: quien-5b9d8f7c6-m2x7p
      3 Hostname: quien-5b9d8f7c6-tw9rd
```

El reparto es aproximadamente equitativo (kube-proxy elige al azar), no estrictamente por turnos.
{{% /details %}}

---

## Ejercicio 4.3 · Desde fuera

{{< practica num="4.3" tipo="Autónoma" duracion="30 min" nivel="2" ra="Despliegue (UD04)" entorno="k8s-lab · Linux" entrega="no" >}}

Publica `quien` de dos formas y accede desde tu equipo (no desde un pod):

1. Como **NodePort** en el 30090. Prueba con la IP de **cada uno** de los tres nodos.
2. Como **LoadBalancer** en el puerto 9090.

¿Qué nodo contesta? ¿Responde siempre el pod del nodo al que llamas?

{{% details "Solución" %}}
```bash
kubectl patch svc quien -p '{"spec":{"type":"NodePort","ports":[{"port":80,"targetPort":80,"nodePort":30090}]}}'
for ip in $(kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'); do
  curl -s http://$ip:30090 | grep Hostname
done
kubectl patch svc quien -p '{"spec":{"type":"LoadBalancer","ports":[{"port":9090,"targetPort":80,"nodePort":30090}]}}'
kubectl get svc quien
curl -s http://<una-EXTERNAL-IP>:9090 | grep Hostname
```

Cualquier nodo acepta la conexión aunque el pod esté en otro: kube-proxy la reenvía. Por eso no siempre contesta un pod del nodo al que llamas. (Con `externalTrafficPolicy: Local` solo responden los nodos que tienen un pod, y se conserva la IP de origen del cliente.)
{{% /details %}}

---

## Reto 4.4 · El Service que no funciona

{{< practica num="4.4" tipo="Reto" duracion="30 min" nivel="3" ra="Despliegue (UD04), Mantenimiento (UD03)" entorno="k8s-lab" entrega="no" >}}

Aplica este fichero. La web no responde a través del Service `tienda`. Encuentra **los dos** errores usando solo `kubectl get`, `describe` y un pod temporal.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: tienda}
spec:
  replicas: 2
  selector: {matchLabels: {app: tienda}}
  template:
    metadata: {labels: {app: tienda}}
    spec:
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.31-alpine
---
apiVersion: v1
kind: Service
metadata: {name: tienda}
spec:
  selector: {app: Tienda}
  ports: [{port: 80, targetPort: 80}]
```

{{% details "Solución" %}}
1. `kubectl get endpointslices -l kubernetes.io/service-name=tienda` → sin endpoints. El selector dice `Tienda` (mayúscula) y las etiquetas son `tienda`: **distinguen mayúsculas**.
2. Corregido el selector, hay endpoints pero `wget -qO- tienda` da *Connection refused*: la imagen `nginx-unprivileged` escucha en el **8080**, no en el 80. `targetPort: 8080`.

```bash
kubectl exec deploy/tienda -- netstat -tln     # muestra :8080
```
{{% /details %}}
