---
title: "4 · Aprende"
weight: 1
bookToc: true
---

# 4 · Services

## Lo que vas a aprender

- Por qué no se puede usar la IP de un pod.
- Cómo un **Service** encuentra sus pods con un **selector** y reparte el tráfico.
- Los tipos **ClusterIP**, **NodePort** y **LoadBalancer**, y cuándo usar cada uno.
- Cómo funciona el **DNS** del clúster.
- Diferenciar `port`, `targetPort` y `nodePort`.

---

## 1. El problema

```bash
kubectl get pods -l app=foguera -o wide
```

{{< ilustra id="ud04-service" alt="Los pods cambian de IP cada vez que se crean. Sin Service, la web apunta a una IP que ya no existe. Con un Service, la web llama siempre al mismo nombre y él reparte entre los pods que haya." pie="Los pods van y vienen; el nombre del Service no cambia." >}}

```text
NAME                   READY   STATUS    IP          NODE
web-7f9b8c5d4e-2hfjk   1/1     Running   10.42.1.9   k3d-curso-agent-0
web-7f9b8c5d4e-9tqzc   1/1     Running   10.42.2.8   k3d-curso-agent-1
web-7f9b8c5d4e-xl4mr   1/1     Running   10.42.0.7   k3d-curso-server-0
```

Tres pods, tres direcciones. Pero si se actualiza el Deployment, se escala o un pod muere, **todas cambian**. Ninguna aplicación puede apuntar a `10.42.1.9`. En Docker Compose lo resolvía el nombre del servicio; en Kubernetes lo resuelve el objeto **Service**.

## 2. Qué es un Service

Un Service es una **dirección IP virtual y un nombre DNS estables** que reparten las conexiones entre los pods que cumplen un selector.

```mermaid
flowchart LR
    C["Cliente<br/>http://web"] --> S["Service <b>web</b><br/>10.43.120.15:80<br/>selector app=foguera,capa=frontal"]
    S --> P1["pod 10.42.1.9:80"]
    S --> P2["pod 10.42.2.8:80"]
    S --> P3["pod 10.42.0.7:80"]
```

> [!TIP]
> **Una comparación.** El Service es el **número de teléfono de la foguera**: siempre el mismo, aunque cambien las personas que contestan. Quien llama no sabe ni le importa quién coge el teléfono; la centralita (kube-proxy) pasa la llamada a quien esté libre.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:              # a qué pods envía el tráfico
    app: foguera
    capa: frontal
  ports:
    - port: 80           # puerto del Service
      targetPort: 80     # puerto del contenedor
```

```bash
kubectl apply -f web-svc.yaml
kubectl get svc web
```

```text
NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.43.120.15   <none>        80/TCP    5s
```

### ¿A qué pods envía? Los Endpoints

```bash
kubectl get endpointslices -l kubernetes.io/service-name=web
```

```text
NAME        ADDRESSTYPE   PORTS   ENDPOINTS                         AGE
web-x7k2p   IPv4          80      10.42.1.9,10.42.2.8,10.42.0.7     20s
```

El clúster mantiene esta lista **automáticamente**: si un pod muere o deja de estar listo, sale de la lista; si aparece uno nuevo con las etiquetas, entra.

> [!IMPORTANT]
> Si un Service «no funciona», lo primero es mirar sus Endpoints. **Una lista vacía significa que el selector no coincide con las etiquetas de ningún pod listo** (o que los pods no están listos). Es el error más frecuente con Services.

### Los puertos, sin liarse

```mermaid
flowchart LR
    F["Fuera del clúster<br/>IP-del-nodo:<b>30080</b>"] -- nodePort --> S["Service<br/>10.43.120.15:<b>80</b>"]
    I["Dentro del clúster<br/>http://web:<b>80</b>"] -- port --> S
    S -- targetPort --> P["contenedor<br/>:<b>8080</b>"]
```

| Campo | Qué puerto es | Ejemplo |
|---|---|---|
| `port` | El del Service, al que llaman los clientes del clúster | 80 |
| `targetPort` | El del contenedor (puede ser un número o el **nombre** del puerto del contenedor) | 8080 o `http` |
| `nodePort` | Solo en NodePort/LoadBalancer: el puerto abierto en todos los nodos (30000–32767) | 30080 |

{{< animacion titulo="Un Service da una dirección fija a pods que cambian" alto="230" >}}
nodos:
  - {id: cli, x: 70, y: 115, t: "Cliente", sub: "web:80", forma: pc, w: 110, h: 60, c: 4}
  - {id: svc, x: 250, y: 115, t: "Service web", sub: "selector app=web", w: 160, h: 60, c: 5}
  - {id: p1, x: 470, y: 45, t: "10.1.0.4", sub: "app=web", w: 120, h: 46, c: 1}
  - {id: p2, x: 470, y: 115, t: "10.1.0.7", sub: "app=web", w: 120, h: 46, c: 1}
  - {id: p3, x: 470, y: 185, t: "10.1.0.9", sub: "app=web", w: 120, h: 46, c: 1}
  - {id: p4, x: 600, y: 185, t: "10.1.0.12", sub: "app=web", w: 70, h: 46, c: 2}
flechas:
  - {id: f1, de: svc, a: p1, discont: true}
  - {id: f2, de: svc, a: p2, discont: true}
  - {id: f3, de: svc, a: p3, discont: true}
  - {id: f4, de: svc, a: p4, discont: true}
pasos:
  - texto: "Tres pods con la etiqueta `app=web`. Cada uno tiene su IP, y **cambia** cada vez que se recrea."
    mostrar: [p1, p2, p3]
  - texto: "El Service tiene una **IP y un nombre fijos** (`web`) y apunta a todos los pods cuyo selector coincide."
    mostrar: [svc, f1, f2, f3]
    resaltar: [svc]
  - texto: "Cada petición que llega al Service se **reparte** entre los pods."
    mostrar: [cli]
    viaje: [{de: cli, a: svc, t: "1", c: 3, dur: 600}, {de: svc, a: p1, t: "1", c: 3, tras: 650, dur: 600}, {de: cli, a: svc, t: "2", c: 2, tras: 1300, dur: 600}, {de: svc, a: p3, t: "2", c: 2, tras: 1950, dur: 600}]
  - texto: "Si un pod muere y se crea otro con IP nueva, el Service lo añade solo. **El cliente no se entera.**"
    ocultar: [p3, f3]
    mostrar: [p4, f4]
    resaltar: [p4]
{{< /animacion >}}

> [!TIP]
> **Sigue la cadena.** Nombre del Service, selector, etiquetas del pod, `targetPort`, puerto de la aplicación. Comprueba cada eslabón en ese orden y encontrarás el que falla.

## 3. Tipos de Service

| Tipo | Accesible desde | Para qué | Equivalente en Docker |
|---|---|---|---|
| **ClusterIP** (por defecto) | Solo dentro del clúster | Comunicación interna: la web habla con la base de datos | Servicio sin `ports:` en Compose |
| **NodePort** | Fuera, en `IP-de-cualquier-nodo:30000–32767` | Pruebas, laboratorios | `-p 30080:80`, pero en todos los nodos |
| **LoadBalancer** | Fuera, con una IP propia | Publicar un servicio en la nube (el proveedor crea un balanceador) | — |
| *Ingress* (no es un tipo, unidad 7) | Fuera, por HTTP/HTTPS con nombres de dominio | Webs: **la forma habitual** | Proxy inverso delante |

{{< ilustra id="ud04-tipos-service" alt="Tres tipos de Service. ClusterIP solo se ve dentro del clúster. NodePort abre un puerto alto en cada nodo. LoadBalancer da una dirección externa propia, normalmente en la nube." pie="De dentro hacia fuera: cada tipo llega más lejos." >}}

### NodePort

```yaml
spec:
  type: NodePort
  selector: {app: foguera, capa: frontal}
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080    # opcional: si no lo pones, elige uno al azar
```

```bash
kubectl get nodes -o wide       # mira la INTERNAL-IP de un nodo, p. ej. 172.19.0.3
curl http://172.19.0.3:30080
```

### LoadBalancer

En la nube, el proveedor crea un balanceador real con una IP pública. En k3d, el componente **ServiceLB** de k3s lo simula usando las IP de los nodos:

```bash
kubectl patch svc web -p '{"spec":{"type":"LoadBalancer","ports":[{"port":9000,"targetPort":80}]}}'
kubectl get svc web
```

```text
NAME   TYPE           CLUSTER-IP     EXTERNAL-IP                        PORT(S)          AGE
web    LoadBalancer   10.43.120.15   172.19.0.2,172.19.0.3,172.19.0.4   9000:31544/TCP   5m
```

> [!NOTE]
> En Linux, las IP de la red Docker de k3d son accesibles desde tu equipo (`curl 172.19.0.3:9000`). Con Docker Desktop (Windows o macOS) no: usa `kubectl port-forward` o publica el puerto al crear el clúster (`-p "9000:9000@loadbalancer"`). En clústeres sin nube ni ServiceLB, el tipo LoadBalancer se queda en `<pending>` salvo que instales **MetalLB** (lo verás en Despliegue).

### Acceso rápido sin publicar nada

```bash
kubectl port-forward svc/web 8081:80
```

Ideal para herramientas de administración que **no** deben estar publicadas (Adminer, paneles).

## 4. El DNS del clúster

CoreDNS da un nombre a cada Service:

```text
<servicio>.<espacio-de-nombres>.svc.cluster.local
web       .default             .svc.cluster.local
```

| Desde un pod en… | Puede usar |
|---|---|
| El mismo espacio de nombres | `web` |
| Otro espacio de nombres | `web.default` (o el nombre completo) |

```bash
kubectl run tmp --rm -it --image=busybox:1.37 -- sh
/ # nslookup web
Name:   web.default.svc.cluster.local
Address: 10.43.120.15
/ # wget -qO- web | head -3
/ # cat /etc/resolv.conf
search default.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.43.0.10
```

La línea `search` es la que permite escribir solo `web`: el sistema prueba a añadir esos sufijos.

> [!TIP]
> **Pruébalo.** Haz `wget -qO- web` varias veces seguidas desde el pod `tmp` contra una web que muestre el nombre del pod (ejercicio 4.2): verás que responden pods distintos. Ese es el reparto de carga.

## 5. Services sin selector y *headless*

| Variante | Cómo | Para qué |
|---|---|---|
| **Headless** | `clusterIP: None` | El DNS devuelve **las IP de los pods**, no una IP virtual. Lo usan los StatefulSets (unidad 6) para que cada réplica tenga nombre propio (`db-0.db`) |
| **ExternalName** | `type: ExternalName`, `externalName: bd.ejemplo.com` | Un alias DNS a algo de fuera del clúster |

## 6. Ponerlo todo en un fichero

Un Deployment y su Service suelen ir juntos, separados por `---`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: web}
spec:
  # ... como en la unidad 3
---
apiVersion: v1
kind: Service
metadata: {name: web}
spec:
  selector: {app: foguera, capa: frontal}
  ports:
    - port: 80
      targetPort: 80
```

## 7. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| `wget: can't connect to remote host: Connection refused` y Endpoints vacíos | El selector no coincide con las etiquetas | Compara `kubectl get svc web -o yaml` (selector) con `kubectl get pods --show-labels` |
| Endpoints con IP, pero la conexión falla | `targetPort` no es el puerto en el que escucha el contenedor | `kubectl exec <pod> -- netstat -tln` o revisa la imagen |
| `nslookup: can't resolve 'web'` | El Service no existe, está en otro espacio de nombres o el nombre está mal escrito | `kubectl get svc -A` y usa `web.<ns>` |
| `EXTERNAL-IP <pending>` siempre | No hay nada que implemente LoadBalancer | En k3d funciona; en kind o kubeadm, MetalLB o usa NodePort/Ingress |
| `provided port is already allocated` | Otro Service usa ese `nodePort` | Elige otro o quita el campo para que lo asigne solo |

## 8. Resumen en cinco líneas

1. Las IP de los pods cambian; un Service da un nombre y una IP fijos.
2. El Service encuentra sus pods por etiquetas; si no funciona, mira los Endpoints.
3. ClusterIP para dentro, NodePort para pruebas, LoadBalancer en la nube; para webs, Ingress.
4. `port` (Service) → `targetPort` (contenedor); `nodePort` solo para acceso desde fuera.
5. Desde un pod, el Service se llama por su nombre: `web` o `web.<espacio-de-nombres>`.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Por qué la web no debe conectarse a la base de datos usando la IP del pod de la base de datos?"
  options: ["Porque es más lenta", "Porque la IP cambia cada vez que el pod se recrea", "Porque los pods no tienen IP", "Porque está prohibido por RBAC"]
  answer: 1
  explain: "Los pods son efímeros. El Service da una dirección y un nombre que no cambian."
- q: "Creas un Service y sus Endpoints están vacíos. ¿Qué revisas primero?"
  options: ["El tipo de Service", "Que el selector coincida con las etiquetas de los pods y que estén listos", "La versión de Kubernetes", "El nodePort"]
  answer: 1
  explain: "Sin pods que cumplan el selector (y estén listos), el Service no tiene a quién enviar."
- q: "Tu contenedor escucha en el 8080 y quieres que los clientes usen `http://api`. ¿Cómo configuras el Service?"
  options: ["`port: 8080`, `targetPort: 80`", "`port: 80`, `targetPort: 8080`", "`nodePort: 8080`", "No se puede"]
  answer: 1
  explain: "`port` es lo que ven los clientes (80, el de HTTP por defecto) y `targetPort` el del contenedor."
- q: "Desde un pod del espacio de nombres `pruebas`, ¿cómo llamas al Service `db` del espacio `foguera`?"
  options: ["`db`", "`db.foguera`", "`foguera.db`", "No se puede entre espacios de nombres"]
  answer: 1
  explain: "El nombre corto solo vale dentro del mismo espacio de nombres; desde otro, `servicio.espacio`."
- q: "¿Qué tipo de Service usarías para la base de datos de la foguera?"
  options: ["LoadBalancer", "NodePort", "ClusterIP", "ExternalName"]
  answer: 2
  explain: "La base de datos solo la usa la web, dentro del clúster: no debe estar accesible desde fuera."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD04 · 2. El modelo de red de Kubernetes](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#2-el-modelo-de-red-de-kubernetes) y [3. Services](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#3-services); práctica [4.4 · Services y LoadBalancer con MetalLB](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-practicas/#práctica-44--services-y-loadbalancer-con-metallb).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud04-services/ud04-juego/): quiz, parejas y caza de errores.
