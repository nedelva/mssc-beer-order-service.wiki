# Order Allocation Saga

The order allocation is the business process of _assigning inventory to an order_. 

## Order Allocation Steps
Primarily, an order allocation consists of the following steps:
* Validate Order
* Allocate Inventory
* Update Order with result of Allocation
* Order Delivered

## Order Allocation Steps in Beer Services
In the Beer Services the above steps translate into:
* **Validate Order** - Call Beer Service, validate beers ordered
* **Allocate Inventory** - Inventory Service Checks for Available Inventory
* **Update Order with Result of Allocation** - Receive Allocation Action
* **Order Delivered** - Gone from system

## Order Cancelation
A key feature of this process is the possibility to perform an _order cancelation at any time until delivery_.
Order Cancelation steps:
* Update Order Status to Canceled
* If Allocated, Release Inventory

## Orchestration Saga
* We need an Saga Coordinator for Order Allocation, that
* Will sequence steps of Microservices to perform Order Allocation, and
* Will accommodate ‘happy path’ of Order Allocation,
* Will apply compensating actions if there are errors, and
* Handle Order Cancelation

