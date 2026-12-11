# Laboratorio 2.3: Configuración Externa y Escalamiento Automático (HPA)

## 1. Objetivo
Externalizar la configuración operativa y credenciales de `inventory-service` mediante `ConfigMap` y `Secret`, habilitar la recolección de métricas en tiempo real con `Metrics Server` e implementar autoescalamiento horizontal (`HorizontalPodAutoscaler`) capaz de responder dinámicamente ante picos de carga sin intervención manual.

---

## 2. Arquitectura y Artefactos Implementados

| Recurso Kubernetes | Nombre | Tipo / Configuración | Propósito |
| :--- | :--- | :--- | :--- |
| `ConfigMap` | `inventory-config` | 3 claves (`APP_ENVIRONMENT`, `INVENTORY_DB_HOST`, `LOG_LEVEL`) | Parámetros no confidenciales por entorno |
| `Secret` | `inventory-secrets` | `Opaque` (`DB_PASSWORD`, `API_KEY_EXTERNAL`) | Credenciales codificadas en Base64 |
| `Deployment` | `inventory-service` | `replicas: 2`, `cpu request: 100m`, `limit: 500m` | Inyección de variables de entorno y base de cálculo para HPA |
| `Metrics Server` | `metrics-server` | `kube-system` (`--kubelet-insecure-tls`) | Recolección de métricas de CPU y memoria de nodos y Pods |
| `HorizontalPodAutoscaler` | `inventory-hpa` | `minReplicas: 2`, `maxReplicas: 6`, `targetCPU: 50%` | Escalamiento automático basado en utilización de CPU |

---

## 3. Externalización de Configuración (`ConfigMap` y `Secret`)
1. **Creación de recursos (`k8s/config-secrets.yaml`):** Se separaron los parámetros de entorno (`production-k8s`, `db.acme.local`, `INFO`) de las credenciales sensibles (`DB_PASSWORD`, `API_KEY_EXTERNAL`).
2. **Inyección en `Deployment` (`k8s/deployment-service.yaml`):** Mediante `env[].valueFrom` (`configMapKeyRef` y `secretKeyRef`), Kubernetes ejecutó un *Rolling Update* limpio pasando las variables al contenedor sin modificar ni recompilar la imagen `tata013/inventory-service:1.0.0`.

![ConfigMap y Secret creados](evidencias-lab-2-3/01-configmap-secrets.jpeg)

![Inyección de variables de entorno en el Pod](evidencias-lab-2-3/02-inyeccion-variables-env.jpeg)

---

## 4. Habilitación de Metrics Server y Configuración del HPA
* **Metrics Server:** Instalado en el namespace `kube-system` y validado con `kubectl top pods`, mostrando un consumo base en reposo de `4m`–`5m` de CPU por réplica (~`3%` respecto al `request` de `100m`).
* **HPA (`k8s/hpa.yaml`):** Configurado sobre `Deployment/inventory-service` con umbral objetivo de `50%` de CPU (`50m`), mínimo de `2` réplicas y máximo de `6` réplicas.

![Metrics Server activo](evidencias-lab-2-3/03-metrics-server-top-pods.jpeg)

![HPA configurado en reposo](evidencias-lab-2-3/04-hpa-configurado-reposo.jpeg)

---

## 5. Prueba de Carga y Escalamiento Automático en Vivo
Se desplegó el Pod generador `inventory-load-gen` (`busybox:1.37`) ejecutando `20` procesos concurrentes contra `http://inventory-service/v1/inventory` durante `180` segundos (~65,300 peticiones totales sin errores HTTP):
1. **Detección del pico de CPU:** La utilización promedio subió de `2%/50%` a `254%/50%`.
2. **Escalamiento progresivo:** El HPA incrementó el número de réplicas de `2` a `4` (`77%/50%`) y posteriormente hasta el límite configurado de `6` réplicas (`61%/50%`), distribuyendo la carga entrante a través del `Service` `ClusterIP`.
3. **Estabilización y reducción automática:** Al finalizar la carga (`2%/50%`), el HPA redujo automáticamente el despliegue de vuelta a `minReplicas: 2` (`New size: 2; reason: All metrics below target`).

![HPA escalando bajo carga](evidencias-lab-2-3/05-hpa-escalado-bajo-carga.jpeg)

![Pods escalados en vivo](evidencias-lab-2-3/06-pods-escalados-en-vivo.jpeg)

![Logs del generador de carga](evidencias-lab-2-3/07-logs-generador-carga.jpeg)

![Eventos SuccessfulRescale del HPA](evidencias-lab-2-3/08-eventos-describe-hpa.jpeg)

---

## 6. Conclusiones
* Definir `resources.requests.cpu` de forma realista (`100m`) es indispensable para que el `HorizontalPodAutoscaler` calcule correctamente los porcentajes de utilización y dispare el escalamiento a tiempo.
* La combinación de `ConfigMap`, `Secret`, sondas de salud (`Startup`, `Readiness`, `Liveness`) y `HPA` completa una arquitectura resiliente, portable entre entornos y elástica ante variaciones reales de tráfico.