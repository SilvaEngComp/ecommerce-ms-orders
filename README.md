# ecommerce-ms-orders

Order management microservice for the e-commerce application. This service owns the order lifecycle: it validates customers and products, persists orders and their items, handles payment updates, and publishes paid-order events for downstream services.

## What this service does

- Creates orders after checking the customer and each product with the Clients and Products services.
- Stores orders and order items in PostgreSQL.
- Accepts payment updates and payment-provider callbacks.
- On successful payment, retrieves customer and product details and publishes the order to Kafka.
- Exposes order lookup and listing endpoints, with OpenAPI documentation.

Payment requests currently generate a payment key in the service; the `BankClientManagerService` does not make an external bank request.

## Platform architecture

The diagram places the highlighted Orders service in the wider platform. Dashed connections show the intended downstream invoicing and shipping workflow, not functionality implemented in this repository.

```mermaid
flowchart TB
    User["User"] --> Web["Web Application"]
    User --> Mobile["Mobile Application"]
    Bank["Bank / Payment Provider"]

    subgraph Platform["Distributed Microservices Platform"]
        subgraph ProductContext["Product Bounded Context"]
            ProductAPI["Product Service<br/>Java / Spring Boot"]
            ProductDB[("PostgreSQL<br/>Products")]
            ProductAPI --> ProductDB
        end

        subgraph CustomerContext["Customer Bounded Context"]
            CustomerAPI["Customer Service<br/>Java / Spring Boot"]
            CustomerDB[("PostgreSQL<br/>Customers")]
            CustomerAPI --> CustomerDB
        end

        subgraph OrderContext["Order Bounded Context - this service"]
            OrderAPI["ecommerce-ms-orders<br/>Order Service<br/>Java / Spring Boot"]
            OrderDB[("PostgreSQL<br/>ecommerceorders")]
            OrderAPI ==> OrderDB
        end

        subgraph BillingContext["Billing Bounded Context"]
            BillingAPI["Billing Service"]
            BillingDB[("PostgreSQL<br/>Invoices")]
            BillingAPI --> BillingDB
        end

        subgraph LogisticsContext["Logistics Bounded Context"]
            LogisticsAPI["Logistics Service"]
            LogisticsDB[("PostgreSQL<br/>Shipments")]
            LogisticsAPI --> LogisticsDB
        end

        subgraph Kafka["Apache Kafka"]
            PaidTopic["ecommerce.payed-orders"]
            InvoicedTopic["Invoiced event"]
            ShippedTopic["Shipped event"]
        end
    end

    Web -->|REST| ProductAPI
    Web -->|REST| CustomerAPI
    Web ==>|Create order| OrderAPI
    Mobile -->|REST| ProductAPI
    Mobile -->|REST| CustomerAPI
    Mobile ==>|Create order| OrderAPI

    Bank -->|Payment status callback| OrderAPI
    OrderAPI ==>|Validate and retrieve customer| CustomerAPI
    OrderAPI ==>|Validate and retrieve products| ProductAPI
    OrderAPI ==>|Publish paid order| PaidTopic

    PaidTopic -.->|Intended| BillingAPI
    BillingAPI -.-> InvoicedTopic
    InvoicedTopic -.-> OrderAPI
    InvoicedTopic -.-> LogisticsAPI
    LogisticsAPI -.-> ShippedTopic
    ShippedTopic -.-> OrderAPI

    classDef service fill:#D6EAF8,stroke:#2471A3,stroke-width:2px,color:#17202A
    classDef database fill:#D5F5E3,stroke:#239B56,stroke-width:2px,color:#17202A
    classDef event fill:#FCF3CF,stroke:#D4AC0D,stroke-width:2px,color:#17202A
    classDef external fill:#FADBD8,stroke:#C0392B,stroke-width:2px,color:#17202A
    classDef highlight fill:#F5B041,stroke:#AF601A,stroke-width:4px,color:#17202A

    class ProductAPI,CustomerAPI,BillingAPI,LogisticsAPI service
    class ProductDB,CustomerDB,BillingDB,LogisticsDB database
    class PaidTopic,InvoicedTopic,ShippedTopic event
    class Bank external
    class OrderAPI,OrderDB highlight
    style OrderContext fill:#FEF5E7,stroke:#AF601A,stroke-width:3px,color:#17202A
```

## Order flow

The numbered steps show order creation followed by a successful payment callback. After saving a new order, the service generates a payment key locally. A failed payment callback instead updates the order to `PAYMENT_ERROR` and saves it without publishing a paid-order event.

```mermaid
flowchart LR
    Client[Client application] -->|1. Create order| Orders[Orders service]
    Orders -->|2. Validate customer| Clients[Clients service]
    Orders -->|3. Validate products| Products[Products service]
    Orders -->|4. Save order and items| PostgreSQL[(PostgreSQL)]
    Payment[Payment provider] -->|5. Payment status callback| Orders
    Orders -->|6. Find order by code and payment key| PostgreSQL
    Orders -->|7. Retrieve customer data| Clients
    Orders -->|8. Retrieve order items| PostgreSQL
    Orders -->|9. Retrieve product details| Products
    Orders -->|10. Publish paid order| Kafka[(Kafka)]
    Orders -->|11. Save updated order| PostgreSQL
```

### Service internals

The REST controllers delegate to `OrderService`, which coordinates the order and payment use cases. The use cases use persistence ports implemented by `PostgresOrderRepository`; Spring Data JPA stores orders and items. Validation and paid-order enrichment call the Clients and Products services, while `PaymentPublisher` sends paid orders to Kafka.

```mermaid
flowchart TD
    subgraph Consumers["E-commerce consumers"]
        Consumer["E-commerce application"]
        Payment["Payment callback"]
    end

    subgraph OrdersService["ecommerce-ms-orders"]
        Controllers["Order and payment callback controllers"]
        OrderService["OrderService"]
        UseCases["Order and payment use cases"]
        Ports["OrderOutputPort and OrderPaymentStatusPort"]
        PersistenceAdapter["PostgresOrderRepository"]
        SpringDataRepo["Order and item JPA repositories"]
        Validation["ValidatorOrderManager"]
        Enrichment["PopulateOrderDetails"]
        FeignClients["Clients and Products Feign clients"]
        Publisher["PaymentPublisher"]

        Controllers -->|"dispatch requests"| OrderService
        OrderService -->|"delegates"| UseCases
        UseCases -->|"use persistence contracts"| Ports
        PersistenceAdapter -.->|"implements ports"| Ports
        PersistenceAdapter -->|"loads and saves orders and items"| SpringDataRepo
        UseCases -->|"validate orders"| Validation
        UseCases -->|"enrich paid orders"| Enrichment
        Enrichment -->|"loads order items"| Ports
        Validation --> FeignClients
        Enrichment --> FeignClients
        UseCases -->|"publish paid orders"| Publisher
    end

    OrderDatabase[("PostgreSQL order database")]
    ExternalServices["Clients and Products services"]
    Kafka["Kafka"]
    Consumer -->|"HTTP REST"| Controllers
    Payment -->|"payment status"| Controllers
    SpringDataRepo -->|"persists orders and items"| OrderDatabase
    FeignClients -->|"HTTP REST"| ExternalServices
    Publisher -->|"paid-order event"| Kafka

    classDef service fill:#FCF3CF,stroke:#D4AC0D,stroke-width:2px,color:#17202A
    classDef database fill:#D5F5E3,stroke:#239B56,stroke-width:2px,color:#17202A
    classDef consumer fill:#D6EAF8,stroke:#2471A3,stroke-width:2px,color:#17202A
    class Consumer,Payment,ExternalServices,Kafka consumer
    class Controllers,OrderService,UseCases,Ports,PersistenceAdapter,SpringDataRepo,Validation,Enrichment,FeignClients,Publisher service
    class OrderDatabase database
```

## API

The service listens on port `8083` by default. Routes are relative to the server root:

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/orders` | Create an order; returns its code with `201 Created`. |
| `GET` | `/orders` | List orders. |
| `GET` | `/orders/{code}` | Get order details; returns `404` when the order is not found. |
| `POST` | `/orders/payment` | Add payment information to an order. |
| `GET` | `/orders/callback-payments` | Receive a payment status callback. Requires the `apiKey` header and a callback request body. |

OpenAPI UI is available at `http://localhost:8083/swagger-ui/index.html` when the service is running.

Order statuses defined by the service are `REQUESTED`, `PAYED`, `SENT`, `PAYMENT_ERROR`, and `PREPARING_TO_SEND`.

## Local configuration

The defaults in `src/main/resources/application.yaml` expect:

| Dependency | Default |
| --- | --- |
| PostgreSQL | `localhost:5555`, database `ecommerceorders` |
| Products service | `http://localhost:8081/products` |
| Clients service | `http://localhost:8082/clients` |
| HTTP server | Port `8083` |
| Kafka topic for paid orders | `ecommerce.payed-orders` |

Configure these values for your environment before running the service. The Kafka broker setting is `ecommerce.config.kafka.server-url`; its current default is `http://localhost:29092`. Kafka expects a broker bootstrap address (typically `host:port`), not an HTTP endpoint, so verify or override this value for your broker.

## Run and test

Requirements: Java 21 and reachable PostgreSQL, Clients, Products, and Kafka services for the corresponding flows.

On Windows:

```powershell
.\gradlew.bat bootRun
.\gradlew.bat test
```

## Built with

- Java 21
- Spring Boot 4
- Spring Data JPA and PostgreSQL
- Spring Cloud OpenFeign
- Spring Kafka
- springdoc OpenAPI
