# Introduction
Discussing about the architecture, active active deployments are useful in case you want to shift your incoming traffic to 2 different regions. It can be based on the Geo-location or the latency, etc. 

## Module
This has 3 modules, *compute*, *network* and *region*.

![image](https://github.com/user-attachments/assets/3e819664-b85c-4cc0-ad7a-eb0d97bcbcca)

### Compute

![image](https://github.com/user-attachments/assets/e8da7140-0c0d-4079-a125-607eb3fd3a4e)

The ***compute*** module is responsible for creating the instances on the basis of availability zones. This means that this module creates 3 instances. Additionally it also installs nginx on the instances so that port 80 is reachable

### Networking

![image](https://github.com/user-attachments/assets/f3744078-e2c9-4d24-a107-f69d7d1e2508)

The **network** module is probably the biggest module which contains the sub modules as shown in the screenshot. The idea of this module is to abstract the creation of the network related things of one AZ which will be duplicated moving forward

### Region

![image](https://github.com/user-attachments/assets/abe6a7c5-62f3-4f40-953c-1c941f501047)

The ***region*** module works to implement the idea of one AZ into one region, by duplicating an AZ, adding internet gateways, route tables, security groups and load balancers

### `main.tf`

The `main.tf` file in the root of the folder multiplies one region into 2, adding route53 and attaching the load balancers based on the weight