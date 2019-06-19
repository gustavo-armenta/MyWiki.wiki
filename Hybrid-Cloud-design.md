# Akamai
#### Caching
Cache most visited pages
#### Load Balancer
* inject cookies and request headers
* proxy based on request path and cookie value to ARR or azure AppGateway

# On-Premise
### DMZ network
#### Global Traffic Manager (GTM)
DNS service to route active-active or active-passive between datacenters
#### Palo Alto Firewall
Allow outbound https traffic
Allow outbound sql traffic to a subset of endpoints
Allow inbound https traffic to a subset of endpoints
#### Microsoft Application Request Routing (ARR)
Proxy based on request path to a specific backend service endpoint
#### NGINX SSL offloading
Configured in active-active datacenter mode
Two VMs per datacenter
Servers listening on https://proxy.domain.com/{app-hostname}/{app-request-path} and passing the request to http://{app-hostname}/{app-request-path}
#### SQL Server Replication Distributor
Configured in active-passive datacenter mode
One VM running Publisher and Distributor per datacenter
Pushing data every 2 minutes through ExpressRoute to China East 2 azure SQL databases
It is configured active-passive, and it requires manual failover

### Corp network
#### Local Traffic Manager (LTM)
Load Balancer Pool to route traffic to a set of servers
Critical applications are partitioned on 4 LTM endpoints
#### Backend services
SOAP endpoints and REST endpoints. Some listening on https and some listening on http.
Applications are deployed in-place, one LTM instance at a time
#### SQL Server
Configured in active-passive datacenter mode
A hostname registered with one ip address per datacenter
2 VMs per datacenter, master-slave configuration with failover group to other datacenter
Only one VM is processing writes at all time
ScaleArc is used as sql load balancer

# Azure Region
## Subscription: Core Services
### Virtual Network
#### Subnet: Gateway (172.16.0.0/27)
It contains all the objects to enable connectivity between on-premise datacenter and azure

**ExpressRouteCircuit**
Provider: Shanghai Telecom Ethernet
Peering location: Shanghai
Location: China East 2
Bandwith: 200 Mbps
SKU: Premium
Connections:
|Name|Status|Connection Type|Peer|
|--|--|--|--|
|Ce2ExpRtConnection|Succeeded|ExpressRoute|Ce2-Dmz-EzpressRoute-Gateway|
|Cn2ExpRtConnection|Succeeded|ExpressRoute|Cn2-Dmz-EzpressRoute-Gateway|
Authorizations:
|Name|Provisioning State|Use Status|
|--|--|--|
|ce2-exprt-gw-con-auth|Succeeded|Available|
|cn2-exprt-gw-con-auth|Succeeded|Available|

Peerings: 
|Type|Status|Primary Subnet|Secondary Subnet|
|--|--|--|--|
|Azure Private|Provisioned|10.128.49.8/30|10.128.49.12/30|
|Azure Public|Not provisioned|
|Microsoft|Not provisioned|

**ExpressRouteConnection**
Virtual Network: Ce2-Dmz-Vnet
Virtual Network Gateway: Ce2-Dmz-EzpressRoute-Gateway (139.217.233.xxx)
Circuit: AzDCnPrd-CE2-ExpressRouteCircuit
Location: China East 2
Routing weight: 0

#### Subnet: AppGateway (192.168.0.0/27)
It contains all the objects to enable the public endpoints to route traffic to the internal application endpoints

**Application Gateway**
Subnet: Ce2-DMZ-Vnet/Ce2DmzAppGatewaySubnet
Frontend public ip address: 139.217.233.47 (appgw.chinaeast2.cloudapp.chinacloudapi.cn)
Tier: WAF
SKU size: Large
Instance count: 3
HTTP/2: Enabled
Firewall status: Enabled
Firewall mode: Prevention
Inspect request body: On
Max request body size: 128 KB
File upload limit: 100 MB
Rule set: OWASP 3.0
Backend pools:
|Name|Rules associated|Target|
|--|--|--|
|Ce2P1BackendPool|1|172.18.0.125|
|Ce2P2BackendPool|1|172.18.0.129|
 Http settings:
|Name|Port|Protocol|Cookie based affinity|Custom probe|Override host name|
|--|--|--|--|--|--|
|Ce2P1HttpSetting|80|HTTP|Enabled|Ce2P1Probe|app-p1.domain.com|
|Ce2P2HttpSetting|80|HTTP|Enabled|Ce2P2Probe|app-p2.domain.com|


## Subscription: Application
### Virtual Network
#### Subnet: Application (172.18.0.0/24)
It contains 3 service fabric clusters:
* P0 (172.18.0.120): deploy the app in a single machine cluster, upload JS and CSS assets to akamai
* P1 (172.18.0.125): deploy the app in a 5 machine cluster
* P2 (172.18.0.129): deploy the app in a 5 machine cluster

It contains a Virtual Machine Scale Set with 2 machines running Azure DevOps agent

#### Subnet: Cassandra (172.17.1.0/24)
It contains Cassandra, Search, and OpsCenter

### Managed Services
#### Container registry
SKU: Standard
Location: China East 2
#### Key vault
SKU: Standard
Location: China East 2
Keys: None
Secrets: passwords and certificates generated outside of azure
Certificates: none, I did not have permissions to generate company certificates
#### Service Bus namespace
Messaging Tier: Standard
Location: China East 2
#### SQL server
SQL Databases in Standard and Premium tiers
Location: China East 2