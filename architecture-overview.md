# Architecture Overview

## System Architecture

```mermaid
graph TB
    Client["🖥️ Client Layer"]
    
    subgraph Frontend["Frontend"]
        Web["Web App"]
        Mobile["Mobile App"]
    end
    
    subgraph Gateway["API Gateway"]
        LB["Load Balancer"]
        Auth["Authentication Service"]
    end
    
    subgraph Services["Microservices"]
        UserSvc["User Service"]
        OrderSvc["Order Service"]
        PaymentSvc["Payment Service"]
        NotifSvc["Notification Service"]
    end
    
    subgraph Data["Data Layer"]
        UserDB[(User DB)]
        OrderDB[(Order DB)]
        Cache["Redis Cache"]
    end
    
    Queue["Message Queue"]
    
    Client --> Web
    Client --> Mobile
    
    Web --> LB
    Mobile --> LB
    
    LB --> Auth
    Auth --> UserSvc
    Auth --> OrderSvc
    Auth --> PaymentSvc
    
    UserSvc --> UserDB
    OrderSvc --> OrderDB
    PaymentSvc --> Queue
    
    Queue --> NotifSvc
    
    UserSvc --> Cache
    OrderSvc --> Cache
```

## Components

- **Frontend**: Web and mobile applications for end users
- **API Gateway**: Handles routing, load balancing, and authentication
- **Microservices**: Independent services for different business domains
- **Data Layer**: Databases and caching layer for data persistence
- **Message Queue**: Asynchronous communication between services
