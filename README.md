# Pickushop
Project: Online Pickup Delivery service app for potenctial users who handle collection, packaging and delivery of online orders. 

## Business Objective
Optimize and digitize the process of collecting, shipping, and delivering merchandise to customers’ homes through a mobile-first web platform, replacing the current manual management model that relies on confirmation calls and notebooks to organize orders; with the goal of reducing operational times by 20% and allowing for a 6-month transition period.

## Scope
### In
1. Order Organization: Management of incoming orders that are assigned to the branch previously designated by the customer in the shopping app.
2. Picking with UPC Scanning: Validation of merchandise picking during the order fulfillment stage at the store.
3. Substitute Management: Automatic generation of substitutes when a product requested in an order is out of stock at the branch. The substitutes have characteristics very similar to those of the original product.

### Out
1. Customer-Warehouse Purchasing System: The e-commerce app already handles the management of customer purchases and orders.
2. Payment Systems: Payment processing for customer orders is handled within the e-commerce app.
3. Customer Interaction: The e-commerce application handles all necessary customer interactions.
4. Maps and Route Planning: External tools are available for estimating and planning routes that connect the branch to the customer's address.

## Potential Users
1. Control Administrators (order management in the Delivery Department of each branch): Users responsible for assigning and tracking incoming orders.
2. Pickers: Users responsible for picking merchandise to fulfill orders.
3. Drivers: Users responsible for transporting and delivering orders to the customer’s home.

## Business Requirements
1. BR-01. The system must ensure that each user works exclusively with the orders and inventory of the branch to which they are assigned.
2. BR-02. The system must allow for the reliable and traceable recording of the retrieval of each item during the picking process.
3. BR-03. The system must automatically suggest substitute products with similar characteristics when an item is out of stock at the branch.
4. BR-04. The system must track the status of each order throughout its lifecycle.
5. BR-05. The system must allow orders to be assigned and reassigned among pickers and drivers within the same branch.
6. BR-06. The system must track operational actions.
7. BR-07. The system must allow incidents to be logged during picking and delivery.
8. BR-08. The system must allow for verifiable confirmation of delivery to the customer.

![Use Cases diagram](docs/images/use-cases.png)




