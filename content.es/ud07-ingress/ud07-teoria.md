---
title: "7 · Aprende"
weight: 1
bookToc: true
---

# 7 · Ingress y HTTPS

## Lo que vas a aprender

- Por qué las webs no se publican con un Service LoadBalancer cada una.
- La diferencia entre el **controlador de Ingress** y los objetos **Ingress**.
- Escribir reglas por **nombre de host** y por **ruta**.
- Servir **HTTPS** con un certificado guardado en un Secret.
- Qué son **cert-manager** y **Gateway API**.

---

## 1. El problema

Tienes la web de socios, Adminer y quizá mañana un WordPress. Publicar cada una con un Service LoadBalancer significa **una IP (y un balanceador de pago en la nube) por aplicación**, y además cada una tendría que gestionar su HTTPS.

Lo que harías sin Kubernetes es poner un **proxy inverso** delante (como en IAW con Apache, o en el proyecto final del curso de Docker con nginx). Ingress es exactamente eso, pero configurado con objetos del clúster.

```mermaid
flowchart LR
    N((Navegador)) -- "https://socis.foguera.test" --> T
    N -- "https://admin.foguera.test" --> T
    subgraph K ["Clúster"]
      T["Controlador de Ingress<br/>(Traefik)<br/>un único LoadBalancer"]
      T -- "socis.foguera.test" --> S1["Service web"] --> P1["pods web"]
      T -- "admin.foguera.test" --> S2["Service adminer"] --> P2["pod adminer"]
    end
```

> [!TIP]
> **Una comparación.** El controlador de Ingress es la **recepción de un hotel**: todo el mundo entra por la misma puerta y la recepcionista mira a quién buscas y te manda a su habitación. Los objetos Ingress son la **lista de huéspedes** que ella consulta.

## 2. Controlador y reglas

| Pieza | Qué es | En k3d |
|---|---|---|
| **Controlador de Ingress** | Un proxy (Traefik, nginx, HAProxy…) que se ejecuta en el clúster y lee los objetos Ingress | **Traefik**, ya instalado, en los puertos 80 y 443 (que publicaste en el 8080 y el 8443) |
| **IngressClass** | Qué controlador atiende cada Ingress (puede haber varios) | `traefik` |
| **Ingress** | Las reglas: «este nombre y esta ruta van a este Service» | Los escribes tú |

```bash
kubectl get ingressclass
kubectl get svc -n kube-system traefik
```

```text
NAME      CONTROLLER                      PARAMETERS   AGE
traefik   traefik.io/ingress-controller   <none>       3d

NAME      TYPE           CLUSTER-IP     EXTERNAL-IP                        PORT(S)
traefik   LoadBalancer   10.43.88.211   172.19.0.2,172.19.0.3,172.19.0.4   80:31580/TCP,443:30914/TCP
```

> [!NOTE]
> Un Ingress sin controlador **no hace nada**: el objeto se crea, pero nadie lo lee. En kind o kubeadm el controlador hay que instalarlo (en Despliegue se usa Traefik con Gateway API).

{{< animacion titulo="Un Ingress reparte por nombre y ruta" alto="230" >}}
nodos:
  - {id: nav, x: 70, y: 115, t: "Navegador", forma: pc, w: 110, h: 60, c: 4}
  - {id: ing, x: 260, y: 115, t: "Controlador Ingress", sub: "un solo punto de entrada", w: 180, h: 64, c: 5}
  - {id: s1, x: 500, y: 45, t: "Service tienda", w: 160, h: 44, c: 1}
  - {id: s2, x: 500, y: 115, t: "Service api", w: 160, h: 44, c: 2}
  - {id: s3, x: 500, y: 185, t: "Service blog", w: 160, h: 44, c: 3}
flechas:
  - {id: f1, de: ing, a: s1, discont: true}
  - {id: f2, de: ing, a: s2, discont: true}
  - {id: f3, de: ing, a: s3, discont: true}
pasos:
  - texto: "Varias aplicaciones en el clúster, cada una con su Service. No quieres un puerto o una IP pública por cada una."
    mostrar: [s1, s2, s3]
  - texto: "El **controlador Ingress** (por ejemplo, Traefik o NGINX) es la única puerta de entrada HTTP/HTTPS."
    mostrar: [ing, nav, f1, f2, f3]
    resaltar: [ing]
  - texto: "Petición a `tienda.local`: la regla por **nombre** la envía al Service `tienda`."
    resaltar: [s1, f1]
    viaje: [{de: nav, a: ing, t: "tienda.local", c: 1, dur: 700}, {de: ing, a: s1, t: "tienda.local", c: 1, tras: 750, dur: 700}]
  - texto: "Petición a `tienda.local/api`: la regla por **ruta** la envía a `api`. El certificado HTTPS también se gestiona aquí, en un solo sitio."
    resaltar: [s2, f2]
    viaje: [{de: nav, a: ing, t: "/api", c: 2, dur: 700}, {de: ing, a: s2, t: "/api", c: 2, tras: 750, dur: 700}]
{{< /animacion >}}

## 3. Reglas por nombre

Primero, que tu equipo sepa que esos nombres son tu clúster. Como son nombres inventados, añádelos a `/etc/hosts`:

```bash
echo "127.0.0.1 socis.foguera.test admin.foguera.test" | sudo tee -a /etc/hosts
```

> [!NOTE]
> El dominio `.test` está reservado para pruebas y nunca existirá en Internet. En Windows, el fichero es `C:\Windows\System32\drivers\etc\hosts` (edítalo como administrador).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: foguera
  namespace: foguera
spec:
  ingressClassName: traefik
  rules:
    - host: socis.foguera.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
    - host: admin.foguera.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: adminer
                port:
                  number: 8080
```

```bash
kubectl apply -f ingress.yaml
kubectl get ingress -n foguera
curl http://socis.foguera.test:8080
```

```text
NAME      CLASS     HOSTS                                   ADDRESS                            PORTS   AGE
foguera   traefik   socis.foguera.test,admin.foguera.test   172.19.0.2,172.19.0.3,172.19.0.4   80      10s

Visita número 12 a la web de la foguera (servidor web-6b8d9c7f5-k2x9q)
```

El `:8080` es solo porque k3d publicó el puerto 80 del clúster en el 8080 de tu equipo. En un servidor real sería el 80.

> [!TIP]
> **Pruébalo sin tocar `/etc/hosts`.** El proxy decide por la cabecera `Host`, así que puedes falsearla: `curl -H 'Host: admin.foguera.test' http://localhost:8080`.

## 4. Reglas por ruta

```yaml
  rules:
    - host: foguera.test
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend: {service: {name: api, port: {number: 80}}}
          - path: /
            pathType: Prefix
            backend: {service: {name: web, port: {number: 80}}}
```

{{< ilustra id="ud07-rutas" alt="Un solo punto de entrada. Las peticiones que empiezan por /api van al servicio api y el resto al servicio web. También se puede repartir por nombre: socis y admin." pie="El Ingress lee la dirección y decide a qué servicio va." >}}

| `pathType` | `/api` coincide con… |
|---|---|
| `Prefix` | `/api`, `/api/`, `/api/socis` (pero no `/apis`) |
| `Exact` | Solo `/api` |

Si varias rutas coinciden, gana **la más larga**. Una petición que no coincide con ninguna regla recibe un `404 page not found` de Traefik.

> [!WARNING]
> El Ingress **no quita** el prefijo: la aplicación `api` recibe `/api/socis`, no `/socis`. Si la aplicación no lo espera, hay que reescribir la ruta con una función propia del controlador (en Traefik, un *Middleware* `stripPrefix`). Es de lo que menos se parece entre controladores.

## 5. HTTPS

El certificado y su clave se guardan en un Secret de tipo `kubernetes.io/tls`, y el Ingress lo referencia. Para pruebas, un certificado autofirmado (o mejor, uno de **mkcert**, en el que tu navegador confía):

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout foguera.key -out foguera.crt \
  -subj "/CN=socis.foguera.test" \
  -addext "subjectAltName=DNS:socis.foguera.test,DNS:admin.foguera.test"
kubectl create secret tls foguera-tls -n foguera --cert=foguera.crt --key=foguera.key
```

```yaml
spec:
  ingressClassName: traefik
  tls:
    - hosts: [socis.foguera.test, admin.foguera.test]
      secretName: foguera-tls
  rules:
    # … igual que antes
```

```bash
curl -k https://socis.foguera.test:8443        # -k: aceptar el autofirmado
curl --cacert foguera.crt https://socis.foguera.test:8443
```

> [!TIP]
> Para que el navegador no se queje: `mkcert -install` y `mkcert socis.foguera.test admin.foguera.test`, y crea el Secret con esos ficheros. Es lo mismo que hiciste en IAW y en el proyecto del curso de Docker.

### Certificados automáticos: cert-manager

En un servidor con un dominio real no se crean certificados a mano: **cert-manager** es un complemento que pide certificados a Let's Encrypt, los guarda en Secrets y los renueva solo. Basta con una anotación en el Ingress:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
```

Lo instalarás con Helm en la unidad 9 si quieres probarlo (con un dominio real o con su emisor autofirmado).

## 6. Gateway API: el sucesor

Ingress se quedó corto: solo HTTP, y cada controlador añade lo que falta con **anotaciones** distintas e incompatibles. **Gateway API** es la nueva API oficial, más expresiva y repartida en papeles:

| Objeto | Quién lo gestiona | Qué define |
|---|---|---|
| `GatewayClass` | Proveedor | Qué controlador se usa |
| `Gateway` | Administración del clúster | Los puertos y certificados de la entrada |
| `HTTPRoute` | El equipo de cada aplicación | Nombres, rutas, reescrituras, reparto por pesos… |

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: socis, namespace: foguera}
spec:
  parentRefs: [{name: entrada, namespace: kube-system}]
  hostnames: [socis.foguera.test]
  rules:
    - backendRefs: [{name: web, port: 80}]
```

> [!NOTE]
> Ingress sigue funcionando y es lo más extendido, por eso empezamos por él. En el curso de especialización de Despliegue se usa **Gateway API con Traefik**: con lo que aprendes aquí, el salto es corto (en vez de `rules` de Ingress, `HTTPRoute`).

## 7. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| `404 page not found` (texto de Traefik) | Ninguna regla coincide con el nombre o la ruta | ¿Has puesto el nombre en `/etc/hosts`? ¿Coincide el `host` exactamente? Prueba con `curl -H 'Host: …'` |
| `Bad Gateway` (502) o `Service Unavailable` (503) | El Ingress apunta a un Service sin Endpoints o a un puerto equivocado | `kubectl get endpointslices -n <ns>`; el `port.number` es el del **Service** |
| `curl: (6) Could not resolve host` | El nombre no está en `/etc/hosts` | Añádelo o usa `-H 'Host:'` |
| `curl: (60) SSL certificate problem: self-signed certificate` | Certificado no reconocido | `-k` para pruebas, `--cacert` o mkcert |
| HTTPS sirve un certificado `TRAEFIK DEFAULT CERT` | El Secret TLS no existe, está en otro espacio de nombres o el `host` no está en `tls.hosts` | El Secret debe estar en el **mismo espacio de nombres** que el Ingress |
| El Ingress no tiene `ADDRESS` | Falta `ingressClassName` o no hay controlador | `kubectl get ingressclass` |

> [!TIP]
> **El código te dice dónde mirar.** Con un 404 de Traefik, revisa las reglas del Ingress. Con un 502 o un 503, las reglas van bien: revisa el Service y sus pods.

## 8. Resumen en cinco líneas

1. Un controlador de Ingress (Traefik en k3d) es el proxy inverso único del clúster.
2. Los objetos Ingress son reglas: nombre de host + ruta → Service y puerto.
3. Gana la ruta más larga; el prefijo no se quita.
4. HTTPS: Secret de tipo TLS en el mismo espacio de nombres y sección `tls` del Ingress; en producción, cert-manager.
5. Gateway API es el sucesor de Ingress: `Gateway` + `HTTPRoute`.

## 9. Comprueba que lo has entendido

{{< quiz >}}
- q: "Creas un Ingress en un clúster recién instalado con kubeadm y no hace nada. ¿Por qué?"
  options: ["Porque falta un Service NodePort", "Porque no hay ningún controlador de Ingress instalado", "Porque Ingress está obsoleto", "Porque falta HTTPS"]
  answer: 1
  explain: "Los objetos Ingress son solo reglas; necesitan un controlador (Traefik, nginx…) que las aplique."
- q: "En la regla del Ingress, `port.number` es el puerto de…"
  options: ["El contenedor", "El Service", "El nodo", "El navegador"]
  answer: 1
  explain: "El Ingress envía al Service, y el Service al `targetPort` del contenedor."
- q: "Tienes rutas `/` → web y `/api` → api. ¿Adónde va `/api/socis`?"
  options: ["A web, porque `/` va primero", "A api, porque gana la coincidencia más larga", "A ninguna", "A las dos"]
  answer: 1
  explain: "Con `Prefix`, `/api` coincide y es más específica que `/`."
- q: "El navegador recibe el certificado por defecto de Traefik en lugar del tuyo. ¿Causa probable?"
  options: ["El Secret TLS está en otro espacio de nombres que el Ingress", "Falta `/etc/hosts`", "El Service es ClusterIP", "El pod no tiene etiquetas"]
  answer: 0
  explain: "Un Ingress solo puede usar Secrets de su espacio de nombres; si no lo encuentra, el controlador usa su certificado por defecto."
- q: "¿Qué ventaja principal tiene Gateway API frente a Ingress?"
  options: ["Es más antiguo", "Es más expresivo, estándar entre controladores y separa los papeles de quien gestiona la entrada y quien gestiona cada aplicación", "No necesita controlador", "Solo funciona con HTTPS"]
  answer: 1
  explain: "Lo que en Ingress se hacía con anotaciones de cada fabricante, en Gateway API es parte de la especificación."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD04 · 4. Entrada HTTP: Ingress y Gateway API](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-teoria/#4-entrada-http-ingress-y-gateway-api) y práctica [4.5 · Gateway API con Traefik y HTTPS](https://lorenalresusta.github.io/Despliegue-Contenedores/ud04-redes-almacenamiento/ud04-practicas/#práctica-45--gateway-api-con-traefik-y-https).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud07-ingress/ud07-juego/): quiz, parejas y caza de errores.
