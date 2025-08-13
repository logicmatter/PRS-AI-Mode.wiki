#    AI RAG Service
<img width="1842" height="658" alt="image" src="https://github.com/user-attachments/assets/f15ee06d-1bad-4598-802c-a6a7453af685" />


# Action

Prepare Data

Create combined compliance views from PRS ADS, Lookup tables, and Compliance Rules in PostgreSQL.

Set Up Embedding Pipeline

Configure embedding generation for compliance data and user queries using Olama embedding model.

Establish vector storage for embeddings with efficient indexing and similarity search.

Develop RAG Backend

Build backend service to handle query embedding, vector retrieval, and LLM-based answer generation.

Integrate Olama LLM for contextual response generation.

Build Chat Interface

Create user-facing chat application for query input and answer display.




----
# Reference

```

@startuml
title AI RAG System Architecture (Top-Down) with Component Notes
skinparam linetype ortho
left to right direction
' Force top-down layout
' workaround by switching direction to top to bottom
' (PlantUML doesn't have explicit top-down layout but left to right can be rotated)

' Set layout to top-down
skinparam rankdir TB

actor User as "1. User"
note right of User
  Submits queries via chat interface
end note

rectangle ChatUI as "7. Chat Interface"
note right of ChatUI
  Frontend chat application interacting with users
end note

rectangle RAGBackend as "6. RAG Backend"
note right of RAGBackend
  Orchestrates embedding queries, vector search,\n
  LLM calls, and response formatting
end note

cloud LLMService as "8. LLM Service"
note right of LLMService
  Runs Olama LLM v3.1+ to generate\n
  context-aware answers
end note

database VectorStore as "5. Vector Store"
note right of VectorStore
  Stores and indexes vector embeddings\n
  for fast similarity search
end note

cloud EmbeddingService as "4. Embedding Service"
note right of EmbeddingService
  Generates vector embeddings from\n
  compliance views and user queries
end note

rectangle Views as "3. Combined Compliance Views"
note right of Views
  SQL views aggregating and structuring data\n
  for embedding generation
end note

database PG as "2. PostgreSQL DB"
note right of PG
  Stores PRS ADS time series data,\n
  Lookup tables, and Compliance Rules
end note

component PRS_ADS as "2a. PRS ADS Data"
note right of PRS_ADS
  Time series sensor and event data
end note

component Lookups as "2b. Lookup Tables"
note right of Lookups
  Reference data and metadata
end note

component ComplianceRules as "2c. Compliance Rules"
note right of ComplianceRules
  Business rules defining compliance criteria
end note

' Data flow
User --> ChatUI : 1
ChatUI --> RAGBackend : 7
RAGBackend --> EmbeddingService : 4 (embed user query)
RAGBackend --> VectorStore : 5 (vector similarity search)
RAGBackend --> LLMService : 8 (generate answer using context)
LLMService --> RAGBackend : 8 (return generated answer)
RAGBackend --> ChatUI : 6
ChatUI --> User : 7

PRS_ADS --> Views : 2a
Lookups --> Views : 2b
ComplianceRules --> Views : 2c

Views --> EmbeddingService : 4 (generate data embeddings)
EmbeddingService --> VectorStore : 5 (store embeddings)

Views --> PG : 2
Lookups --> PG : 2
ComplianceRules --> PG : 2

@enduml


```
