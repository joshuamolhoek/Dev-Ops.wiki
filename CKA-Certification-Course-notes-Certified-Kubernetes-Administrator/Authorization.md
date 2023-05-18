The following are the different types of authorization modes

NODE

ABAC

RBAC - Role Based Access Control

WEBHOOK

AlwaysAllow

AlwaysDeny

you can set the mode by modifying the Kube-apiserver file

--authorization-mode=AlwaysAllow \\

it is set to AlwaysAllow by default

when adding multiple rules look below

--authorization-mode=Node,RBAC,Webhook \\

how to create a RBAC

developer-role.yaml

apiVersion: rbac.authorization.k8's.io/v1

Kind: Role

metadata:
  
  name: developer

rules:

- apiGroups: [""]

  resources: ["pods"]

  verbs: ["list", "get", "create", "update", "delete"]

then create the rule using the following command

kubectl create -f developer-role.yaml

then create the rule binding file look below for an example

apiVersion: rbac.authorization.k8s.io/v1

kind: RoleBinding

metadata:

  name: devuser-developer-binding

subjects:

- kind: User

  name: dev-user

  apiGroup: rbac.authorization.k8s.io

roleRef:

  kind: Role

  name: developer

  apiGroup: rbac.authorization.k8s.io

then create it using the following command

kubectl create -f devuser-developer-binding.yaml

kubectl get rols

kubectl get rolebindings

kubectl describe role developer

kubectl describe rolebinding devuser-developer-binding

how to confim or check if you have the roles needed to modify certain nodes etc.

kubectl auth can-i create deployments

kubectl auth can-i delete nodes

kubectl auth can-i create deployments --as dev-user

kubectl auth can-i create pods --as dev-user

kubectl auth can-i create pods --as dev-user --namespace test

Resource names - simple add it to the developer-role.yaml 

apiVersion; rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "create", "update"]
  resourceNames: ["blue", "orange"]

USEFUL COMMANDS

kubectl describe role kube-proxy -n kube-system

kubectl describe role -n kube-system kube-proxy

kubectl describe rolebinding kube-proxy -n kube-system

kubectl get pods --as dev-user

kubectl create role developer --namespace=default --verb=list,create,delete --resource=pods

kubectl create rolebinding dev-user-binding --namespace=default --role=developer --user=dev-user

