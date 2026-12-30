---
title: "3 · Aprende"
weight: 1
bookToc: true
---

# 3 · Deployments

## Lo que vas a aprender

- La relación entre **Deployment**, **ReplicaSet** y **pod**.
- Escribir el manifiesto de un Deployment y entender su **plantilla** y su **selector**.
- **Escalar** el número de réplicas.
- **Actualizar** a una versión nueva sin cortar el servicio y **volver atrás** si algo falla.
- Elegir entre las estrategias `RollingUpdate` y `Recreate`.

---

## 1. Tres objetos encadenados

```mermaid
flowchart TB
    D["Deployment <b>web</b><br/>«3 réplicas de foguera-web:1.0»<br/>gestiona versiones"]
    D --> RS["ReplicaSet <b>web-6d4cf56db6</b><br/>«mantén 3 pods iguales»"]
    RS --> P1["pod web-6d4cf56db6-a1b2c"]
    RS --> P2["pod web-6d4cf56db6-d3e4f"]
    RS --> P3["pod web-6d4cf56db6-g5h6i"]
```

| Objeto | Qué hace | ¿Lo creas tú? |
|---|---|---|
| **Deployment** | Guarda qué versión quieres y cuántas copias; gestiona los cambios de versión | **Sí** |
| **ReplicaSet** | Mantiene exactamente N pods idénticos | No: lo crea el Deployment, uno por versión |
| **Pod** | Ejecuta los contenedores | No: los crea el ReplicaSet |

Por eso los pods se llaman `web-6d4cf56db6-a1b2c`: nombre del Deployment + identificador del ReplicaSet + letras aleatorias.

> [!TIP]
> **Una comparación.** El Deployment es la **comisión de la foguera** que decide «este año, 3 carrozas con el diseño B». El ReplicaSet es el **taller** que fabrica y repara carrozas de **un** diseño. Si la comisión cambia al diseño C, abre un taller nuevo y va cerrando el viejo poco a poco.

## 2. El manifiesto

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: foguera
spec:
  replicas: 3
  selector:                      # ¿qué pods son míos?
    matchLabels:
      app: foguera
      capa: frontal
  template:                      # plantilla de los pods que crearé
    metadata:
      labels:                    # ⚠ tienen que coincidir con el selector
        app: foguera
        capa: frontal
    spec:
      containers:
        - name: web
          image: nginx:1.31-alpine
          ports:
            - containerPort: 80
```

Fíjate en que dentro de `template` hay **un pod completo** (con su `metadata` y su `spec`): es lo que escribiste en la unidad 2, ahora como plantilla.

> [!IMPORTANT]
> Las etiquetas de `template.metadata.labels` deben cumplir el `selector`. Si no, el clúster lo rechaza: `selector does not match template labels`. El selector **no se puede cambiar** después de crear el Deployment.

```bash
kubectl apply -f web.yaml
kubectl get deploy,rs,pods -l app=foguera
```

```text
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   3/3     3            3           15s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-6d4cf56db6   3         3         3       15s

NAME                       READY   STATUS    RESTARTS   AGE
pod/web-6d4cf56db6-8kq2m   1/1     Running   0          15s
pod/web-6d4cf56db6-pz7tv   1/1     Running   0          15s
pod/web-6d4cf56db6-w4xnh   1/1     Running   0          15s
```

| Columna del Deployment | Significado |
|---|---|
| `READY` | Pods listos / deseados |
| `UP-TO-DATE` | Pods que ya tienen la última versión de la plantilla |
| `AVAILABLE` | Pods listos para recibir tráfico |

## 3. Escalar

Dos maneras, y una es mejor:

```bash
kubectl scale deployment web --replicas=5          # rápida, para probar
```

```yaml
spec:
  replicas: 5                                       # mejor: cambia el fichero y apply
```

```bash
kubectl apply -f web.yaml
```

> [!WARNING]
> Si escalas con `kubectl scale` y después haces `apply` del fichero viejo, volverás al número del fichero. **El fichero manda.** Acostúmbrate a que los cambios se hagan en el YAML (y en Git).

## 4. Actualizar sin cortar: *rolling update*

Cambia la imagen en el fichero (`nginx:1.31-alpine` → `foguera-web:1.0`, por ejemplo) y aplica. El Deployment crea un **ReplicaSet nuevo** y va pasando pods de uno a otro poco a poco:

```mermaid
sequenceDiagram
    participant D as Deployment
    participant V as ReplicaSet v1 (viejo)
    participant N as ReplicaSet v2 (nuevo)
    D->>N: crea 1 pod nuevo
    N-->>D: listo
    D->>V: elimina 1 pod viejo
    D->>N: crea otro pod nuevo
    N-->>D: listo
    D->>V: elimina otro pod viejo
    Note over V,N: …hasta que el viejo queda a 0 réplicas
```

```bash
kubectl apply -f web.yaml
kubectl rollout status deployment web
```

```text
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

```bash
kubectl get rs -l app=foguera
```

```text
NAME             DESIRED   CURRENT   READY   AGE
web-6d4cf56db6   0         0         0       10m
web-7f9b8c5d4e   3         3         3       40s
```

El ReplicaSet viejo se **conserva con 0 réplicas**: es lo que permite volver atrás.

### Ajustar el ritmo

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # cuántos pods de más puede haber durante el cambio
      maxUnavailable: 0    # cuántos pueden faltar: 0 = nunca menos de los deseados
  minReadySeconds: 5       # cuánto tiempo debe estar listo un pod para darlo por bueno
```

| Estrategia | Cómo funciona | Cuándo |
|---|---|---|
| `RollingUpdate` (por defecto) | Sustituye pods poco a poco; conviven las dos versiones un rato | Webs y API sin estado: casi siempre |
| `Recreate` | Borra todos los viejos y después crea los nuevos: hay corte | Cuando dos versiones **no pueden convivir** (p. ej., una aplicación que cambia el esquema de la base de datos) |

> [!IMPORTANT]
> Para que un *rolling update* no corte de verdad, Kubernetes necesita saber **cuándo un pod nuevo está listo**. Sin sondas (unidad 8) lo da por listo en cuanto arranca el contenedor, aunque la aplicación tarde 20 segundos en responder.

{{< animacion titulo="Rolling update: de v1 a v2 sin cortar el servicio" alto="210" >}}
nodos:
  - {id: a1, x: 140, y: 110, t: "v1", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: a2, x: 260, y: 110, t: "v1", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: a3, x: 380, y: 110, t: "v1", forma: circulo, r: 28, c: 1, lleno: true}
  - {id: b1, x: 500, y: 110, t: "v2", forma: circulo, r: 28, c: 2, lleno: true}
  - {id: b2, x: 140, y: 110, t: "v2", forma: circulo, r: 28, c: 2, lleno: true}
  - {id: b3, x: 260, y: 110, t: "v2", forma: circulo, r: 28, c: 2, lleno: true}
  - {id: tx, x: 320, y: 30, t: "", forma: texto, w: 400, h: 20}
  - {id: svc, x: 320, y: 185, t: "El Service reparte a los pods listos", forma: texto, w: 360, h: 20}
pasos:
  - texto: "Tres pods con la versión 1 atienden tráfico."
    mostrar: [a1, a2, a3, svc, tx]
    cambiar: {tx: "3 × v1"}
  - texto: "Cambias la imagen a `:2.0`. Kubernetes crea **un pod v2** sin tocar los v1 (`maxSurge`)."
    mostrar: [b1]
    cambiar: {tx: "3 × v1 + 1 × v2 (arrancando)"}
    resaltar: [b1]
  - texto: "Cuando el v2 está **listo** (pasa la *readiness probe*), retira un v1. Siempre hay pods atendiendo."
    ocultar: [a1]
    mostrar: [b2]
    cambiar: {tx: "2 × v1 + 2 × v2"}
    resaltar: [b2]
  - texto: "Repite hasta terminar: **cero cortes**. Si el v2 no arrancara, se detendría aquí y los v1 seguirían atendiendo. `kubectl rollout undo` vuelve atrás."
    ocultar: [a2, a3]
    mostrar: [b3]
    mover: {b1: [380, 110]}
    cambiar: {tx: "3 × v2"}
    resaltar: [b3]
{{< /animacion >}}

## 5. Historial y vuelta atrás

```bash
kubectl rollout history deployment web
```

{{< ilustra id="ud03-rollback" alt="Un Deployment guarda sus versiones. La revisión 1 usa la 1.0, la 2 la 1.1 y la 3 la 1.2, que falla. rollout undo vuelve a la revisión 2 en segundos." pie="Las versiones anteriores siguen guardadas: volver es una orden." >}}

```text
deployment.apps/web
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Para que la columna `CHANGE-CAUSE` diga algo útil, pon una anotación al cambiar:

```yaml
metadata:
  name: web
  annotations:
    kubernetes.io/change-cause: "Imagen foguera-web:1.1: nuevo horario de mascletàs"
```

¿La versión nueva falla? Vuelve a la anterior en segundos:

```bash
kubectl rollout undo deployment web                  # a la revisión anterior
kubectl rollout undo deployment web --to-revision=1  # a una concreta
```

> [!WARNING]
> `rollout undo` cambia el clúster, **no tu fichero**. Corrige también el YAML (y Git): si no, el próximo `apply` volverá a poner la versión que falla.

Otras órdenes útiles:

```bash
kubectl rollout restart deployment web   # recrea todos los pods sin cambiar nada (p. ej., tras cambiar un ConfigMap)
kubectl rollout pause deployment web     # pausa un despliegue a medias
kubectl rollout resume deployment web
```

> [!TIP]
> **Ensaya la vuelta atrás.** Haz un `rollout undo` en clase, con calma y con el cronómetro. El día que falle de verdad sabrás cuánto se tarda.

## 6. ¿Qué pasa si la versión nueva no arranca?

Supón que te equivocas en la etiqueta de la imagen (`foguera-web:1.2` no existe):

```bash
kubectl get pods -l app=foguera
```

```text
NAME                   READY   STATUS             RESTARTS   AGE
web-7f9b8c5d4e-2hfjk   1/1     Running            0          8m
web-7f9b8c5d4e-9tqzc   1/1     Running            0          8m
web-7f9b8c5d4e-xl4mr   1/1     Running            0          8m
web-85c6d7f9b-q2wds    0/1     ImagePullBackOff   0          50s
```

Con `maxUnavailable: 0`, el Deployment **no quita ningún pod viejo** hasta que el nuevo esté listo. La web sigue funcionando con la versión anterior y tú tienes tiempo de arreglarlo con `rollout undo`. Pasados 10 minutos (`progressDeadlineSeconds`), el Deployment marca el despliegue como fallido (`ProgressDeadlineExceeded`).

## 7. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| `The Deployment "web" is invalid: spec.template.metadata.labels: Invalid value: ... selector does not match template labels` | Etiquetas de la plantilla y selector distintos | Que coincidan |
| `spec.selector: Invalid value: ... field is immutable` | Has cambiado el selector de un Deployment existente | Borra el Deployment y créalo de nuevo |
| `READY 0/3` y pods en `ImagePullBackOff` | Imagen mal escrita | Corrige el YAML y `apply`, o `rollout undo` |
| El despliegue se queda en `Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination` | Los pods nuevos no llegan a estar listos | `kubectl describe pod` del pod nuevo |
| Has borrado un pod y vuelve; has borrado el ReplicaSet y vuelve | Es lo esperado: los gestiona el Deployment | Para quitarlo, `kubectl delete deployment web` |

## 8. Resumen en cinco líneas

1. Deployment → ReplicaSet (uno por versión) → pods. Tú solo creas el Deployment.
2. El selector y las etiquetas de la plantilla tienen que coincidir.
3. Se escala cambiando `replicas` en el YAML.
4. Al cambiar la plantilla se hace un *rolling update*; `maxUnavailable: 0` evita perder capacidad.
5. `rollout status`, `history` y `undo` para seguir, revisar y deshacer.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué objeto crea directamente los pods de un Deployment?"
  options: ["El propio Deployment", "Un ReplicaSet", "El kubelet sin intermediarios", "Un Service"]
  answer: 1
  explain: "El Deployment crea un ReplicaSet por versión y es el ReplicaSet el que mantiene los pods."
- q: "Cambias la imagen y haces `apply`. ¿Qué pasa con el ReplicaSet viejo?"
  options: ["Se borra", "Se queda con 0 réplicas para poder volver atrás", "Sigue con todas sus réplicas", "Se convierte en el nuevo"]
  answer: 1
  explain: "Se conserva (por defecto, los 10 últimos) y es lo que usa `rollout undo`."
- q: "¿Qué ajuste garantiza que nunca haya menos pods que los deseados durante una actualización?"
  options: ["`maxSurge: 0`", "`maxUnavailable: 0`", "`replicas: 0`", "`type: Recreate`"]
  answer: 1
  explain: "Con `maxUnavailable: 0` primero se crean pods nuevos y solo cuando están listos se quitan viejos."
- q: "Escalas a 6 con `kubectl scale` y luego haces `apply` del fichero, que dice 3. ¿Cuántas réplicas quedan?"
  options: ["6", "3", "9", "Da error"]
  answer: 1
  explain: "El fichero describe el estado deseado y lo sobrescribe. Por eso los cambios se hacen en el YAML."
- q: "¿Cuándo usarías la estrategia `Recreate`?"
  options: ["Siempre", "Cuando la versión vieja y la nueva no pueden funcionar a la vez", "Para tener más réplicas", "Para no perder datos"]
  answer: 1
  explain: "Recreate para todo y arranca lo nuevo: hay corte, pero nunca conviven dos versiones."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD03 · 6. Controladores de cargas de trabajo](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#6-controladores-de-cargas-de-trabajo) y [9. Actualizaciones y vuelta atrás](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#9-actualizaciones-y-vuelta-atrás); prácticas [3.3](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-practicas/#práctica-33--replicasets-deployments-y-autocuración) y [3.4](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-practicas/#práctica-34--actualización-progresiva-y-vuelta-atrás). En Mantenimiento: [UD04 · 8. Actualizar sin perder datos](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#8-actualizar-sin-perder-datos).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud03-deployments/ud03-juego/): quiz, parejas y caza de errores.
