Getting started

docker run --network none nginx

docker run --network none nginx

docker run --network host nginx

docker run nginx

docker network ls

ip link

ip link add docker0 type bridge

ip addr

docker run nginx

ip netns

docker inspect <name>

ip netns

when networking in docker the container is the namespace

ip link

ip -n <name> link

ip -n <name> addr

interface numbers are used to demonstrate pairs it will look something like this

if1 - if2

if3 - if 4

and so on

it will always be an even number and a odd number

docker run nginx

docker run -p 8080:80 nginx

now everyone outside the internal network will be able to reach the webpage

iptables \

-t nat \

-A PREROUTING \

-j DNAT \

--dport 8080 \

--to-destination 80

iptables \

-t nat \

-A DOCKER \

-j DNAT \

--dport 8080 \

--to-destination 172.17.0.3:80

iptables -nvL -t nat

