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




![image](https://github.com/user-attachments/assets/551bcd83-cd92-4190-9bf1-fe999f869587)

It operates in three main stages:

1. Data Retrieval: Efficiently queries historical and recent sensor data (e.g., last 5 matching weekdays for the target hour) from a PostgreSQL database, ensuring enough context for accurate metric calculations.
2. Metrics Calculation: Calculates a rich set of KPIs grouped into Base, Behavior/Quality, Distribution Shape, and Trend categories. These metrics capture data completeness, signal quality, statistical properties, and temporal patterns necessary for fault detection, anomaly analysis, drift detection, and system performance tracking.
3. Data Storage: Inserts or updates the computed KPIs back into PostgreSQL for easy retrieval by dashboards, alerting systems, or machine learning pipelines.

The design leverages Python with pandas and numpy for data processing, providing flexibility for future enhancements and advanced analytics, while relying on PostgreSQL for scalable storage and efficient querying.




