---
title: "2 · Practica"
weight: 2
bookToc: true
---

# 2 · Practica

---

## Ejercicio 2.1 · Tu primer manifiesto

{{< practica num="2.1" tipo="Guiada" duracion="30 min" nivel="1" ra="Despliegue (UD03)" entorno="k8s-lab · k3d" entrega="no" >}}

1. Escribe `pod-adminer.yaml`: un pod `adminer` con la imagen `adminer:5`, puerto 8080 y etiquetas `app: foguera` y `capa: herramientas`.
2. Aplícalo y comprueba que está `Running` y en qué nodo.
3. Accede con `port-forward` desde el navegador.
4. Mira sus registros mientras recargas la página.
5. Genera el mismo manifiesto con `kubectl run --dry-run=client -o yaml` y compáralo con el tuyo.

{{% details "Solución" %}}
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: adminer
  labels:
    app: foguera
    capa: herramientas
spec:
  containers:
    - name: adminer
      image: adminer:5
      ports:
        - containerPort: 8080
```

```bash
kubectl apply -f pod-adminer.yaml
kubectl get pod adminer -o wide
kubectl port-forward pod/adminer 8082:8080      # http://localhost:8082
kubectl logs -f adminer                          # en otra terminal
kubectl run adminer --image=adminer:5 --port=8080 -l app=foguera,capa=herramientas --dry-run=client -o yaml
```

El generado añade campos vacíos (`resources: {}`, `status: {}`) y `restartPolicy: Always`. Generar y retocar es una forma rápida de empezar un manifiesto.
{{% /details %}}

---

## Ejercicio 2.2 · Rompe y diagnostica

{{< practica num="2.2" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD03), Mantenimiento (UD03)" entorno="k8s-lab" entrega="no" >}}

Crea estos tres pods, uno a uno. Para cada uno, anota el estado que ves en `kubectl get pods`, la línea de `describe` o de `logs` que explica el fallo y cómo lo arreglarías.

```yaml
# roto-1.yaml
apiVersion: v1
kind: Pod
metadata: {name: roto-1}
spec:
  containers:
    - name: web
      image: nginx:1.31-alpne
---
# roto-2.yaml
apiVersion: v1
kind: Pod
metadata: {name: roto-2}
spec:
  containers:
    - name: db
      image: mariadb:11.8
---
# roto-3.yaml
apiVersion: v1
kind: Pod
metadata: {name: roto-3}
spec:
  containers:
    - name: tarea
      image: busybox:1.37
      command: ["sh", "-c", "echo hola; exit 3"]
```

{{% details "Solución" %}}
| Pod | Estado | Pista | Arreglo |
|---|---|---|---|
| `roto-1` | `ErrImagePull` → `ImagePullBackOff` | Events: `failed to resolve reference "docker.io/library/nginx:1.31-alpne": not found` | Etiqueta mal escrita: `1.31-alpine` |
| `roto-2` | `Error` → `CrashLoopBackOff` | `kubectl logs roto-2 --previous`: *You need to specify one of MARIADB_ROOT_PASSWORD, MARIADB_ROOT_PASSWORD_HASH, MARIADB_ALLOW_EMPTY_ROOT_PASSWORD and MARIADB_RANDOM_ROOT_PASSWORD* | Añadir una variable `env` (unidad 5) |
| `roto-3` | `Error` → `CrashLoopBackOff`, `RESTARTS` subiendo | `describe`: `Last State: Terminated, Reason: Error, Exit Code: 3`; los registros dicen `hola` | Es una tarea que termina: con `restartPolicy: Never` (o un Job) quedaría `Error` sin reintentos; si debe terminar bien, `exit 0` |

```bash
kubectl delete pod roto-1 roto-2 roto-3
```
{{% /details %}}

---

## Ejercicio 2.3 · Dos contenedores, una carpeta

{{< practica num="2.3" tipo="Guiada" duracion="30 min" nivel="2" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

Crea el pod `reloj` de la sección 6 de la teoría. Comprueba que el texto cambia cada 5 segundos con `port-forward`. Después:

1. ¿Qué IP tiene cada contenedor?
2. Borra el pod y créalo otra vez. ¿Se conserva algo de la carpeta `html`?

{{% details "Solución" %}}
```bash
kubectl exec reloj -c nginx -- hostname -i
kubectl exec reloj -c escritor -- hostname -i     # la misma
kubectl delete pod reloj && kubectl apply -f reloj.yaml
```

Los dos contenedores tienen **la misma IP**: es la del pod. Un `emptyDir` se crea vacío con el pod y se borra con él: no sirve para guardar datos (para eso, la unidad 6).
{{% /details %}}

---

## Ejercicio 2.4 · Tu imagen en el clúster

{{< practica num="2.4" tipo="Autónoma" duracion="30 min" nivel="2" ra="Despliegue (UD03)" entorno="k8s-lab · Docker" entrega="no" >}}

Lleva al clúster la imagen `foguera-web:1.0` que construiste en el [ejercicio 4.1 del curso de Docker](https://lorenalresusta.github.io/Docker/ud04-dockerfile/ud04-practicas/) (si no la tienes, constrúyela de nuevo) y ejecútala en un pod `foguera-web`. Comprueba con `port-forward` que se ve tu página.

{{% details "Solución" %}}
```bash
docker image ls foguera-web
k3d image import foguera-web:1.0 -c curso
```

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: foguera-web
  labels: {app: foguera, capa: frontal}
spec:
  containers:
    - name: web
      image: foguera-web:1.0
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 80
```

Si tu imagen usa `nginxinc/nginx-unprivileged` (unidad 8 del curso de Docker), el puerto es el 8080.
{{% /details %}}

---

## Reto 2.5 · Esperar a la base de datos

{{< practica num="2.5" tipo="Reto" duracion="30 min" nivel="3" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

Busca con `kubectl explain pod.spec.initContainers` qué es un contenedor de inicio. Crea un pod con nginx que, antes de arrancar, ejecute un contenedor de inicio que espere hasta que el nombre `basedades` se pueda resolver por DNS. Comprueba que el pod se queda en `Init:0/1`. En la unidad 4 crearás el Service `basedades` y verás que el pod arranca solo.

{{% details "Solución" %}}
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: espera
spec:
  initContainers:
    - name: espera-bd
      image: busybox:1.37
      command: ["sh", "-c", "until nslookup basedades; do echo esperando; sleep 3; done"]
  containers:
    - name: web
      image: nginx:1.31-alpine
```

```bash
kubectl apply -f espera.yaml
kubectl get pod espera                  # Init:0/1
kubectl logs espera -c espera-bd        # "esperando" una y otra vez
```

Los contenedores de inicio se ejecutan **en orden** y cada uno tiene que **terminar bien** antes de que arranquen los contenedores normales. Son el equivalente a `depends_on` de Compose, pero comprobando de verdad que la otra pieza está disponible.
{{% /details %}}
