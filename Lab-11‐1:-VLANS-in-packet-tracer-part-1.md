To create VLANS on a switch you will need to edit the VLAN database of the switch. You can add VLANS do the database using a VLAN number and a VLAN name. In the config-terminal of a router enter `vlan 10` then `name Sales` then `exit`

To configure an access port you can use the dropdown or in global configuration mode of the terminal enter the interface you would like to use. `interface fa0/1' for example. Configure the port as an access port `switchport mode access` the set the vlan `switchport access vlan 10
'. 

To configure a trunk port, in global confiruation, enter 'interface fa0/2' to select the interface. Then configure the interface as trunk `switchport mode trunk`. To allows VLANS on the interface enter `switchport trunk allowed vlan add 10,20,30`

