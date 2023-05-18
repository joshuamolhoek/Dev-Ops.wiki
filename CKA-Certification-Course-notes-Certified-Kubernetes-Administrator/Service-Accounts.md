How to create a Service Account

kubectl create serviceaccount dashboard-sa

kubectl get serviceaccount

kubectl describe serviceaccount dashboard-sa

kubectl describe secret dashboard0sa0token-kbbdm

curl https://192.168.56.70:6443/api -insecure

--header "Authorization: Bearer <key generated>"

kubectl get serviceaccount

default is always created automatically

example below

pod-definition.yml

apiVersion: v1
kind:
metadata:
  name: my-kubernetes-dashboard
spec:
 containers:
   - name: my-kubernetes-dashboard
     image: my-kubernetes-dashboard

kubectl describe pod my-kubernetes-dashboard

kubectl exec -it my-kubernetes-dashboard --ls /var/run/secrets/kubernetes.io/serviceaccount

how to view the token

kubectl exec -it my-kubernetes-dashboard cat /var/run/secrets/kubernetes.io/serviceaccount/token

kubectl describe pod my-kubernetes-dashboard

