To ensure that the **SpendiQ** application meets its quality scenarios, the following architecture tactics are proposed. These tactics address the prioritized quality attributes of **Performance**, **Resilience**, **Security**, and **Usability**. The list is kept minimal to streamline the deployment and component diagrams while ensuring comprehensive coverage.

The following are the 5 architectural tactics that were designed to cover the top 4 prioritized Quality Attributes based in the Quality Scenarios.

### **1. Asynchronous Processing**

**Justification:**

- **Performance:** Enables the app to handle multiple tasks concurrently without blocking the main thread, ensuring smooth and responsive user interactions even during intensive operations like data synchronization and processing.
- **Resilience:** Allows the system to continue operating smoothly by decoupling task execution, preventing failures in one task from cascading to others.

### **2. Caching**

**Justification:**

- **Performance:** Reduces data retrieval times by storing frequently accessed data locally, minimizing the need to fetch data from external services repeatedly.
- **Resilience:** Provides data availability even when external services experience latency or temporary outages, ensuring the app remains functional.


### **3. Retry Mechanisms**

**Justification:**

- **Resilience:** Automatically retries failed network requests or operations, mitigating the impact of transient failures such as network instability or temporary service outages.
- **Security:** Enhances data integrity by ensuring that critical operations complete successfully, reducing the risk of incomplete transactions.


### **4. Data Encryption**

**Justification:**

- **Security:** Protects sensitive financial data by encrypting it both in transit and at rest, preventing unauthorized access and ensuring data confidentiality.


### **5. Responsive UI**

**Justification:**

- **Usability:** Ensures that the user interface remains smooth and responsive, providing immediate feedback for user actions and preventing frustration caused by lag or unresponsiveness.


---

## 🔑 Priority of Quality Attributes

The following priority order applies consistently across all scenarios:

1. **Performance**
2. **Resilience**
3. **Security**
4. **Usability**

The rationale behind choosing these 4 attributes can be found in the [Quality Scenario and Attributes Section](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/wiki/Quality-Scenario-and-Attributes) of the Sprint 2 entry inside the Wiki.

This prioritization aligns with the core functionalities of **SpendiQ**, where efficient data handling and secure operations are fundamental to providing valuable financial management tools to users.

---

## Implementation of the Tactics inside Components and Deployment Nodes

### **Architecture Tactics Implementation in Components**

- **Asynchronous Processing:**
  - **Components:** `Firebase DataProcessor`, `Firebase Connection Facade`, `External Services Facade`, `Local Database Connection Facade`
  - **Description:** These components handle tasks and data communication asynchronously to maintain a positive performance and resilience in the overall system.

- **Caching:**
  - **Components:** `Local Database Connection Facade`, `Device's Local Storage`
  - **Description:** Implements local caching of frequently accessed data to enhance performance and provide data availability during service latency.

- **Retry Mechanisms:**
  - **Components:** `Firebase DataProcessor`, `Firebase Connection Facade`, `External Services Facade`, `Local Database Connection Facade`
  - **Description:** Incorporates retry logic to handle transient failures in data synchronization and network requests.

- **Data Encryption:**
  - **Components:** `Firebase DataProcessor`, `Firebase Connection Facade`, `External Services Facade`, `Local Database Connection Facade`, `AuthenticationService`. Also, the different nodes that communicate with the HTTPS/2 protocol in the [Deployment and Context Diagram](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/blob/main/deliverables/Sprint%202/architectural-diagrams/Deployment-Diagram.png)
  - **Description:** Ensures all data transmissions and storage are encrypted to maintain data integrity, confidenciality and the overall security of the system.

- **Responsive UI:**
  - **Components:** `App Views` (e.g., `SpecialOffersView`, `OfferDetailView`)
  - **Description:** UI components update reactively and provide immediate feedback to ensure a smooth user experience.


**Note:** Each tactic is reflected in the **Component Diagram** by annotating the relevant components and in the **Deployment Diagram** by showing how components are distributed across nodes. This ensures that architectural decisions are clearly represented and aligned with the quality attributes and scenarios.

---