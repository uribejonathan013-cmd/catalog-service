# Laboratorio 2.2: Despliegue Multiservicio, Health Probes, Self-Healing y Rolling Updates

## 1. Objetivo
Empaquetar y publicar la imagen del microservicio `catalog-service` en Docker Hub, desplegar una arquitectura multiservicio en Kubernetes (`catalog-service` junto con dependencias de datos y mensajería), configurar sondas de salud activas (**Liveness y Readiness Probes** mediante MicroProfile Health), comprobar la recuperación automática ante fallos (**Self-Healing**) y ejecutar actualizaciones progresivas sin tiempo de inactividad (**Rolling Update** y **Rollback**).

---

## 2. Arquitectura y Artefactos del Despliegue

Para garantizar alta disponibilidad y desacoplamiento entre componentes, la solución se estructuró mediante manifiestos declarativos separados por responsabilidad:

| Componente / Objeto | Tipo en Kubernetes | Función Técnica en el Sistema |
| :--- | :--- | :--- |
| **`catalog-service` (`v1.0.0` / `v1.1.0`)** | `Deployment` + `Service` | Microservicio principal desarrollado en Quarkus; expone endpoints REST y sondas de salud `/q/health/live` y `/q/health/ready`. |
| **Base de Datos / Dependencias** | `Deployment` + `Service` | Servicios de respaldo internos comunicados mediante resolución DNS interna del clúster (`CoreDNS`). |
| **`Liveness Probe`** | Configuración en `PodSpec` | Verifica periódicamente si la JVM y el proceso de Quarkus siguen vivos; si falla reiteradamente, el `kubelet` reinicia el contenedor. |
| **`Readiness Probe`** | Configuración en `PodSpec` | Evalúa si el Pod está listo para recibir tráfico HTTP; si falla, el `Service` lo retira temporalmente de los *Endpoints* activos sin matarlo. |
| **`RollingUpdate` Strategy** | Estrategia de `Deployment` | Reemplaza Pods antiguos por nuevos de forma gradual (`maxUnavailable` / `maxSurge`), manteniendo continuidad total del servicio. |

---

## 3. Desarrollo, Ejecución y Análisis de Resultados

### 3.1 Construcción de Imagen Inmutable y Publicación en Docker Hub (`v1.0.0`)
Antes de orquestar el servicio en Kubernetes, el código compilado de Quarkus se empaquetó en una imagen de contenedor autocontenida mediante `docker build` y se etiquetó con versionado semántico explícito (`v1.0.0`), evitando el uso de etiquetas mutables como `latest`. Posteriormente, se publicó en el registro remoto con `docker push` para que el `kubelet` del clúster pudiera descargarla de forma determinista desde cualquier nodo.

![Build y Push a Docker Hub](01-build-push-dockerhub.jpeg)

---

### 3.2 Despliegue Multiservicio y Comunicación Interna
Se aplicaron los manifiestos YAML de la arquitectura completa (`kubectl apply -f`), levantando simultáneamente las réplicas de `catalog-service` y sus servicios dependientes. Al inspeccionar con `kubectl get all`, se validó que:
* Todos los Pods alcanzaron el estado `Running` con `1/1` contenedores listos (`READY`).
* Cada `Service` obtuvo su `ClusterIP` estable y registró correctamente los `Endpoints` de los Pods asociados, permitiendo el descubrimiento de servicios por nombre DNS sin acoplar direcciones IP efímeras.

![Despliegue Multiservicio](02-despliegue-multiservicio.jpeg)

---

### 3.3 Validación de Health Probes (MicroProfile Health: Liveness y Readiness)
Quarkus integra la especificación **Eclipse MicroProfile Health**, exponiendo rutas estándar que Kubernetes consulta mediante peticiones HTTP `GET`:
* **`/q/health/live` (*Liveness*):** Confirma que el proceso de la aplicación no ha entrado en un estado de bloqueo (*deadlock*) o fallo irrecuperable.
* **`/q/health/ready` (*Readiness*):** Confirma que la aplicación terminó de inicializar y que sus conexiones externas están operativas antes de enrutarle usuarios.

Mediante `curl` / `Invoke-RestMethod` y `kubectl describe pod`, se verificó que ambos endpoints devuelven estado `UP` (`HTTP 200`) y que el `kubelet` mantiene activos los contadores de éxito sin disparar reinicios falsos durante el arranque.

![Validación Health Probes](03-validacion-health-probes.jpeg)

---

### 3.4 Comprobación de Autorreparación (*Self-Healing*) ante Fallos
Para demostrar la resiliencia ante caídas inesperadas de procesos o contenedores, se forzó la eliminación de una de las réplicas activas (`kubectl delete pod <pod-name>`). De inmediato ocurrió la siguiente secuencia de reconciliación:
1. El controlador del **`ReplicaSet`** detectó que las réplicas activas cayeron de $N$ a $N-1$.
2. En cuestión de segundos, programó un nuevo Pod de reemplazo (`ContainerCreating` → `Running`).
3. El `Service` esperó a que la **`Readiness Probe`** del nuevo Pod respondiera `UP` antes de incluir su IP en el balanceo de carga, evitando que las peticiones de los clientes cayeran en un contenedor aún en arranque.

![Autorreparación Self-Healing](04-autorreparacion-self-healing.jpeg)

---

### 3.5 Actualización Progresiva sin Tiempo de Inactividad (*Rolling Update* a `v1.1.0`)
Se generó una nueva versión de la aplicación (`v1.1.0`), se publicó en Docker Hub y se actualizó la imagen del `Deployment` mediante `kubectl set image` (o actualización declarativa del manifiesto). Al observar el progreso con `kubectl rollout status`, se comprobó cómo Kubernetes creó un segundo `ReplicaSet` para la versión `v1.1.0` y fue escalando progresivamente las réplicas nuevas mientras terminaba ordenadamente (`Terminating`) las réplicas `v1.0.0`, garantizando **cero interrupciones (*Zero-Downtime Deployment*)**.

![Rolling Update v1.1.0](05-rolling-update-v1-1-0.jpeg)

---

### 3.6 Auditoría de Revisiones y Reversión Controlada (*Rollback*)
Finalmente, se inspeccionó el historial de despliegues mediante `kubectl rollout history deployment/catalog-service`, verificando que Kubernetes conserva las revisiones previas (`REVISION 1`, `REVISION 2`) junto con la causa de cada cambio. Al ejecutar `kubectl rollout undo`, el controlador revirtió el clúster hacia la versión estable anterior (`v1.0.0`) reutilizando el `ReplicaSet` previo, demostrando un mecanismo inmediato de mitigación ante fallos en producción.

![Rollback e Historial](06-rollback-historial.jpeg)

---

## 4. Conclusiones
* **Despliegues deterministas:** Versionar imágenes explícitamente (`v1.0.0`, `v1.1.0`) en un registro remoto permite trazabilidad exacta entre el código fuente y los contenedores ejecutándose en el clúster.
* **Observabilidad activa de salud:** La combinación de **Liveness** y **Readiness Probes** evita tanto procesos zombis como el envío de tráfico hacia Pods que todavía están iniciando o degradados.
* **Continuidad operativa:** Los mecanismos nativos de **Self-Healing**, **Rolling Update** y **Rollback** permiten mantener la disponibilidad del microservicio durante fallos de contenedores, actualizaciones de versión y reversiones de emergencia.