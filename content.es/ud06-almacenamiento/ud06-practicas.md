---
title: "6 · Practica"
weight: 2
bookToc: true
---

# 6 · Practica

---

## Ejercicio 6.1 · Que el contador no se pierda

{{< practica num="6.1" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD04)" entorno="k8s-lab · k3d" entrega="no" >}}

Partiendo de la práctica 5.1:

1. Añade un PVC `dades-db` de 1 GiB y móntalo en `/var/lib/mysql` del Deployment `db`. Pon la estrategia `Recreate`.
2. Como el pod viejo usaba un volumen vacío, borra el Deployment `db` y aplica de nuevo.
3. Haz varias visitas, **borra el pod de la base de datos** y comprueba que el contador sigue.
4. ¿En qué nodo y en qué carpeta están físicamente los datos?

{{% details "Solución" %}}
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: dades-db, namespace: foguera}
spec:
  accessModes: [ReadWriteOnce]
  resources: {requests: {storage: 1Gi}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: db, namespace: foguera}
spec:
  replicas: 1
  strategy: {type: Recreate}           # nunca dos MariaDB con el mismo disco
  selector: {matchLabels: {app: foguera, capa: datos}}
  template:
    metadata: {labels: {app: foguera, capa: datos}}
    spec:
      volumes:
        - name: dades
          persistentVolumeClaim: {claimName: dades-db}
      containers:
        - name: mariadb
          image: mariadb:11.8
          # env: como en la 5.1
          volumeMounts:
            - {name: dades, mountPath: /var/lib/mysql}
```

```bash
kubectl delete deploy db -n foguera && kubectl apply -f socis.yaml
kubectl delete pod -n foguera -l capa=datos
kubectl get pv -o custom-columns=NOMBRE:.metadata.name,NODO:.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0].values[0],RUTA:.spec.hostPath.path
docker exec k3d-curso-agent-0 ls /var/lib/rancher/k3s/storage/
```

Sin `Recreate`, al actualizar el Deployment se crearía la MariaDB nueva **antes** de quitar la vieja, con las dos sobre el mismo disco.
{{% /details %}}

---

## Ejercicio 6.2 · De Deployment a StatefulSet

{{< practica num="6.2" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD03, UD04)" entorno="k8s-lab" entrega="no" >}}

Sustituye el Deployment `db` y su PVC por un **StatefulSet** `db` con `volumeClaimTemplates` y un Service headless `db`. Comprueba:

1. El nombre del pod y del PVC.
2. Que `db-0.db` se resuelve desde un pod temporal del espacio `foguera`.
3. Que la web sigue funcionando sin cambiar nada (sigue conectándose a `db`).

{{% details "Solución" %}}
Usa el manifiesto de la sección 6 de la teoría, con las mismas variables de entorno que en la 5.1.

```bash
kubectl delete deploy db -n foguera; kubectl delete svc db -n foguera; kubectl delete pvc dades-db -n foguera
kubectl apply -f db-sts.yaml
kubectl get sts,pod,pvc -n foguera -l capa=datos
kubectl run tmp -n foguera --rm -it --image=busybox:1.37 -- nslookup db-0.db
```

El contador vuelve a 1: el PVC es nuevo (`dades-db-0`). La web no necesita cambios porque sigue preguntando por `db`, que ahora resuelve directamente a la IP de `db-0`.
{{% /details %}}

---

## Ejercicio 6.3 · Copia y restauración

{{< practica num="6.3" tipo="Guiada" duracion="30 min" nivel="2" ra="Mantenimiento (UD04)" entorno="k8s-lab" entrega="no" >}}

1. Haz unas cuantas visitas y una copia con `mariadb-dump` a tu equipo.
2. **Simula el desastre**: entra en la base de datos y borra la tabla `visites`.
3. Restaura la copia y comprueba que el contador continúa donde estaba.

{{% details "Solución" %}}
```bash
kubectl exec -n foguera db-0 -- sh -c 'mariadb-dump -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" --single-transaction "$MARIADB_DATABASE"' | gzip > foguera.sql.gz
zcat foguera.sql.gz | grep -c 'INSERT INTO'
kubectl exec -n foguera db-0 -- sh -c 'mariadb -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE" -e "DROP TABLE visites"'
gunzip -c foguera.sql.gz | kubectl exec -i -n foguera db-0 -- sh -c 'mariadb -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" "$MARIADB_DATABASE"'
```

Fíjate en `-i` (sin `-t`) al restaurar: hace falta para pasar datos por la entrada estándar.
{{% /details %}}

---

## Reto 6.4 · ¿Qué sobrevive?

{{< practica num="6.4" tipo="Reto" duracion="40 min" nivel="3" ra="Mantenimiento (UD05)" entorno="k8s-lab" entrega="no" >}}

Predice primero y comprueba después qué pasa con los datos de `db-0` en cada caso (haz una copia antes):

1. `kubectl delete pod db-0 -n foguera`
2. `kubectl delete sts db -n foguera` y vuelves a aplicarlo
3. Cambias la política del PV a `Retain` y borras el PVC `dades-db-0`. ¿Qué estado tiene el PV? ¿Puedes recuperar los datos?

{{% details "Pistas" %}}
1. Se conservan: el nuevo `db-0` monta `dades-db-0`.
2. Se conservan: los PVC de un StatefulSet no se borran con él (`persistentVolumeClaimRetentionPolicy` por defecto es `Retain`).
3. El PV pasa a `Released`: los datos siguen en el nodo, pero el PV no se vincula a un PVC nuevo hasta que quitas su `spec.claimRef`:

   ```bash
   kubectl patch pv <pv> -p '{"spec":{"claimRef":null}}'
   ```

   Después, un PVC con `volumeName: <pv>` (y el mismo tamaño y clase) lo recupera. Con la política `Delete` el disco ya no existiría.
{{% /details %}}
