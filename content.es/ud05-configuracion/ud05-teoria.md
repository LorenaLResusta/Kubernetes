---
title: "5 · Aprende"
weight: 1
bookToc: true
---

# 5 · ConfigMaps, Secrets y espacios de nombres

## Lo que vas a aprender

- Separar proyectos con **espacios de nombres** (*namespaces*).
- Guardar configuración en un **ConfigMap** y contraseñas en un **Secret**.
- Pasarlos a los contenedores como **variables de entorno** o como **ficheros**.
- Qué pasa cuando cambias la configuración de algo que ya está en marcha.
- Por qué un Secret **no está cifrado** y qué se hace en serio.

---

## 1. Espacios de nombres

Un espacio de nombres es una **carpeta** dentro del clúster. Sirve para separar proyectos, equipos o entornos (pruebas y producción) y para poner permisos y cuotas a cada uno.

{{< ilustra id="ud05-namespaces" alt="Un clúster con dos espacios de nombres, pruebas y producción. En los dos hay un pod llamado web y no chocan, porque cada uno está en su espacio." pie="Mismo nombre, distinto espacio: no chocan." >}}

```bash
kubectl get namespaces
```

```text
NAME              STATUS   AGE
default           Active   2d
kube-node-lease   Active   2d
kube-public       Active   2d
kube-system       Active   2d
```

| Espacio | Qué hay |
|---|---|
| `default` | Donde va todo si no dices otra cosa (lo que has hecho hasta ahora) |
| `kube-system` | Las piezas del propio clúster. **No toques nada aquí** |
| `kube-public`, `kube-node-lease` | Uso interno |

```bash
kubectl create namespace foguera
kubectl get pods -n foguera                       # -n en cada orden
kubectl config set-context --current --namespace=foguera   # o cambiar el de por defecto
```

O en el propio manifiesto:

```yaml
metadata:
  name: web
  namespace: foguera
```

> [!CAUTION]
> `kubectl delete namespace foguera` borra **todo** lo que hay dentro, incluidos los volúmenes de datos (según su política, unidad 6). Sin preguntar.

> [!NOTE]
> No todo vive en un espacio de nombres: los nodos, los PersistentVolumes o las StorageClasses son de todo el clúster. `kubectl api-resources --namespaced=false` los lista.

## 2. El problema: configuración dentro de la imagen

La aplicación de socios necesita saber a qué base de datos conectarse. Si lo escribes en la imagen, necesitarías una imagen distinta para pruebas y para producción. La regla de oro (la misma que en Docker):

> [!IMPORTANT]
> **La misma imagen en todos los entornos; lo que cambia es la configuración, que va fuera.** Lo normal, en un **ConfigMap**; lo sensible, en un **Secret**.

```mermaid
flowchart LR
    CM["ConfigMap <b>socis-config</b><br/>DB_HOST=db<br/>DB_NAME=foguera"] --> P
    S["Secret <b>socis-bd</b><br/>DB_PASSWORD=••••"] --> P
    I["Imagen foguera-socis:1.0<br/>(igual en todas partes)"] --> P["Pod web"]
```

## 3. ConfigMap

### Crearlo

Desde un manifiesto (lo recomendable, porque va a Git):

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: socis-config
  namespace: foguera
data:
  DB_HOST: db
  DB_NAME: foguera
  DB_USER: foguera
  APP_TITOL: "Foguera Port d'Alacant"
```

O con una orden, desde literales o desde ficheros:

```bash
kubectl create configmap socis-config -n foguera \
  --from-literal=DB_HOST=db --from-literal=DB_NAME=foguera
kubectl create configmap nginx-conf -n foguera --from-file=default.conf
```

> [!TIP]
> Truco para tener lo mejor de las dos formas: genera el YAML con la orden y guárdalo. `kubectl create configmap nginx-conf --from-file=default.conf --dry-run=client -o yaml > nginx-conf.yaml`.

### Usarlo como variables de entorno

```yaml
    spec:
      containers:
        - name: web
          image: foguera-socis:1.0
          envFrom:                              # todas las claves como variables
            - configMapRef:
                name: socis-config
          env:                                  # o una a una, con otro nombre
            - name: TITOL
              valueFrom:
                configMapKeyRef:
                  name: socis-config
                  key: APP_TITOL
```

### Usarlo como ficheros

Cada clave se convierte en un fichero dentro de la carpeta montada:

```yaml
    spec:
      volumes:
        - name: conf
          configMap:
            name: nginx-conf
      containers:
        - name: nginx
          image: nginx:1.31-alpine
          volumeMounts:
            - name: conf
              mountPath: /etc/nginx/conf.d       # aparece /etc/nginx/conf.d/default.conf
              readOnly: true
```

> [!WARNING]
> Montar en una carpeta **tapa** todo lo que había en ella en la imagen. Para poner un solo fichero sin tapar la carpeta, usa `subPath: default.conf` con `mountPath: /etc/nginx/conf.d/default.conf`… pero entonces no se actualiza al cambiar el ConfigMap (sección 5).

{{< animacion titulo="Una imagen, varios entornos: la configuración va aparte" alto="220" >}}
nodos:
  - {id: img, x: 90, y: 110, t: "Imagen web:1.4", sub: "la misma siempre", w: 150, h: 60, c: 4}
  - {id: cmd, x: 320, y: 50, t: "ConfigMap (desarrollo)", sub: "LOG=debug", w: 190, h: 50, c: 3}
  - {id: cmp, x: 320, y: 175, t: "ConfigMap (producción)", sub: "LOG=warn", w: 190, h: 50, c: 6}
  - {id: pd, x: 550, y: 50, t: "pod en dev", sub: "LOG=debug", w: 140, h: 50, c: 1}
  - {id: pp, x: 550, y: 175, t: "pod en prod", sub: "LOG=warn", w: 140, h: 50, c: 1}
flechas:
  - {id: f1, de: img, a: pd}
  - {id: f2, de: img, a: pp}
  - {id: f3, de: cmd, a: pd}
  - {id: f4, de: cmp, a: pp}
pasos:
  - texto: "Si la configuración va **dentro** de la imagen, necesitas una imagen distinta para cada entorno. Mal asunto."
    mostrar: [img]
  - texto: "Con un **ConfigMap** por espacio de nombres, la configuración vive fuera, como objeto de Kubernetes."
    mostrar: [cmd, cmp]
  - texto: "Al arrancar, cada pod recibe sus valores como **variables de entorno** o como ficheros montados."
    mostrar: [pd, pp, f1, f2, f3, f4]
    viaje: [{de: cmd, a: pd, t: "LOG", c: 3}, {de: cmp, a: pp, t: "LOG", c: 6}]
  - texto: "Misma imagen, comportamiento distinto. Para contraseñas se usa un **Secret**, que funciona igual pero con más control de acceso."
    resaltar: [img]
{{< /animacion >}}

## 4. Secret

Igual que un ConfigMap, pero para datos sensibles:

```bash
kubectl create secret generic socis-bd -n foguera \
  --from-literal=DB_PASSWORD="$(openssl rand -base64 18)"
```

O en un manifiesto, con `stringData` para escribir el valor tal cual:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: socis-bd
  namespace: foguera
type: Opaque
stringData:
  DB_PASSWORD: "Cambia-me-2026"
```

Se usa igual que un ConfigMap, cambiando `configMapRef` por `secretRef` y `configMapKeyRef` por `secretKeyRef`:

```yaml
          envFrom:
            - configMapRef: {name: socis-config}
            - secretRef: {name: socis-bd}
```

### Un Secret no es secreto

```bash
kubectl get secret socis-bd -n foguera -o yaml
```

{{< ilustra id="ud05-secret" alt="La contraseña sol123 aparece en el Secret como c29sMTIz. Parece cifrada, pero es solo base64: cualquiera la convierte de vuelta con una orden y sin clave." pie="base64 no necesita clave: se deshace con una orden." >}}

```yaml
data:
  DB_PASSWORD: Q2FtYmlhLW1lLTIwMjY=
```

```bash
echo Q2FtYmlhLW1lLTIwMjY= | base64 -d
```

```text
Cambia-me-2026
```

> [!CAUTION]
> **base64 no es cifrado**: es solo una forma de escribir datos binarios como texto. Cualquiera con permiso para leer Secrets del espacio de nombres ve las contraseñas. Y un manifiesto de Secret subido a Git es una contraseña publicada.

Lo que sí hace que un Secret sea más seguro que un ConfigMap:

| Medida | Qué aporta |
|---|---|
| **RBAC** (unidad 9) | Se puede dejar leer ConfigMaps pero no Secrets |
| **Cifrado en reposo** de etcd | Los Secrets se guardan cifrados en la base de datos del clúster (lo configura quien administra el clúster) |
| Montarlos como **ficheros** mejor que como variables | Las variables aparecen en registros de errores, en `/proc` y en herramientas de depuración |
| **Sealed Secrets**, **SOPS**, **External Secrets** | Guardar en Git los secretos **cifrados**, o traerlos de un gestor externo (Vault, el de la nube) |

En este curso: crea los Secrets con `kubectl create secret` (o un fichero que esté en `.gitignore`) y **no los subas a Git**.

> [!TIP]
> **Haz la prueba.** Crea un Secret de mentira y descodifícalo con `base64 -d`. Cuando ves lo poco que cuesta, ya no se te olvida que no está cifrado.

## 5. ¿Qué pasa si cambio la configuración?

| Cómo se usa | ¿Se entera el pod en marcha? |
|---|---|
| Variables (`env`, `envFrom`) | **No.** Las variables se leen al arrancar. Hay que recrear los pods: `kubectl rollout restart deploy/web` |
| Volumen montado (carpeta) | **Sí**, al cabo de un minuto aproximadamente. Pero la aplicación tiene que releer el fichero (nginx necesita `nginx -s reload`) |
| Volumen con `subPath` | **No.** Hay que recrear el pod |

> [!TIP]
> Una práctica habitual es **cambiar el nombre** del ConfigMap en cada versión (`socis-config-v2`) y apuntar el Deployment al nuevo: así el cambio provoca un *rolling update* y, si va mal, `rollout undo` vuelve también a la configuración anterior. Kustomize (unidad 9) lo hace automáticamente.

Y si una configuración **no debe cambiar nunca** en caliente, márcala como `immutable: true`: protege de errores y descarga trabajo al clúster.

## 6. Errores típicos

| Lo que ves | Qué pasa | Solución |
|---|---|---|
| Pod en `CreateContainerConfigError` | Falta el ConfigMap o Secret (o una clave) al que hace referencia | `describe pod`: `configmap "socis-config" not found`. Créalo **en el mismo espacio de nombres** |
| `Error from server (NotFound): ... not found` y lo acabas de crear | Lo creaste en otro espacio de nombres | `kubectl get cm,secret -A \| grep socis` |
| Has cambiado el ConfigMap y la aplicación sigue igual | Las variables no se recargan | `kubectl rollout restart` |
| La aplicación no encuentra sus ficheros tras montar un ConfigMap | El montaje ha tapado la carpeta | Monta en otra carpeta o usa `subPath` |
| Una clave con caracteres raros no se convierte en variable con `envFrom` | Los nombres de variable no admiten `-` ni `.` | Usa `env` con `valueFrom` y otro nombre |

## 7. Resumen en cinco líneas

1. Los espacios de nombres separan proyectos; `-n` o `metadata.namespace`; borrar uno lo borra todo.
2. La imagen es la misma en todas partes; la configuración va en ConfigMaps y las contraseñas en Secrets.
3. Se pasan como variables (`envFrom`, `env.valueFrom`) o como ficheros (volúmenes).
4. Las variables no se actualizan en caliente: `rollout restart`.
5. Un Secret está en base64, no cifrado: protégelo con RBAC, no lo subas a Git y usa herramientas de cifrado.

## 8. Comprueba que lo has entendido

{{< quiz >}}
- q: "Cambias `DB_HOST` en el ConfigMap y la aplicación, que lo lee con `envFrom`, sigue usando el valor viejo. ¿Qué haces?"
  options: ["Esperar un minuto", "`kubectl rollout restart deploy/web`", "Borrar el ConfigMap", "Nada, es un fallo de Kubernetes"]
  answer: 1
  explain: "Las variables de entorno se fijan al arrancar el contenedor: hay que crear pods nuevos."
- q: "¿Qué protección da por sí sola la codificación base64 de un Secret?"
  options: ["Cifrado fuerte", "Ninguna: se decodifica con `base64 -d`", "Que solo lo lea root", "Que no se guarde en etcd"]
  answer: 1
  explain: "base64 es una codificación, no un cifrado. La protección viene de RBAC, del cifrado de etcd y de no publicarlo."
- q: "Un pod está en `CreateContainerConfigError`. ¿Cuál es la causa más probable?"
  options: ["La imagen no existe", "Falta el ConfigMap o el Secret al que hace referencia", "No hay memoria", "El Service está mal"]
  answer: 1
  explain: "El kubelet no puede preparar la configuración del contenedor: `describe` dice qué objeto o clave falta."
- q: "¿Qué ocurre con `kubectl delete namespace foguera`?"
  options: ["Solo se borra el nombre", "Se borra todo lo que contiene ese espacio de nombres", "Se mueve todo a `default`", "Pide confirmación"]
  answer: 1
  explain: "Es una de las órdenes más destructivas: borra todos los objetos del espacio de nombres."
- q: "¿Cuál es la forma más segura de llevar la contraseña de la base de datos al contenedor?"
  options: ["En el Dockerfile", "En un ConfigMap", "En un Secret montado como fichero, con acceso limitado por RBAC", "En la etiqueta del pod"]
  answer: 2
  explain: "Secret (para poder separar permisos), mejor como fichero que como variable, y sin publicarlo en Git."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD03 · 7. Configuración: ConfigMaps y Secrets](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#7-configuración-configmaps-y-secrets) y [UD05 · 7. Gestión de secretos](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#7-gestión-de-secretos); práctica [3.5 · Configuración, secretos, sondas y recursos](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-practicas/#práctica-35--configuración-secretos-sondas-y-recursos).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud05-configuracion/ud05-juego/): quiz, parejas y caza de errores.
