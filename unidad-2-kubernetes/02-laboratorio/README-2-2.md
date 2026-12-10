# Laboratorio 2.2: Despliegue de Múltiples Microservicios, Health Probes, Self-Healing y Rolling Updates

## 1. Objetivo
Implementar y orquestar dos microservicios en Kubernetes (`catalog-service` heredado de la Unidad 1 e `inventory-service` desarrollado en Quarkus), aplicando políticas de alta disponibilidad, sondas de salud (`StartupProbe`, `ReadinessProbe`, `LivenessProbe`), recuperación automática ante fallos (*Self-Healing*) y actualizaciones sin tiempo de inactividad (*Rolling Updates* y *Rollback*).

---

## 2. Arquitectura y Stack Tecnológico
* **Lenguaje y Framework:** Java 25 (`25.0.5`), Quarkus (`smallrye-health`, `rest-jackson`), Maven (`3.9.15`).
* **Contenedorización:** Imagen base `registry.access.redhat.com/ubi9/openjdk-25-runtime:1.24`, ejecutada bajo usuario sin privilegios (`USER 185`).
* **Registro de Imágenes:** Docker Hub (`tata013/inventory-service:1.0.0` y `tata013/inventory-service:1.1.0`).
* **Orquestador:** Kubernetes local (Docker Desktop).

| Microservicio | Réplicas | Tipo de Service | Puerto Interno / Contenedor | Rol en el Clúster |
| :--- | :---: | :---: | :---: | :--- |
| `catalog-service` | 1 | `ClusterIP` | `8080` -> `8080` | Servicio heredado de catálogo |
| `inventory-service` | 2 | `ClusterIP` | `80` -> `8080` | Nuevo microservicio de inventario con alta disponibilidad |

---

## 3. Desarrollo, Empaquetado y Publicación de `inventory-service`
1. **Endpoint REST (`/v1/inventory`):** Implementado en `InventoryResource.java` devolviendo estado operativo en formato JSON (`service`, `status`, `timestamp`).
2. **Empaquetado Docker:** Se construyó la imagen ligera multicapa en 4 capas (`/deployments/lib`, `*.jar`, `/deployments/app`, `/deployments/quarkus`) y se publicó en Docker Hub bajo el repositorio `tata013/inventory-service:1.0.0`.

![Build y Push a Docker Hub](evidencias-lab-2-2/01-build-push-dockerhub.jpeg)

---

## 4. Despliegue Multiservicio y Configuración de Health Probes
En `proyecto-base-unidad-02/inventory-service/k8s/deployment-service.yaml` se definieron:
* **Gestión de recursos (QoS):** `requests` (`100m` CPU, `256Mi` RAM) y `limits` (`500m` CPU, `512Mi` RAM).
* **3 Sondas de Salud:**
  * **`StartupProbe` (`/health/started`):** Permite hasta 60 segundos (`failureThreshold: 20`, `periodSeconds: 3`) para el arranque de la JVM sin terminaciones prematuras.
  * **`ReadinessProbe` (`/health/ready`):** Controla el ingreso de tráfico desde el `Service` (`failureThreshold: 2`, `periodSeconds: 5`).
  * **`LivenessProbe` (`/health/live`):** Reinicia el contenedor si el proceso deja de responder (`failureThreshold: 3`, `periodSeconds: 10`).

### Validación de Despliegue y Endpoints de Salud
Se desplegaron ambos servicios mediante `kubectl apply` y se verificó mediante `kubectl describe pod` y `kubectl exec` que las tres sondas respondieran `{"status": "UP"}`:

![Despliegue Multiservicio](evidencias-lab-2-2/02-despliegue-multiservicio.jpeg)

![Validación Health Probes](evidencias-lab-2-2/03-validacion-health-probes.jpeg)

---

## 5. Autorreparación (*Self-Healing*)
Para comprobar la resiliencia del `ReplicaSet` (`replicas: 2`), se eliminó manualmente uno de los Pods activos mediante `kubectl delete pod`:
* El controlador detectó de inmediato la desviación respecto al estado deseado y creó un Pod de reemplazo (`Pending` -> `ContainerCreating` -> `1/1 Running`) en aproximadamente 10 segundos sin intervención manual.

![Autorreparación Self-Healing](evidencias-lab-2-2/04-autorreparacion-self-healing.jpeg)

---

## 6. Rolling Update sin Downtime (`v1.0.0` -> `v1.1.0`) y Rollback
Se configuró la estrategia `RollingUpdate` con `maxSurge: 1` y `maxUnavailable: 0` para garantizar cero interrupciones durante actualizaciones:
1. **Actualización a `v1.1.0`:** Se incorporó el campo `"version": "v1.1.0"` en `InventoryResource.java`, se publicó `tata013/inventory-service:1.1.0` en Docker Hub y se aplicó en caliente con `kubectl set image deployment/inventory-service`. Kubernetes levantó cada réplica nueva y esperó a que pasara su `ReadinessProbe` antes de terminar las réplicas anteriores.
2. **Rollback a `v1.0.0`:** Mediante `kubectl rollout undo deployment/inventory-service`, se revirtió el despliegue a la versión anterior reutilizando el `ReplicaSet` previo escalado a `0`, verificando con `kubectl rollout history` y `curl` la restauración inmediata del payload de `v1.0.0`.

![Rolling Update v1.1.0](evidencias-lab-2-2/05-rolling-update-v1-1-0.jpeg)

![Rollback e Historial](evidencias-lab-2-2/06-rollback-historial.jpeg)

---

## 7. Conclusiones
* La separación entre `StartupProbe`, `ReadinessProbe` y `LivenessProbe` evita tanto el reinicio prematuro de aplicaciones Java durante el arranque como el envío de tráfico hacia instancias no preparadas.
* La combinación de `replicas: 2` con `maxSurge: 1` y `maxUnavailable: 0` asegura disponibilidad continua ante fallos de contenedores o despliegues de nuevas versiones en producción.
