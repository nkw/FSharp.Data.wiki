Welcome to the FSharp.Data wiki!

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