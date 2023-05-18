docker login private-registry.io

docker run private-registry.io/apps/internal-app

kubectl create secret docker-registry regcred \

--docker-service= private-registry.io

--docker-username=registry-user

--docker-password=registry-password

--docker-email= registry-user@org.com

an example of it in a file looks like below

apiVersion: v1

kind: Pod

metadata: 

  name: nginx-pod

spec:

  containers:

  - name: nginx

    image: private-registry.io/apps/internal-app

  imagePullSecrets:
  
  - name: regcred

USEFUL COMMANDS

how to create a new secret object with the credentials required to access the registry

name: private-reg-cred

username: dock_user

password: dock_password

server: myprivateregistry.com:5000

email: dock_user@myprivateregistry.com

kubectl create secret docker-registry private-reg-cred --docker-username=dock_user --docker-password=dock_password --docker-server=myprivateregistry.com:5000 --docker-email=dock_user@myprivateregistry.com
