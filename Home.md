# !Bienvenido a la Práctica de Cilium Network Policy!

La práctica es para securizar con Cilium Network Policy la comunicación entre `frontend` y `backend`, evitando que `hacker` se conecte al `backend`.

1) Preparamos el entorno para crear las **Network Policy**:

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

2) Ahora comprobamos la conexión entre `frontend` y `backend` de la siguiente manera:

```yaml
kubectl exec -t -n cilium-test frontend -- curl -s backend-svc/
```

3) Comprobemos que el `hacker` también se conecta:

```yaml
kubectl exec -t -n cilium-test hacker -- curl -s backend-svc/
```

4) La **Cilium Network Policy** para evitar que el `hacker` nos pueda atacar:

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

|-> [Documentación](https://docs.cilium.io/en/stable/security/policy/#network-policy)