Networking Model

Every POD should have and IP Address

Every POD should be able to communicate with every other POD in the same node

Every POD should be able to communicate with every other POD on other nodes without NAT

ip link add v-net-0 type bridge

ip link set dev v-net-0 up

ip addr add 192.168.15.5/24 dev v-net-0

ip link add veth-red type veth peer name veth-red-br

ip link set veth-red netns red

ip -n red addr add 192.168.15.1 dev veth-red

ip -n red link set veth-red up

ip link set veth-red-br master v-net-0

ip netns exec blue ip route add 192.168.1.0/24 via 192.168.15.5

iptables -t nat -A POSTROUTING -s 192.168.15.0/24 -j MASQUERADE

