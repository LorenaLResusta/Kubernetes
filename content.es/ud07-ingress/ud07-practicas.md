---
title: "7 · Practica"
weight: 2
bookToc: true
---

# 7 · Practica

---

## Ejercicio 7.1 · La foguera por nombre

{{< practica num="7.1" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD04), IAW" entorno="k8s-lab · k3d" entrega="no" >}}

1. Añade al espacio `foguera` un Deployment y un Service `adminer` (`adminer:5`, puerto 8080).
2. Crea el Ingress `foguera` con `socis.foguera.test` → `web` y `admin.foguera.test` → `adminer`.
3. Añade los nombres a `/etc/hosts` y prueba los dos en el navegador (puerto 8080).
4. Entra en Adminer: servidor `db`, usuario `foguera` y la contraseña del Secret. ¿Ves la tabla `visites`?

{{% details "Solución" %}}
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: adminer, namespace: foguera}
spec:
  replicas: 1
  selector: {matchLabels: {app: adminer}}
  template:
    metadata: {labels: {app: adminer}}
    spec:
      containers:
        - name: adminer
          image: adminer:5
          ports: [{containerPort: 8080}]
---
apiVersion: v1
kind: Service
metadata: {name: adminer, namespace: foguera}
spec:
  selector: {app: adminer}
  ports: [{port: 8080, targetPort: 8080}]
```

El Ingress, el de la sección 3 de la teoría. La contraseña: `kubectl get secret socis-bd -n foguera -o jsonpath='{.data.DB_PASSWORD}' | base64 -d`.

> Publicar Adminer así está bien en el laboratorio. En un servidor real, mejor `kubectl port-forward` o protegerlo (autenticación en el controlador o una NetworkPolicy, unidad 9).
{{% /details %}}

---

## Ejercicio 7.2 · Rutas

{{< practica num="7.2" tipo="Guiada" duracion="30 min" nivel="2" ra="Despliegue (UD04)" entorno="k8s-lab" entrega="no" >}}

Con el Deployment `quien` (whoami) de la práctica 4.2 en `default`, crea un Ingress para `foguera.test` con dos rutas: `/` → `web` y `/quien` → `quien`. ¿Qué ruta (`URL`) recibe whoami cuando pides `/quien/hola`? ¿Por qué tienes que crear el Ingress en `default` y no en `foguera`?

{{% details "Solución" %}}
```bash
curl -s -H 'Host: foguera.test' localhost:8080/quien/hola | grep -E 'GET|Hostname'
```

whoami muestra `GET /quien/hola`: el Ingress no quita el prefijo. Un Ingress solo puede enviar a Services de **su** espacio de nombres; como `web` está en `foguera` y `quien` en `default`, necesitarías dos Ingress (uno en cada espacio, mismo `host` y distinta ruta), o mover `quien`. Traefik combina las reglas de los dos.
{{% /details %}}

---

## Ejercicio 7.3 · HTTPS

{{< practica num="7.3" tipo="Guiada" duracion="40 min" nivel="2" ra="Despliegue (UD04), SAD" entorno="k8s-lab · mkcert" entrega="no" >}}

1. Crea un certificado para `socis.foguera.test` y `admin.foguera.test` (mkcert u openssl).
2. Guárdalo en el Secret TLS `foguera-tls` y añade la sección `tls` al Ingress.
3. Comprueba con `curl -v https://socis.foguera.test:8443` qué certificado se presenta (`subject`, `issuer`).
4. **Ampliación**: haz que HTTP redirija a HTTPS con la anotación de Traefik `traefik.ingress.kubernetes.io/router.middlewares` y un Middleware `redirectScheme`.

{{% details "Solución" %}}
```bash
mkcert -install && mkcert socis.foguera.test admin.foguera.test
kubectl create secret tls foguera-tls -n foguera \
  --cert=socis.foguera.test+1.pem --key=socis.foguera.test+1-key.pem
kubectl apply -f ingress.yaml
curl -v https://socis.foguera.test:8443 2>&1 | grep -E 'subject:|issuer:'
```

Ampliación:

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata: {name: a-https, namespace: foguera}
spec:
  redirectScheme: {scheme: https, permanent: true, port: "8443"}
```

```yaml
metadata:
  annotations:
    traefik.ingress.kubernetes.io/router.middlewares: foguera-a-https@kubernetescrd
```

El nombre es `<espacio>-<middleware>@kubernetescrd`. El `port: "8443"` solo hace falta por el puerto publicado de k3d. Esto es **específico de Traefik**: con otro controlador se hace distinto (justo el problema que resuelve Gateway API).
{{% /details %}}

---

## Reto 7.4 · Lo mismo con Gateway API

{{< practica num="7.4" tipo="Reto" duracion="60 min" nivel="3" ra="Despliegue (UD04)" entorno="k8s-lab · Gateway API" entrega="no" >}}

Activa Gateway API en el Traefik de k3s y sustituye la regla de `socis.foguera.test` por un `Gateway` y una `HTTPRoute`.

{{% details "Pistas" %}}
1. Instala las definiciones (CRD) de Gateway API (versión estándar) con `kubectl apply -f` desde la página de versiones del proyecto `kubernetes-sigs/gateway-api`.
2. Activa el proveedor en Traefik con un `HelmChartConfig` de k3s:

   ```yaml
   apiVersion: helm.cattle.io/v1
   kind: HelmChartConfig
   metadata: {name: traefik, namespace: kube-system}
   spec:
     valuesContent: |-
       providers:
         kubernetesGateway:
           enabled: true
   ```

3. Comprueba que aparece una `GatewayClass` (`kubectl get gatewayclass`) y crea un `Gateway` que escuche en el punto de entrada `web` de Traefik (puerto 8000 dentro del pod), con `allowedRoutes.namespaces.from: All`.
4. Crea la `HTTPRoute` de la teoría apuntando a ese `Gateway` y borra la regla equivalente del Ingress.

Compara con la [práctica 4.5 de Despliegue](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-practicas/#práctica-45--gateway-api-con-traefik-y-https), que lo hace paso a paso.
{{% /details %}}
