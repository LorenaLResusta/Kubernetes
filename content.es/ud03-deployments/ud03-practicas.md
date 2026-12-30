---
title: "3 · Practica"
weight: 2
bookToc: true
---

# 3 · Practica

---

## Ejercicio 3.1 · La web de la foguera con tres réplicas

{{< practica num="3.1" tipo="Guiada" duracion="30 min" nivel="1" ra="Despliegue (UD03)" entorno="k8s-lab · k3d" entrega="no" >}}

1. Escribe `web.yaml` con un Deployment `web` de 3 réplicas de `foguera-web:1.0` (importada al clúster en la práctica 2.4), etiquetas `app: foguera`, `capa: frontal`, y `maxUnavailable: 0`.
2. Aplícalo y comprueba que hay un Deployment, un ReplicaSet y tres pods repartidos entre nodos.
3. Borra el ReplicaSet. ¿Qué pasa?
4. Escala a 5 cambiando el fichero.

{{< ilustra id="ud03-p-replicas" alt="Lo que se va a ver en el ejercicio: un Deployment crea un ReplicaSet y este crea los pods." pie="Los tres niveles que debes localizar con kubectl get." >}}

{{% details "Solución" %}}
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels: {app: foguera}
spec:
  replicas: 3
  selector:
    matchLabels: {app: foguera, capa: frontal}
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}
  template:
    metadata:
      labels: {app: foguera, capa: frontal}
    spec:
      containers:
        - name: web
          image: foguera-web:1.0
          imagePullPolicy: IfNotPresent
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f web.yaml
kubectl get deploy,rs,pods -l app=foguera -o wide
kubectl delete rs -l app=foguera      # el Deployment crea otro ReplicaSet con el mismo nombre
```

El Deployment ve que no hay ningún ReplicaSet para su plantilla y lo vuelve a crear, con pods nuevos.
{{% /details %}}

---

## Ejercicio 3.2 · Versión nueva

{{< practica num="3.2" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD03), Mantenimiento (UD04)" entorno="k8s-lab · Docker" entrega="no" >}}

1. Cambia el texto de la página de la foguera, construye `foguera-web:1.1` e impórtala al clúster.
2. En una terminal deja `kubectl get pods -l app=foguera -w`; en otra, deja un bucle que pida la página cada segundo:

   ```bash
   kubectl port-forward deploy/web 8081:80 &
   while true; do curl -s localhost:8081 | grep -o '<h1>.*</h1>'; sleep 1; done
   ```

3. Cambia la imagen en `web.yaml` a `1.1`, añade la anotación `kubernetes.io/change-cause` y aplica. Observa las dos terminales.
4. Consulta el historial.

{{% details "Solución" %}}
```bash
docker build -t foguera-web:1.1 . && k3d image import foguera-web:1.1 -c curso
kubectl apply -f web.yaml
kubectl rollout status deploy/web
kubectl rollout history deploy/web
```

En la primera terminal se ve cómo nacen pods nuevos y terminan los viejos de uno en uno. En la segunda, el título cambia de la versión vieja a la nueva.

> `port-forward` a un Deployment se ata a **un** pod: cuando ese pod se borra, el túnel se corta. En la unidad 4 lo harás contra un Service, que reparte entre todos y no se corta.
{{% /details %}}

---

## Ejercicio 3.3 · Una versión que no funciona

{{< practica num="3.3" tipo="Guiada" duracion="20 min" nivel="2" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

Despliega a propósito `foguera-web:1.2` (que no existe). Comprueba que la web sigue funcionando con la 1.1, mira el estado con `rollout status` y vuelve atrás. Arregla también el fichero.

{{% details "Solución" %}}
```bash
kubectl set image deploy/web web=foguera-web:1.2
kubectl get pods -l app=foguera          # 3 Running (1.1) + 1 ImagePullBackOff
kubectl rollout status deploy/web --timeout=30s
kubectl rollout undo deploy/web
kubectl rollout history deploy/web
```

Gracias a `maxUnavailable: 0` ningún pod viejo se ha retirado. Tras el `undo`, el pod roto desaparece. Y si el fichero sigue diciendo `1.1`, ya está bien; si lo habías cambiado a `1.2`, corrígelo.
{{% /details %}}

---

## Reto 3.4 · Mide el corte

{{< practica num="3.4" tipo="Reto" duracion="40 min" nivel="3" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

Compara cuántas peticiones fallan al actualizar entre 1.0 y 1.1 con la estrategia `Recreate` y con `RollingUpdate` + `maxUnavailable: 0`. Para que el bucle de peticiones no dependa de un pod concreto, lánzalo **desde dentro del clúster** contra un Service (adelántate a la unidad 4 con `kubectl expose deploy/web --port 80`).

{{% details "Pistas" %}}
```bash
kubectl expose deploy/web --port 80
kubectl run carga --rm -it --image=busybox:1.37 -- sh -c \
  'ok=0; ko=0; for i in $(seq 1 120); do if wget -qO- -T 1 web >/dev/null 2>&1; then ok=$((ok+1)); else ko=$((ko+1)); fi; sleep 0.5; done; echo "ok=$ok fallos=$ko"'
```

Lanza la actualización mientras corre el bucle. Con `Recreate` verás varios fallos (el tiempo entre que mueren los viejos y arrancan los nuevos). Con `RollingUpdate` normalmente 0, aunque puede escaparse alguno: los pods se dan por listos antes de que nginx responda y se retiran sin terminar las peticiones en curso. Las **sondas** de la unidad 8 cierran ese hueco.
{{% /details %}}
