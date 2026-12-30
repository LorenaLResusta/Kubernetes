---
title: "8 · Aprende"
weight: 1
bookToc: true
---

# 8 · Salud, recursos y escalado

## Lo que vas a aprender

- Las tres **sondas**: *liveness*, *readiness* y *startup*, y qué hace Kubernetes con cada una.
- **Peticiones** (*requests*) y **límites** (*limits*) de CPU y memoria.
- Escalar automáticamente con el **HorizontalPodAutoscaler**.
- Poner **cuotas** a un espacio de nombres.
- Ejecutar tareas con **Jobs** y programarlas con **CronJobs**.

---

## 1. «En marcha» no es «funcionando»

Sin sondas, Kubernetes solo sabe si el **proceso** del contenedor sigue vivo. Pero un proceso puede estar vivo y:

- colgado (no responde a nada),
- arrancando todavía (MariaDB tarda unos segundos; una aplicación Java, un minuto),
- sin poder trabajar (ha perdido la conexión con la base de datos).

Las **sondas** son comprobaciones que el kubelet hace periódicamente, igual que el `healthcheck:` de Compose, pero con tres significados distintos:

| Sonda | Pregunta | Si falla… | Comparación |
|---|---|---|---|
| **`startupProbe`** | ¿Has terminado de arrancar? | Espera; las otras sondas no empiezan hasta que esta acierta. Si falla demasiadas veces, reinicia | No molestar al cocinero mientras enciende los fogones |
| **`readinessProbe`** | ¿Puedes atender ahora? | **Te saca del Service** (no recibes tráfico), pero no te reinicia | Poner el cartel de «cerrado» un rato |
| **`livenessProbe`** | ¿Sigues vivo? | **Reinicia el contenedor** | Si el cocinero se ha desmayado, se le sustituye |

```mermaid
flowchart LR
    A[Arranca el contenedor] --> S{startupProbe}
    S -- falla N veces --> R[Reinicio]
    S -- acierta --> L{livenessProbe<br/>y readinessProbe<br/>periódicas}
    L -- "readiness falla" --> O["Fuera del Service<br/>(sigue vivo)"]
    O -- "vuelve a acertar" --> L
    L -- "liveness falla N veces" --> R
```

### Cómo se comprueba

| Tipo | Ejemplo | Para |
|---|---|---|
| `httpGet` | `path: /salut`, `port: 80`: correcto si responde 200–399 | Webs y API |
| `tcpSocket` | `port: 3306`: correcto si acepta la conexión | Servicios que no son HTTP |
| `exec` | `command: ["healthcheck.sh", "--connect"]`: correcto si termina con 0 | Comprobaciones a medida |
| `grpc` | `port: 9090` | Servicios gRPC |

```yaml
      containers:
        - name: web
          image: foguera-socis:1.0
          readinessProbe:
            httpGet: {path: /, port: 80}
            periodSeconds: 5          # cada 5 s
            failureThreshold: 2       # 2 fallos seguidos = no listo
          livenessProbe:
            httpGet: {path: /, port: 80}
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3       # 30 s sin responder = reinicio
        - name: mariadb
          image: mariadb:11.8
          startupProbe:
            exec: {command: ["healthcheck.sh", "--connect", "--innodb_initialized"]}
            periodSeconds: 5
            failureThreshold: 30      # hasta 150 s para arrancar
          readinessProbe:
            exec: {command: ["healthcheck.sh", "--connect", "--innodb_initialized"]}
            periodSeconds: 10
```

> [!WARNING]
> La sonda de **vida** debe comprobar solo que **el propio proceso** responde, **nunca** sus dependencias. Si la web comprueba la base de datos en su `livenessProbe` y la base de datos cae, Kubernetes reiniciará **todas** las webs en bucle, que no arregla nada y lo empeora. Las dependencias, en la de **disponibilidad** como mucho.

> [!IMPORTANT]
> La `readinessProbe` es lo que hace que un *rolling update* no corte (unidad 3): un pod nuevo no recibe tráfico ni cuenta como disponible hasta que la sonda acierta.

> [!TIP]
> **Una pregunta para elegir la sonda:** «si falla, ¿lo arregla un reinicio?». Si la respuesta es sí, sonda de vida. Si es no, sonda de disponibilidad.

## 2. Peticiones y límites

```yaml
          resources:
            requests:            # lo que se RESERVA: el planificador lo usa para elegir nodo
              cpu: 100m
              memory: 128Mi
            limits:              # lo MÁXIMO que puede usar
              cpu: 500m
              memory: 256Mi
```

| Unidad | Significado |
|---|---|
| `cpu: 1` | Un núcleo completo |
| `cpu: 500m` | Medio núcleo (500 *milicores*) |
| `memory: 128Mi` | 128 mebibytes (Mi, Gi = potencias de 2) |

| | Si se supera… |
|---|---|
| Límite de **CPU** | El contenedor va **más lento** (se le frena), pero no muere |
| Límite de **memoria** | El núcleo lo **mata**: `OOMKilled`, código 137, y se reinicia |
| Peticiones de todos los pods > capacidad del nodo | Los pods nuevos se quedan en **`Pending`**: `0/3 nodes are available: 3 Insufficient memory` |

```bash
kubectl top pods -n foguera
kubectl top nodes
kubectl describe node k3d-curso-agent-0 | grep -A8 'Allocated resources'
```

```text
NAME                   CPU(cores)   MEMORY(bytes)
db-0                   3m           98Mi
web-6b8d9c7f5-k2x9q    1m           12Mi
web-6b8d9c7f5-r7mzt    1m           11Mi
```

{{< ilustra id="ud08-recursos" alt="La petición de memoria, 128 megas, es lo que se reserva. El límite, 256, es lo máximo. Entre los dos el pod puede crecer si el nodo tiene sitio. Si pasa del límite de memoria, se mata y se reinicia. Con la CPU solo se frena." pie="Petición: lo que te guardan. Límite: hasta dónde te dejan." >}}

> [!TIP]
> Cómo elegir los valores: mira con `kubectl top` cuánto consume en uso normal, pon la **petición** cerca de ese valor y el **límite de memoria** con margen (entre 1,5 y 2 veces). Muchos equipos no ponen límite de CPU para no frenar picos, pero **siempre** límite de memoria.

### Clases de calidad de servicio

Según cómo pongas peticiones y límites, el pod recibe una clase. Cuando un nodo se queda sin memoria, Kubernetes desaloja primero los de clase más baja:

| Clase | Condición | Se desaloja |
|---|---|---|
| `Guaranteed` | Peticiones = límites, de CPU y memoria, en todos los contenedores | El último |
| `Burstable` | Hay alguna petición o límite, pero no iguales | En medio |
| `BestEffort` | Sin peticiones ni límites | **El primero** |

## 3. Escalado automático: HPA

El **HorizontalPodAutoscaler** cambia el número de réplicas de un Deployment según el consumo. Necesita dos cosas: **metrics-server** (k3s ya lo trae) y que los contenedores tengan **peticiones** de CPU (el porcentaje se calcula sobre ellas).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: {name: web, namespace: foguera}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60     # objetivo: 60 % de la petición de CPU
```

```bash
kubectl get hpa -n foguera -w
```

```text
NAME   REFERENCE        TARGETS        MINPODS   MAXPODS   REPLICAS   AGE
web    Deployment/web   cpu: 4%/60%    2         8         2          1m
web    Deployment/web   cpu: 187%/60%  2         8         2          2m
web    Deployment/web   cpu: 187%/60%  2         8         4          2m
web    Deployment/web   cpu: 95%/60%   2         8         7          3m
web    Deployment/web   cpu: 58%/60%   2         8         7          4m
```

```mermaid
flowchart LR
    M["metrics-server<br/>mide CPU"] --> H["HPA<br/>¿media > 60 %?"]
    H -- "sí" --> U["sube réplicas"]
    H -- "durante 5 min por debajo" --> D["baja réplicas"]
    U & D --> DEP["Deployment web"]
```

> [!NOTE]
> El HPA sube rápido y **baja despacio** (espera 5 minutos por defecto), para no estar subiendo y bajando sin parar. Y si usas HPA, **quita `replicas` del manifiesto del Deployment**: si no, cada `apply` deshace lo que ha decidido el HPA.

{{< animacion titulo="HPA: más pods cuando sube la carga" alto="220" >}}
nodos:
  - {id: hpa, x: 90, y: 60, t: "HPA", sub: "objetivo: CPU 60 %", w: 150, h: 54, c: 5}
  - {id: cpu, x: 90, y: 160, t: "CPU media", sub: "35 %", w: 150, h: 54, c: 4}
  - {id: p1, x: 300, y: 110, t: "web", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: p2, x: 400, y: 110, t: "web", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: p3, x: 500, y: 110, t: "web", forma: circulo, r: 28, c: 2, lleno: true}
  - {id: p4, x: 600, y: 110, t: "web", forma: circulo, r: 28, c: 2, lleno: true}
  - {id: car, x: 450, y: 30, t: "", forma: texto, w: 300, h: 20}
pasos:
  - texto: "Dos pods y poca carga. El HPA mira cada 15 s el uso medio de CPU (por eso los pods necesitan `requests`)."
    mostrar: [hpa, cpu, p1, p2, car]
    cambiar: {car: "tráfico normal"}
  - texto: "Llega una oleada de visitas (rebajas, un anuncio…). La CPU media sube al **90 %**, por encima del objetivo."
    cambiar: {cpu: {sub: "90 %"}, car: "¡oleada de visitas!"}
    resaltar: [cpu]
  - texto: "El HPA calcula cuántos pods hacen falta (2 × 90/60 = 3, redondeando hacia arriba) y **sube las réplicas**. Aquí llega a 4 por margen."
    mostrar: [p3, p4]
    cambiar: {cpu: {sub: "45 %"}}
    resaltar: [p3, p4]
    viaje: [{de: hpa, a: p3, t: "+1", c: 5}, {de: hpa, a: p4, t: "+1", c: 5, tras: 300}]
  - texto: "Cuando la carga baja, espera unos minutos (para no ir arriba y abajo) y **reduce** otra vez hasta el mínimo."
    ocultar: [p3, p4]
    cambiar: {cpu: {sub: "30 %"}, car: "tráfico normal"}
{{< /animacion >}}

## 4. Cuotas por espacio de nombres

Para que un proyecto no se quede con todo el clúster:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: {name: cuota, namespace: foguera}
spec:
  hard:
    requests.cpu: "2"
    requests.memory: 2Gi
    limits.memory: 4Gi
    pods: "20"
    persistentvolumeclaims: "5"
---
apiVersion: v1
kind: LimitRange                 # valores por defecto para quien no ponga resources
metadata: {name: por-defecto, namespace: foguera}
spec:
  limits:
    - type: Container
      defaultRequest: {cpu: 100m, memory: 64Mi}
      default: {memory: 256Mi}
```

Con una cuota de CPU o memoria, **todo pod** del espacio tiene que declarar peticiones (o recibirlas del LimitRange). Si no: `failed quota: cuota: must specify requests.cpu`.

## 5. Tareas: Job y CronJob

Un Deployment mantiene procesos que **no terminan**. Para algo que se ejecuta **hasta acabar** (una migración, una copia de seguridad) está el **Job**; para repetirlo según un horario, el **CronJob** (mismo formato que `cron`).

{{< ilustra id="ud08-job" alt="Un Deployment mantiene el pod siempre en marcha. Un Job lo arranca, hace su tarea y termina. Un CronJob lanza un Job a una hora fija, por ejemplo cada noche." pie="Siempre en marcha, una vez o a su hora." >}}

```yaml
apiVersion: batch/v1
kind: CronJob
metadata: {name: copia-bd, namespace: foguera}
spec:
  schedule: "15 3 * * *"              # cada día a las 03:15 (hora del clúster, UTC)
  timeZone: Europe/Madrid             # o en tu zona horaria
  concurrencyPolicy: Forbid           # no empezar una si la anterior no ha terminado
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2                 # reintentos si falla
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: dump
              image: mariadb:11.8
              envFrom:
                - configMapRef: {name: socis-config}
                - secretRef: {name: socis-bd}
              command: ["sh", "-c"]
              args:
                - mariadb-dump -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASSWORD" --single-transaction "$DB_NAME"
                  | gzip > /copies/foguera-$(date +%F_%H%M).sql.gz
                  && find /copies -name '*.sql.gz' -mtime +7 -delete
              volumeMounts:
                - {name: copies, mountPath: /copies}
          volumes:
            - name: copies
              persistentVolumeClaim: {claimName: copies}
```

```bash
kubectl get cronjob -n foguera
kubectl create job --from=cronjob/copia-bd copia-ahora -n foguera   # lanzarlo ya, para probar
kubectl get jobs,pods -n foguera -l job-name=copia-ahora
kubectl logs -n foguera job/copia-ahora
```

> [!CAUTION]
> Una copia que se queda **en el mismo clúster** no te salva si se pierde el clúster. En un entorno real, el CronJob debe subir la copia fuera (almacenamiento de objetos S3, otro servidor). Lo verás en Mantenimiento · UD04.

## 6. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| `RESTARTS` sube sin parar; `describe`: `Liveness probe failed: ... connection refused` | La sonda de vida empieza antes de que la aplicación arranque, o comprueba un puerto o ruta equivocados | `startupProbe` o `initialDelaySeconds` mayor; revisa ruta y puerto |
| `READY 0/1` y `Running`; `describe`: `Readiness probe failed: HTTP probe failed with statuscode: 500` | La aplicación responde pero con error (p. ej., sin base de datos) | `kubectl logs`; arregla la dependencia |
| `Last State: Terminated, Reason: OOMKilled, Exit Code: 137` | Superó el límite de memoria | Sube el límite o busca la fuga |
| Pod `Pending`: `Insufficient cpu` / `Insufficient memory` | Las **peticiones** no caben en ningún nodo | Baja las peticiones, quita réplicas o añade nodos |
| HPA con `TARGETS <unknown>/60%` | Faltan peticiones de CPU o métricas | Pon `resources.requests.cpu`; comprueba `kubectl top pods` |
| `exceeded quota` / `must specify requests` | Cuota del espacio de nombres | Declara `resources` o añade un LimitRange |
| CronJob que no se ejecuta a la hora esperada | El horario es UTC | Usa `timeZone` |

## 7. Resumen en cinco líneas

1. *startup* = ¿ha arrancado?; *readiness* = ¿le mando tráfico?; *liveness* = ¿lo reinicio?
2. La sonda de vida nunca comprueba dependencias.
3. Las peticiones sirven para planificar; los límites, para frenar (CPU) o matar (memoria).
4. El HPA ajusta las réplicas según el consumo respecto a las peticiones; necesita metrics-server.
5. Job para tareas que terminan; CronJob para programarlas (con `timeZone` y sin solaparse).

## 8. Comprueba que lo has entendido

{{< quiz >}}
- q: "La web pierde la conexión con la base de datos durante 1 minuto. ¿Qué sonda debería reflejarlo?"
  options: ["`livenessProbe`, para reiniciarla", "`readinessProbe`, para sacarla del Service sin reiniciarla", "`startupProbe`", "Ninguna"]
  answer: 1
  explain: "Reiniciar la web no arregla la base de datos. Como mucho, que deje de recibir tráfico mientras tanto."
- q: "Un contenedor supera su límite de memoria. ¿Qué pasa?"
  options: ["Va más lento", "Se le mata (`OOMKilled`) y se reinicia", "Se mueve a otro nodo", "Nada"]
  answer: 1
  explain: "La memoria no se puede «frenar»: el núcleo mata el proceso. La CPU, en cambio, se limita."
- q: "Un HPA muestra `<unknown>/60%`. ¿Qué falta casi siempre?"
  options: ["Un Service", "Peticiones de CPU en los contenedores", "Un Ingress", "Más nodos"]
  answer: 1
  explain: "El porcentaje se calcula respecto a `requests.cpu`; sin peticiones, no hay porcentaje."
- q: "Tu pod se queda en `Pending` con `Insufficient memory`, pero `kubectl top nodes` muestra memoria libre. ¿Por qué?"
  options: ["Por un error de metrics-server", "Porque el planificador mira las **peticiones** reservadas, no el consumo real", "Porque falta un PVC", "Porque la imagen es muy grande"]
  answer: 1
  explain: "El planificador reparte según lo reservado (`requests`), aunque esos pods consuman menos."
- q: "¿Qué objeto usarías para la copia de seguridad de cada noche?"
  options: ["Deployment", "DaemonSet", "CronJob", "StatefulSet"]
  answer: 2
  explain: "Un CronJob crea un Job a la hora programada; el Job ejecuta la tarea hasta que termina."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD03 · 8. Salud y recursos](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#8-salud-y-recursos), [10. Escalado](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#10-escalado) y [UD05 · 5. Políticas de admisión y cuotas](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#5-políticas-de-admisión-y-cuotas). En Mantenimiento: [UD01 · Monitorización y alarmas](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud01-monitorizacion-alarmas/ud01-teoria/), [UD03 · 5. Fallos y reinicios de la aplicación](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud03-extraccion-datos/ud03-teoria/#5-fallos-y-reinicios-de-la-aplicación) y [UD04 · 3. Programar y verificar las copias](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#3-programar-y-verificar-las-copias).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud08-salud-recursos/ud08-juego/): quiz, parejas y caza de errores.
