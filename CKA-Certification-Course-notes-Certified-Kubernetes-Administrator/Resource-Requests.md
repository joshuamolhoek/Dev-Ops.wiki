Example of what Resource Requests would look like in a file

apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
  labels:
    name: simple-webapp-color
spec:
  containers:
  - name: simple-webapp-color
    image: simple-webapp-color
    ports:
      - containerPort: 8080
    resources:
      requests:
        memory: "1Gi"
        cpu: 1


resource - CPU

1 AWS vCPU

1 GCP Core

1 Azure Core

1 Hyperthread

Instead of using the stand Gigabyte(1 G), Megabyte(1 M), or Kilobyte(1 K) you will instead use

Gibibyte(1 Gi), Mebibyte(1 Mi), or Kibibyte(1 Ki)

by default Kubernetes sets a max on the resources that will be used, look below for an example on how you would change the resources from the default

apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp-color
  labels:
    name: simple-webapp-color
spec:
  containers:
  - name: simple-webapp-color
    image: simple-webapp-color
    ports:
      - containerPort: 8080
    resources:
      requests:
        memory: "1Gi"
        cpu: 1
      limits:
        memory: "2Gi"
        cpu: 2

More examples as follows

apiVersion: v1
kind: LimitRange
metadata:
  name: mem-limit-range
spec:
  limits:
  - default:
      memory: 512Mi
    defaultRequest:
      memory: 256Mi
    type: Container

apiVersion: v1
kind: LimitRange
metadata:
  name: cpu-limit-range
spec:
  limits:
  - default:
      cpu: 1
    defaultRequest:
      cpu: 0.5
    type: Container

if there is any other questions go to the kubernetes reference page

https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource 


