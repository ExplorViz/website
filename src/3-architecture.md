---
hide:
  - navigation
  - toc
---

# Architecture

On this page, we present an overview of our technology stack and the relevant data flow in the ExplorViz software system.

## Technology Stack

The software components that are part of the ExplorViz software stack can be divided into four groups: Clients and Data Sources, Gateways, Backend Services, and Messaging and Data Storage components.
The following diagram shows the components of each group together with their most important languages, frameworks, and libraries.

<figure markdown>
![ExplorViz Technology Stack](images/technology-stack.svg){width="1200"}
<figcaption>Technology stack of the ExplorViz software system, divided into four groups of software components. The color of an inner box indicate the primary programming language of a component. Gray boxes represent third-party software that is deployed as part of the ExplorViz software stack.</figcaption>
</figure>

**Clients and Data Sources.** The Frontend is a single-page application written in TypeScript and React. It renders the 3D visualization with Three.js and React Three Fiber and supports virtual and augmented reality devices via WebXR. The ExplorViz Extension integrates the visualization into Visual Studio Code. The Trace Generator is a small web application that uses the OpenTelemetry SDK to produce synthetic traces, e.g., for testing and demonstration purposes.

**Gateways.** There are two dedicated software components to manage the flow of data into the ExplorViz software system. An nginx reverse proxy serves the Frontend and forwards its requests to the backend services. Telemetry data enters through a custom build of the OpenTelemetry Collector, which is extended by ExplorViz-specific components, namely an exporter, a parsing processor, and a token validator.

**Backend Services.** Each backend service has a clearly delimited responsibility and uses the technology which suits it best. The User Service, Landscape Service, and Code Analyzer are implemented in Java using Quarkus. The Telemetry Service is written in Go. The Collaboration Service, AI Chat Service, and VS Code Backend are Node.js applications written in TypeScript.

**Messaging and Data Storage.** Apache Kafka decouples the services which exchange data asynchronously. The persistent data is distributed over three databases, each chosen to match data it holds: ClickHouse stores telemetry data (traces, metrics, logs), Neo4j stores the landscape structure and associated data structures as a graph, and MongoDB stores landscape tokens, users, and snapshots.

## Data Flow

The following diagram abstracts from the employed technologies and instead shows which data is exchanged between the components.

<figure markdown>
![ExplorViz Data Flow Diagram](images/data-flow.svg){width="1200"}
<figcaption>Conceptual overview of data flow (represented by arrows) in the ExplorViz software system. Cylinders represent databases. White rectangular boxes represent software components deployed as part of the ExplorViz software stack. White rounded rectangles represent external artifacts or software systems. Colored boxes semantically group the depicted components (color carries no additional meaning).</figcaption>
</figure>

**Telemetry ingestion.** Instrumented applications and the Trace Generator send traces, metrics, and logs to the OpenTelemetry Collector. The collector writes the telemetry data to the Telemetry Database and passes the software structures it recovers from that data on to the Landscape Service.

**Static analysis.** The Frontend sends analysis requests to the Code Analyzer. The Code Analyzer then reads the source code, commit history, and contributor data of a Git repository and passes the extracted code structures and contributor data on to the Landscape Service.

**Landscape structure.** The Landscape Service merges the structures recovered from telemetry data with those from static analysis and persists the resulting landscape structure graph in the Landscape Database. The User Service manages landscape tokens, users, and snapshots in the User Database and informs the Landscape Service about landscape token events.

**Visualization.** The Frontend, which the browser loads via the reverse proxy, combines data from multiple services. It receives the landscape structure from the Landscape Service and the traces, metrics, logs, communication, and timestamps from the Telemetry Service, which reads them from the Telemetry Database.

**Collaboration and AI assistance.** The Collaboration Service keeps the shared room state in sync between all users who explore a landscape together. The AI Chat Service exchanges chat messages with the Frontend and forwards prompts to an external LLM provider.

**IDE integration.** The ExplorViz Extension for Visual Studio Code synchronizes its state with the Frontend, such that the visualization and the source code in the editor stay connected.
