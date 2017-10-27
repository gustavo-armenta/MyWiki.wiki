# Client in corp network
* Proxy
  * Public IP
    * Service (Storage, SQL, etc)
    * Load Balancer
    * Virtual Machine
* Express Route
  * Virtual Network Subnet
    * Private IP
      * Load Balancer
      * Virtual Machine
  * Public Peering
    * Virtual Network Service Endpoint
      * Service (Storage, SQL, etc)

# Client in virtual network subnet
* Private IP in same virtual network, same subnet
* Private IP in same virtual network, different subnet
* Peering
  * Private IP in different virtual network, same region
* VNet-to-VNet connection
  * Private IP in a virtual network in different region
* Private IP in different subscription, different virtual network
* Public IP of Service (Storage, SQL, etc)
* Virtual Network Service Endpoint of Service (Storage, SQL, etc)
