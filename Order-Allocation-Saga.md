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

![Orchestration_Saga](https://user-images.githubusercontent.com/34475545/209434481-22e0effa-3668-43fc-ac1b-d04f11a9b6de.png)
## Saga Execution Coordinator

We (will) implement the execution coordinator using Spring State Machine with:
* **Events **- VALIDATE_ORDER, VALIDATION_PASSED, VALIDATION_FAILED,
  ALLOCATION_SUCCESS, ALLOCATION_NO_INVENTORY, ALLOCATION_FAILED,
  BEER_ORDER_PICKED_UP, CANCEL_ORDER
* **States **- NEW, VALIDATED, VALIDATION_EXCEPTION, ALLOCATED, ALLOCATION_ERROR,
  PENDING_INVENTORY,PICKED_UP, DELIVERED, DELIVERY_EXCEPTION, CANCELED