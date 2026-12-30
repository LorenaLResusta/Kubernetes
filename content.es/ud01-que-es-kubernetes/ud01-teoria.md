---
title: "1 · Aprende"
weight: 1
bookToc: true
---

# 1 · Qué es Kubernetes

## Lo que vas a aprender

- Qué problemas aparecen cuando una aplicación con contenedores tiene que funcionar **siempre** y para **mucha gente**.
- Qué es un **orquestador** y por qué Kubernetes es el más usado.
- Las **piezas de un clúster**: plano de control y nodos.
- La idea más importante del curso: el **estado deseado**.
- Crear tu clúster con **k3d** y dar tus primeras órdenes con **`kubectl`**.

---

## 1. El problema: Compose se queda corto

Al final del curso de Docker tenías la aplicación de socios de la foguera funcionando con `docker compose up -d` en **un** equipo. Perfecto para clase. Ahora imagina que la usan todas las fogueras de Alicante durante las Hogueras:

| Situación | Con Docker Compose en un equipo |
|---|---|
| El equipo se estropea a las 3 de la mañana | La web se cae hasta que alguien lo arregla |
| Hay diez veces más visitas la noche de la *cremà* | Un solo equipo no da abasto; repartir entre varios es manual |
| Hay que actualizar la aplicación | `docker compose up -d` para el contenedor viejo y arranca el nuevo: unos segundos sin servicio |
| La versión nueva tiene un fallo | Volver atrás a mano, deprisa y con nervios |
| Un contenedor se queda colgado pero no se para | `restart` no lo detecta: sigue «en marcha» pero no responde |

{{< ilustra id="ud01-compose-k8s" alt="Compose maneja contenedores en un solo servidor: si se apaga, todo para. Kubernetes reparte los contenedores en varios nodos: si uno cae, crea sus contenedores en otro." pie="Con un solo servidor, si cae, cae todo. Con varios nodos, el trabajo se muda." >}}

Hace falta alguien que **vigile** continuamente, **reparta** el trabajo entre varias máquinas, **sustituya** lo que falla y **actualice** sin cortar. Ese alguien es un **orquestador**.

## 2. Qué es Kubernetes

**Kubernetes** (en griego, «timonel»; abreviado **K8s**, por las 8 letras entre la K y la s) es un orquestador de contenedores. Lo creó Google a partir de su experiencia con miles de servidores y desde 2015 lo mantiene la *Cloud Native Computing Foundation*. Hoy lo ofrecen todos los proveedores de nube y es el estándar de facto.

> [!TIP]
> **Una comparación.** Piensa en el **jefe de cocina** de un restaurante muy grande. No cocina él: recibe los pedidos («quiero 3 paellas en la mesa 5»), reparte el trabajo entre los cocineros (los nodos), comprueba constantemente cómo va todo y, si un cocinero se pone malo, pasa su trabajo a otro. Tú solo le dices **qué** quieres, no **cómo** hacerlo.

Kubernetes **no sustituye a Docker**: sigue ejecutando contenedores creados a partir de imágenes como las que ya sabes construir. Lo que añade es la capa de organización por encima.

## 3. Las piezas de un clúster

Un **clúster** es un conjunto de máquinas (**nodos**) que Kubernetes gestiona como si fuera una sola.

```mermaid
flowchart TB
    U["Tú<br/>kubectl"] --> API
    subgraph CP ["Plano de control (el «cerebro»)"]
      API["kube-apiserver<br/>la puerta de entrada"]
      ETCD[("etcd<br/>el estado de todo")]
      SCH["kube-scheduler<br/>decide en qué nodo va cada pod"]
      CM["controller-manager<br/>los bucles que vigilan"]
      API <--> ETCD
      SCH <--> API
      CM <--> API
    end
    subgraph N1 ["Nodo 1"]
      K1["kubelet"] --> R1["containerd"] --> P1["pods"]
      KP1["kube-proxy"]
    end
    subgraph N2 ["Nodo 2"]
      K2["kubelet"] --> R2["containerd"] --> P2["pods"]
      KP2["kube-proxy"]
    end
    API <--> K1
    API <--> K2
```

| Pieza | Dónde | Qué hace | Comparación |
|---|---|---|---|
| **kube-apiserver** | Plano de control | Recibe todas las peticiones. Nadie toca etcd ni los nodos directamente: todo pasa por aquí | El mostrador de pedidos |
| **etcd** | Plano de control | Base de datos con el estado de todos los objetos | La libreta de pedidos |
| **kube-scheduler** | Plano de control | Elige el nodo donde se ejecutará cada pod nuevo, según los recursos libres | Quien reparte los platos entre cocineros |
| **controller-manager** | Plano de control | Bucles que comparan lo que **debería** haber con lo que **hay** y corrigen | El jefe que da vueltas mirando |
| **kubelet** | Cada nodo | Arranca y vigila los contenedores que le asignan e informa al API server | El cocinero |
| **containerd** | Cada nodo | El motor que ejecuta contenedores (el mismo que usa Docker por debajo) | Los fogones |
| **kube-proxy** | Cada nodo | Configura la red para que los Services lleguen a los pods | Los camareros que llevan cada plato a su mesa |

> [!NOTE]
> En un clúster real el plano de control suele estar en tres máquinas propias (por si una falla) y los pods de las aplicaciones van en los nodos de trabajo. En k3d todo va dentro de contenedores Docker en tu equipo, pero las piezas son las mismas.

## 4. La idea clave: estado deseado

En Docker das **órdenes**: «arranca», «para», «borra». En Kubernetes **describes cómo quieres que esté el sistema** y el clúster trabaja sin parar para que la realidad coincida con tu descripción.

```mermaid
flowchart LR
    D["Estado deseado<br/>(lo que escribes en YAML)<br/>«3 copias de la web»"] --> C{"Controlador<br/>compara"}
    R["Estado real<br/>(lo que hay)<br/>«2 copias funcionando»"] --> C
    C -- "falta 1" --> A["Actúa:<br/>crea otra copia"]
    A --> R
```

> [!IMPORTANT]
> Es como un **termostato**: no le dices «enciende la calefacción 20 minutos», le dices «quiero 21 grados» y él enciende y apaga lo que haga falta, todo el rato. Si un pod se muere, **nadie tiene que enterarse**: el controlador ve que faltan copias y crea otra. A esto se le llama **autocuración**.

Por eso en Kubernetes casi todo se escribe en **ficheros YAML** (manifiestos) que se aplican con `kubectl apply -f`. Esos ficheros se guardan en Git y son la documentación viva de lo que hay en el clúster.

{{< animacion titulo="El bucle de control: Kubernetes corrige solo" alto="230" >}}
nodos:
  - {id: des, x: 100, y: 60, t: "Estado deseado", sub: "replicas: 3", w: 160, h: 56, c: 5}
  - {id: ctl, x: 100, y: 170, t: "Controlador", sub: "compara sin parar", w: 160, h: 56, c: 3}
  - {id: n1, x: 400, y: 115, t: "", w: 380, h: 170, c: 4}
  - {id: nt, x: 400, y: 45, t: "Estado real (nodos)", forma: texto, w: 200, h: 20}
  - {id: p1, x: 290, y: 125, t: "web-1", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: p2, x: 400, y: 125, t: "web-2", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: p3, x: 510, y: 125, t: "web-3", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: p4, x: 510, y: 125, t: "web-4", forma: circulo, r: 28, c: 2, lleno: true}
  - {id: cnt, x: 400, y: 180, t: "3 de 3 en marcha", forma: texto, w: 200, h: 20}
flechas:
  - {id: f1, de: des, a: ctl}
pasos:
  - texto: "Tú no das órdenes paso a paso: **declaras** lo que quieres. Aquí, tres copias de la web."
    mostrar: [des, n1, nt]
  - texto: "El controlador compara lo deseado con lo real y crea los pods que faltan."
    mostrar: [ctl, f1, p1, p2, p3, cnt]
    viaje: [{de: ctl, a: p1, t: "crea", c: 3}, {de: ctl, a: p2, t: "crea", c: 3}, {de: ctl, a: p3, t: "crea", c: 3}]
  - texto: "Un nodo falla y `web-3` desaparece. Ahora hay **2 de 3**: el estado real ya no coincide."
    ocultar: [p3]
    cambiar: {cnt: "2 de 3 en marcha"}
    resaltar: [cnt]
  - texto: "El controlador lo detecta en segundos y crea un pod nuevo. **Nadie ha tenido que hacer nada.** Esto es la autorreparación."
    mostrar: [p4]
    cambiar: {cnt: "3 de 3 en marcha"}
    resaltar: [p4]
    viaje: [{de: ctl, a: p4, t: "crea", c: 3}]
{{< /animacion >}}

> [!TIP]
> **Cambia el verbo.** En lugar de «arranca otra copia», di «quiero tres copias». Si tu frase describe un resultado, ya piensas en estado deseado.

## 5. Tu clúster

Si aún no lo has hecho, sigue [Preparar el entorno](/guia/entorno/) y crea el clúster del curso:

```bash
k3d cluster create curso --agents 2 -p "8080:80@loadbalancer" -p "8443:443@loadbalancer"
kubectl get nodes
```

```text
NAME                 STATUS   ROLES                  AGE   VERSION
k3d-curso-agent-0    Ready    <none>                 41s   v1.33.4+k3s1
k3d-curso-agent-1    Ready    <none>                 41s   v1.33.4+k3s1
k3d-curso-server-0   Ready    control-plane,master   47s   v1.33.4+k3s1
```

Cada «nodo» es un contenedor Docker:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}'
```

```text
NAMES                IMAGE
k3d-curso-serverlb   ghcr.io/k3d-io/k3d-proxy:5.8.3
k3d-curso-agent-1    rancher/k3s:v1.33.4-k3s1
k3d-curso-agent-0    rancher/k3s:v1.33.4-k3s1
k3d-curso-server-0   rancher/k3s:v1.33.4-k3s1
```

¿Y qué hay ya funcionando dentro? Los pods del propio sistema, en el espacio de nombres `kube-system`:

```bash
kubectl get pods -A
```

```text
NAMESPACE     NAME                                      READY   STATUS      RESTARTS   AGE
kube-system   coredns-64fd4b4794-xk2lw                  1/1     Running     0          2m
kube-system   helm-install-traefik-crd-6f8rn            0/1     Completed   0          2m
kube-system   helm-install-traefik-lk9wq                0/1     Completed   1          2m
kube-system   local-path-provisioner-774c6665dc-7hv2x   1/1     Running     0          2m
kube-system   metrics-server-6f4c6675d5-9mbbh           1/1     Running     0          2m
kube-system   svclb-traefik-0a1b2c3d-4lh6p              2/2     Running     0          90s
kube-system   svclb-traefik-0a1b2c3d-g7wq2              2/2     Running     0          90s
kube-system   svclb-traefik-0a1b2c3d-zx8mn              2/2     Running     0          90s
kube-system   traefik-c98fdf6fb-q8p2s                   1/1     Running     0          90s
```

| Pod | Para qué sirve | Lo verás en la unidad |
|---|---|---|
| `coredns` | El DNS del clúster: traduce nombres de Services a direcciones | 4 |
| `traefik` y `svclb-traefik` | El controlador de Ingress y el balanceador de k3s | 4, 7 |
| `local-path-provisioner` | Crea volúmenes automáticamente en el disco de los nodos | 6 |
| `metrics-server` | Mide CPU y memoria (`kubectl top`, escalado automático) | 8 |
| `helm-install-*` | Tareas que instalaron Traefik al arrancar; ya han terminado (`Completed`) | 9 |

## 6. Primer despliegue (con prisas)

Más adelante lo haremos siempre con ficheros YAML. Ahora, para ver la magia, una orden directa:

```bash
kubectl create deployment hola --image=nginx:1.31-alpine --replicas=2
kubectl get pods -o wide
```

```text
NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE
hola-7c9f8b6d5c-2xkqp   1/1     Running   0          12s   10.42.1.4   k3d-curso-agent-0
hola-7c9f8b6d5c-v8m4n   1/1     Running   0          12s   10.42.2.3   k3d-curso-agent-1
```

Dos copias de nginx, **cada una en un nodo distinto**: el planificador las ha repartido. Ahora borra una a propósito y mira qué pasa:

```bash
kubectl delete pod hola-7c9f8b6d5c-2xkqp
kubectl get pods
```

```text
NAME                    READY   STATUS    RESTARTS   AGE
hola-7c9f8b6d5c-v8m4n   1/1     Running   0          1m
hola-7c9f8b6d5c-zt5rw   1/1     Running   0          3s
```

Ha aparecido otro pod (fíjate en la edad: 3 segundos). Pediste **2 copias** y el clúster mantiene 2 copias. Eso es el estado deseado en acción.

Para verlo en el navegador sin publicar nada todavía, `port-forward` crea un túnel desde tu equipo:

```bash
kubectl port-forward deployment/hola 8081:80
```

Abre `http://localhost:8081` (la página de bienvenida de nginx) y pulsa Ctrl+C para cerrar el túnel. Para terminar:

```bash
kubectl delete deployment hola
```

> [!TIP]
> **Pruébalo.** Antes de borrarlo, abre una segunda terminal con `kubectl get pods -w` (la `-w` sigue los cambios en directo) y en la primera borra un pod. Verás en tiempo real cómo uno pasa a `Terminating` y otro a `ContainerCreating` y `Running`.

## 7. Cómo se habla con kubectl

Todas las órdenes siguen el mismo patrón:

```text
kubectl  <verbo>   <tipo>       [<nombre>]   [opciones]
kubectl  get       pods                      -o wide
kubectl  describe  deployment   hola
kubectl  delete    pod          hola-7c9f8b6d5c-2xkqp
kubectl  logs                   hola-7c9f8b6d5c-v8m4n   -f
```

| Verbo | Para qué |
|---|---|
| `get` | Listar: ¿qué hay y cómo está? |
| `describe` | Detalle de un objeto, con los **eventos** al final: ¿por qué está así? |
| `apply -f` | Crear o actualizar a partir de un fichero |
| `delete` | Borrar |
| `logs` | Ver lo que escribe la aplicación |
| `exec` | Ejecutar algo dentro de un contenedor |
| `explain` | Documentación de un tipo de objeto o de un campo |

`kubectl` no necesita que memorices los campos de cada objeto: **pregúntale**.

```bash
kubectl explain pod.spec.containers.ports
```

```text
KIND:       Pod
VERSION:    v1

FIELD: ports <[]ContainerPort>

DESCRIPTION:
    List of ports to expose from the container. ...
```

## 8. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| `The connection to the server localhost:8080 was refused` | `kubectl` no encuentra la configuración del clúster (`~/.kube/config`) | Crea el clúster con k3d (lo configura solo) o `k3d kubeconfig merge curso --kubeconfig-switch-context` |
| `Unable to connect to the server: dial tcp 0.0.0.0:xxxxx: connect: connection refused` | El clúster está parado (has reiniciado la máquina) | `k3d cluster start curso` |
| Nodos `NotReady` | Arrancando, o le falta memoria a la máquina | Espera un minuto; si sigue, da más RAM a la máquina virtual |
| `error: the server doesn't have a resource type "pod"s"` | Tipo mal escrito | `kubectl api-resources` muestra los nombres correctos |
| `Error from server (NotFound): pods "hola" not found` | El nombre de un pod incluye letras aleatorias | Copia el nombre exacto de `kubectl get pods` (o usa el tabulador) |

## 9. Resumen en cinco líneas

1. Un orquestador vigila, reparte, sustituye y actualiza contenedores en varias máquinas.
2. Un clúster tiene un plano de control (API server, etcd, planificador, controladores) y nodos (kubelet, containerd, kube-proxy).
3. Tú describes el **estado deseado**; los controladores trabajan sin parar para conseguirlo.
4. Si un pod muere, se crea otro: autocuración.
5. `kubectl <verbo> <tipo> <nombre>`: `get` para ver, `describe` para entender, `explain` para preguntar.

## 10. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué problema de Docker Compose resuelve Kubernetes?"
  options: ["Que Compose no sabe construir imágenes", "Que Compose trabaja en un equipo y no reparte, sustituye ni actualiza sin cortes en varias máquinas", "Que Compose no admite volúmenes", "Que Compose solo funciona en Linux"]
  answer: 1
  explain: "Compose es estupendo en un equipo. Kubernetes añade varias máquinas, vigilancia continua, autocuración y actualizaciones progresivas."
- q: "¿Con qué pieza habla `kubectl`?"
  options: ["Con el kubelet de cada nodo", "Con etcd", "Con el kube-apiserver", "Con containerd"]
  answer: 2
  explain: "Todo pasa por el API server, que guarda el estado en etcd y lo comunica a los nodos."
- q: "Pides 2 réplicas y borras un pod. ¿Qué ocurre?"
  options: ["Se queda 1 réplica hasta que la crees tú", "El Deployment crea otro pod para volver a tener 2", "Se borra el Deployment", "Se reinicia el clúster"]
  answer: 1
  explain: "El controlador compara el estado deseado (2) con el real (1) y crea uno nuevo. Es la autocuración."
- q: "¿Qué pieza decide en qué nodo se ejecuta un pod nuevo?"
  options: ["kube-scheduler", "kube-proxy", "CoreDNS", "kubelet"]
  answer: 0
  explain: "El planificador elige el nodo; después el kubelet de ese nodo arranca los contenedores."
- q: "No sabes qué campos tiene `spec` de un Deployment. ¿Qué haces?"
  options: ["Adivinar", "`kubectl explain deployment.spec`", "`kubectl get deployment`", "`docker inspect`"]
  answer: 1
  explain: "`kubectl explain` es la documentación integrada de cualquier objeto y campo."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD03 · 1. Por qué orquestar](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#1-por-qué-orquestar), [2. Arquitectura de un clúster](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#2-arquitectura-de-un-clúster) y [3. Formas de instalar Kubernetes](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#3-formas-de-instalar-kubernetes). Allí se usa **kind** en lugar de k3d: las órdenes `kubectl` son idénticas.

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud01-que-es-kubernetes/ud01-juego/): quiz, parejas y caza de errores.
