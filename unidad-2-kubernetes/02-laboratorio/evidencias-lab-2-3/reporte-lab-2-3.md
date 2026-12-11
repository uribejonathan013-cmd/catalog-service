# Laboratorio 2.3: Configuración Externa (ConfigMaps y Secrets), Metrics Server y Autoescalado Horizontal (HPA)

## 1. Objetivo
Desacoplar la configuración y las credenciales sensibles del código fuente y de la imagen del contenedor mediante objetos **`ConfigMap`** y **`Secret`** (cumpliendo el principio *Twelve-Factor App*), habilitar la recolección de telemetría en tiempo real con **`Metrics Server`**, configurar una política de autoescalado horizontal (**`HorizontalPodAutoscaler` - HPA**) basada en consumo de CPU y validar tanto el escalado dinámico bajo carga como la rotación de secretos sin tiempo de inactividad.

---

## 2. Arquitectura y Artefactos del Despliegue

Para que un microservicio sea verdaderamente portable entre entornos (`dev`, `qa`, `prod`) y elástico ante picos de demanda, se introdujeron los siguientes recursos en Kubernetes:

| Recurso / Componente | Tipo en Kubernetes | Función Técnica en el Clúster |
| :--- | :--- | :--- |
| **`ConfigMap`** | `ConfigMap` | Almacena parámetros de configuración no sensibles en pares clave-valor (mensajes de entorno, perfiles, parámetros de aplicación). |
| **`Secret`** (`inventory-secrets`) | `Secret` (`Opaque`) | Almacena información confidencial (como `DB_PASSWORD`, tokens o claves API) codificada en Base64 y aislada del código fuente. |
| **`resources.requests` / `limits`** | Configuración en `PodSpec` | Define el presupuesto de CPU (`millicores`) m memoria (`Mi`) garantizado y máximo por contenedor; requisito indispensable para que el HPA calcule porcentajes de uso. |
| **`Metrics Server`** | Add-on en `kube-system` | Recolecta métricas de uso real de CPU y memoria desde el `kubelet` de cada nodo (vía Summary API) y las expone en la Metrics API (`metrics.k8s.io`). |
| **`HorizontalPodAutoscaler`** | `autoscaling/v2` | Controlador que consulta métricas cada 15 segundos y ajusta dinámicamente el campo `spec.replicas` del `Deployment` entre un mínimo (`minReplicas`) y un máximo (`maxReplicas`). |

---

## 3. Desarrollo, Ejecución y Análisis de Resultados

### 3.1 Creación de `ConfigMap` y `Secret` (Externalización de Configuración)
En lugar de incrustar propiedades de entorno o contraseñas dentro de `application.properties` o del `Dockerfile`, se crearon objetos independientes en Kubernetes mediante `kubectl apply -f`:
* El **`ConfigMap`** centraliza variables operativas modificables sin recompilar la imagen.
* El **`Secret`** (`inventory-secrets`) encapsula credenciales sensibles como `DB_PASSWORD`, evitando que queden expuestas en el historial de Git o en las capas públicas de Docker Hub.

Al consultar `kubectl get configmaps,secrets`, se verificó que ambos recursos quedaron registrados en el namespace correspondiente y listos para ser consumidos por los Pods.

![ConfigMap y Secret creados](01-configmap-secrets.jpeg)

---

### 3.2 Inyección de Variables de Entorno en el Pod
Mediante las directivas `envFrom` / `secretKeyRef` en el manifiesto del `Deployment`, Kubernetes proyectó las claves del `ConfigMap` y del `Secret` (`DB_PASSWORD`) directamente como variables de entorno dentro del proceso de Quarkus al iniciar el contenedor.

Al inspeccionar el entorno interno del Pod en ejecución (`kubectl exec <pod> -- env`), se comprobó que Quarkus resolvió y cargó dinámicamente los valores inyectados desde el clúster sin tener credenciales escritas en el código.

![Inyección de variables de entorno en el Pod](02-inyecion-variables-env.jpeg)

---

### 3.3 Despliegue y Verificación de `Metrics Server` (`kubectl top`)
El autoescalador horizontal de Kubernetes no puede tomar decisiones si el clúster carece de telemetría de recursos. Tras instalar y habilitar **`Metrics Server`** en el clúster local (ajustando el flag `--kubelet-insecure-tls` requerido en entornos Docker Desktop), se ejecutó `kubectl top nodes` y `kubectl top pods`, confirmando que la API de métricas reporta en tiempo real el consumo exacto de CPU (en *millicores*, `m`) y memoria (en *mebibytes*, `Mi`) de cada Pod activo.

![Metrics Server activo](03-metrics-server-top-pods.jpeg)

---

### 3.4 Configuración del `HorizontalPodAutoscaler` (HPA) en Estado de Reposo
Se definió el objeto **`HorizontalPodAutoscaler`** apuntando al `Deployment` del microservicio, estableciendo:
* **Rango de réplicas:** desde `minReplicas` hasta `maxReplicas`.
* **Métrica objetivo (*Target*):** umbral promedio de utilización de CPU respecto al `cpu.request` declarado en el contenedor.

Al consultar `kubectl get hpa` en condiciones normales sin tráfico artificial, se observó que la utilización actual (`TARGETS`) se mantiene por debajo del umbral configurado y el número de réplicas (`REPLICAS`) permanece estable en su valor mínimo, optimizando el consumo de hardware del nodo.

![HPA configurado en reposo](04-hpa-configurado-reposo.jpeg)

---

### 3.5 Prueba de Carga y Escalado Automático bajo Estrés
Para validar la elasticidad ante picos repentinos de demanda, se lanzó un contenedor generador de carga (`busybox` / `curl` en bucle continuo) realizando peticiones HTTP concurrentes contra el `Service` del microservicio.

El lazo de control del HPA evaluó la métrica con la fórmula:
$\$\text{Réplicas Deseadas} = \left\lceil \text{Réplicas Actuales} \times \left( \frac{\text{Métrica Actual}}{\text{Métrica Objetivo}} \right) \right\rceil$$

Al superar el umbral de CPU establecido, el HPA incrementó automáticamente el número deseado de réplicas y ordenó al `Deployment` aprovisionar nuevos Pods para distribuir la carga entrante.

![HPA escalando bajo carga](05-hpa-escalado-bajo-carga.jpeg)

---

### 3.6 Monitoreo de Pods Escalados en Vivo
Mientras el generador de tráfico continuaba enviando solicitudes, se monitoreó el clúster en tiempo real mediante `kubectl get pods -w` y `kubectl top pods`, evidenciando cómo las nuevas réplicas pasaron por `Pending` → `ContainerCreating` → `Running` (`1/1`) y comenzaron a recibir tráfico balanceado por el `Service`, reduciendo la presión de CPU individual por Pod.

![Pods escalados en vivo](06-pods-escalados-en-vivo.jpeg)

---

### 3.7 Auditoría del Generador de Carga y Respuesta del Servicio
Se inspeccionaron los logs del contenedor cliente de pruebas (`kubectl logs`) para confirmar que durante todo el proceso de escalado las peticiones HTTP fueron atendidas con éxito, validando que la expansión horizontal absorbió el incremento de concurrencia sin degradar la disponibilidad del microservicio.

![Logs del generador de carga](07-logs-generador-carga.jpeg)

---

### 3.8 Trazabilidad de Eventos del HPA (`SuccessfulRescale`)
Al ejecutar `kubectl describe hpa`, se auditó la bitácora oficial de decisiones del controlador (`Events`), destacando los eventos **`SuccessfulRescale`** con el motivo exacto (*"cpu resource utilization above target"*) y la transición en el conteo de réplicas (así como el posterior *scale-down* gradual tras detener la carga y cumplirse la ventana de estabilización de 5 minutos para evitar *flapping*).

![Eventos SuccessfulRescale del HPA](08-eventos-describe-hpa.jpeg)

---

### 3.9 Rotación de Secretos: Cómo se Actualiza la Contraseña en los Pods sin Recompilar
Cuando se externaliza la contraseña de la base de datos (`DB_PASSWORD`) en el `Secret` llamado `inventory-secrets` y se inyecta en los Pods de `inventory-service` mediante `secretKeyRef`, **no es necesario modificar el código fuente ni construir una nueva imagen Docker** al rotar credenciales.

#### Proceso paso a paso de actualización en Kubernetes
1. **Actualización del `Secret`:** Primero se actualiza el valor de `DB_PASSWORD` dentro del `Secret` `inventory-secrets` (ya sea editando `k8s/config-secrets.yaml` y aplicando `kubectl apply`, o parchando directamente el recurso con `kubectl patch secret`).
2. **Comportamiento de las variables de entorno en memoria:** Kubernetes inyecta las variables de entorno provenientes de `secretKeyRef` úuicamente en el momento en que el contenedor arranca. Por esta razón, los Pods que ya estaban en ejecución continúan viendo la contraseña anterior en memoria.
3. **Reinicio progresivo sin tiempo de caída (*Rolling Restart*):** Para que los Pods adopten la nueva contraseña sin interrumpir el servicio, se ejecuta un reinicio controlado mediante `kubectl rollout restart deployment/inventory-service`. Kubernetes crea Pods nuevos que leen la contraseña actualizada del `Secret` y apaga los Pods antiguos uno por uno una vez que los nuevos superan su *Readiness Probe*, logrando **cero tiempo de inactividad (*Zero-Downtime*)**.

#### Comandos de Demostración y Verificación en Terminal
```powershell
# 1. Actualizar la contraseña en el Secret inventory-secrets
kubectl patch secret inventory-secrets -p='{\"stringData\":{\"DB_PASSWORD\":\"NuevaClave2026!\"}}'

# 2. Reiniciar los Pods sin downtime para que lean la nueva variable de entorno
kubectl rollout restart deployment/inventory-service

# 3. Verificar dentro del nuevo Pod que ya tiene la contraseña actualizada (DB_PASSWORD=NuevaClave2026!)
$POD_NAME = kubectl get pods -l app=inventory-service -o jsonpath='{.items[0].metadata.name}'
kubectl exec $POD_NAME -- env | Select-String "DB_PASSWORD"
```

---

## 4. Conclusiones
* **Portabilidad y seguridad (*Twelve-Factor App*):** Separar configuración (`ConfigMap`) y credenciales (`Secret`) del artefacto de despliegue permite promover exactamente la misma imagen de contenedor entre ambientes sin exponer datos sensibles.
* **Elasticidad basada en telemetría real:** La integración de **`Metrics Server`** con el **`HorizontalPodAutoscaler`** automatiza el dimensionamiento horizontal del microservicio ante picos de tráfico y libera recursos cuando la demanda disminuye.
* **Rotación de credenciales sin tiempo de inactividad:** Gracias a `secretKeyRef` y al mecanismo de `kubectl rollout restart`, es posible rotar contraseñas de base de datos en caliente creando Pods nuevos con la credencial actualizada mientras se retiran los anteriores sin interrumpir el servicio.
