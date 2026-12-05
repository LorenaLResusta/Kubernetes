---
title: "9 · Practica"
weight: 2
bookToc: true
---

# 9 · Practica

---

## Ejercicio 9.1 · Instalar con Helm

{{< practica num="9.1" tipo="Guiada" duracion="30 min" nivel="1" ra="Despliegue (UD03)" entorno="k8s-lab · Helm" entrega="no" >}}

1. Instala Helm e instala `podinfo` con los valores de la teoría en el espacio `demo`.
2. Añade `podinfo.foguera.test` a `/etc/hosts` y ábrelo en el navegador.
3. Cambia el mensaje y el color, y haz `helm upgrade`. Mira el historial.
4. Vuelve a la revisión 1 y después desinstálalo. ¿Se borra el espacio de nombres?

{{% details "Solución" %}}
```bash
helm install demo podinfo/podinfo -n demo --create-namespace -f valores-podinfo.yaml
helm upgrade demo podinfo/podinfo -n demo -f valores-podinfo.yaml
helm history demo -n demo
helm rollback demo 1 -n demo
helm uninstall demo -n demo
kubectl get ns demo          # sigue existiendo: Helm no borra el espacio que creó con --create-namespace
kubectl delete ns demo
```
{{% /details %}}

---

## Ejercicio 9.2 · Pruebas y producción con Kustomize

{{< practica num="9.2" tipo="Guiada" duracion="50 min" nivel="2" ra="Despliegue (UD03)" entorno="k8s-lab" entrega="no" >}}

Organiza los manifiestos de la foguera (`web`, `db`, Services, Ingress) en una base y dos overlays:

| | `pruebas` | `produccion` |
|---|---|---|
| Espacio de nombres | `foguera-pruebas` | `foguera` |
| Réplicas de `web` | 1 | 3 |
| Imagen | `foguera-socis:1.1` | `foguera-socis:1.0` |
| Nombre en el Ingress | `pruebas.foguera.test` | `socis.foguera.test` |

Despliega los dos a la vez y comprueba que cada uno tiene **su propia base de datos**.

{{% details "Solución" %}}
```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources: [web.yaml, db.yaml, ingress.yaml]
labels:
  - pairs: {app.kubernetes.io/part-of: foguera}
```

```yaml
# overlays/pruebas/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: foguera-pruebas
resources: [../../base, namespace.yaml]
images:
  - {name: foguera-socis, newTag: "1.1"}
replicas:
  - {name: web, count: 1}
configMapGenerator:
  - name: socis-config
    literals: [DB_HOST=db, DB_NAME=foguera, DB_USER=foguera]
patches:
  - target: {kind: Ingress, name: foguera}
    patch: |-
      - op: replace
        path: /spec/rules/0/host
        value: pruebas.foguera.test
```

```bash
kubectl create ns foguera-pruebas
kubectl create secret generic socis-bd -n foguera-pruebas --from-literal=DB_PASSWORD="$(openssl rand -base64 18)"
kubectl kustomize overlays/pruebas | less
kubectl apply -k overlays/pruebas
kubectl apply -k overlays/produccion
curl -H 'Host: pruebas.foguera.test' localhost:8080
curl -H 'Host: socis.foguera.test' localhost:8080
```

Los contadores son independientes: cada overlay crea su StatefulSet `db` y su PVC en su espacio. Los Secrets se crean aparte porque no van a Git.
{{% /details %}}

---

## Ejercicio 9.3 · Endurecer la foguera

{{< practica num="9.3" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD05), SAD" entorno="k8s-lab" entrega="no" >}}

1. Etiqueta el espacio `foguera` con `pod-security.kubernetes.io/warn=restricted` y vuelve a aplicar los manifiestos. ¿Qué avisos salen?
2. Corrige el pod de `adminer` y el de `web` para que cumplan `restricted` (pista: la imagen `php:8.4-apache` escucha en el 80 como root; prueba a usar el usuario `www-data` y el puerto 8080).
3. Cuando no haya avisos, cambia `warn` por `enforce`.

{{% details "Solución orientativa" %}}
```bash
kubectl label ns foguera pod-security.kubernetes.io/warn=restricted
kubectl apply -k overlays/produccion
```

```text
Warning: would violate PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "web" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (...), runAsNonRoot != true (...), seccompProfile (...)
```

Para la web PHP hay que cambiar la imagen: Apache tiene que escuchar en un puerto alto para no necesitar privilegios. En el `Dockerfile`:

```dockerfile
FROM php:8.4-apache
RUN docker-php-ext-install pdo_mysql \
 && sed -i 's/Listen 80/Listen 8080/' /etc/apache2/ports.conf \
 && sed -i 's/:80>/:8080>/' /etc/apache2/sites-available/000-default.conf
COPY public/ /var/www/html/
USER www-data
EXPOSE 8080
```

Y en el Deployment, el `securityContext` de la sección 3 con `runAsUser: 33` (`www-data`), `containerPort: 8080` y el Service con `targetPort: 8080`. Apache necesita escribir en `/var/run/apache2` y `/var/lock/apache2`: o no pones `readOnlyRootFilesystem`, o montas un `emptyDir` en esas rutas. MariaDB y Adminer cumplen `restricted` con `runAsNonRoot`, `runAsUser` (999 para MariaDB) y el resto del contexto de seguridad.
{{% /details %}}

---

## Ejercicio 9.4 · Solo la web llega a la base de datos

{{< practica num="9.4" tipo="Guiada" duracion="30 min" nivel="2" ra="Despliegue (UD05), SAD" entorno="k8s-lab" entrega="no" >}}

1. Desde un pod temporal **sin** etiquetas, comprueba que puedes conectar al puerto 3306 de `db` (`nc -zv db 3306`).
2. Aplica la NetworkPolicy `db-solo-web` de la teoría.
3. Repite la prueba. Haz la misma prueba desde un pod temporal con la etiqueta `capa=frontal`.
4. ¿Sigue funcionando Adminer? ¿Por qué? Arréglalo.

{{% details "Solución" %}}
```bash
kubectl run tmp -n foguera --rm -it --image=busybox:1.37 -- nc -zv -w 3 db 3306                     # open
kubectl apply -f netpol-db.yaml
kubectl run tmp -n foguera --rm -it --image=busybox:1.37 -- nc -zv -w 3 db 3306                     # timed out
kubectl run tmp -n foguera --rm -it --labels=capa=frontal --image=busybox:1.37 -- nc -zv -w 3 db 3306  # open
```

Adminer deja de llegar a la base de datos porque no tiene la etiqueta `capa: frontal`. Añade otra entrada a `from`:

```yaml
        - podSelector:
            matchLabels: {app: adminer}
```

(Dentro de la misma lista `from`, los elementos se suman: basta con cumplir uno.) Observa también que cualquiera que cree un pod con la etiqueta `capa=frontal` pasa el filtro: por eso las NetworkPolicy van de la mano de RBAC.
{{% /details %}}

---

## Reto 9.5 · Una cuenta de solo lectura

{{< practica num="9.5" tipo="Reto" duracion="40 min" nivel="3" ra="Despliegue (UD05)" entorno="k8s-lab" entrega="no" >}}

Crea una **ServiceAccount** `vigilant` en `foguera` que pueda ver pods, sus registros, Services y Deployments, pero **no** Secrets ni hacer cambios. Obtén un token para ella, crea un contexto de `kubectl` que lo use y comprueba qué puede hacer.

{{% details "Pistas" %}}
```bash
kubectl create sa vigilant -n foguera
kubectl apply -f role-lector.yaml            # el Role de la teoría
kubectl create rolebinding vigilant-lector -n foguera --role=lector --serviceaccount=foguera:vigilant
TOKEN=$(kubectl create token vigilant -n foguera --duration=1h)
kubectl config set-credentials vigilant --token="$TOKEN"
kubectl config set-context vigilant --cluster=k3d-curso --user=vigilant --namespace=foguera
kubectl --context=vigilant get pods                    # funciona
kubectl --context=vigilant logs deploy/web             # funciona
kubectl --context=vigilant get secrets                 # Forbidden
kubectl --context=vigilant delete pod -l capa=frontal  # Forbidden
kubectl --context=vigilant get pods -n kube-system     # Forbidden
kubectl auth can-i --list -n foguera --as system:serviceaccount:foguera:vigilant
```

Se usa un contexto propio (y no `kubectl --token`) porque tu configuración ya lleva un certificado de administrador, que el servidor comprobaría antes que el token. Al terminar: `kubectl config delete-context vigilant`.

Es exactamente lo que harías para dar acceso a una herramienta de monitorización o a una persona que solo tiene que consultar.
{{% /details %}}
