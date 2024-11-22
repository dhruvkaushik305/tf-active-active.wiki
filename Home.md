Hi there, this is the wiki for **tf-active-active** 

Discussing about the architecture, active active deployments are useful in case you want to shift your incoming traffic to 2 different regions. It can be based on the geoloaction or the latency, etc. 

This has 3 modules, *compute*, *network* and *region*.

The ***compute*** module contains the logic for creating the instances provided the network interface id's that they have to be attached to. Additionally they also require availability zone and AMI id to be specified. Its `main.tf` is written to loop over each network interface id and create an instance for it.

The ***network*** module has its own sub modules for better organisation. It has sub modules for an internet gateway, load balancers, nat_gateways, network_interfaces, security_groups and subnets.
They are combined by the `main.tf` of the networking module. The idea is to abstract the creation of all the network related things of one AZ which can be duplicated moving forward

The ***region*** module works to implement the idea of one AZ into one region, by duplicating an AZ, adding an internet gateway and load balancers

The `main.tf` file in the root of the folder multiplies one region into 2 and also adding a route53 with it.

All these modules work together by sending appropriate outputs that another module can use. The routing has been configured in the networking module itself in respective sub modules. These are the routes that are considered as of now
- Internet to the Internet Gateway
- Internet Gateway to the NAT Gateway
- Public subnet to the web and app subnets