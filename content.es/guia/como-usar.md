---
title: "Cómo usar el curso"
weight: 10
---

# Cómo usar el curso

## Cómo es cada unidad

| Página | Qué hay | Cómo usarla |
|---|---|---|
| **Aprende** | La explicación, con dibujos, comparaciones con cosas cotidianas y cajas **Pruébalo** | Lee con la terminal abierta y el clúster en marcha. Cada **Pruébalo** se hace en el momento |
| **Practica** | Ejercicios de menos a más, con la **solución escondida** y un reto final | Haz el ejercicio, comprueba con la lista y solo entonces abre la solución |

Y en cada página de **Aprende**:

- **Lo que vas a aprender** al principio, para saber adónde vas.
- **Errores típicos** con el estado o el mensaje que verás (`ImagePullBackOff`, `CrashLoopBackOff`, `Pending`…) y cómo se arregla.
- **Resumen en cinco líneas** y un **test** de autoevaluación que se corrige solo.
- Al final, el enlace al apartado del **curso de especialización** que sigue desde ahí.

## Un método que funciona

```mermaid
flowchart LR
    Y[Escribe el YAML] --> A["kubectl apply -f"]
    A --> G["kubectl get<br/>¿está Running?"]
    G -- sí --> R[Rómpelo a propósito:<br/>borra un pod, cambia la imagen…]
    G -- no --> D["kubectl describe<br/>y mira los Events"]
    D --> Y
    R --> S[Observa cómo<br/>se recupera]
```

> [!IMPORTANT]
> **Las tres órdenes que más vas a escribir:** `kubectl get` (¿cómo está?), `kubectl describe` (¿por qué?, mira siempre la sección **Events** del final) y `kubectl logs` (¿qué dice la aplicación?). Con ellas se resuelve el 90 % de los problemas.

## Las cajas de colores

> [!NOTE]
> **Nota.** Un detalle que amplía la explicación.

> [!TIP]
> **Pruébalo / Consejo.** Algo para hacer ahora o una forma mejor de hacerlo.

> [!IMPORTANT]
> **Clave.** Si solo te quedas con una idea de la sección, que sea esta.

> [!WARNING]
> **Atención.** Un error frecuente.

> [!CAUTION]
> **Peligro.** Esta orden borra datos o expone un servicio.

## Si te atascas

1. `kubectl get pods` y mira la columna **STATUS** y **RESTARTS**.
2. `kubectl describe pod <nombre>` y lee los **Events** de abajo arriba.
3. `kubectl logs <pod>` (y `kubectl logs <pod> --previous` si se ha reiniciado).
4. Busca el estado en la tabla de **errores típicos** de la unidad.
5. Empieza de cero sin miedo: `k3d cluster delete` y `k3d cluster create` tardan menos de un minuto. Por eso guardamos todo en ficheros YAML.

## Ficheros del curso

Crea una carpeta por unidad (`~/k8s/ud02`, `~/k8s/ud03`…) y guarda ahí los manifiestos. Si además la conviertes en un repositorio Git, tendrás tu propio «libro de recetas» para las asignaturas.
