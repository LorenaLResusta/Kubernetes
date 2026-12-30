---
title: "2 · Aprende"
weight: 1
bookToc: true
---

# 2 · Pods y manifiestos YAML

## Lo que vas a aprender

- Qué es un **pod** y en qué se diferencia de un contenedor.
- Leer y escribir un **manifiesto** YAML: `apiVersion`, `kind`, `metadata`, `spec`.
- Crear, mirar, entrar y borrar pods con `kubectl`.
- Usar **etiquetas** para organizar y encontrar objetos.
- Entender los **estados** de un pod y diagnosticar los más habituales.
- Ejecutar **tus propias imágenes** en el clúster.

---

## 1. Qué es un pod

Kubernetes no ejecuta contenedores sueltos: los mete en **pods**. Un pod es un envoltorio para **uno o varios contenedores** que:

- comparten la **misma dirección IP** (se hablan por `localhost`),
- pueden compartir **volúmenes**,
- se planifican **siempre juntos** en el mismo nodo y nacen y mueren juntos.

```mermaid
flowchart LR
    subgraph P ["Pod  · IP 10.42.1.7"]
      C1["contenedor<br/>web (nginx) :80"]
      C2["contenedor<br/>(opcional) ayudante"]
      V[("volumen<br/>compartido")]
      C1 --- V --- C2
    end
```

> [!TIP]
> **Una comparación.** Un pod es una **vaina de guisantes** (*pod* en inglés): los guisantes (contenedores) van dentro, juntos, y se cosechan a la vez. En la inmensa mayoría de los casos la vaina tiene **un solo guisante**: un pod = un contenedor.

| Docker | Kubernetes |
|---|---|
| Un contenedor con su IP | Un pod con su IP; dentro, normalmente un contenedor |
| `docker run nginx` | Un manifiesto `kind: Pod` (aunque casi nunca se crean así, ver sección 7) |

## 2. Anatomía de un manifiesto

Un manifiesto es un fichero YAML que describe un objeto. Todos tienen **cuatro partes**:

```yaml
apiVersion: v1                # 1. Qué versión de la API define este tipo
kind: Pod                     # 2. Qué tipo de objeto es
metadata:                     # 3. Quién es: nombre, espacio de nombres, etiquetas
  name: web
  labels:
    app: foguera
    capa: frontal
spec:                         # 4. Cómo lo quieres (el estado deseado)
  containers:
    - name: nginx
      image: nginx:1.31-alpine
      ports:
        - containerPort: 80
```

### Repaso rápido de YAML

| Regla | Ejemplo |
|---|---|
| La **sangría** marca qué va dentro de qué. Siempre con **espacios**, nunca tabuladores | `metadata:` y debajo `  name: web` |
| `clave: valor`, con un espacio después de los dos puntos | `name: web` |
| Las listas empiezan con guion | `- name: nginx` |
| Los textos que parecen números o booleanos, entre comillas | `version: "1.0"`, `activo: "true"` |
| Varios objetos en un fichero, separados por `---` | Un Deployment y su Service juntos |

> [!WARNING]
> El 80 % de los errores al empezar son de **sangría**. Configura el editor para que el tabulador inserte dos espacios y usa la extensión YAML de VS Code: subraya el error antes de que llegue al clúster.

## 3. Crear y mirar un pod

Guarda el manifiesto anterior como `pod-web.yaml`:

```bash
kubectl apply -f pod-web.yaml
kubectl get pods
```

```text
pod/web created
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          6s
```

| Columna | Significado |
|---|---|
| `READY` | Contenedores listos / contenedores del pod |
| `STATUS` | Estado (sección 5) |
| `RESTARTS` | Cuántas veces se ha reiniciado algún contenedor. Si sube, algo va mal |
| `AGE` | Tiempo desde que se creó |

### `describe`: el informe completo

```bash
kubectl describe pod web
```

```text
Name:             web
Namespace:        default
Node:             k3d-curso-agent-1/172.19.0.4
Labels:           app=foguera
                  capa=frontal
Status:           Running
IP:               10.42.2.5
Containers:
  nginx:
    Image:          nginx:1.31-alpine
    Port:           80/TCP
    State:          Running
      Started:      ...
    Ready:          True
    Restart Count:  0
...
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  20s   default-scheduler  Successfully assigned default/web to k3d-curso-agent-1
  Normal  Pulling    19s   kubelet            Pulling image "nginx:1.31-alpine"
  Normal  Pulled     15s   kubelet            Successfully pulled image "nginx:1.31-alpine" in 4.1s
  Normal  Created    15s   kubelet            Created container: nginx
  Normal  Started    15s   kubelet            Started container nginx
```

> [!IMPORTANT]
> Los **Events** del final cuentan la historia del pod: el planificador lo asignó a un nodo, el kubelet descargó la imagen, creó el contenedor y lo arrancó. **Cuando algo falla, la explicación casi siempre está aquí.**

### Registros, entrar y acceder

```bash
kubectl logs web                      # lo que escribe nginx
kubectl logs -f web                   # seguirlo (Ctrl+C para salir)
kubectl exec -it web -- sh            # terminal dentro del contenedor
kubectl exec web -- cat /etc/os-release
kubectl port-forward pod/web 8081:80  # http://localhost:8081
```

Fíjate en el `--`: separa las opciones de `kubectl` de la orden que se ejecuta dentro.

### Ver y cambiar

```bash
kubectl get pod web -o wide           # con IP y nodo
kubectl get pod web -o yaml           # todo lo que el clúster sabe del pod
kubectl delete -f pod-web.yaml        # o: kubectl delete pod web
```

> [!TIP]
> **Pruébalo.** Mira `kubectl get pod web -o yaml`: además de lo que escribiste, el clúster ha añadido muchos campos (`status`, valores por defecto, `uid`…). Lo que tú escribes es solo el **estado deseado**; el resto lo rellena Kubernetes.

## 4. Etiquetas

Las **etiquetas** (*labels*) son parejas `clave: valor` que pegas a cualquier objeto. No hacen nada por sí mismas, pero son la forma en que Kubernetes **agrupa y encuentra** cosas: los Services y los Deployments eligen «sus» pods por etiquetas.

{{< ilustra id="ud02-etiquetas" alt="Cuatro pods con etiquetas. El selector app igual a web elige los dos pods que llevan esa etiqueta, estén donde estén y se llamen como se llamen." pie="Se elige por la etiqueta, no por el nombre." >}}

```bash
kubectl get pods --show-labels
kubectl get pods -l app=foguera                 # filtrar
kubectl get pods -l 'capa in (frontal,datos)'
kubectl label pod web entorno=pruebas           # añadir una
kubectl label pod web entorno-                  # quitarla (guion al final)
```

| Etiqueta habitual | Para qué |
|---|---|
| `app: foguera` | A qué aplicación pertenece |
| `capa: frontal` / `datos` | Qué papel cumple |
| `entorno: pruebas` / `produccion` | Dónde se usa |
| `app.kubernetes.io/name`, `app.kubernetes.io/version` | Etiquetas recomendadas oficiales (las usa Helm) |

## 5. Estados y ciclo de vida

```mermaid
stateDiagram-v2
    [*] --> Pending: kubectl apply
    Pending --> ContainerCreating: asignado a un nodo
    ContainerCreating --> Running: imagen descargada y contenedor arrancado
    Running --> Succeeded: el proceso termina bien (código 0)
    Running --> Failed: termina con error y no se reinicia
    Running --> CrashLoopBackOff: se cae una y otra vez
    CrashLoopBackOff --> Running: reintento
    ContainerCreating --> ImagePullBackOff: no puede descargar la imagen
```

| Estado | Qué significa | Qué mirar |
|---|---|---|
| `Pending` | Aún no tiene nodo | `describe`: ¿falta CPU o memoria? ¿un volumen no disponible? |
| `ContainerCreating` | Descargando la imagen o preparando volúmenes | Esperar; si tarda mucho, `describe` |
| `Running` | Al menos un contenedor en marcha | Si `READY` es `0/1`, la sonda de disponibilidad falla (unidad 8) |
| `Completed` / `Succeeded` | Terminó bien. Normal en tareas, raro en servicios | ¿Era una tarea? Si no, el proceso principal ha terminado |
| `ErrImagePull` → `ImagePullBackOff` | No puede descargar la imagen | Nombre o etiqueta mal escritos, registro privado, imagen local no importada |
| `Error` → `CrashLoopBackOff` | El contenedor arranca y se cae; Kubernetes reintenta esperando cada vez más (10 s, 20 s, 40 s… hasta 5 min) | `kubectl logs <pod> --previous` |
| `OOMKilled` | Superó su límite de memoria | Límite demasiado bajo o fuga de memoria (unidad 8) |

El campo `restartPolicy` del pod decide qué hacer cuando un contenedor termina: `Always` (por defecto: servicios), `OnFailure` o `Never` (tareas).

{{< animacion titulo="La vida de un pod" alto="200" >}}
nodos:
  - {id: s1, x: 80, y: 80, t: "Pending", sub: "buscando nodo", w: 120, h: 54, c: 5}
  - {id: s2, x: 240, y: 80, t: "ContainerCreating", sub: "baja la imagen", w: 150, h: 54, c: 3}
  - {id: s3, x: 400, y: 80, t: "Running", sub: "en marcha", w: 120, h: 54, c: 2}
  - {id: s4, x: 560, y: 80, t: "Succeeded", sub: "o Failed", w: 120, h: 54, c: 4}
  - {id: s5, x: 400, y: 170, t: "CrashLoopBackOff", sub: "se cae y reinicia", w: 170, h: 50, c: 6}
  - {id: pod, x: 80, y: 20, t: "pod web", forma: etiqueta, c: 1}
flechas:
  - {id: f1, de: s1, a: s2}
  - {id: f2, de: s2, a: s3}
  - {id: f3, de: s3, a: s4}
  - {id: f4, de: s3, a: s5}
pasos:
  - texto: "`kubectl apply -f pod.yaml`: el pod existe pero aún no tiene nodo. Estado **Pending**."
    mostrar: [s1, pod]
    resaltar: [s1]
  - texto: "El planificador le asigna un nodo y este descarga la imagen: **ContainerCreating**. Si la imagen no existe verás `ErrImagePull`."
    mostrar: [s2, f1]
    mover: {pod: [240, 20]}
    resaltar: [s2]
  - texto: "El contenedor arranca: **Running**. Ojo: «en marcha» no significa «funcionando bien»."
    mostrar: [s3, f2]
    mover: {pod: [400, 20]}
    resaltar: [s3]
  - texto: "Si el proceso termina con error una y otra vez, Kubernetes lo reinicia esperando cada vez más: **CrashLoopBackOff**. Mira `kubectl logs --previous`."
    mostrar: [s5, f4]
    mover: {pod: [400, 205]}
    resaltar: [s5]
  - texto: "Si el proceso acaba (como una tarea), el pod termina en **Succeeded** o **Failed**."
    mostrar: [s4, f3]
    mover: {pod: [560, 20]}
    resaltar: [s4]
{{< /animacion >}}

> [!TIP]
> **`logs` o `describe`.** Si el contenedor llegó a arrancar, empieza por `logs`. Si no llegó, no habrá registros: ve a `describe` y lee los eventos.

## 6. Pods con varios contenedores

A veces dos procesos tienen que ir **pegados**: uno hace el trabajo principal y otro le ayuda (un *sidecar*). Por ejemplo, un contenedor que escribe la web y nginx que la sirve, compartiendo una carpeta:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: reloj
spec:
  volumes:
    - name: html
      emptyDir: {}                      # carpeta temporal compartida; muere con el pod
  containers:
    - name: nginx
      image: nginx:1.31-alpine
      volumeMounts:
        - name: html
          mountPath: /usr/share/nginx/html
    - name: escritor
      image: busybox:1.37
      command: ["sh", "-c"]
      args:
        - while true; do
            echo "<h1>Foguera · $(date +%H:%M:%S)</h1>" > /html/index.html;
            sleep 5;
          done
      volumeMounts:
        - name: html
          mountPath: /html
```

{{< ilustra id="ud02-sidecar" alt="Un pod con dos contenedores. Uno escribe la web en una carpeta compartida y el otro, nginx, la sirve. Comparten la IP, los volúmenes y la vida: nacen y mueren juntos." pie="Dentro del pod, los dos comparten carpeta e IP." >}}

```bash
kubectl apply -f reloj.yaml
kubectl get pod reloj                    # READY 2/2
kubectl logs reloj -c nginx              # con varios contenedores hay que decir cuál
kubectl exec reloj -c nginx -- wget -qO- localhost
```

> [!NOTE]
> Los usos reales de los contenedores auxiliares son: recoger registros, renovar certificados, hacer de proxy (las *service mesh*), o preparar algo antes de que arranque la aplicación (**contenedores de inicio**, `initContainers`, en el reto de la práctica).

## 7. Por qué casi nunca se crean pods sueltos

Borra el pod `web` y… no vuelve. Un pod creado a mano **no tiene a nadie que lo vigile**: si se borra o su nodo cae, se pierde. Por eso, en la práctica, los pods los crea otro objeto:

| Objeto | Para qué | Unidad |
|---|---|---|
| **Deployment** | Aplicaciones sin datos propios (webs, API) | 3 |
| **StatefulSet** | Bases de datos y aplicaciones con identidad y disco propios | 6 |
| **DaemonSet** | Un pod en cada nodo (agentes) | 9 |
| **Job** / **CronJob** | Tareas que terminan / programadas | 8 |

Los pods sueltos solo se usan para **pruebas rápidas**:

```bash
kubectl run prueba --rm -it --image=busybox:1.37 -- sh
```

## 8. Tus propias imágenes

En el curso de Docker construiste `foguera-web:1.0`. Esa imagen está en **tu** Docker, pero los nodos del clúster tienen su propio containerd y no la ven. Hay dos caminos:

| Camino | Cómo | Cuándo |
|---|---|---|
| **Importarla** al clúster de k3d | `k3d image import foguera-web:1.0 -c curso` | Pruebas en tu equipo |
| **Subirla a un registro** | `docker push ghcr.io/<usuario>/foguera-web:1.0` | Siempre en un clúster real |

```yaml
    - name: web
      image: foguera-web:1.0
      imagePullPolicy: IfNotPresent     # usa la importada; no intentes descargarla
```

> [!WARNING]
> Con la etiqueta `latest` (o sin etiqueta), Kubernetes usa `imagePullPolicy: Always` e intenta descargarla de Docker Hub aunque la hayas importado: `ImagePullBackOff`. **Pon siempre una versión** a tus imágenes.

## 9. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| `error: error parsing pod.yaml: error converting YAML to JSON: yaml: line 7: mapping values are not allowed in this context` | Sangría o dos puntos mal puestos | Revisa la línea indicada y la anterior |
| `error validating data: ValidationError(Pod.spec.containers[0]): unknown field "port"` | Campo mal escrito | `kubectl explain pod.spec.containers` (es `ports`) |
| `ImagePullBackOff` | Imagen inexistente, etiqueta mal escrita o no importada | `describe` → Events: `Failed to pull image ... not found` |
| `CrashLoopBackOff` | La aplicación se cae al arrancar | `kubectl logs <pod> --previous` |
| `Error from server (BadRequest): a container name must be specified for pod reloj, choose one of: [nginx escritor]` | Pod con varios contenedores | Añade `-c <contenedor>` |
| `The Pod "web" is invalid: spec: Forbidden: pod updates may not change fields other than ...` | Casi nada de un pod se puede cambiar en caliente | Bórralo y créalo otra vez (o usa un Deployment, que lo hace por ti) |

## 10. Resumen en cinco líneas

1. Un pod es uno (o varios) contenedores con la misma IP y volúmenes compartidos.
2. Todo manifiesto tiene `apiVersion`, `kind`, `metadata` y `spec`; la sangría, con espacios.
3. `apply` para crear, `get` para ver, `describe` (Events) para entender, `logs` y `exec` para mirar dentro.
4. Las etiquetas agrupan objetos y son la base de los selectores.
5. Los pods sueltos no se recuperan: se crean a través de Deployments y compañía.

## 11. Comprueba que lo has entendido

{{< quiz >}}
- q: "Dos contenedores del mismo pod, ¿cómo se comunican?"
  options: ["Por el nombre del pod", "Por `localhost`, porque comparten la dirección IP", "No pueden", "A través de un Service obligatoriamente"]
  answer: 1
  explain: "Los contenedores de un pod comparten el espacio de red: se ven en `localhost` en puertos distintos."
- q: "Un pod está en `CrashLoopBackOff`. ¿Qué orden es la más útil?"
  options: ["`kubectl get nodes`", "`kubectl logs <pod> --previous`", "`kubectl delete node`", "`docker ps`"]
  answer: 1
  explain: "El contenedor arranca y se cae: los registros del intento anterior dicen por qué."
- q: "¿Para qué sirven las etiquetas?"
  options: ["Para dar nombre al pod", "Para agrupar y seleccionar objetos (los Services y Deployments las usan para encontrar sus pods)", "Para cifrar el pod", "Solo para decorar"]
  answer: 1
  explain: "Los selectores por etiqueta son el pegamento entre objetos en Kubernetes."
- q: "Has importado `foguera-web:latest` al clúster y el pod da `ImagePullBackOff`. ¿Por qué?"
  options: ["Porque k3d no admite imágenes propias", "Porque con `latest` Kubernetes intenta descargarla siempre del registro", "Porque falta un Service", "Porque el pod no tiene etiquetas"]
  answer: 1
  explain: "Con `latest` la política por defecto es `Always`. Usa una versión (`1.0`) o `imagePullPolicy: IfNotPresent`."
- q: "¿Qué parte del manifiesto describe el estado deseado?"
  options: ["`apiVersion`", "`metadata`", "`spec`", "`status`"]
  answer: 2
  explain: "`spec` es lo que pides. `status` lo rellena el clúster con lo que hay."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD03 · 4. El modelo declarativo: objetos y YAML](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#4-el-modelo-declarativo-objetos-y-yaml) y [5. Pods](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#5-pods); práctica [3.2 · Pods y manifiestos YAML](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-practicas/#práctica-32--pods-y-manifiestos-yaml).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud02-pods/ud02-juego/): quiz, parejas y caza de errores.
