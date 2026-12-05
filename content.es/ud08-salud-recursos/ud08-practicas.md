---
title: "8 · Practica"
weight: 2
bookToc: true
---

# 8 · Practica

---

## Ejercicio 8.1 · Sondas para la foguera

{{< practica num="8.1" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD03)" entorno="k8s-lab · k3d" entrega="no" >}}

1. Añade al StatefulSet `db` una `startupProbe` y una `readinessProbe` con `healthcheck.sh` (como en la teoría).
2. Añade a la web una `readinessProbe` y una `livenessProbe` HTTP.
3. Escala `db` a 0 réplicas. ¿Qué pasa con las webs: se reinician o dejan de estar listas? Mira los Endpoints del Service `web`.
4. Vuelve a escalar `db` a 1.

{{% details "Solución" %}}
Con la sonda de disponibilidad en `/` (que consulta la base de datos), al quitar la base de datos el PHP responde **500**: las webs pasan a `0/1` y salen de los Endpoints. Si la `livenessProbe` también apunta a `/`, además **se reinician en bucle**, que es justo el error de la sección 1 de la teoría.

La solución correcta es que la sonda de vida compruebe algo que no dependa de la base de datos. Añade a la imagen un `public/salut.php` con `<?php echo "ok";` (versión `foguera-socis:1.1`) y úsalo en la `livenessProbe`:

```yaml
          readinessProbe:
            httpGet: {path: /, port: 80}
            periodSeconds: 5
            failureThreshold: 2
          livenessProbe:
            httpGet: {path: /salut.php, port: 80}
            periodSeconds: 10
            failureThreshold: 3
```

```bash
kubectl scale sts db -n foguera --replicas=0
kubectl get pods -n foguera -w
kubectl get endpointslices -n foguera -l kubernetes.io/service-name=web
kubectl scale sts db -n foguera --replicas=1
```

> Observa que la sonda de disponibilidad en `/` **suma una visita** cada 5 segundos por réplica. En una aplicación real se usa una ruta propia (`/listo`) que comprueba la base de datos sin escribir.
{{% /details %}}

---

## Ejercicio 8.2 · Provoca un OOMKilled

{{< practica num="8.2" tipo="Guiada" duracion="20 min" nivel="1" ra="Mantenimiento (UD03)" entorno="k8s-lab" entrega="no" >}}

Crea un pod `glot` con `python:3.13-alpine`, límite de memoria de 32 Mi y la orden `python -c "x = bytearray(100*1024*1024); import time; time.sleep(3600)"`. Diagnostica qué le pasa con `get` y `describe`.

{{% details "Solución" %}}
```yaml
apiVersion: v1
kind: Pod
metadata: {name: glot}
spec:
  containers:
    - name: py
      image: python:3.13-alpine
      command: ["python", "-c", "x = bytearray(100*1024*1024); import time; time.sleep(3600)"]
      resources:
        requests: {memory: 16Mi}
        limits: {memory: 32Mi}
```

```bash
kubectl apply -f glot.yaml
kubectl get pod glot -w                        # OOMKilled → CrashLoopBackOff
kubectl describe pod glot | grep -A4 'Last State'
```

```text
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
```

Es el mismo 137 que viste en el [curso de Docker](https://lorenalresusta.github.io/Docker/ud08-buenas-practicas/ud08-teoria/#5-límites-de-recursos), ahora con el motivo escrito.
{{% /details %}}

---

## Ejercicio 8.3 · Escalado automático con carga

{{< practica num="8.3" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

1. Pon a la web peticiones de `cpu: 50m` y `memory: 64Mi` y límite de memoria de `128Mi`. Quita `replicas` del manifiesto.
2. Crea el HPA de la teoría (2 – 8 réplicas, 60 %).
3. Genera carga desde dentro del clúster y observa el HPA y los pods en dos terminales.
4. Para la carga y mide cuánto tarda en volver a 2 réplicas.

{{% details "Solución" %}}
```bash
kubectl apply -f socis.yaml -f hpa.yaml
kubectl get hpa -n foguera -w                         # terminal 1
kubectl run carga -n foguera --rm -it --image=busybox:1.37 -- \
  sh -c 'while true; do wget -qO- web >/dev/null; done'     # terminal 2 (Ctrl+C para parar)
```

Con un solo bucle quizá no llegue: abre dos o tres. Al parar, el HPA tarda unos **5 minutos** en empezar a bajar (`stabilizationWindowSeconds` de bajada). Se puede ajustar en `spec.behavior.scaleDown`.
{{% /details %}}

---

## Ejercicio 8.4 · Copia nocturna

{{< practica num="8.4" tipo="Autónoma" duracion="40 min" nivel="2" ra="Mantenimiento (UD04)" entorno="k8s-lab" entrega="no" >}}

1. Crea un PVC `copies` de 1 GiB y el CronJob `copia-bd` de la teoría.
2. Lánzalo a mano con `kubectl create job --from=cronjob/...` y comprueba que hay un fichero `.sql.gz`.
3. ¿Cómo sacarías esa copia del clúster a tu equipo?
4. Cambia el horario para que se ejecute cada 2 minutos y comprueba el historial de Jobs. Después, déjalo como estaba.

{{% details "Solución" %}}
```bash
kubectl apply -f copies-pvc.yaml -f cronjob.yaml
kubectl create job --from=cronjob/copia-bd copia-ahora -n foguera
kubectl wait --for=condition=complete job/copia-ahora -n foguera --timeout=60s
kubectl run ver -n foguera --rm -it --image=busybox:1.37 \
  --overrides='{"spec":{"volumes":[{"name":"c","persistentVolumeClaim":{"claimName":"copies"}}],"containers":[{"name":"ver","image":"busybox:1.37","command":["ls","-l","/c"],"volumeMounts":[{"name":"c","mountPath":"/c"}]}]}}'
```

Para sacarla: un pod que monte el PVC y `kubectl cp foguera/<pod>:/copies/<fichero> .`. Con `schedule: "*/2 * * * *"`, `kubectl get jobs -n foguera` muestra como mucho 3 completados (`successfulJobsHistoryLimit`).

> Si el PVC `copies` es RWO y el Job va a otro nodo distinto del de la primera vez, en k3d con `local-path` el pod se planificará en el nodo donde está el volumen. En un clúster real con varias zonas, las copias van a almacenamiento de objetos.
{{% /details %}}

---

## Reto 8.5 · La sonda que lo rompe todo

{{< practica num="8.5" tipo="Reto" duracion="30 min" nivel="3" ra="Despliegue (UD03), Mantenimiento (UD03)" entorno="k8s-lab" entrega="no" >}}

Este Deployment arranca y a los pocos segundos entra en un bucle de reinicios. La aplicación no tiene ningún fallo. Encuéntralo y arréglalo **sin** quitar las sondas.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: lento}
spec:
  replicas: 1
  selector: {matchLabels: {app: lento}}
  template:
    metadata: {labels: {app: lento}}
    spec:
      containers:
        - name: app
          image: busybox:1.37
          command: ["sh", "-c", "echo arrancando; sleep 40; echo listo > /tmp/listo; httpd -f -p 8080"]
          livenessProbe:
            httpGet: {path: /, port: 8080}
            periodSeconds: 5
            failureThreshold: 3
```

{{% details "Solución" %}}
La aplicación tarda 40 s en escuchar y la sonda de vida la da por muerta a los 15 s (3 fallos × 5 s): Kubernetes la reinicia antes de que pueda arrancar, para siempre.

```yaml
          startupProbe:
            exec: {command: ["cat", "/tmp/listo"]}
            periodSeconds: 5
            failureThreshold: 12        # hasta 60 s para arrancar
          livenessProbe:
            tcpSocket: {port: 8080}
            periodSeconds: 5
            failureThreshold: 3
```

Mientras la `startupProbe` no acierta, la de vida no se ejecuta. (La sonda de vida pasa a `tcpSocket` porque `httpd` sin ficheros responde 404 en `/`, que la sonda HTTP consideraría un fallo.)
{{% /details %}}
