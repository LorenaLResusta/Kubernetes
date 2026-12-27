---
title: "9 · Aprende"
weight: 1
bookToc: true
---

# 9 · Helm, Kustomize y buenas prácticas

## Lo que vas a aprender

- Instalar y configurar aplicaciones con **Helm** y crear un chart propio.
- Adaptar manifiestos a cada entorno con **Kustomize**.
- Endurecer los pods con el **contexto de seguridad** y los **Pod Security Standards**.
- Dar permisos justos con **RBAC**.
- Aislar pods con **NetworkPolicy**.
- Un **método de depuración** y una lista de comprobación final.

---

## 1. Helm: el gestor de paquetes de Kubernetes

Instalar algo como Prometheus a mano son decenas de manifiestos. **Helm** los empaqueta:

| Concepto | Qué es | Comparación con Debian |
|---|---|---|
| **Chart** | Un paquete: plantillas de manifiestos + valores por defecto | Un `.deb` |
| **Repositorio** | Un sitio de donde descargar charts (HTTP u OCI) | Un repositorio de `apt` |
| **Valores** (*values*) | Las opciones configurables del chart | `debconf` |
| **Release** | Una instalación concreta de un chart en el clúster, con nombre | Un paquete instalado |

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

### Instalar un chart

```bash
helm repo add podinfo https://stefanprodan.github.io/podinfo
helm repo update
helm show values podinfo/podinfo | less          # ¿qué se puede configurar?
```

Tus cambios, en un fichero de valores:

```yaml
# valores-podinfo.yaml
replicaCount: 2
ui:
  message: "Hogueras 2027"
  color: "#c0392b"
ingress:
  enabled: true
  className: traefik
  hosts:
    - host: podinfo.foguera.test
      paths: [{path: /, pathType: Prefix}]
resources:
  requests: {cpu: 10m, memory: 32Mi}
  limits: {memory: 128Mi}
```

```bash
helm install demo podinfo/podinfo -n demo --create-namespace -f valores-podinfo.yaml
helm list -A
kubectl get all -n demo
```

```text
NAME   NAMESPACE   REVISION   UPDATED                 STATUS     CHART            APP VERSION
demo   demo        1          2026-12-05 10:41:07     deployed   podinfo-6.9.2    6.9.2
```

### Actualizar, deshacer, desinstalar

```bash
helm upgrade demo podinfo/podinfo -n demo -f valores-podinfo.yaml   # tras cambiar valores o versión
helm history demo -n demo
helm rollback demo 1 -n demo
helm uninstall demo -n demo
```

> [!TIP]
> `helm template demo podinfo/podinfo -f valores-podinfo.yaml` muestra los manifiestos que **generaría**, sin instalar nada. Es la mejor forma de entender qué hace un chart.

> [!WARNING]
> Fija siempre la **versión del chart** (`--version 6.9.2`) en lo que sea importante: si no, un `helm upgrade` puede traer una versión nueva con cambios incompatibles. Y revisa de quién es un chart antes de instalarlo: le estás dando permiso para crear cualquier cosa en tu clúster.

### Tu propio chart

```bash
helm create foguera
```

```text
foguera/
├── Chart.yaml            nombre, versión del chart y de la aplicación
├── values.yaml           valores por defecto
└── templates/            manifiestos con huecos {{ .Values.… }}
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    └── _helpers.tpl
```

Una plantilla es un manifiesto con huecos:

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: web
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

## 2. Kustomize: lo mismo, sin plantillas

Kustomize parte de manifiestos **normales** (una **base**) y les aplica **parches** por entorno (los *overlays*). Viene dentro de `kubectl` (`kubectl apply -k`).

```text
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── web.yaml
│   └── db.yaml
└── overlays/
    ├── pruebas/
    │   └── kustomization.yaml     1 réplica, espacio foguera-pruebas
    └── produccion/
        └── kustomization.yaml     3 réplicas, otra imagen, espacio foguera
```

```yaml
# overlays/produccion/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: foguera
resources:
  - ../../base
images:
  - name: foguera-socis
    newTag: "1.1"
replicas:
  - name: web
    count: 3
configMapGenerator:                  # genera el ConfigMap con un sufijo que cambia con el contenido
  - name: socis-config
    literals: [DB_HOST=db, DB_NAME=foguera, DB_USER=foguera]
```

```bash
kubectl kustomize overlays/produccion      # ver el resultado
kubectl apply -k overlays/produccion
```

| | Helm | Kustomize |
|---|---|---|
| Idea | Plantillas con valores | Manifiestos normales + parches |
| Para | Distribuir aplicaciones a otros (instalar Prometheus, cert-manager…) | Tus propias aplicaciones en varios entornos |
| Gestión de versiones instaladas | Sí (`history`, `rollback`) | No (lo hace Git) |

Se combinan sin problema: muchos equipos instalan con Helm lo de terceros y usan Kustomize para lo suyo.

## 3. Contexto de seguridad

Lo que en Docker eran `--user`, `--read-only` y `--cap-drop` (unidad 8 del curso de Docker), aquí es el `securityContext`:

```yaml
    spec:
      securityContext:                       # para todo el pod
        runAsNonRoot: true
        runAsUser: 101
        fsGroup: 101
        seccompProfile: {type: RuntimeDefault}
      automountServiceAccountToken: false     # si la aplicación no habla con la API
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:1.31-alpine
          securityContext:                   # para el contenedor
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: [ALL]}
          volumeMounts:
            - {name: tmp, mountPath: /tmp}   # lo que necesite escribir
      volumes:
        - name: tmp
          emptyDir: {}
```

### Pod Security Standards

Kubernetes puede **obligar** a que todos los pods de un espacio de nombres cumplan un nivel, con una etiqueta:

| Nivel | Qué exige |
|---|---|
| `privileged` | Nada |
| `baseline` | Prohíbe lo claramente peligroso: contenedores privilegiados, red o procesos del nodo, `hostPath` |
| `restricted` | Además: no root, sin escalada de privilegios, sin capacidades, perfil seccomp |

```bash
kubectl label namespace foguera pod-security.kubernetes.io/enforce=restricted
```

Si un pod no cumple: `Error from server (Forbidden): ... violates PodSecurity "restricted:latest": runAsNonRoot != true ...`. Puedes empezar con `warn` en lugar de `enforce` para ver avisos sin bloquear.

## 4. RBAC: quién puede hacer qué

```mermaid
flowchart LR
    U["Usuario o<br/>ServiceAccount"] -- RoleBinding --> R["Role<br/>«get, list pods<br/>en foguera»"]
```

| Objeto | Qué define | Ámbito |
|---|---|---|
| **Role** / **ClusterRole** | Permisos: verbos (`get`, `list`, `create`, `delete`…) sobre recursos (`pods`, `secrets`…) | Un espacio de nombres / todo el clúster |
| **RoleBinding** / **ClusterRoleBinding** | Quién tiene ese Role | Un espacio de nombres / todo el clúster |
| **ServiceAccount** | Identidad de un programa (un pod) dentro del clúster | Un espacio de nombres |

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: {name: lector, namespace: foguera}
rules:
  - apiGroups: ["", "apps"]
    resources: [pods, pods/log, services, deployments]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: {name: lector-ana, namespace: foguera}
subjects:
  - kind: User
    name: ana
roleRef:
  kind: Role
  name: lector
  apiGroup: rbac.authorization.k8s.io
```

```bash
kubectl auth can-i list pods -n foguera --as ana       # yes
kubectl auth can-i get secrets -n foguera --as ana     # no
kubectl auth can-i delete pods -n foguera --as ana     # no
```

> [!IMPORTANT]
> En k3d eres **administradora o administrador del clúster** (`cluster-admin`): puedes hacerlo todo. En un clúster compartido real nunca será así. Acostúmbrate a pensar qué permisos mínimos necesita cada persona y cada aplicación.

> [!TIP]
> **Comprueba también el «no».** Con `kubectl auth can-i` verifica lo que debe poder hacer cada persona y lo que no. Un permiso de más no da ningún error: solo se ve si lo buscas.

## 5. NetworkPolicy: cortafuegos entre pods

Por defecto, **todos los pods pueden hablar con todos**, en cualquier espacio de nombres. Una NetworkPolicy lo restringe. Por ejemplo, que a la base de datos **solo** llegue la web:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: db-solo-web, namespace: foguera}
spec:
  podSelector:                       # a qué pods se aplica
    matchLabels: {capa: datos}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: {capa: frontal}
      ports:
        - {protocol: TCP, port: 3306}
```

En cuanto un pod tiene alguna política de entrada, **todo lo que no esté permitido queda bloqueado**. Una política frecuente para empezar es «denegar todo» en el espacio de nombres y abrir lo necesario.

> [!NOTE]
> Las NetworkPolicy las aplica el **complemento de red** del clúster. k3s lo trae activado; en kind hay que instalar Calico o Cilium (en Despliegue usas Calico). Si el complemento no las admite, se crean pero **no hacen nada**.

{{< animacion titulo="NetworkPolicy: solo la web puede hablar con la base de datos" alto="220" >}}
nodos:
  - {id: web, x: 100, y: 60, t: "web", sub: "app=web", w: 120, h: 50, c: 1}
  - {id: otro, x: 100, y: 170, t: "pod comprometido", sub: "app=debug", w: 150, h: 50, c: 6}
  - {id: pol, x: 330, y: 115, t: "NetworkPolicy", sub: "entrada: solo app=web", w: 180, h: 56, c: 5}
  - {id: bd, x: 550, y: 115, t: "bd", sub: "app=bd :5432", w: 120, h: 56, c: 2}
pasos:
  - texto: "Por defecto, en Kubernetes **todos los pods pueden hablar con todos**. Un pod comprometido llega a la base de datos."
    mostrar: [web, otro, bd]
    viaje: [{de: otro, a: bd, t: "5432", c: 6}]
  - texto: "Creas una NetworkPolicy que selecciona los pods `app=bd` y solo permite entrada desde `app=web`."
    mostrar: [pol]
    resaltar: [pol]
  - texto: "La web sigue conectando sin problemas."
    viaje: [{de: web, a: bd, t: "SQL", c: 1}]
  - texto: "El otro pod ya **no pasa**: la conexión se corta. Ojo: el plugin de red del clúster tiene que admitir NetworkPolicy (Calico, Cilium…)."
    viaje: [{de: otro, a: pol, t: "bloqueado", c: 6}]
    resaltar: [otro]
{{< /animacion >}}

## 6. Otros controladores que conviene conocer

| Objeto | Para |
|---|---|
| **DaemonSet** | Un pod en cada nodo: agentes de registros (Alloy, Fluent Bit), de monitorización (node-exporter). Lo verás en Mantenimiento |
| **PodDisruptionBudget** | «Que nunca haya menos de N réplicas disponibles» durante mantenimientos de nodos (`kubectl drain`) |
| **Operadores** | Programas que administran una aplicación compleja (bases de datos, Prometheus) a partir de objetos propios |

## 7. Método de depuración

```mermaid
flowchart TB
    A["kubectl get pods"] --> B{"STATUS"}
    B -- Pending --> C["describe pod → Events:<br/>¿recursos? ¿volumen? ¿cuota?"]
    B -- "ImagePullBackOff" --> D["describe → nombre de la imagen,<br/>registro, imagen importada"]
    B -- "CrashLoopBackOff" --> E["logs --previous<br/>¿configuración? ¿OOMKilled?"]
    B -- "CreateContainerConfigError" --> F["describe → ConfigMap o Secret que falta"]
    B -- "Running 0/1" --> G["describe → readiness probe"]
    B -- "Running 1/1 pero no va" --> H["Service: endpoints<br/>Ingress: host, ruta, puerto<br/>NetworkPolicy"]
```

Herramientas extra:

```bash
kubectl get events -n foguera --sort-by=.lastTimestamp | tail -20
kubectl debug -it <pod> --image=busybox:1.37 --target=<contenedor>   # depurar un pod sin shell
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash          # caja de herramientas de red
```

## 8. Lista de comprobación final

- [ ] Todo en **ficheros** (YAML, Kustomize o Helm) y en **Git**, salvo los Secrets.
- [ ] Imágenes con **versión fijada**, nunca `latest`.
- [ ] Cada aplicación en su **espacio de nombres**.
- [ ] **Deployments** para lo que no tiene estado; **StatefulSets** con **PVC** para bases de datos.
- [ ] **Sondas** de disponibilidad y de vida (esta, sin dependencias); de arranque si tarda.
- [ ] **Peticiones** en todos los contenedores y **límite de memoria**.
- [ ] Configuración en **ConfigMaps**; contraseñas en **Secrets** que no van a Git.
- [ ] Publicación solo por **Ingress** con **HTTPS**; las bases de datos, en **ClusterIP**.
- [ ] `securityContext` restrictivo y, si se puede, `restricted` en el espacio de nombres.
- [ ] **NetworkPolicy** para la base de datos.
- [ ] **Copias** programadas (CronJob) y **probadas**, fuera del clúster.

## 9. Resumen en cinco líneas

1. Helm instala charts configurados con valores; `upgrade`, `history` y `rollback` gestionan versiones.
2. Kustomize adapta tus manifiestos por entorno con parches, sin plantillas (`kubectl apply -k`).
3. `securityContext`: no root, sin escalada, sin capacidades, solo lectura; los PSS lo imponen por espacio de nombres.
4. RBAC da permisos mínimos (Role + RoleBinding); `kubectl auth can-i` los comprueba.
5. Las NetworkPolicy cierran el tráfico entre pods; por defecto todo está abierto.

## 10. Comprueba que lo has entendido

{{< quiz >}}
- q: "¿Qué orden muestra los manifiestos que crearía un chart sin instalar nada?"
  options: ["`helm install --now`", "`helm template`", "`helm list`", "`kubectl get all`"]
  answer: 1
  explain: "`helm template` renderiza las plantillas con tus valores y las imprime."
- q: "Quieres la misma aplicación en pruebas (1 réplica) y producción (3 réplicas, otra etiqueta de imagen) sin duplicar ficheros. ¿Qué usas?"
  options: ["Copiar y pegar los YAML", "Kustomize con una base y dos overlays", "Dos clústeres", "Un Job"]
  answer: 1
  explain: "Kustomize está pensado exactamente para eso, y viene con kubectl."
- q: "Etiquetas un espacio de nombres con `enforce=restricted` y un pod de nginx oficial es rechazado. ¿Por qué?"
  options: ["Porque nginx no funciona en Kubernetes", "Porque la imagen oficial arranca como root y el nivel `restricted` lo prohíbe", "Porque falta un Service", "Porque falta HTTPS"]
  answer: 1
  explain: "`restricted` exige `runAsNonRoot` y más. Usa `nginx-unprivileged` con el contexto de seguridad adecuado."
- q: "¿Cómo compruebas si el usuario `ana` puede borrar pods en `foguera`?"
  options: ["`kubectl get pods --user ana`", "`kubectl auth can-i delete pods -n foguera --as ana`", "Preguntándole", "`helm list`"]
  answer: 1
  explain: "`auth can-i` con `--as` evalúa los permisos de otra identidad."
- q: "Sin ninguna NetworkPolicy, ¿qué pods pueden conectarse a la base de datos?"
  options: ["Solo los de su espacio de nombres", "Ninguno", "Todos los pods del clúster", "Solo los que tengan su etiqueta"]
  answer: 2
  explain: "Por defecto la red del clúster es plana y abierta. Las NetworkPolicy la cierran."
{{< /quiz >}}

> [!NOTE]
> **En el curso de especialización.** [Despliegue · UD03 · 11. Empaquetado: Helm y Kustomize](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-teoria/#11-empaquetado-helm-y-kustomize); [UD05 · 3. Endurecimiento](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#3-endurecimiento-de-contenedores), [4. RBAC](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#4-control-de-acceso-autenticación-y-rbac), [5. Políticas de admisión](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#5-políticas-de-admisión-y-cuotas) y [6. Políticas de red](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-teoria/#6-políticas-de-red). En Mantenimiento, para dar de baja una aplicación sin dejar restos: [UD05 · Terminación](https://lorenalresusta.github.io/Mantenimiento-Contenedores/ud05-terminacion/ud05-teoria/).

> [!TIP]
> **Ponte a prueba.** ¿Has terminado la unidad? Intenta ganar la medalla en el [juego](/ud09-helm-buenas-practicas/ud09-juego/): quiz, parejas y caza de errores.
