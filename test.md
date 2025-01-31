Welcome to the FSharp.Data wiki!

```mermaid
C4Context
  title Context Diagram for "Terrace"

  System_Ext(Kafka, "Apache Kafka", "Data streaming platform")
  System_Ext(PM, "PM Service", "External service sending search requests")
  System_Ext(Prm, "Prm Service", "External service sending search requests")
  System_Ext(L, "L Service", "External service sending search requests")

  System(Terrace, "Terrace", "Subscribes to Kafka topics and serves data to external services")

  Rel(Kafka, Terrace, "Publishes data to", "Kafka topics (subscription)")
  Rel(PM, Terrace, "Sends search requests", "REST/GraphQL")
  Rel(Prm, Terrace, "Sends search requests", "REST/GraphQL")
  Rel(L, Terrace, "Sends search requests", "REST/GraphQL")
```

```mermaid
C4Container
  title Container Diagram for "Terrace"

  Person_Ext(PM, "PM Service", "External service sending search requests")
  Person_Ext(Prm, "Prm Service", "External service sending search requests")
  Person_Ext(L, "L Service", "External service sending search requests")

  System_Boundary(Terrace, "Terrace") {
    Container(WebAPI, "Web API", "REST/GraphQL", "Exposes endpoints for search requests")
    Container(OrleansSilo, "Orleans Silo", "Microsoft Orleans", "Distributed dataset for Kafka topics")
    Container(KafkaConsumer, "Kafka Consumer", "Kafka", "Subscribes to Kafka topics and processes messages")
    Container(PostgreSQL, "PostgreSQL", "Database", "Stores persisted messages")
  }

  System_Ext(Kafka, "Apache Kafka", "Data streaming platform")

  Rel(PM, WebAPI, "Sends search requests", "REST/GraphQL")
  Rel(Prm, WebAPI, "Sends search requests", "REST/GraphQL")
  Rel(L, WebAPI, "Sends search requests", "REST/GraphQL")

  Rel(WebAPI, OrleansSilo, "Queries data", "gRPC/Orleans API")
  Rel(OrleansSilo, PostgreSQL, "Persists/Retrieves data", "SQL")
  Rel(KafkaConsumer, OrleansSilo, "Sends processed messages", "Internal API")
  Rel(Kafka, KafkaConsumer, "Publishes data to", "Kafka topics (subscription)")
```

```mermaid
C4Context
  title Context Diagram for Terrace System

  System_Boundary(terrace_boundary, "Terrace System") {
    System(terrace, "Terrace", "Processes data from Kafka and serves search requests via REST/GraphQL")
  }

  System_Ext(kafka, "Apache Kafka", "Message Broker")
  System_Ext(pm, "PM", "External Service PM")
  System_Ext(prm, "PRM", "External Service PRM")
  System_Ext(l, "L", "External Service L")

  Rel(pm, terrace, "Sends search requests", "REST/GraphQL")
  Rel(prm, terrace, "Sends search requests", "REST/GraphQL")
  Rel(l, terrace, "Sends search requests", "REST/GraphQL")
  Rel(terrace, kafka, "Subscribes to", "Kafka topics")
```

```mermaid
C4Context
    title "Context Diagram for Terrace System"
    %%tag System_Boundary c1 System Boundary

    System_Boundary(c1, "Terrace System") {
        System(Terrace, "Terrace", "Subscribes to Kafka topics, processes data, and serves it to external services.")
    }

    System_Ext(Kafka, "Kafka", "Message Broker")
    System_Ext(PM, "PM (Product Management)", "External service for managing product information", "REST/GraphQL")
    System_Ext(PRM, "PRM (Partner Relationship Management)", "External service for managing partner relationships", "REST/GraphQL")
    System_Ext(L, "L (Logistics)", "External service for managing logistics", "REST/GraphQL")
    System_Ext(Other, "Other External Services", "Other services consuming data from Terrace", "REST/GraphQL")

    Rel(Terrace, Kafka, "Subscribes to topics", "Kafka Protocol")
    Rel(PM, Terrace, "Sends search requests", "REST/GraphQL")
    Rel(PRM, Terrace, "Sends search requests", "REST/GraphQL")
    Rel(L, Terrace, "Sends search requests", "REST/GraphQL")
    Rel(Other, Terrace, "Sends search requests", "REST/GraphQL")
```