# !Bienvenido a la Práctica de Cilium Network Policy!

La práctica es para securizar con Cilium Network Policy la comunicación entre `frontend` y `backend`, evitando que `hacker` se conecte al `backend`.

1) Preparamos el entorno para crear las **Network Policy**:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: cilium-mtls-test
---
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
  namespace: cilium-mtls-test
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
  namespace: cilium-mtls-test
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
  namespace: cilium-mtls-test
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
  namespace: cilium-mtls-test
  labels:
    app: hacker
spec:
  containers:
  - name: curl
    image: curlimages/curl
    command: ["sleep", "3600"]
```

2) 