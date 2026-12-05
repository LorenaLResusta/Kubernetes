---
title: "10 · Proyecto final"
weight: 100
bookToc: true
---

# 10 · Proyecto final: la foguera en Kubernetes

Toca juntarlo todo. Vas a desplegar la aplicación de socios de la foguera en el clúster como lo harías en un entorno real: datos persistentes, web escalable y sin cortes, HTTPS, configuración separada, seguridad básica, copias programadas y todo en un repositorio Git que cualquiera pueda desplegar.

**Tiempo orientativo:** 6 – 8 horas. **Lo que necesitas:** las unidades 1 a 9 y el [proyecto final del curso de Docker](https://lorenalresusta.github.io/Docker/ud09-proyecto/) (o, al menos, la imagen de la aplicación).

## Lo que tienes que construir

```mermaid
flowchart LR
    U((Navegador)) -- "https://socis.foguera.test:8443" --> IN["Ingress (Traefik)<br/>TLS foguera-tls"]
    subgraph NS ["espacio de nombres foguera · PSS restricted"]
      IN --> SW["Service web"] --> W["Deployment web<br/>2 – 6 réplicas (HPA)<br/>sondas · límites"]
      W --> SD["Service db<br/>(headless)"] --> D["StatefulSet db<br/>MariaDB 11.8"]
      D --- PVC[("PVC dades-db-0")]
      CJ["CronJob copia-bd<br/>cada noche"] --> SD
      CJ --- PVC2[("PVC copies")]
      CM["ConfigMap"] -.-> W & D & CJ
      SE["Secret<br/>(fuera de Git)"] -.-> W & D & CJ
      NP{{"NetworkPolicy:<br/>a db solo web y copia"}} -.-> D
    end
```

| Pieza | Requisitos |
|---|---|
| **Imagen** | `foguera-socis` con versión fijada, sin root, en el puerto 8080, con una ruta de salud (`/salut.php`) que no dependa de la base de datos y otra de disponibilidad (`/listo.php`) que sí la compruebe **sin escribir** |
| **db** | StatefulSet de 1 réplica con `volumeClaimTemplates`, Service headless, sondas de arranque y disponibilidad, peticiones y límites, contexto de seguridad |
| **web** | Deployment con `maxUnavailable: 0`, sondas, peticiones y límites, `envFrom` de ConfigMap y Secret, HPA de 2 a 6 réplicas |
| **Ingress** | `socis.foguera.test` con HTTPS (certificado de mkcert o autofirmado en un Secret TLS) |
| **Seguridad** | Espacio de nombres con `pod-security.kubernetes.io/enforce=restricted`; NetworkPolicy para `db`; ningún Secret en Git |
| **Copias** | CronJob diario con `timeZone`, conservación de 7 días, y una **restauración probada** |
| **Organización** | Kustomize con `base` y overlays `pruebas` y `produccion` (o un chart de Helm propio, si lo prefieres) |
| **Repositorio** | `README.md` con requisitos, despliegue en pocas órdenes, arquitectura, cómo hacer y restaurar una copia, cómo actualizar y volver atrás |

## Pasos sugeridos

{{% steps %}}

1. **Imagen**: parte de la `foguera-socis` de la práctica 5.1 y aplica los cambios de la práctica 9.3 (usuario `www-data`, puerto 8080). Añade `salut.php` y `listo.php`. Construye `1.0` e impórtala.
2. **Base de datos**: StatefulSet con sondas y recursos. Comprueba que los datos sobreviven a `kubectl delete pod db-0`.
3. **Web**: Deployment, Service y sondas. Escala a mano a 3 y comprueba el reparto.
4. **Entrada**: Ingress con HTTPS. Comprueba con `curl -v` el certificado.
5. **Seguridad**: etiqueta `warn=restricted`, corrige hasta que no haya avisos y pasa a `enforce`. Añade la NetworkPolicy y comprueba que un pod cualquiera no llega a `db:3306`.
6. **Escalado**: HPA y una prueba de carga. Anota cuántas réplicas llega a tener.
7. **Copias**: CronJob, lánzalo a mano, saca la copia a tu equipo y **restáurala** en el overlay de pruebas.
8. **Actualización sin cortes**: construye `1.1` con algún cambio visible, despliégala con un bucle de peticiones en marcha (reto 3.4) y comprueba que no hay fallos. Después haz `rollout undo`.
9. **Organiza y documenta**: Kustomize, `README.md`, `.gitignore` (claves, certificados, copias).
10. **Prueba de fuego**: `k3d cluster delete curso`, crea el clúster de nuevo y despliégalo todo siguiendo **solo** tu `README.md`.

{{% /steps %}}

## Ayudas

{{% details "listo.php y salut.php" %}}
```php
<?php // salut.php — ¿está vivo PHP? (sonda de vida)
echo "ok\n";
```

```php
<?php // listo.php — ¿puedo atender? (sonda de disponibilidad)
$dsn = sprintf('mysql:host=%s;dbname=%s', getenv('DB_HOST'), getenv('DB_NAME'));
try {
    new PDO($dsn, getenv('DB_USER'), getenv('DB_PASSWORD'), [PDO::ATTR_TIMEOUT => 2]);
    echo "ok\n";
} catch (PDOException $e) {
    http_response_code(503);
    echo "sin base de datos\n";
}
```
{{% /details %}}

{{% details "Contexto de seguridad de MariaDB para restricted" %}}
```yaml
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
        seccompProfile: {type: RuntimeDefault}
      containers:
        - name: mariadb
          image: mariadb:11.8
          securityContext:
            allowPrivilegeEscalation: false
            capabilities: {drop: [ALL]}
```

`fsGroup: 999` hace que el volumen pertenezca al grupo de MariaDB y pueda escribir en él. Con `local-path` puede no aplicarse; si MariaDB no puede escribir en `/var/lib/mysql`, añade un contenedor de inicio que haga `chown` (no podrá con `restricted`) o crea el PVC con una clase que respete `fsGroup`. Documenta la decisión que tomes.
{{% /details %}}

{{% details "NetworkPolicy completa" %}}
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: db-acceso, namespace: foguera}
spec:
  podSelector: {matchLabels: {capa: datos}}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {matchLabels: {capa: frontal}}
        - podSelector: {matchLabels: {app: copia-bd}}
      ports: [{protocol: TCP, port: 3306}]
```

Recuerda poner `app: copia-bd` en `jobTemplate.spec.template.metadata.labels` del CronJob.
{{% /details %}}

## Lista de comprobación

- [ ] `git clone` + crear el Secret + `kubectl apply -k overlays/produccion` y funciona.
- [ ] `https://socis.foguera.test:8443` muestra el contador.
- [ ] `kubectl get pods -n foguera`: todo `Running` y `READY` completo, sin reinicios.
- [ ] `kubectl delete pod db-0` no pierde datos.
- [ ] Escalar `db` a 0 deja las webs `0/1` pero **sin reiniciarse**.
- [ ] Un pod sin etiquetas no llega a `db:3306`.
- [ ] Un pod que corra como root es rechazado en el espacio `foguera`.
- [ ] El HPA sube réplicas con carga y las baja después.
- [ ] Hay copias en el PVC `copies` y has restaurado una.
- [ ] Una actualización con un bucle de peticiones en marcha no da fallos; `rollout undo` funciona.
- [ ] `git status` limpio: sin claves, contraseñas ni copias en el repositorio.

## Y después

- En **Despliegue de contenedores** harás algo muy parecido con *BiciAlacant* ([práctica 3.10](https://lorenalresusta.github.io/Despliegue-Contenedores/ud03-kubernetes/ud03-practicas/#práctica-310--bicialacant-en-kubernetes) y [práctica 5.8](https://lorenalresusta.github.io/Despliegue-Contenedores/ud05-seguridad-monitorizacion/ud05-practicas/#práctica-58--práctica-final-bicialacant-en-alta-disponibilidad)), en un clúster de varios nodos montado con kubeadm, con MetalLB, Gateway API, Calico, Prometheus y Loki.
- En **Mantenimiento de contenedores** vigilarás un sistema así: métricas y alarmas, registros centralizados, copias con Velero, actualizaciones y, al final, su baja ordenada.
