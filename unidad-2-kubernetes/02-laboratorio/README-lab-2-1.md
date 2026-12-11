# Laboratorio 2.1: Arquitectura de Kubernetes, Red Plana y Jerarquía de Objetos

## 1. Objetivo
Explorar los componentes internos del plano de control (*Control Plane*) y nodos de trabajo de un clúster Kubernetes, desplegar una aplicación de prueba (`demo-deployment.yaml`), verificar el funcionamiento del modelo de red plana (*Flat Network*) entre Pods y comprender la jerarquía de control entre `Deployment`, `ReplicaSet` y `Pod`.

---

## 2. Arquitectura y Artefactos Analizados

| Componente / Objeto | Namespace | Función Principal |
| :--- | :--- | :--- |
| **Control Plane** (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`) | `kube-system` | Orquestación, estado deseado del clúster, programación de Pods y controladores |
| **Red y DNS** (`coredns`, `kube-proxy`) | `kube-system` | Resolución de nombres interna y enrutamiento de tráfico entre Pods y Services |
| **Deployment** (`demo-deployment.yaml`) | `default` | Declaración del estado deseado (imagen, réplicas y plantilla de Pods) |
| **ReplicaSet** | `default` | Garantiza que el número exacto de réplicas de Pods esté activo en todo momento |
| **Pods** | `default` | Unidad mínima de ejecución con dirección IP única dentro de la red plana |

---

## 3. Desarrollo y Resultados Observados

### 3.1 Inspección del Control Plane y Componentes del Clúster
Mediante `kubectl get nodes`, `kubectl get componentstatuses` y `kubectl get pods -n kube-system` se verificó que el nodo local (`docker-desktop`) se encuentra en estado `Ready` y que todos los componentes críticos del sistema (`etcd`, `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `coredns` y `kube-proxy`) operan saludables y sin reinicios.

![Control Plane y componentes del sistema](evidencias-lab-2-1/01-control-plane-y-componentstatuses.jpeg)

---

### 3.2 Despliegue y Registro de Eventos (`Deployment`)
Al aplicar el manifiesto `demo-deployment.yaml`, el controlador de despliegues creó automáticamente un `ReplicaSet` y programó los Pods en el nodo disponible. Con `kubectl describe` se observaron los eventos del ciclo de vida (`Scheduled`, `Pulling`, `Pulled`, `Created` y `Started`), confirmando la transición limpia hasta el estado `Running`.

![Eventos del Deployment](evidencias-lab-2-1/02-eventos-deployment.jpeg)

---

### 3.3 Verificación de Red Plana (*Flat Network*) e IPs de Pods
Al consultar los Pods con `kubectl get pods -o wide`, se comprobó que Kubernetes asigna a cada Pod una dirección IP privada única dentro del rango interno del clúster (`10.1.x.x`), permitiendo que cada réplica tenga su propio espacio de red aislado sin conflictos de puertos.

![Red plana e IPs asignadas a los Pods](evidencias-lab-2-1/03-red-plana-ips.jpeg)

---

### 3.4 Prueba de Conectividad Interna entre Pods (`curl`)
Siguiendo el principio de red plana de Kubernetes (donde todos los Pods pueden comunicarse directamente entre sí por IP sin necesidad de NAT), se ejecutó `curl` desde un Pod cliente hacia la dirección IP interna de otro Pod, obteniendo respuesta HTTP exitosa y validando la comunicación directa dentro del clúster.

![Conectividad directa entre Pods mediante curl](evidencias-lab-2-1/04-conectividad-curl.jpeg)

---

### 3.5 Jerarquía de Control (`Deployment` → `ReplicaSet` → `Pod`)
Al inspeccionar los recursos con `kubectl get deployment,rs,pods` y sus referencias de propietario (`ownerReferences`), se validó la cadena de autocuración de Kubernetes:
1. El **`Deployment`** administra las actualizaciones y delega el conteo de réplicas al **`ReplicaSet`**.
2. El **`ReplicaSet`** supervisa constantemente los **`Pods`** mediante selectores de etiquetas (`labels`).
3. Si un Pod es eliminado manualmente, el `ReplicaSet` detecta la discrepancia entre el estado actual y el deseado y crea inmediatamente un Pod de reemplazo.

![Jerarquía de objetos en Kubernetes](evidencias-lab-2-1/05-jerarquia-objetos.jpeg)

---

## 4. Conclusiones
* Kubernetes separa claramente el **plano de control** (`kube-system`) de las cargas de trabajo de usuario (`default`), garantizando estabilidad y observabilidad mediante eventos detallados.
* El modelo de **red plana** asigna una IP única por Pod y permite comunicación directa sin NAT, simplificando el descubrimiento de servicios.
* La jerarquía **`Deployment` → `ReplicaSet` → `Pod`** constituye la base de la **autocuración (*self-healing*)** y permite escalar o actualizar aplicaciones sin perder disponibilidad.