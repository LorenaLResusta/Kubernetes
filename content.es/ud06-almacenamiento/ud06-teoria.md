---
title: "6 · Aprende"
weight: 1
bookToc: true
---

# 6 · Almacenamiento persistente

## Lo que vas a aprender

- Qué tipos de volumen hay y cuáles conservan los datos.
- La pareja **PersistentVolume** (el disco) y **PersistentVolumeClaim** (la petición).
- Cómo una **StorageClass** crea discos automáticamente.
- Modos de acceso y **política de borrado**: cuándo se pierden los datos.
- Por qué las bases de datos van en un **StatefulSet**.
- Hacer y restaurar una **copia de seguridad** de una base de datos del clúster.

---

## 1. El problema

En la práctica 5.1, al borrar el pod de MariaDB el contador volvía a cero. Es lo mismo que pasaba en Docker sin volumen, con un problema añadido: **el pod nuevo puede arrancar en otro nodo**, así que ni siquiera vale una carpeta del equipo.

| Tipo de volumen | Vive lo que… | Para qué |
|---|---|---|
| `emptyDir` | El pod | Carpeta temporal compartida entre contenedores del pod |
| `configMap`, `secret` | El objeto | Configuración como ficheros (unidad 5) |
| `hostPath` | El nodo | Una carpeta del nodo. **Evítalo**: si el pod cambia de nodo, no encuentra sus datos, y es un riesgo de seguridad |
| **`persistentVolumeClaim`** | Hasta que lo borras tú | **Datos de verdad** |

## 2. PV, PVC y StorageClass

```mermaid
flowchart LR
    P["Pod <b>db</b><br/>monta el volumen en<br/>/var/lib/mysql"] --> PVC["PersistentVolumeClaim <b>dades-db</b><br/>«necesito 1 GiB,<br/>lectura-escritura»"]
    PVC -- "vinculado (Bound)" --> PV["PersistentVolume <b>pvc-3f2a…</b><br/>1 GiB en el nodo agent-0"]
    SC["StorageClass <b>local-path</b><br/>«sé crear discos»"] -. "lo crea automáticamente" .-> PV
```

| Objeto | Qué es | Quién lo crea | Comparación |
|---|---|---|---|
| **PersistentVolume (PV)** | Un disco concreto del clúster (local, NFS, de la nube…) | El administrador, o automáticamente | Un trastero |
| **PersistentVolumeClaim (PVC)** | La petición de una aplicación: tamaño y modo de acceso | **Tú**, junto a la aplicación | El contrato de alquiler del trastero |
| **StorageClass (SC)** | Un tipo de almacenamiento y el programa que crea PV bajo demanda | El administrador | La empresa de trasteros que te da uno cuando firmas |

> [!IMPORTANT]
> La aplicación **solo pide** (PVC); no sabe ni le importa si el disco es local, NFS o de la nube. El mismo manifiesto funciona en tu k3d y en un clúster de AWS: solo cambia la StorageClass.

```bash
kubectl get storageclass
```

```text
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   3d
```

k3s trae `local-path`, que crea los volúmenes como carpetas en el disco del nodo (en `/var/lib/rancher/k3s/storage/`). Es la clase **por defecto**: si un PVC no dice otra cosa, usa esta.

{{< animacion titulo="Del PVC al disco: aprovisionamiento dinámico" alto="220" >}}
nodos:
  - {id: pod, x: 80, y: 110, t: "pod bd", forma: circulo, r: 32, c: 1, lleno: true}
  - {id: pvc, x: 240, y: 110, t: "PVC datos", sub: "pido 5 Gi, RWO", w: 140, h: 56, c: 5}
  - {id: sc, x: 420, y: 40, t: "StorageClass", sub: "local-path", w: 150, h: 50, c: 3}
  - {id: pv, x: 420, y: 165, t: "PV", sub: "5 Gi", w: 120, h: 50, c: 2}
  - {id: disk, x: 580, y: 165, t: "Disco", forma: cilindro, w: 90, h: 60, c: 4}
flechas:
  - {id: f1, de: pod, a: pvc}
  - {id: f2, de: pvc, a: sc, discont: true}
  - {id: f3, de: sc, a: pv, discont: true}
  - {id: f4, de: pvc, a: pv}
  - {id: f5, de: pv, a: disk, sin: true}
pasos:
  - texto: "El pod no habla de discos: usa un **PVC**, una petición «quiero 5 Gi de lectura y escritura»."
    mostrar: [pod, pvc, f1]
  - texto: "El PVC indica una **StorageClass**: la receta para fabricar discos en este clúster."
    mostrar: [sc, f2]
    resaltar: [sc]
  - texto: "La StorageClass crea un **PV** a medida, enlazado con un disco real."
    mostrar: [pv, disk, f3, f5]
    resaltar: [pv]
  - texto: "El PVC queda **Bound** a ese PV. Si el pod se borra y se recrea, vuelve a montar el mismo PVC: los datos siguen."
    mostrar: [f4]
    cambiar: {pvc: {sub: "Bound"}}
    resaltar: [pvc, f4]
{{< /animacion >}}

## 3. Pedir un volumen

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dades-db
  namespace: foguera
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
  # storageClassName: local-path   # opcional: si no, la de por defecto
```

```bash
kubectl apply -f pvc.yaml
kubectl get pvc -n foguera
```

```text
NAME       STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   AGE
dades-db   Pending                                      local-path     4s
```

`Pending` **es normal aquí**: la clase tiene `WaitForFirstConsumer`, así que no crea el disco hasta que un pod lo usa (para crearlo en el nodo donde vaya ese pod). Al montarlo:

```yaml
    spec:
      volumes:
        - name: dades
          persistentVolumeClaim:
            claimName: dades-db
      containers:
        - name: mariadb
          image: mariadb:11.8
          volumeMounts:
            - name: dades
              mountPath: /var/lib/mysql
```

```text
NAME       STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
dades-db   Bound    pvc-3f2a9c1e-5b7d-4e2a-9f1c-8d6e4b2a7c90   1Gi        RWO            local-path     1m
```

## 4. Modos de acceso

| Modo | Abreviatura | Significado | Ejemplos de almacenamiento |
|---|---|---|---|
| `ReadWriteOnce` | RWO | Lectura y escritura desde **un nodo** a la vez | Discos locales, discos de bloque de la nube. **El más común** |
| `ReadOnlyMany` | ROX | Solo lectura desde muchos nodos | NFS, CephFS |
| `ReadWriteMany` | RWX | Lectura y escritura desde muchos nodos | NFS, CephFS, Azure Files, EFS |
| `ReadWriteOncePod` | RWOP | Un solo pod en todo el clúster | Discos CSI que lo admiten |

> [!WARNING]
> Un Deployment de **varias réplicas** con un PVC RWO: todas las réplicas tienen que ir al mismo nodo, y si dos procesos de MariaDB escriben los mismos ficheros, **corrompen la base de datos**. Una base de datos = una réplica con su disco (o un StatefulSet con un disco por réplica y replicación configurada).

## 5. ¿Cuándo se pierden los datos?

| Borras… | ¿Se pierden los datos? |
|---|---|
| El pod | **No.** El nuevo pod monta el mismo PVC |
| El Deployment o StatefulSet | **No.** El PVC sigue ahí |
| El **PVC** | Depende de la `reclaimPolicy` del PV: con **`Delete`** (la habitual en clases dinámicas) **sí, se borra el disco**; con `Retain` el PV y sus datos se quedan |
| El **espacio de nombres** | Se borran sus PVC, y por tanto los datos si la política es `Delete` |

> [!CAUTION]
> `kubectl delete pvc` o `kubectl delete ns` con la política `Delete` **borran los datos sin preguntar**. Para datos importantes: copias de seguridad (sección 7) y, si quieres una red de seguridad, cambia la política del PV a `Retain`:
> `kubectl patch pv <nombre-del-pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'`

> [!WARNING]
> **Antes de borrar un PVC o un espacio de nombres**, mira la columna `RECLAIM POLICY` de `kubectl get pv`. Si pone `Delete` y no tienes copia, para.

## 6. StatefulSet: para bases de datos

Un Deployment trata a sus pods como **intercambiables** (nombres aleatorios, mismo volumen para todos). Una base de datos necesita lo contrario:

| | Deployment | StatefulSet |
|---|---|---|
| Nombres de los pods | Aleatorios: `web-6d4cf56db6-a1b2c` | Fijos y ordenados: `db-0`, `db-1`, `db-2` |
| Volumen | Uno compartido (si lo hay) | **Uno propio por pod**, que se conserva aunque el pod se recree |
| Orden de arranque | Todos a la vez | De uno en uno, en orden (`db-0` antes que `db-1`) |
| Nombre DNS propio | No | Sí, con un Service *headless*: `db-0.db.foguera.svc.cluster.local` |
| Para | Webs, API | Bases de datos, colas, cualquier cosa con identidad y disco |

{{< ilustra id="ud06-statefulset" alt="En un Deployment los pods tienen nombres al azar y son intercambiables. En un StatefulSet tienen nombre fijo, db-0, db-1, y cada uno conserva su propio volumen al recrearse." pie="Cada pod con su nombre y su disco, siempre los mismos." >}}

```yaml
apiVersion: v1
kind: Service
metadata: {name: db, namespace: foguera}
spec:
  clusterIP: None                  # headless: nombres DNS por pod
  selector: {app: foguera, capa: datos}
  ports: [{port: 3306}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata: {name: db, namespace: foguera}
spec:
  serviceName: db
  replicas: 1
  selector: {matchLabels: {app: foguera, capa: datos}}
  template:
    metadata: {labels: {app: foguera, capa: datos}}
    spec:
      containers:
        - name: mariadb
          image: mariadb:11.8
          envFrom: [...]                    # como en la unidad 5
          volumeMounts:
            - {name: dades, mountPath: /var/lib/mysql}
  volumeClaimTemplates:                    # un PVC por réplica, creado automáticamente
    - metadata: {name: dades}
      spec:
        accessModes: [ReadWriteOnce]
        resources: {requests: {storage: 1Gi}}
```

```bash
kubectl get sts,pods,pvc -n foguera -l capa=datos
```

```text
NAME                  READY   AGE
statefulset.apps/db   1/1     40s

NAME       READY   STATUS    RESTARTS   AGE
pod/db-0   1/1     Running   0          40s

NAME                                 STATUS   VOLUME          CAPACITY   ACCESS MODES
persistentvolumeclaim/dades-db-0     Bound    pvc-91c4…       1Gi        RWO
```

El PVC se llama `<plantilla>-<statefulset>-<número>`: `dades-db-0`. Si borras el pod `db-0`, el nuevo `db-0` vuelve a montar `dades-db-0`. Y al borrar el StatefulSet, **los PVC no se borran** (protección por defecto).

> [!NOTE]
> Escalar un StatefulSet de MariaDB a 3 **no** crea un clúster de base de datos: crea tres bases de datos independientes y vacías. La replicación se configura en la propia base de datos o, mejor, con un **operador** (MariaDB Operator, CloudNativePG para PostgreSQL), que es un programa que sabe administrar esa base de datos dentro de Kubernetes.

## 7. Copias de seguridad

Un volumen persistente **no es una copia de seguridad**: si alguien borra una tabla, el disco guarda fielmente la tabla borrada. Igual que en Docker, para una base de datos lo correcto es una **copia lógica**:

```bash
kubectl exec -n foguera db-0 -- sh -c \
  'mariadb-dump -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" --single-transaction "$MARIADB_DATABASE"' \
  | gzip > foguera-$(date +%F).sql.gz
```

Restaurar:

```bash
gunzip -c foguera-2026-12-05.sql.gz | kubectl exec -i -n foguera db-0 -- sh -c \
  'mariadb -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"'
```

En la unidad 8 lo convertirás en un **CronJob** que se ejecuta solo cada noche. Para copiar el clúster entero (objetos y volúmenes) existe **Velero**, que verás en Mantenimiento.

## 8. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| PVC `Pending` y ningún pod lo usa | `WaitForFirstConsumer`: es normal | Crea el pod que lo usa |
| PVC `Pending` con pod usándolo; `describe`: `no persistent volumes available ... and no storage class is set` | No hay StorageClass por defecto ni PV que encaje | Indica `storageClassName` o crea un PV |
| Pod `Pending`: `0/3 nodes are available: 3 node(s) didn't match PersistentVolume's node affinity` | Un volumen `local-path` está atado a un nodo que ya no existe o no está disponible | En clústeres reales, almacenamiento en red; en k3d, recrear el PVC (se pierden los datos) |
| MariaDB no arranca: `[ERROR] InnoDB: ... Unable to lock ./ibdata1` | Dos pods usando el mismo volumen de base de datos | Una sola réplica, estrategia `Recreate` en el Deployment, o StatefulSet |
| Cambias la contraseña en el Secret y MariaDB no la acepta | Las variables `MARIADB_*` solo se aplican al **crear** la base de datos (volumen vacío) | Cambia la contraseña con SQL, o borra el PVC si son datos de prueba |
| PVC atascado en `Terminating` | Lo está usando un pod (protección `kubernetes.io/pvc-protection`) | Borra primero el pod o el Deployment |

## 9. Resumen en cinco líneas

1. Los datos van en un PVC; la StorageClass crea el PV automáticamente.
2. RWO = un nodo a la vez: una base de datos, una réplica y su disco.
3. Borrar el pod o el Deployment no borra los datos; borrar el PVC o el espacio de nombres, sí (con `Delete`).
4. Las bases de datos, en StatefulSet: nombres fijos, un volumen por réplica, Service headless.
5. Un volumen no es una copia de seguridad: `mariadb-dump` con `kubectl exec` (y más adelante, un CronJob).

## 10. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué objeto escribes tú para que tu aplicación tenga disco?"
  options: ["Un PersistentVolume", "Un PersistentVolumeClaim", "Una StorageClass", "Un hostPath"]
  answer: 1
  explain: "La aplicación pide con un PVC; la StorageClass crea el PV que lo satisface."
- q: "Creas un PVC con `local-path` y se queda en `Pending`. ¿Es un error?"
  options: ["Sí, siempre", "No: con `WaitForFirstConsumer` espera a que un pod lo use", "Sí, falta memoria", "No, pero hay que reiniciar el clúster"]
  answer: 1
  explain: "El disco se crea en el nodo donde se planifique el pod que lo usa."
- q: "¿Qué borra los datos de una clase con `reclaimPolicy: Delete`?"
  options: ["Borrar el pod", "Borrar el Deployment", "Borrar el PVC o el espacio de nombres", "Reiniciar el nodo"]
  answer: 2
  explain: "El PV se libera y se borra junto con su disco cuando desaparece el PVC."
- q: "¿Por qué no se pone MariaDB en un Deployment de 3 réplicas con un PVC RWO?"
  options: ["Porque es lento", "Porque varias instancias escribiendo los mismos ficheros corrompen la base de datos", "Porque los Deployments no admiten volúmenes", "Porque MariaDB no funciona en Kubernetes"]
  answer: 1
  explain: "Una base de datos sin replicación configurada debe tener un único proceso escribiendo sus ficheros."
- q: "Tienes un PVC. ¿Necesitas además copias de seguridad?"
  options: ["No, el PVC ya es persistente", "Sí: el PVC guarda también los errores (una tabla borrada) y puede perderse con el nodo o con un `delete`", "Solo en la nube", "Solo si hay varias réplicas"]
  answer: 1
  explain: "Persistente no significa respaldado. Copia lógica periódica y, a ser posible, fuera del clúster."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD04 · 6. Almacenamiento en Kubernetes](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#6-almacenamiento-en-kubernetes) y práctica [4.6 · Almacenamiento dinámico con StorageClasses y NFS](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-practicas/#práctica-46--almacenamiento-dinámico-con-storageclasses-y-nfs). En Mantenimiento: [UD04 · 2. Qué hay que copiar](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#2-qué-hay-que-copiar-en-un-sistema-de-contenedores), [5. Velero](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud04-backup-actualizaciones/ud04-teoria/#5-velero-copia-y-restauración-del-clúster) y [UD05 · 2. Lo que sobrevive a `kubectl delete`](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud05-terminacion/ud05-teoria/#2-lo-que-sobrevive-a-kubectl-delete).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud06-almacenamiento/ud06-juego/): quiz, parejas y caza de errores.
