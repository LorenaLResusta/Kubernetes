# Kubernetes desde cero

Curso práctico y progresivo de **Kubernetes** para quien ya conoce Docker y quiere llegar con soltura a los cursos de especialización de **Despliegue** y **Mantenimiento de contenedores**. Sitio estático con [Hugo](https://gohugo.io/) y el tema [hugo-book](https://github.com/alex-shpak/hugo-book), con la misma estructura que el resto de repositorios de apuntes.

Publicado en GitHub Pages: <https://lorenalresusta.github.io/Kubernetes/> · Antes: [Docker desde cero](https://lorenalresusta.github.io/Docker/).

## Estructura

```text
content.es/
├── _index.md                       portada y camino del curso
├── guia/                           cómo usar el curso, entorno (k3d), asignaturas, De Docker a Kubernetes, chuleta y glosario
├── ud01-que-es-kubernetes/         _index · ud01-teoria (Aprende) · ud01-practicas (Practica)
├── ud02-pods/
├── ud03-deployments/
├── ud04-services/
├── ud05-configuracion/
├── ud06-almacenamiento/
├── ud07-ingress/
├── ud08-salud-recursos/
├── ud09-helm-buenas-practicas/
└── ud10-proyecto/                  proyecto final
layouts/_shortcodes/                practica, quiz, descarga, figura, sw
```

Cada página **Aprende** tiene: objetivos, explicación con comparaciones y diagramas, cajas *Pruébalo*, errores típicos, resumen en cinco líneas, test autocorregible y enlace al apartado del curso de especialización que continúa. Cada página **Practica** tiene ejercicios de dificultad creciente con la **solución desplegable**.

El entorno del curso es **k3d** (k3s en Docker): un servidor y dos nodos, con Traefik, ServiceLB, `local-path` y metrics-server incluidos. Las salidas de las órdenes son representativas; nombres, IP, edades y versiones cambian en cada clúster.

## Uso local

```bash
git submodule update --init --recursive
hugo server -D            # http://localhost:1313/Kubernetes/
```

Hace falta **Hugo extended ≥ 0.158**. La GitHub Action publica el sitio al hacer `push` a `main` (*Settings → Pages → Source: GitHub Actions*).
