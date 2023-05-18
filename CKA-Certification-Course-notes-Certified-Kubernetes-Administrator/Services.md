once you enter your service-definition.yml file make sure it looks something like this

apiVersion: v1
kind: Service
metadata:
    name: myapp-service

spec:
    type: NodePort
    ports:
     - targetPort: 80
       port: 80
       nodePort: 30008
    selector:
       app: myapp
       type: front-end




how to create a service 

kubectl create -f service-definition.yml

how to see the service created 

kubectl get services

then use the command to access the web server

curl http://192.168.1.2:30008

Common commands

kubectl get service

kubectl describe service

