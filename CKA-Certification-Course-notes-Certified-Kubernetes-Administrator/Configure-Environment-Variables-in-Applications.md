docker run -e APP_COLOR=pink simple-webapp-color

the imperative way

kubectl create configmap

kubectl create configmap \ app-config --from-literal=APP_COLOR=blue \ --from -literal=APP_MOD=prod

kubectl create configmap

<config-name> --from-file=<path-to-file>

kubectl create configmap \ app-config --from-file=app_config.properties

the declarative way

kubectl create -f

in the config.yaml file the config should look as follows

apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_COLOR: blue
  APP_MODE: prod

kubect; create -f config-map.yaml

what it should look like in a pod

pod-definition.yaml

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
    envFrom:
      - configMapRef:
            name: app-config

How to see how many configmaps there are

kubectl describe configmaps

The following command is an example of how to create a new webapp

kubectl create configmap webapp-config-map --from-literal=APP_COLOR=darkblue --from-literal=APP_OTHER=disregard

