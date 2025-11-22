# azure-network
learning Azure Networking Step by Step.
Create a Resource group.

#Create a CoreServices Virtual Network with 4 Subnets.

1st Virtual Newtwork:
Name: CoreServicesVnet 
Private IP address: 10.10.0.0/16

Subnet 1: 
Name: GatewaySubnet
Private IP address: 10.10.0.0/27

Subent 2: 
Name: SharedServicesSubnet
Private IP address: 10.10.10.0/24

Subnet 3:
Name: DatabaseSubnet
Private IP address: 10.10.20.0/24

Subnet 4:
Name: PublicWebServicesSbunet
Private IP address: 10.10.30.0/24

##Create Manufacturing Services Virtual network with 4 Subnets.

2nd Virtual Network:
Name: ManufacturingVnet
Private IP Address: 10.20.0.0/16

Subnet 1:
Name: ManufacturingSystemSubnet
Private IP Address: 10.20.0.0/27

Subnet 2: 
Name:SensorSubnet1
Private IP Address: 10.20.10.0/24

Subnet 3: 
Name: SensorSystem2
Private IP Address: 10.20.20.0/24

Subnet 4: 
Name: SensorSystem3
Private IP Address: 10.20.30.0/24
