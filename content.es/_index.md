---
title: "Kubernetes desde cero"
weight: 1
bookToc: true
---

# Kubernetes desde cero

Un curso **práctico y progresivo** para aprender Kubernetes partiendo de lo que ya sabes de Docker. Está pensado para que llegues preparada o preparado a los cursos de especialización de **Despliegue de contenedores** y **Mantenimiento de contenedores**, donde Kubernetes es el escenario de casi todas las prácticas.

| | |
|---|---|
| **Para quién** | Alumnado de ASIR y de cursos de especialización, y profesorado que quiera ponerse al día |
| **Qué necesitas saber** | Docker a nivel del curso [Docker desde cero](https://lorenalresusta.github.io/Docker/): imágenes, contenedores, puertos, volúmenes y Compose |
| **Duración orientativa** | 35 – 45 horas, a tu ritmo |
| **Entorno** | Una máquina Debian 13 con Docker, `kubectl` y **k3d** (un clúster Kubernetes completo dentro de Docker) |
| **Hilo del curso** | La aplicación de socios de la foguera (PHP + MariaDB) que *dockerizaste* en el curso de Docker, ahora en un clúster |

> [!TIP]
> **Cómo aprovechar el curso.** Kubernetes da mucho miedo al principio porque hay muchas palabras nuevas. El truco es ir de una en una: **cada unidad añade un solo tipo de objeto** y lo usa enseguida. Escribe tú los ficheros YAML (no los copies sin mirar), aplícalos y **rómpelos a propósito** para ver cómo reacciona el clúster.

## El camino

```mermaid
flowchart LR
    A["1 · Qué es<br/>Kubernetes"] --> B["2 · Pods"]
    B --> C["3 · Deployments"]
    C --> D["4 · Services"]
    D --> E["5 · Configuración:<br/>ConfigMaps y Secrets"]
    E --> F["6 · Almacenamiento"]
    F --> G["7 · Ingress"]
    G --> H["8 · Salud, recursos<br/>y escalado"]
    H --> I["9 · Helm y<br/>buenas prácticas"]
    I --> J["10 · Proyecto final"]
```

## Unidades

<div class="sad-cards">
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>1 · Qué es Kubernetes</h3><p>Por qué hace falta un orquestador, piezas de un clúster, el modelo declarativo, tu clúster con k3d y tus primeras órdenes con <code>kubectl</code>.</p><div class="sad-card-links"><a href="ud01-que-es-kubernetes/ud01-teoria/">Aprende</a> · <a href="ud01-que-es-kubernetes/ud01-practicas/">Practica</a> · <a href="ud01-que-es-kubernetes/ud01-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>2 · Pods y manifiestos YAML</h3><p>La unidad mínima, cómo se escribe un manifiesto, etiquetas, registros, entrar en un pod y el ciclo de vida.</p><div class="sad-card-links"><a href="ud02-pods/ud02-teoria/">Aprende</a> · <a href="ud02-pods/ud02-practicas/">Practica</a> · <a href="ud02-pods/ud02-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>3 · Deployments</h3><p>Réplicas, autocuración, escalado, actualizaciones progresivas y vuelta atrás.</p><div class="sad-card-links"><a href="ud03-deployments/ud03-teoria/">Aprende</a> · <a href="ud03-deployments/ud03-practicas/">Practica</a> · <a href="ud03-deployments/ud03-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>4 · Services</h3><p>Una dirección fija para pods que cambian: ClusterIP, NodePort, LoadBalancer y el DNS del clúster.</p><div class="sad-card-links"><a href="ud04-services/ud04-teoria/">Aprende</a> · <a href="ud04-services/ud04-practicas/">Practica</a> · <a href="ud04-services/ud04-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">3 h</span><h3>5 · ConfigMaps y Secrets</h3><p>Sacar la configuración y las contraseñas de la imagen: variables, ficheros montados y espacios de nombres.</p><div class="sad-card-links"><a href="ud05-configuracion/ud05-teoria/">Aprende</a> · <a href="ud05-configuracion/ud05-practicas/">Practica</a> · <a href="ud05-configuracion/ud05-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>6 · Almacenamiento</h3><p>Volúmenes persistentes, reclamaciones, clases de almacenamiento y StatefulSets para bases de datos.</p><div class="sad-card-links"><a href="ud06-almacenamiento/ud06-teoria/">Aprende</a> · <a href="ud06-almacenamiento/ud06-practicas/">Practica</a> · <a href="ud06-almacenamiento/ud06-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>7 · Ingress y HTTPS</h3><p>Una sola entrada HTTP para muchas aplicaciones: reglas por nombre y ruta, certificados TLS y una mirada a Gateway API.</p><div class="sad-card-links"><a href="ud07-ingress/ud07-teoria/">Aprende</a> · <a href="ud07-ingress/ud07-practicas/">Practica</a> · <a href="ud07-ingress/ud07-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>8 · Salud, recursos y escalado</h3><p>Sondas, peticiones y límites, escalado automático (HPA), Jobs y CronJobs.</p><div class="sad-card-links"><a href="ud08-salud-recursos/ud08-teoria/">Aprende</a> · <a href="ud08-salud-recursos/ud08-practicas/">Practica</a> · <a href="ud08-salud-recursos/ud08-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">4 h</span><h3>9 · Helm y buenas prácticas</h3><p>Instalar aplicaciones con Helm, Kustomize, seguridad básica (RBAC, contextos de seguridad, políticas de red) y depuración.</p><div class="sad-card-links"><a href="ud09-helm-buenas-practicas/ud09-teoria/">Aprende</a> · <a href="ud09-helm-buenas-practicas/ud09-practicas/">Practica</a> · <a href="ud09-helm-buenas-practicas/ud09-juego/">Juego</a></div></div>
  <div class="sad-card"><span class="sad-card-ra">6 h</span><h3>10 · Proyecto final</h3><p>La aplicación de la foguera en Kubernetes: base de datos persistente, web escalable, HTTPS, copias y documentación.</p><div class="sad-card-links"><a href="ud10-proyecto/">Empezar</a></div></div>
</div>

## Tu progreso

Cada unidad tiene un **juego** con tres retos: quiz, parejas y caza de errores. Complétalos para ganar su medalla y subir de nivel. Las marcas se guardan solo en este navegador.

{{< progreso >}}

## Material de consulta

- [Cómo usar el curso](/guia/como-usar/) · [Preparar el entorno](/guia/entorno/)
- [Para qué te sirve en cada asignatura](/guia/asignaturas/)
- [De Docker a Kubernetes: equivalencias](/guia/de-docker-a-kubernetes/)
- [Chuleta de `kubectl`](/guia/chuleta/) · [Glosario](/guia/glosario/)
- Antes de este curso: [Docker desde cero](https://lorenalresusta.github.io/Docker/)

## Convenciones

> [!NOTE]
> Las órdenes se escriben **sin el símbolo del sistema** (`$`) para que puedas copiarlas. La salida, cuando se muestra, va en un bloque aparte. La tuya no será idéntica: los nombres de los pods llevan letras aleatorias, y cambian las direcciones IP, las edades y las versiones.

> [!WARNING]
> Las cajas de **Atención** avisan de errores típicos. Las de **Peligro** (en rojo) avisan de órdenes que borran cosas: léelas dos veces. En un clúster de prácticas no pasa nada; en uno real, `kubectl delete` no pide confirmación.
