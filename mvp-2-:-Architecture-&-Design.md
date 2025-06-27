# Design Approach
A layered design with following components
List of components 
* Dashboard UI: User interface that displays metrics and interacts with the service layer.
* REST API Service: Exposes HTTP endpoints to handle client requests and interact with the manager layer.
* MetricsManager: Orchestrates metric retrieval, computation, caching, and persistence workflows.
* MetricsGenerator: Performs KPI calculations from raw sensor data using statistical methods.
* Retriever: Fetches raw sensor data from the database or external sources.
* ubscriber: Retrieves cached precomputed metrics from storage to improve performance.
* ublisher: Saves newly computed metrics back to storage for future reuse.
* B: Central database storing raw data and cached metrics.

![image](https://github.com/user-attachments/assets/88bfddb5-cab9-4273-b4ee-23118f624d9a)


