# 🛒 Project: GoMart — Mini Mart Management System

## 🎯 Overview

A small mart management backend that handles:
- Product inventory
- Orders and billing
- Stock notifications
- Caching and async updates

## 🧩 Core Components
#### 1. Product (HTTP/gRPC + Postgres + Redis)

- Manage products (CRUD)
- Store product info in Postgres
- Cache frequently accessed products in Redis
- Provide REST endpoints for:

```
GET /products (list products, supports pagination)
GET /products/{id}
POST /products
PATCH /products/{id}
DELETE /products/{id}
```
When stock is low, publish a message to RabbitMQ (low_stock_queue).

#### 2. Order Service (HTTP/gRPC + Postgres + RabbitMQ)

- Handles creation of customer orders
- Deducts stock (via gRPC to Product Service)
- Persists order details in Postgres
- Publishes “OrderCreated” events to RabbitMQ
- gRPC Endpoints:

```
CreateOrder(customer_id, items[]) → OrderResponse
GetOrder(id) → Order
```

#### 3. Notification Service (RabbitMQ Consumer + Redis)

- Listens to `low_stock_queue` and `order_created_queue`
- Stores notifications in Redis (for fast dashboard retrieval)
- Sends email and push notification


## 🗄️ Schema

##### **products**
Stores information about available products in the mart:

| column       | type          | constraints            | description            |
| ------------ | ------------- | ---------------------- | ---------------------- |
| `id`         | SERIAL        | PRIMARY KEY            | Unique product ID      |
| `name`       | TEXT          | NOT NULL               | Product name           |
| `price`      | NUMERIC(10,2) | NOT NULL               | Product price per unit |
| `stock`      | INTEGER       | NOT NULL DEFAULT 0     | Current stock quantity |
| `updated_at` | TIMESTAMP     | NOT NULL DEFAULT NOW() | Last updated timestamp |


##### **orders**

Stores customer orders placed in the mart.

| column          | type          | constraints            | description              |
| --------------- | ------------- | ---------------------- | ------------------------ |
| `id`            | SERIAL        | PRIMARY KEY            | Unique order ID          |
| `customer_name` | TEXT          | NOT NULL               | Name of the customer     |
| `total_price`   | NUMERIC(10,2) | NOT NULL               | Total price of the order |
| `created_at`    | TIMESTAMP     | NOT NULL DEFAULT NOW() | Order creation time      |

##### **order_items**

Stores the list of products included in each order.

| column              | type          | constraints                                      | description                        |
| ------------------- | ------------- | ------------------------------------------------ | ---------------------------------- |
| `id`                | SERIAL        | PRIMARY KEY                                      | Unique order item ID               |
| `order_id`          | INTEGER       | NOT NULL REFERENCES orders(id) ON DELETE CASCADE | Link to the order                  |
| `product_id`        | INTEGER       | NOT NULL REFERENCES products(id)                 | Link to the product                |
| `quantity`          | INTEGER       | NOT NULL                                         | Quantity of the product ordered    |
| `price_at_purchase` | NUMERIC(10,2) | NOT NULL                                         | Product price at the time of order |

##### **notifications**

Stores system notifications such as low-stock alerts or new orders.

| column       | type      | constraints            | description                                            |
| ------------ | --------- | ---------------------- | ------------------------------------------------------ |
| `id`         | SERIAL    | PRIMARY KEY            | Unique notification ID                                 |
| `type`       | TEXT      | NOT NULL               | Notification type (`LOW_STOCK`, `ORDER_CREATED`, etc.) |
| `message`    | TEXT      | NOT NULL               | Notification message                                   |
| `created_at` | TIMESTAMP | NOT NULL DEFAULT NOW() | Timestamp of notification creation                     |

##### **diagram**

```
+----------------------+
|      products        |
+----------------------+
| id SERIAL PK         |
| name TEXT            |
| price NUMERIC(10,2)  |
| stock INTEGER         |
| updated_at TIMESTAMP |
+----------------------+
           |
           | 1 ────< (many)
           |
           v
+----------------------+
|     order_items      |
+----------------------+
| id SERIAL PK         |
| order_id INT FK ----┐
| product_id INT FK --┘---> products.id
| quantity INT         |
| price_at_purchase NUMERIC(10,2) |
+----------------------+
           ^
           | (many) >─── 1
           |
+----------------------+
|       orders         |
+----------------------+
| id SERIAL PK         |
| customer_name TEXT   |
| total_price NUMERIC(10,2) |
| created_at TIMESTAMP |
+----------------------+

+----------------------+
|    notifications     |
+----------------------+
| id SERIAL PK         |
| type TEXT            |
| message TEXT         |
| created_at TIMESTAMP |
+----------------------+
```