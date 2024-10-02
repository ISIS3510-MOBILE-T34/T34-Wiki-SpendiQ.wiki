## 

## 3.4. Architecture Tactics

To ensure that the **SpendiQ** application meets its quality scenarios, the following architecture tactics are proposed. These tactics address the prioritized quality attributes of **Performance**, **Resilience**, **Security**, and **Usability**. The list is kept minimal to streamline the deployment and component diagrams while ensuring comprehensive coverage.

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

### **Justification for Priority Order:**

- **Performance** is prioritized to ensure that the app remains responsive and efficient, providing a smooth user experience even during complex operations.
- **Resilience** is essential to maintain data integrity and system stability, especially when handling concurrent processes or recovering from failures.
- **Security** is crucial to protect sensitive financial data and maintain user trust, ensuring that all operations adhere to high-security standards.
- **Usability** enhances the overall user experience, making the app intuitive and easy to navigate, but it is balanced against the need for performance and system reliability.

This prioritization aligns with the core functionalities of **SpendiQ**, where efficient data handling and secure operations are fundamental to providing valuable financial management tools to users.

---

## 11. Components and Deployment Nodes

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
  - **Components:** `Firebase DataProcessor`, `Firebase Connection Facade`, `External Services Facade`, `Local Database Connection Facade`, `AuthenticationService`
  - **Description:** Ensures all data transmissions and storage are encrypted to maintain data integrity, confidenciality and the overall security of the system.

- **Responsive UI:**
  - **Components:** `App Views` (e.g., `SpecialOffersView`, `OfferDetailView`)
  - **Description:** UI components update reactively and provide immediate feedback to ensure a smooth user experience.


**Note:** Each tactic is reflected in the **Component Diagram** by annotating the relevant components and in the **Deployment Diagram** by showing how components are distributed across nodes. This ensures that architectural decisions are clearly represented and aligned with the quality attributes and scenarios.

---