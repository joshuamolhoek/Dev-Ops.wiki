docker run ubuntu

docker ps

docker ps -a

docker run ubuntu sleep 5

docker run ubuntu-sleeper sleep 10

docker run ubuntu-sleeper 10

in order to get this outcome to happen everytime you run it you would have to create your own ubuntu image and put in the proper parameters in json format or define it properly look below for the examples

FROM Ubuntu

CMD sleep 5

CMD command param1   CMD sleep 5

CMD ["command", "param1"]    CMD ["sleep", "5"]  

Or

FROM Ubuntu

ENTRYPOINT ["sleep"]

CMD ["5"]

you can also override this command on startup by running the following command

docker run --entrypoint sleep2.0 ubuntu-sleeper 10

make sure that you separate the command and parameter other wise it wont work look below for an example of what NOT to do

CMD ["sleep 5"]

example of a file with the sleep command

apiVersion: v1
kind: Pod
metadata:
 name: ububtu-sleeper-pod
spec:
 containers:
   - name: ubuntu-sleeper
     image: ubuntu-sleeper
     command:["sleep2.0"]
     args: ["10"]










