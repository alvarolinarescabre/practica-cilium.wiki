# !Bienvenido a las Práctica des Cilium!

-----

# Plantilla de Manifiestos (YAML)

Este es el conjunto de recursos que usaremos para casi todas las prácticas. Guárdalo como `labs-template.yaml`.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cilium-labs
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-svc
  namespace: cilium-labs
spec:
  ports:
  - port: 80
  selector:
    app: frontend
---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
  namespace: cilium-labs
spec:
  ports:
  - port: 80
  selector:
    app: backend
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  namespace: cilium-labs
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
        tier: "1"
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
          protocol: TCP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  namespace: cilium-labs
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
        tier: "2"
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
          protocol: TCP
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: cilium-labs
  labels:
    app: client
    tier: "0"
spec:
  containers:
  - name: curl
    image: curlimages/curl
    command: ["sleep", "3600"]
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: cilium-labs
  labels:
    app: client
    tier: "0"
spec:
  containers:
  - name: curl
    image: curlimages/curl
    command: ["sleep", "3600"]
```

-----

## 🚀 Nivel Básico: Instalación y Visibilidad

### Práctica 1: Instalación y Verificación de Cilium

**Objetivo:** Instalar Cilium en el clúster y verificar que todos los componentes funcionan.

#### Pasos a seguir

1.  Instala Cilium CLI (si no lo tienes).
2.  Usa el CLI para instalar Cilium en tu clúster (ej. `cilium install`).
3.  Verifica el estado de la instalación.
4.  Comprueba que los pods de Cilium (agentes) estén corriendo en cada nodo.

#### Solución

<details>
<summary>Ver Solución</summary>

```bash
# 1. Instalar CLI (ej. en macOS)
# brew install cilium-cli

# 2. Instalar Cilium en el clúster (ej. para Kind/Minikube)
cilium install

# 3. Verificar el estado
cilium status

# Expected output (simplified):
#    /¯¯\
# /¯¯\__/¯¯\    Cilium:         OK
# \__/¯¯\__/    Operator:       OK
#    \__/       Hubble:         OK
# ...

# 4. Comprobar los pods
kubectl get pods -n kube-system | grep cilium

# Expected output:
# cilium-6svlq                     1/1     Running   0          2m
# cilium-operator-...              1/1     Running   0          2m
```

</details>

-----

### Práctica 2: Desplegar Aplicaciones de Prueba

**Objetivo:** Desplegar los manifiestos de la plantilla para tener servicios con los que trabajar.

#### Pasos a seguir

1.  Aplica el fichero `labs-template.yaml` que definimos al principio.
2.  Verifica que el namespace `cilium-labs` existe.
3.  Verifica que los pods `frontend`, `backend` y `client` estén en estado `Running`.

#### Solución

<details>
<summary>Ver Solución</summary>

```bash
# 1. Aplicar el manifiesto
kubectl apply -f labs-template.yaml

# 2. Verificar namespace
kubectl get ns | grep cilium-labs

# 3. Verificar pods
kubectl get pods -n cilium-labs -o wide

# Expected output:
# NAME                       READY   STATUS    RESTARTS   AGE   IP             NODE
# frontend-xxxxxxxx-yyyyy    1/1     Running   0          1m    10.0.1.100   kind-worker
# backend-xxxxxxxx-zzzzz     1/1     Running   0          1m    10.0.1.101   kind-worker
# client                     1/1     Running   0          1m    10.0.1.99    kind-worker
```

</details>

-----

### Práctica 3: Visibilidad con Hubble UI

**Objetivo:** Habilitar y usar la UI de Hubble para visualizar el tráfico de red.

#### Pasos a seguir

1.  Habilitar Hubble (si no se hizo durante la instalación).
2.  Hacer *port-forward* al servicio de Hubble.
3.  Acceder a la UI de Hubble en tu navegador (`http://localhost:12000`).
4.  Selecciona el namespace `cilium-labs` y observa el mapa de servicios.

#### Solución

<details>
<summary>Ver Solución</summary>

```bash
# 1. Habilitar Hubble (si es necesario)
cilium hubble enable --ui

# 2. Hacer port-forward (en una terminal separada)
cilium hubble ui

# 3. Abrir el navegador
# La terminal anterior te dará la URL, usualmente http://localhost:12000

# 4. Navegar la UI
# (Acción manual en el navegador)
```

</details>

-----

### Práctica 4: Probar Conectividad (Default Allow)

**Objetivo:** Verificar que, por defecto, todos los pods dentro del namespace pueden comunicarse entre sí.

#### Pasos a seguir

1.  Entra con una shell al pod `client`.
2.  Desde `client`, haz un `curl` al servicio `frontend-svc`.
3.  Desde `client`, haz un `curl` al servicio `backend-svc`.
4.  Entra al pod `frontend` y haz un `curl` a `backend-svc`.
5.  Observa los flujos en la UI de Hubble.

#### Solución

<details>
<summary>Ver Solución</summary>

```bash
# 1. Entrar al pod client
kubectl exec -it -n cilium-labs client -- sh

# 2. Curl a frontend (dentro del pod 'client')
curl http://frontend-svc


# 3. Curl a backend (dentro del pod 'client')
curl http://backend-svc

exit

# 4. Entrar al pod frontend (primero, obtén el nombre del pod)
FRONTEND_POD=$(kubectl get pods -n cilium-labs -l app=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl http://backend-svc

# 5. Observa Hubble
# (Acción manual en el navegador, deberías ver líneas verdes entre los servicios)
```

</details>

-----

## 🔶 Nivel Intermedio: Políticas L3/L4 y DNS

### Práctica 5: Política "Default Deny" (Aislar Namespace)

**Objetivo:** Aplicar una política que bloquee *todo* el tráfico (Ingress) al namespace `cilium-labs` por defecto.

#### Pasos a seguir

1.  Crea un manifiesto YAML para una `CiliumNetworkPolicy` llamada `default-deny-ingress`.
2.  La política debe seleccionar todos los pods en el namespace `cilium-labs`.
3.  Debe definir una regla `ingress` vacía (`{}`). Esto significa "no se permite ningún ingreso", a menos que otra política lo autorice.
4.  Aplica la política.
5.  Repite la Práctica 4 (intentar hacer `curl` desde `client` a `frontend-svc`). Debería fallar (timeout).

#### Solución

<details>
<summary>Ver Solución</summary>

```yaml
# Guarda esto como policy-01-default-deny.yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "default-deny-ingress"
  namespace: cilium-labs
spec:
  endpointSelector: {}  # Selecciona todos los pods del namespace
  ingress:
  - {} # Lista vacía = denegar todo el ingreso
```

```bash
# 4. Aplicar la política
kubectl apply -f policy-01-default-deny.yaml

# 5. Probar conectividad (fallará)
kubectl exec -it -n cilium-labs client -- curl --connect-timeout 5 http://frontend-svc

# Expected output:
# curl: (28) Connection timed out after 5000 milliseconds
```

</details>

-----

### Práctica 6: Política L3 (Pod-a-Pod)

**Objetivo:** Con `default-deny` activo, permitir explícitamente que `client` hable con `frontend`.

#### Pasos a seguir

1.  Crea una `CiliumNetworkPolicy` llamada `allow-client-to-frontend`.
2.  Debe seleccionar el *endpoint* (destino) `app=frontend`.
3.  Debe definir una regla `ingress` que permita tráfico `fromEndpoints` (desde) que coincidan con la *label* `app=client`.
4.  Aplica la política.
5.  Verifica: `curl` de `client` a `frontend-svc` (debería funcionar).
6.  Verifica: `curl` de `client` a `backend-svc` (debería fallar, no hay política para ello).

#### Solución

<details>
<summary>Ver Solución</summary>

```yaml
# Guarda esto como policy-02-client-to-frontend.yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "allow-client-to-frontend"
  namespace: cilium-labs
spec:
  endpointSelector:
    matchLabels:
      app: frontend # Aplica esta política a 'frontend'
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: client # Permite tráfico DESDE 'client'
```

```bash
# 4. Aplicar la política
kubectl apply -f policy-02-client-to-frontend.yaml

# 5. Probar client -> frontend (Funciona)
kubectl exec -it -n cilium-labs client -- curl --connect-timeout 5 http://frontend-svc
# Expected: Salida de Nginx Web Page

# 6. Probar client -> backend (Falla)
kubectl exec -it -n cilium-labs client -- curl --connect-timeout 5 http://backend-svc
# Expected: Connection timed out
```

</details>

-----

### Práctica 7: Política L3/L4 (Por Label y Puerto)

**Objetivo:** Permitir que `frontend` hable con `backend` sólo en el puerto 80/TCP.

#### Pasos a seguir

1.  Crea una `CiliumNetworkPolicy` llamada `allow-frontend-to-backend`.
2.  Debe seleccionar el *endpoint* `app=backend`.
3.  Debe definir una regla `ingress` que permita tráfico `fromEndpoints` con label `app=frontend`.
4.  *Además*, la regla debe especificar `toPorts` para el puerto `80` protocolo `TCP`.
5.  Aplica la política.
6.  Verifica: Haz `curl` desde `frontend` a `backend-svc` (debería funcionar).

#### Solución

<details>
<summary>Ver Solución</summary>

```yaml
# Guarda esto como policy-03-frontend-to-backend.yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "allow-frontend-to-backend"
  namespace: cilium-labs
spec:
  endpointSelector:
    matchLabels:
      app: backend # Aplica esta política a 'backend'
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: frontend # Permite tráfico DESDE 'frontend'
    toPorts:
    - ports:
      - port: "80" # Y SÓLO al puerto 80...
        protocol: TCP
```

```bash
# 5. Aplicar la política
kubectl apply -f policy-03-frontend-to-backend.yaml

# 6. Probar frontend -> backend (Funciona)
FRONTEND_POD=$(kubectl get pods -n cilium-labs -l app=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl http://backend-svc
# Expected: Salida de Nginx Web Page
```

</details>

-----

### Práctica 8: Política de Egress (Salida a DNS)

**Objetivo:** Permitir que el pod `backend` haga peticiones de salida (egress) solo a un FQDN (dominio) específico, ej. `google.com`.

#### Pasos a seguir

1.  Primero, verifica que `backend` *no* puede salir (debería estar bloqueado por `default-deny` si no hemos puesto políticas de egress).
2.  Crea una `CiliumNetworkPolicy` llamada `allow-egress-to-google`.
3.  Debe seleccionar el *endpoint* `app=backend`.
4.  Debe definir una regla `egress` que permita `toFQDNs` (Fully Qualified Domain Names) `google.com`.
5.  Aplica la política.
6.  Verifica: Entra al pod `backend` y haz `curl google.com` (debería funcionar).
7.  Verifica: Entra al pod `backend` y haz `curl cilium.io` (debería fallar).

#### Solución

<details>
<summary>Ver Solución</summary>

```yaml
# Guarda esto como policy-04-egress-dns.yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "allow-backend-fqdn-proxy"
  namespace: cilium-labs
spec:
  endpointSelector:
    matchLabels:
      app: backend # Esta política se aplica solo a 'backend'

  egress:
  # --- REGLA 1 (Revisada): PROXY DNS ---
  # Esta regla ahora tiene dos partes:
  # 1. 'toServices': Permite que el tráfico vaya al Service 'kube-dns'.
  # 2. 'rules: dns': Le dice a Cilium que intercepte y actúe
  #    como proxy en todas las peticiones DNS (matchPattern: "*").
  #
  # Esta intercepción es lo que le permite a Cilium aprender
  # las IPs para la Regla 2.
  - toServices:
    - k8sService:
        serviceName: kube-dns
        namespace: kube-system
    toPorts:
    - ports:
      - port: "53"
        protocol: UDP
      rules:
        dns:
          - matchPattern: "*" # <-- LA CLAVE: Forzar inspección

  # --- REGLA 2: Permitir la salida a Google.com ---
  # Esta regla ahora funcionará, porque la Regla 1
  # está "aprendiendo" las IPs de google.com para ella.
  - toFQDNs:
    - matchName: "google.com"
```

```bash
# 1. Probar que no sale (antes de aplicar)
BACKEND_POD=$(kubectl get pods -n cilium-labs -l app=backend -o jsonpath='{.items[0].metadata.name}')
# (Instalamos curl en el echoserver)
kubectl exec -it -n cilium-labs $BACKEND_POD -- apt-get update && apt-get install -y curl
kubectl exec -it -n cilium-labs $BACKEND_POD -- curl --connect-timeout 5 google.com
# Expected: Debería fallar (si no hay una política de egress 'allow all' por defecto)

# 5. Aplicar la política
kubectl apply -f policy-04-egress-dns.yaml

# 6. Probar egress a Google (Funciona)
kubectl exec -it -n cilium-labs $BACKEND_POD -- curl -I google.com
# Expected: HTTP/2 301 (o similar)

# 7. Probar egress a otro sitio (Falla)
kubectl exec -it -n cilium-labs $BACKEND_POD -- curl --connect-timeout 5 cilium.io
# Expected: Connection timed out
```

</details>

-----

### Práctica 9: Política de Egress (a `kube-dns`)

**Objetivo:** Un problema común es que al aplicar políticas de Egress, los pods pierden la resolución DNS. Debemos permitir explícitamente el tráfico a `core-dns`.

#### Pasos a seguir

1.  Crea una `CiliumNetworkPolicy` llamada `allow-dns`.
2.  Debe seleccionar *todos* los pods (`{}`).
3.  Debe definir una regla `egress` que permita `toEndpoints` con la *label* `k8s:io.kubernetes.pod.namespace=kube-system` Y `k8s:k8s-app=kube-dns`.
4.  La regla debe ser para el puerto `53` (DNS) y protocolo `UDP`.
5.  Aplica la política. (Esto asegura que la Práctica 8 siga funcionando).

#### Solución

<details>
<summary>Ver Solución</summary>

```yaml
# Guarda esto como policy-05-allow-dns.yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "allow-dns-queries"
  namespace: cilium-labs
spec:
  endpointSelector: {} # A todos los pods
  egress:
  - toEndpoints:
    - matchLabels:
        "k8s:io.kubernetes.pod.namespace": "kube-system"
        "k8s:k8s-app": "core-dns"
    toPorts:
    - ports:
      - port: "53"
        protocol: UDP
```

```bash
# 5. Aplicar la política
kubectl apply -f policy-05-allow-dns.yaml

# Ahora la Práctica 8 (Egress a Google) funcionará de forma fiable
# porque la resolución de 'google.com' está permitida.
```

</details>

-----

## 🔥 Nivel Avanzado: Políticas L7 y Service Mesh

### Práctica 10: Política L7 (HTTP)

**Objetivo:** Con L3/L4 ya permitido (Práctica 7), restringir `frontend` -\> `backend` para que solo permita peticiones `GET` al path `/` y deniegue `POST`.

#### Pasos a seguir

1.  Modifica la política `allow-frontend-to-backend` (Práctica 7).
2.  Añade una sección `rules` dentro de `toPorts`.
3.  Define una regla `http` que solo permita `method: "GET"` y `path: "/"`.
4.  Aplica la política actualizada.
5.  Verifica: `curl GET http://backend-svc` desde `frontend` (Funciona).
6.  Verifica: `curl -X POST http://backend-svc` desde `frontend` (Falla, "Access denied").

#### Solución

<details\>
<summary>Ver Solución</summary>

```yaml
# Modificamos policy-03-frontend-to-backend.yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "allow-frontend-to-backend" # Mismo nombre, para actualizar
  namespace: cilium-labs
spec:
  endpointSelector:
    matchLabels:
      app: backend
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: frontend
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
      rules: # <-- Aquí está la magia L7
        http:
        - method: "GET"
          path: "/"
```

```bash
# 4. Aplicar la política
kubectl apply -f policy-03-frontend-to-backend.yaml # Re-aplicamos el YAML modificado

# 5. Probar GET (Funciona)
FRONTEND_POD=$(kubectl get pods -n cilium-labs -l app=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl http://backend-svc
# Expected: Salida de Nginx Web Page

# 6. Probar POST (Falla)
kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl -X POST http://backend-svc
# Expected: HTTP request denied (o similar)
```

</details>

-----

### Práctica 11: Visibilidad L7 con Hubble

**Objetivo:** Usar Hubble para ver las peticiones HTTP (método, path, y código de respuesta) que acabamos de filtrar.

#### Pasos a seguir

1.  Abre la UI de Hubble.
2.  Asegúrate de tener habilitada la visibilidad L7 (suele estar por defecto si se usa la política L7).
3.  Genera tráfico (los `curl` de la práctica anterior).
4.  Haz clic en el flujo (la línea) entre `frontend` y `backend`.
5.  En el panel lateral, observa las peticiones: deberías ver las `GET /` con código 200 y las `POST` con código 403 (Forbidden).

#### Solución

<details>
<summary>Ver Solución</summary>

```bash
# Esta práctica es principalmente visual en la UI de Hubble (http://localhost:12000)

# 1. Abre Hubble.
# 2. Selecciona namespace 'cilium-labs'.
# 3. Genera tráfico (en otra terminal):
FRONTEND_POD=$(kubectl get pods -n cilium-labs -l app=frontend -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl http://backend-svc
kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl -X POST http://backend-svc
kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl -X DELETE http://backend-svc

# 4. Haz clic en la línea entre 'frontend' y 'backend' en Hubble.
# 5. En el panel lateral "Flows", deberías ver:
#    - GET /   (Type: HTTP, Verdict: Forwarded, Status: 200)
#    - POST /  (Type: HTTP, Verdict: Dropped, Status: 403)
#    - DELETE / (Type: HTTP, Verdict: Dropped, Status: 403)
```

</details>

-----

### Práctica 12: Política `ClusterWide` (Cluster-wide)

**Objetivo:** Crear una política que aplique a *todo* el clúster, no solo a un namespace. Ejemplo: Prohibir que *cualquier* pod (excepto los de `kube-system`) hable con el API Server.

#### Pasos a seguir

1.  Crea un manifiesto para una `CiliumClusterwideNetworkPolicy` (CCNP).
2.  El `endpointSelector` debe ser `{}` (todos los pods).
3.  La regla `egress` debe denegar (`toEndpoints`) el tráfico al `endpoint` de `kube-apiserver`.
      * *Nota*: Esto es peligroso. Una mejor práctica es:
4.  Crea una CCNP que *deniegue* el acceso *desde* `cilium-labs` *hacia* `kube-system`.
5.  Aplica la CCNP.
6.  Verifica: Intenta hacer `curl` desde `client` al servicio `kube-dns` en `kube-system` (debería fallar, aunque la Práctica 9 lo permitía, esto tiene más prioridad o es más restrictivo).

#### Solución

<details>
<summary>Ver Solución</summary>

```yaml
# Guarda esto como policy-06-clusterwide-deny.yaml
# Denegar que 'cilium-labs' hable con 'kube-system'
apiVersion: "cilium.io/v2"
kind: CiliumClusterwideNetworkPolicy
metadata:
  name: "deny-labs-to-kube-system"
spec:
  # Aplica esta política a los pods de kube-system
  endpointSelector:
    matchLabels:
      "k8s:io.kubernetes.pod.namespace": "kube-system"
  # Deniega el ingreso DESDE cilium-labs
  ingress:
  - fromRequires:
    - matchLabels:
        "k8s:io.kubernetes.pod.namespace": "cilium-labs"
    # ¡Importante! Poner una regla de ingreso vacía ({})
    # en una política 'fromRequires' NO funciona como denegación.
    # La forma correcta de denegar A->B es seleccionar B y
    # NO permitir el ingreso desde A.
    #
    # Un enfoque más simple (Denegar Egress desde A hacia B):
    # (Este YAML es el correcto)
    endpointSelector:
      matchLabels:
        "k8s:io.kubernetes.pod.namespace": "cilium-labs"
    egress:
    # Permitir DNS (necesario)
    - toEndpoints:
      - matchLabels:
          "k8s:k8s-app": "kube-dns"
          "k8s:io.kubernetes.pod.namespace": "kube-system"
      toPorts:
      - ports:
        - port: "53"
          protocol: UDP
    # Y permitir cualquier otra cosa EXCEPTO kube-system
    # (Esto es complejo. Un 'default-deny' en Egress es más fácil)
```

*Nota de la Solución: Esta práctica es avanzada y compleja de definir correctamente sin romper el clúster. Un ejemplo más simple es:*

```yaml
# policy-06-clusterwide-deny-safer.yaml
# Denegar que el pod 'client' (tier=0) hable con el API server
# (Asumiendo que el API server tiene la label 'k8s-app=kube-apiserver')
apiVersion: "cilium.io/v2"
kind: CiliumClusterwideNetworkPolicy
metadata:
  name: "deny-client-to-apiserver"
spec:
  endpointSelector:
    matchLabels:
      "k8s:app": "kube-apiserver"
      "k8s:io.kubernetes.pod.namespace": "kube-system"
  ingress:
  - fromEndpoints:
    # Denegar desde 'client'
    - matchLabels:
        app: client
        "k8s:io.kubernetes.pod.namespace": "cilium-labs"
    # Esta sintaxis no existe (denegar desde).
    # La forma correcta es:
    # "Permitir desde CUALQUIERA EXCEPTO client"
    # (Lo que es demasiado complejo para esta práctica)

    # --- Solución Realista ---
    # Apliquemos una política de Egress a 'client'
    # que le prohíba hablar con el 'kubernetes' service.
    # (Usamos una política normal, no ClusterWide, para esto)
    
    apiVersion: "cilium.io/v2"
    kind: CiliumNetworkPolicy
    metadata:
      name: "deny-client-egress-to-apiserver"
      namespace: cilium-labs
    spec:
      endpointSelector:
        matchLabels:
          app: client
      egress:
      - toEntities:
        - "world" # Permitir salida al mundo (ej. Práctica 8)
      # PERO... no añadimos "cluster" o "kube-apiserver"
      # Si el 'default' es 'deny', esto fallará.
      
      # (La práctica CCNP es difícil de demostrar sin un setup complejo)
```

</details>

-----

### Práctica 13: Habilitar Cilium Service Mesh (Sin Sidecar)

**Objetivo:** Habilitar el modo Service Mesh de Cilium para obtener métricas L7 avanzadas sin inyectar sidecars (como Istio).

#### Pasos a seguir

1.  Asegurarse de que la instalación de Cilium soporta Service Mesh (generalmente requiere `enable-servicemesh-beta=true` o similar durante el `cilium install` o `upgrade`).
2.  Anotar el namespace `cilium-labs` para que Cilium lo gestione.
3.  (Opcional) Habilitar L7 Ingress/Gateway.
4.  Reiniciar los pods del namespace para que Cilium intercepte el tráfico.

#### Solución

<details>
<summary>Ver Solución</summary>

```bash
# 1. Actualizar Cilium para habilitar Service Mesh (si no se hizo)
# NOTA: Esto puede causar disrupción.
cilium upgrade --set serviceMesh.enabled=true

# (Esperar a que 'cilium status' vuelva a OK)

# 2. Anotar el namespace
kubectl annotate ns cilium-labs cilium.io/service-mesh-enabled=true

# 3. Reiniciar los pods para que Cilium aplique la configuración
kubectl rollout restart deployment -n cilium-labs frontend
kubectl rollout restart deployment -n cilium-labs backend
# (El pod 'client' también debe reiniciarse)
kubectl delete pod -n cilium-labs client && kubectl apply -f labs-template.yaml

# 4. Verificar
# (No hay salida directa, pero ahora podemos hacer Prácticas 14 y 15)
```

</details>

-----

### Práctica 14: Observabilidad L7 (Service Mesh)

**Objetivo:** Con Service Mesh habilitado, obtener métricas L7 (latencia, RPS, códigos 5xx) usando Hubble.

#### Pasos a seguir

1.  Abre Hubble UI.
2.  Genera tráfico (Práctica 10 y 11).
3.  Selecciona el servicio `backend-svc` en Hubble.
4.  En el panel, busca la pestaña de "Service Mesh" o "Metrics".
5.  Observa las latencias (P50, P90, P99), tasa de errores y peticiones por segundo (RPS).

#### Solución

<details>
<summary>Ver Solución</summary>

```bash
# Esta práctica es 100% visual en la UI de Hubble.

# 1. Abre http://localhost:12000
# 2. Genera tráfico (en bucle para ver métricas)
FRONTEND_POD=$(kubectl get pods -n cilium-labs -l app=frontend -o jsonpath='{.items[0].metadata.name}')
while true; do
    kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl -s -o /dev/null http://backend-svc
    kubectl exec -it -n cilium-labs $FRONTEND_POD -- curl -s -o /dev/null -X POST http://backend-svc
    sleep 0.5
done

# 3. Observa Hubble.
# (Verás métricas detalladas de HTTP que no estaban disponibles antes,
# como latencias de P90+, separadas por método y path).
```

</details>

-----

### Práctica 15: Seguridad Service Mesh (mTLS)

**Objetivo:** Usar Cilium Service Mesh para forzar la encriptación mTLS (mutual TLS) entre `frontend` y `backend` sin cambiar el código de la aplicación.

#### Pasos a seguir

1.  Asegurarse de que Service Mesh (Práctica 13) esté activo.
2.  Asegurarse de que Cilium tiene la gestión de certificados habilitada (o instalar `cert-manager`).
3.  Crear una `CiliumNetworkPolicy` (o modificar la existente) para `backend`.
4.  Añadir la sección `auth` (autenticación) al `ingress`.
5.  Especificar `mode: "required"` y `type: "spire"` (o el que use Cilium).
6.  Aplica la política.
7.  Verifica: El tráfico (Práctica 14) sigue fluyendo, pero si inspeccionas el tráfico a nivel de nodo (con `tcpdump`), estará encriptado.

#### Solución

<details>
<summary>Ver Solución</summary>

```yaml
# Modificamos policy-03-frontend-to-backend.yaml
# (Asumiendo que los certificados se gestionan automáticamente)

apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "allow-frontend-to-backend-mtls"
  namespace: cilium-labs
spec:
  endpointSelector:
    matchLabels:
      app: backend
  ingress:
  - fromEndpoints:
    - matchLabels:
        app: frontend
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
      rules:
        http:
        - method: "GET"
          path: "/"
        - method: "POST" # Permitamos POST para ver qué pasa
          path: "/"
    # Añadimos la sección de autenticación mTLS
    auth:
      mode: "required" # Requiere mTLS
```

```bash
# 3. Aplicar la política
kubectl apply -f policy-03-frontend-to-backend-mtls.yaml

# 4. Verificar
# El tráfico de 'frontend' a 'backend' ahora debe usar mTLS.
# Si otro pod (ej. 'client') intenta acceder sin mTLS (y sin política),
# será rechazado a nivel de autenticación (no solo de red).

# 5. Probar desde 'client' (sin mTLS)
kubectl exec -it -n cilium-labs client -- curl http://backend-svc
# Expected: Debería fallar, "connection reset by peer" o similar,
# porque 'client' no presenta un certificado SPIFFE válido.
```
</details>

-----

(extra) La práctica es para securizar con Cilium Network Policy la comunicación entre `frontend` y `backend`, evitando que `hacker` se conecte al `backend`.

- Preparamos el entorno para crear las **Network Policy**:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cilium-test
---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
  namespace: cilium-test
spec:
  ports:
  - port: 80
  selector:
    app: backend
---
apiVersion: v1
kind: Pod
metadata:
  name: backend
  namespace: cilium-test
  labels:
    app: backend
spec:
  containers:
  - name: nginx
    image: nginx
---
apiVersion: v1
kind: Pod
metadata:
  name: frontend
  namespace: cilium-test
  labels:
    app: frontend
spec:
  containers:
  - name: curl
    image: curlimages/curl
    command: ["sleep", "3600"]
---
apiVersion: v1
kind: Pod
metadata:
  name: hacker
  namespace: cilium-test
  labels:
    app: hacker
spec:
  containers:
  - name: curl
    image: curlimages/curl
    command: ["sleep", "3600"]
```

- Aplicamos la plantilla anterior:

```yaml
kubectl apply -f <fichero-de-la-plantilla-anterior>.yaml
```

<details>
<summary>Ver Solución</summary>

1) Ahora comprobamos la conexión entre `frontend` y `backend` de la siguiente manera:

```yaml
kubectl exec -t -n cilium-test frontend -- curl -s backend-svc/
```

2) Comprobemos que el `hacker` también se conecta:

```yaml
kubectl exec -t -n cilium-test hacker -- curl -s backend-svc/
```

3) La **Cilium Network Policy** para evitar que el `hacker` nos pueda atacar:

```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "require-for-backend"
  namespace: cilium-test
spec:
  # 1. Selecciona el pod 'backend'
  endpointSelector:
    matchLabels:
      app: backend
  # 2. Define la regla de entrada
  ingress:
  - fromEndpoints:
    # 3. Solo permite pods con la etiqueta 'app: frontend'
    - matchLabels:
        app: frontend
```

4) Aplicamos la **Cilium Netwrok Policy**

```yaml
kubectl apply -f <fichero-de-la-politica-ciliun>.yaml
```

5) Volvemos a revisar que `hacker` no nos puede atacar:

```yaml
kubectl exec -t -n cilium-test hacker -- curl -s backend-svc/
```

6) Y para terminar comprobamos que `frontend` y `backend` se pueden comunicar:

```yaml
kubectl exec -t -n cilium-test frontend -- curl -s backend-svc/
```

7) Basado en la documentación, modifica el **Cilium Network Policy** para que `frontend` no pueda hacer ping a `backend`.

</details>