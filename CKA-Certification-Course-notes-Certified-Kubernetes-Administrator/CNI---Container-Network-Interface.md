the steps to create a Network Namespace

1. Create Network Namespace

2. Create Bridge Network/Interface

3. Create VETH Pairs (pipe, Virtual Cable)

4. Attach vEth to Namespace

5. Attach Other vEth to Bridge

6. Assign IP Addresses

7. Bring the interfaces up

8. Enable NAT - IP Masquerade

The steps to setup docker networking

1. Create Network Namespace

2. Create Bridge Network/Interface

3. Create VETH Pairs (Pipe, Virtual Cable)

4. Attach vEth to Namespace

5. Attach Other vEth to bridge

6. Assign IP Addresses

7. Bring the interfaces up

8. Enable NAT - IP Masquerade

use the following command to allow for the automation of the steps 2-8 as listed above

bridge add 2e34dcf34 /var/run/netns/2e34dcf34

now once you input step one and add this command it will automatically reach out through the bridge and pull the required information

there are alot of different services that allow CNI, RKT, Mesos, Kubernetes, weaveworks, flannel, cilium, vmware nsx, However docker uses their own type of CNI called CNM Container Network Model it is the same in theory but very different in setup

you can still use CNI in docker you just have to set it up manually look below for setup

docker run --network=none nginx

bridge add 2e34dcf34 /var/run/netns/2e34dcf34

COMMANDS

ip link

ip addr

ip addr add 192.168.1.10/24 dev eth0

ip route

ip route add 192.168.1.0/24 via 192.168.2.1

cat /proc/sys/net/ipv4/ip_forward

1

arp

netstat -plnt

route



