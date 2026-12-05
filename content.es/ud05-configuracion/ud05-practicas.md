---
title: "5 · Practica"
weight: 2
bookToc: true
---

# 5 · Practica

---

## Ejercicio 5.1 · La aplicación de socios en su espacio de nombres

{{< practica num="5.1" tipo="Guiada" duracion="60 min" nivel="2" ra="Despliegue (UD03)" entorno="k8s-lab · Docker" entrega="no" >}}

Vas a llevar al clúster el contador de visitas de la [unidad 7 del curso de Docker](https://lorenalresusta.github.io/Docker/ud07-compose/ud07-teoria/), **todavía sin guardar datos** (eso, en la unidad 6).

1. Construye la imagen `foguera-socis:1.0` con este `Dockerfile` y `public/index.php`, e impórtala al clúster:

   ```dockerfile
   FROM php:8.4-apache
   RUN docker-php-ext-install pdo_mysql
   COPY public/ /var/www/html/
   ```

   ```php
   <?php
   $dsn = sprintf('mysql:host=%s;dbname=%s;charset=utf8mb4', getenv('DB_HOST'), getenv('DB_NAME'));
   try {
       $pdo = new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'), [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);
       $pdo->exec('CREATE TABLE IF NOT EXISTS visites (id INT AUTO_INCREMENT PRIMARY KEY, quan TIMESTAMP DEFAULT CURRENT_TIMESTAMP)');
       $pdo->exec('INSERT INTO visites () VALUES ()');
       $n = $pdo->query('SELECT COUNT(*) FROM visites')->fetchColumn();
       echo "Visita número $n a la web de la foguera (servidor " . gethostname() . ")\n";
   } catch (PDOException $e) {
       http_response_code(500);
       echo "No hay conexión con la base de datos\n";
       error_log($e->getMessage());
   }
   ```

2. Crea el espacio de nombres `foguera`, un ConfigMap `socis-config` (`DB_HOST`, `DB_NAME`, `DB_USER`) y un Secret `socis-bd` (`DB_PASSWORD`) con una contraseña aleatoria.
3. Crea un Deployment `db` (1 réplica, `mariadb:11.8`) que tome `MARIADB_DATABASE`, `MARIADB_USER` y `MARIADB_PASSWORD` del ConfigMap y del Secret, con `MARIADB_RANDOM_ROOT_PASSWORD: "1"`, y su Service ClusterIP `db` en el 3306.
4. Crea un Deployment `web` (2 réplicas de `foguera-socis:1.0`) con `envFrom` del ConfigMap y del Secret, y su Service `web`.
5. Prueba con `port-forward` y recarga varias veces: ¿qué cambia en la respuesta?

{{% details "Solución" %}}
```bash
docker build -t foguera-socis:1.0 . && k3d image import foguera-socis:1.0 -c curso
kubectl create namespace foguera
kubectl create secret generic socis-bd -n foguera --from-literal=DB_PASSWORD="$(openssl rand -base64 18)"
```

```yaml
# socis.yaml
apiVersion: v1
kind: ConfigMap
metadata: {name: socis-config, namespace: foguera}
data:
  DB_HOST: db
  DB_NAME: foguera
  DB_USER: foguera
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: db, namespace: foguera}
spec:
  replicas: 1
  selector: {matchLabels: {app: foguera, capa: datos}}
  template:
    metadata: {labels: {app: foguera, capa: datos}}
    spec:
      containers:
        - name: mariadb
          image: mariadb:11.8
          ports: [{containerPort: 3306}]
          env:
            - name: MARIADB_DATABASE
              valueFrom: {configMapKeyRef: {name: socis-config, key: DB_NAME}}
            - name: MARIADB_USER
              valueFrom: {configMapKeyRef: {name: socis-config, key: DB_USER}}
            - name: MARIADB_PASSWORD
              valueFrom: {secretKeyRef: {name: socis-bd, key: DB_PASSWORD}}
            - name: MARIADB_RANDOM_ROOT_PASSWORD
              value: "1"
---
apiVersion: v1
kind: Service
metadata: {name: db, namespace: foguera}
spec:
  selector: {app: foguera, capa: datos}
  ports: [{port: 3306, targetPort: 3306}]
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: web, namespace: foguera}
spec:
  replicas: 2
  selector: {matchLabels: {app: foguera, capa: frontal}}
  template:
    metadata: {labels: {app: foguera, capa: frontal}}
    spec:
      containers:
        - name: web
          image: foguera-socis:1.0
          imagePullPolicy: IfNotPresent
          ports: [{containerPort: 80}]
          envFrom:
            - configMapRef: {name: socis-config}
            - secretRef: {name: socis-bd}
---
apiVersion: v1
kind: Service
metadata: {name: web, namespace: foguera}
spec:
  selector: {app: foguera, capa: frontal}
  ports: [{port: 80, targetPort: 80}]
```

```bash
kubectl apply -f socis.yaml
kubectl get all -n foguera
kubectl run tmp -n foguera --rm -it --image=busybox:1.37 -- sh -c 'for i in 1 2 3 4; do wget -qO- web; done'
```

```text
Visita número 1 a la web de la foguera (servidor web-6b8d9c7f5-k2x9q)
Visita número 2 a la web de la foguera (servidor web-6b8d9c7f5-r7mzt)
Visita número 3 a la web de la foguera (servidor web-6b8d9c7f5-k2x9q)
Visita número 4 a la web de la foguera (servidor web-6b8d9c7f5-r7mzt)
```

Cambia el servidor (dos réplicas) pero el contador es común: las dos usan la misma base de datos. Ahora **borra el pod de `db`** y vuelve a probar: el contador empieza de cero. Lo arreglarás en la unidad 6.

> Si al principio da *No hay conexión con la base de datos*, espera: MariaDB tarda unos segundos en estar lista. Las sondas de la unidad 8 lo evitan.
{{% /details %}}

---

## Ejercicio 5.2 · La configuración de nginx en un ConfigMap

{{< practica num="5.2" tipo="Guiada" duracion="30 min" nivel="2" ra="Despliegue (UD03), IAW" entorno="k8s-lab" entrega="no" >}}

Crea un Deployment de `nginx:1.31-alpine` cuya configuración (`default.conf`) venga de un ConfigMap y devuelva una cabecera `X-Foguera: Hogueras 2027` y un `return 200 "Bon dia\n";` en `/salut`. Comprueba con `curl -i` a través de `port-forward`.

{{% details "Solución" %}}
```nginx
# default.conf
server {
    listen 80;
    add_header X-Foguera "Hogueras 2027" always;
    location /salut { default_type text/plain; return 200 "Bon dia\n"; }
    location / { root /usr/share/nginx/html; }
}
```

```bash
kubectl create configmap nginx-conf -n foguera --from-file=default.conf --dry-run=client -o yaml > nginx-conf.yaml
kubectl apply -f nginx-conf.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: proxy, namespace: foguera}
spec:
  replicas: 1
  selector: {matchLabels: {app: proxy}}
  template:
    metadata: {labels: {app: proxy}}
    spec:
      volumes:
        - name: conf
          configMap: {name: nginx-conf}
      containers:
        - name: nginx
          image: nginx:1.31-alpine
          volumeMounts:
            - {name: conf, mountPath: /etc/nginx/conf.d, readOnly: true}
```

```bash
kubectl port-forward -n foguera deploy/proxy 8083:80 &
curl -i localhost:8083/salut
```
{{% /details %}}

---

## Ejercicio 5.3 · Leer un Secret

{{< practica num="5.3" tipo="Autónoma" duracion="15 min" nivel="1" ra="SAD, Despliegue (UD05)" entorno="k8s-lab" entrega="no" >}}

Saca la contraseña del Secret `socis-bd` en una sola orden, sin copiar y pegar. Después, comprueba si se ve también desde dentro del pod `web` y desde `kubectl describe pod`.

{{% details "Solución" %}}
```bash
kubectl get secret socis-bd -n foguera -o jsonpath='{.data.DB_PASSWORD}' | base64 -d; echo
kubectl exec -n foguera deploy/web -- printenv DB_PASSWORD
kubectl describe pod -n foguera -l capa=frontal | grep -A3 Environment
```

Cualquiera con permiso de `exec` en el pod la ve como variable. `describe` solo muestra de dónde viene (`Secret socis-bd`), no el valor. Conclusión: los permisos sobre Secrets **y** sobre `exec` son igual de delicados.
{{% /details %}}

---

## Reto 5.4 · Cambios en caliente

{{< practica num="5.4" tipo="Reto" duracion="30 min" nivel="3" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

Con el `proxy` del ejercicio 5.2, cambia el texto de `/salut` a `Bona nit` en el ConfigMap y averigua:

1. ¿Cuánto tarda en cambiar el fichero **dentro** del contenedor?
2. ¿Cambia la respuesta de nginx sola? ¿Qué hace falta?
3. Repite con un montaje `subPath`. ¿Qué diferencia hay?

{{% details "Pistas" %}}
```bash
kubectl apply -f nginx-conf.yaml
watch -n2 "kubectl exec -n foguera deploy/proxy -- cat /etc/nginx/conf.d/default.conf | grep return"
kubectl exec -n foguera deploy/proxy -- nginx -s reload
```

1. Entre unos segundos y algo más de un minuto (lo que tarda el kubelet en sincronizar).
2. No: nginx lee la configuración al arrancar. `nginx -s reload` o `kubectl rollout restart`.
3. Con `subPath` el fichero **nunca** se actualiza en el pod en marcha: solo al recrearlo.
{{% /details %}}
