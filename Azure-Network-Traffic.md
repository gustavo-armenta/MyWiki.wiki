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