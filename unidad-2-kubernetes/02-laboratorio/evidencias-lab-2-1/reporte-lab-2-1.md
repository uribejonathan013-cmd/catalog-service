# Laboratorio 2.1: Arquitectura de Kubernetes, Red Plana y Jerarquía de Objetos

## 1. Objetivo
Analizar a profundidad la arquitectura interna de un clúster de Kubernetes (separación entre *Control Plane* y *Worker Node*), comprender la función de cada componente crítico del sistema, desplegar una carga de trabajo declarativa mediante manifiestos YAML, verificar el modelo de comunicación de **red plana (*Flat Network*)** entre Pods y demostrar el mecanismo de **autocuración (*self-healing*)** sustentado en la jerarquía Deployment → ReplicaSet → Pod.

---

## 2. Arquitectura y Artefactos Analizados

Kubernetes opera bajo un modelo **declarativo basado en estado deseado (*Desired State*)**: el administrador define *qué* quiere ejecutar y el plano de control ejecuta lazos de reconciliación (*Control Loops*) continuos para garantizar que el estado actual del clúster coincida con el estado declarado.

| Componente / Objeto | Namespace | Función Técnica en el Clúster |
| :--- | :--- | :--- |
| **kube-apiserver** | kube-system | Punto único de entrada al clúster. Expone la API REST, valida autenticación/autorización (RBAC) y procesa todas las operaciones kubectl. |
| **etcd** | kube-system | Base de datos distribuida clave-valor altamente disponible donde se persiste todo el estado y configuración del clúster. |
| **kube-scheduler** | kube-system | Vigila Pods recién creados sin nodo asignado y selecciona el nodo óptimo evaluando recursos disponibles, afinidades y restricciones. |
| **kube-controller-manager** | kube-system | Ejecuta los controladores principales (Nodes, ReplicaSets, Endpoints, ServiceAccounts) que comparan el estado actual contra el deseado. |
| **coredns** | kube-system | Servidor DNS interno del clúster que resuelve nombres de Services y Pods a sus direcciones IP dinámicas. |
| **kube-proxy** | kube-system | Mantiene reglas de red (iptables / IPVS) en cada nodo para enrutar tráfico hacia los Pods detrás de un Service. |
| **Deployment** (demo-deployment.yaml) | default | Objeto de alto nivel que gestiona el ciclo de vida, escalado y actualizaciones sin tiempo de inactividad (*Rolling Updates*) de la aplicación. |
| **ReplicaSet** | default | Controlador intermedio creado por el Deployment cuya única responsabilidad es mantener activo el número exacto de réplicas de Pods. |
| **Pod** | default | Unidad mínima de despliegue y planificación en Kubernetes; encapsula uno o más contenedores que comparten red (IP) y almacenamiento. |

---

## 3. Desarrollo, Ejecución y Análisis de Resultados

### 3.1 Inspección del Control Plane y Estado del Clúster
Como primer paso, se auditó la salud de la infraestructura base utilizando comandos de inspección sobre el nodo y el espacio de nombres kube-system:
* **kubectl get nodes:** Confirmó que el nodo docker-desktop (que cumple simultáneamente los roles de control-plane y worker en este entorno local) se encuentra en estado Ready.
* **kubectl get componentstatuses y kubectl get pods -n kube-system:** Permitió verificar que los procesos esenciales del plano de control (etcd, kube-apiserver, kube-controller-manager, kube-scheduler) y los servicios de red (coredns, kube-proxy, pnkit-controller) están en ejecución (Running) con cero reinicios anómalos.

Esto demuestra que la capa de orquestación está completamente operativa y lista para recibir manifiestos declarativos sin pérdida de estado.

![Control Plane y componentes del sistema](01-control-plane-y-componentstatuses.jpeg)

---

### 3.2 Despliegue Declarativo y Ciclo de Vida de Eventos (Deployment)
A continuación, se aplicó el manifiesto demo-deployment.yaml mediante kubectl apply -f. En lugar de crear contenedores de forma imperativa, Kubernetes procesó la definición en cadena:
1. El kube-apiserver validó el manifiesto YAML y almacenó el objeto Deployment en etcd.
2. El controlador de Deployment detectó el nuevo recurso y creó automáticamente un ReplicaSet asociado.
3. El controlador de ReplicaSet solicitó la creación de las réplicas de Pods configuradas.
4. El kube-scheduler asignó cada Pod al nodo disponible.

Al ejecutar kubectl describe sobre el recurso desplegado, se inspeccionó la tabla cronológica de **Eventos (Events)**, observando paso a paso las fases de arranque del contenedor en el kubelet:
* **Scheduled:** Asignación del Pod al nodo docker-desktop.
* **Pulling / Pulled:** Descarga (o verificación en caché local) de la imagen del contenedor.
* **Created / Started:** Creación del entorno aislado del contenedor e inicio del proceso principal, alcanzando finalmente la fase Running.

![Eventos del Deployment](02-eventos-deployment.jpeg)

---

### 3.3 Verificación del Modelo de Red Plana (*Flat Network*) e IPs de Pods
Kubernetes impone un modelo de red estrictamente definido conocido como **Red Plana (*Flat Network*)**, bajo tres reglas fundamentales:
1. Todo Pod obtiene su propia dirección IP única dentro del clúster.
2. Los contenedores dentro de un mismo Pod comparten el mismo *Network Namespace* (misma IP y comunicación vía localhost).
3. Todos los Pods pueden comunicarse con cualquier otro Pod en cualquier nodo sin necesidad de traducción de direcciones de red (**NAT**).

Al ejecutar kubectl get pods -o wide, se constató que cada réplica desplegada recibió una dirección IP privada distinta perteneciente a la subred interna del clúster (10.1.x.x), eliminando colisiones de puertos incluso cuando múltiples réplicas escuchan en el mismo puerto interno (por ejemplo, el puerto 80).

![Red plana e IPs asignadas a los Pods](03-red-plana-ips.jpeg)

---

### 3.4 Prueba de Conectividad Directa entre Pods (curl)
Para validar empíricamente el principio de red plana sin NAT, se estableció comunicación directa entre dos Pods distintos dentro del clúster:
* Se tomó la dirección IP asignada a uno de los Pods destino (obtenida en el paso anterior).
* Desde otro Pod activo (o contenedor cliente en la misma red del clúster), se ejecutó una petición HTTP mediante **curl http://<IP-DEL-POD>**.
* El Pod destino respondió inmediatamente con el contenido esperado (200 OK), confirmando que el enrutamiento interno de paquetes entre Pods funciona de extremo a extremo de manera transparente.

![Conectividad directa entre Pods mediante curl](04-conectividad-curl.jpeg)

---

### 3.5 Jerarquía de Control (Deployment → ReplicaSet → Pod) y Autocuración
Finalmente, se analizó la relación jerárquica entre los objetos creados mediante kubectl get deployment,rs,pods y la inspección de metadatos (ownerReferences y labels):

* **Nivel 1 — Deployment:** Actúa como el administrador de versiones. Si se actualiza la imagen o configuración, crea un nuevo ReplicaSet y migra el tráfico gradualmente.
* **Nivel 2 — ReplicaSet:** Actúa como el vigilante de disponibilidad. Utiliza un selector de etiquetas (matchLabels) para contar cuántos Pods saludables existen en el clúster.
* **Nivel 3 — Pod:** Es efímero por diseño; no se repara si muere, sino que es reemplazado por una instancia nueva.

Para comprobar el principio de **autocuración (*self-healing*)**, se eliminó intencionalmente uno de los Pods activos con kubectl delete pod <nombre-pod>. De manera inmediata, el lazo de reconciliación del ReplicaSet detectó que el número de réplicas vivas cayó por debajo del umbral deseado y aprovisionó un nuevo Pod con un nuevo identificador y una nueva dirección IP, restaurando la capacidad total del servicio sin intervención manual.

![Jerarquía de objetos en Kubernetes](05-jerarquia-objetos.jpeg)

---

## 4. Conclusiones
* **Separación de responsabilidades:** La arquitectura de Kubernetes aísla el plano de control (kube-system) de las cargas de trabajo de usuario (default), proporcionando trazabilidad completa de cada transición mediante eventos (kubectl describe).
* **Simplicidad en comunicaciones internas:** El modelo de **red plana** asigna una identidad de red (IP) única a cada Pod y permite comunicación directa sin NAT, sentando las bases para el balanceo de carga dinámico mediante objetos Service.
* **Resiliencia nativa mediante jerarquía:** La cadena **Deployment → ReplicaSet → Pod** demuestra que los Pods son unidades descartables y que la alta disponibilidad recae en los controladores declarativos, capaces de detectar fallos y reemplazar instancias automáticamente en segundos.