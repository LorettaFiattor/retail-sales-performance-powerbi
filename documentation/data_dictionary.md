# Data Dictionary

The Power BI model contains 13 data tables (including Calendar) and one dedicated measures table. `Orders` and `Order_item` form the core of the transactional model.

## Model Tables

| Table | Description |
|---|---|
| `Orders` | Order identifiers, transaction dates, customer, store and promotion references. |
| `Order_item` | Order line items, product references, quantities, prices and sales amounts. |
| `Customers` | Customer identifiers, cities and registration dates. |
| `Product` | Product identifiers, prices, category and supplier references. |
| `Category` | Product category identifiers and names. |
| `Supplier` | Supplier identifiers and countries. |
| `Store` | Store identifiers and cities. |
| `Promotion` | Promotional discounts and discount percentages. |
| `Payment` | Payment identifiers, order references and payment amounts. |
| `Shipment` | Shipment identifiers, order references and shipment statuses. |
| `Returns` | Return identifiers, order item references and refund amounts. |
| `Employee` | Employee identifiers, salaries and store references. |
| `Calendar` | Date attributes supporting monthly, quarterly and annual analysis. |
| `_Measures` | Centralized DAX measures supporting dashboard calculations. |

## Data Model

![Power BI data model](data_model.png)

The model connects orders to order items and related customer, store, promotion and calendar tables. Product, category and supplier relationships support product-level analysis. Payment, shipment, returns and employee tables provide additional business context; their presence does not imply that every field is used in the dashboard.
