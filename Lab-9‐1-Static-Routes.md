To setup static routes you use the ip route command in cisco, or use the route command in linux.
You will need to know the network address of the of the destination network and the ip address associated with the interface the traffic will be sent through.

## Example
This will be an example command to setup a static route between two routers

Router A: 
Network: 192.168.1.0
Address used for forwarding: 10.10.20.2

Router B:
Network: 192.168.2.0
Address used for forwarding: 10.10.10.2

Router A commands:
`enable` to enable the router
`conf t` to enter the configuration terminal
`ip route 192.168.2.0 255.255.255.0 10.20.20.2`

Router B commands:
`enable` to enable the router
`conf t` to enter the configuration terminal
`ip route 192.168.1.0 255.255.255.0 10.20.10.2`


