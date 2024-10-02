## [[0. Changes Made Since the Sprint 1]]

Following, we present a sub-section for each change that was done since the delivery of Sprint 1.

### 0.1 Quality Scenarios

We decided to focus on only 4 quality attributes, in order to have a realistic approach in terms of priority in the implementation and deployment. As we need to provide an architecture tactic to address each quality attribute, it's better to have up to 4 prioritized attributes. The rest of them are not actively considered and will be left as a trade-off of our prioritization process.

Below are the refined quality scenarios for the **SpendiQ** application. Each scenario focuses on a maximum of four quality attributes: **Performance**, **Resilience**, **Security**, and **Usability**. After all scenarios, the priority of these attributes is listed, accompanied by a justification tailored to the context of the app.

---

### **Scenario #1: Conflicting Expense Entries**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Performance, Resilience, Security**                                                                                                                                         |
| **App status and context**                      | The app is active on Sofía’s phone, and she is logging a manual expense while the SMS parsing system automatically logs a new transaction at the same time.                     |
| **Changes in the context (includes what the persona is doing)** | Sofía manually enters an expense while the SMS parser simultaneously logs a purchase.                                                                                          |
| **System reaction to the changes in the context** | The app must prevent a race condition by ensuring manual entry and automatic logging do not overwrite each other, using locks or a queue system to manage transaction entries.     |

---

### **Scenario #2: GPS and Manual Budget Update Conflict**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Performance, Resilience, Usability**                                                                                                                                         |
| **App status and context**                      | Jeison is at a shopping mall, and the app sends him a location-based spending alert. At the same time, he manually adjusts his budget.                                           |
| **Changes in the context (includes what the persona is doing)** | Jeison adjusts his shopping budget while a location-based notification is triggered.                                                                                          |
| **System reaction to the changes in the context** | The system must handle the real-time budget update and the GPS-based alert without freezing or losing data, ensuring both changes are processed without conflict.                   |

---

### **Scenario #3: Syncing Cloud Data During Offline Manual Entry**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Resilience, Performance**                                                                                                                                                    |
| **App status and context**                      | Tim is offline while manually entering cash expenses, but the app is syncing data from the cloud as soon as he regains network connectivity.                                      |
| **Changes in the context (includes what the persona is doing)** | Tim connects to Wi-Fi, and the app starts syncing previously unsynced expenses and retrieving updates from the cloud.                                                             |
| **System reaction to the changes in the context** | The system must prioritize syncing without overwriting new manual entries, using conflict resolution mechanisms to merge local and cloud changes.                                   |

---

### **Scenario #4: Savings Goal Conflict During System Auto-Save**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Resilience, Performance**                                                                                                                                                    |
| **App status and context**                      | Sofía is adjusting her savings goal during an automatic background process where the app saves all user data periodically.                                                     |
| **Changes in the context (includes what the persona is doing)** | Sofía manually updates her goal at the same time as the system auto-saves her progress.                                                                                        |
| **System reaction to the changes in the context** | The app needs to lock the goal-setting process to ensure Sofía’s manual update is applied before the auto-save occurs to prevent data corruption.                                  |

---

### **Scenario #5: Biometric Authentication Interruption**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Security, Performance, Resilience**                                                                                                                                         |
| **App status and context**                      | Jeison is logging into the app using biometric authentication, while a notification about his spending trends is triggered.                                                   |
| **Changes in the context (includes what the persona is doing)** | While Jeison is authenticating, a system push notification about his spending trends pops up.                                                                                   |
| **System reaction to the changes in the context** | The biometric process must be completed before the notification is processed to avoid data breaches or system interruptions.                                                   |

---

### **Scenario #6: Simultaneous Notification and SMS Parsing**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Performance, Resilience**                                                                                                                                                    |
| **App status and context**                      | Tim receives a notification about a bill reminder while the SMS parsing system logs an expense at the same time.                                                                |
| **Changes in the context (includes what the persona is doing)** | The app tries to process both the notification and the expense parsing simultaneously.                                                                                           |
| **System reaction to the changes in the context** | The app must handle both operations without freezing or slowing down, by managing system threads effectively to avoid bottlenecks.                                               |

---

### **Scenario #7: Location Services Interfering with International Expense**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Performance, Resilience**                                                                                                                                                    |
| **App status and context**                      | Jeison logs an expense in a foreign currency while his phone’s GPS service tracks his location for a spending alert.                                                            |
| **Changes in the context (includes what the persona is doing)** | Jeison enters a foreign expense while the system processes a location-based notification.                                                                                       |
| **System reaction to the changes in the context** | The app must manage both processes without causing delays in currency conversion or location-based notifications by ensuring parallel execution.                                 |

---

### **Scenario #8: Custom Category Creation during Sync**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Resilience, Usability**                                                                                                                                                       |
| **App status and context**                      | Jeison creates a new category while the app syncs recent transactions with the cloud.                                                                                           |
| **Changes in the context (includes what the persona is doing)** | Jeison is reorganizing his budget and creates a new category mid-sync.                                                                                                         |
| **System reaction to the changes in the context** | The system must ensure that the new category is added locally without conflicting with the data being synced, using a temporary local cache to resolve conflicts.                   |

---

### **Scenario #9: Currency Conversion Delay During Bill Reminder**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Performance, Resilience**                                                                                                                                                    |
| **App status and context**                      | Sofía receives a bill reminder while converting a foreign expense to her home currency.                                                                                         |
| **Changes in the context (includes what the persona is doing)** | The app attempts to convert the foreign currency while processing the bill reminder simultaneously.                                                                            |
| **System reaction to the changes in the context** | The app should handle the reminder notification asynchronously, ensuring the currency conversion process completes without delays.                                              |

---

### **Scenario #10: Background Data Sync and UI Responsiveness**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Performance, Resilience, Usability**                                                                                                                                         |
| **App status and context**                      | Tim is viewing his budget breakdown while background data sync is occurring.                                                                                                   |
| **Changes in the context (includes what the persona is doing)** | Tim navigates through the app's visual breakdown, causing high data load while sync is still in progress.                                                                       |
| **System reaction to the changes in the context** | The system must maintain UI responsiveness by prioritizing the user interaction while the background sync continues without causing lags.                                        |

---

### **Scenario #11: Language Switch During Active Task**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Usability**                                                                                                                                                                   |
| **App status and context**                      | Jeison switches the app’s language to Spanish while adjusting his budget categories.                                                                                            |
| **Changes in the context (includes what the persona is doing)** | Jeison switches languages mid-task, potentially causing inconsistencies in the app’s UI.                                                                                        |
| **System reaction to the changes in the context** | The system must ensure that all active processes are completed before the language switch occurs to prevent data loss or UI inconsistencies.                                     |

---

### **Scenario #12: App Crash During Heavy Analysis**

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved in the scenario** | **Performance, Resilience**                                                                                                                                                    |
| **App status and context**                      | Sofía is generating a spending trend analysis report, which involves heavy data processing.                                                                                      |
| **Changes in the context (includes what the persona is doing)** | The analysis task takes longer than expected, causing potential app crashes.                                                                                                   |
| **System reaction to the changes in the context** | The app must handle the task asynchronously, providing user feedback on progress while ensuring resilience to prevent crashes during heavy processing.                          |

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

## 1. Business Questions (WIP)

### 1.1. Type 1

**1. In which platform and OS version has the app experienced the most crashes in the last 30 days?** <br>

&emsp;**Justification:** This question is critical for the development team as it provides actionable insights into the app's stability across different platforms and OS versions. By identifying the specific environments where the app is most prone to crashes, the development team can prioritize troubleshooting efforts, deploy targeted fixes, and optimize performance. This type of telemetry data is indispensable for maintaining the app's reliability and ensuring a seamless user experience, ultimately reducing user churn caused by technical issues. <br>

**2. On which platform and operating system versions has the app experienced the highest number of bugs in the last month?** <br>

&emsp;**Justification:** Knowing in detail the platforms and operating system versions where the app has experienced the most bugs is critical for the development team. This allows prioritizing the solution of specific bugs and optimizing the stability of the application. A quick and efficient response to these issues ensures that users do not experience interruptions, improving their satisfaction and reducing the likelihood of them abandoning the app due to technical issues. This metric can also inform the need for additional testing in certain environments before future upgrades.


### 1.2. Type 2

**1. At which time of the day do users most frequently log into their daily cash expenses?** <br>

&emsp;**Justification:** Understanding the time of day when users are most active allows the development team to tailor the app's user experience to these peak usage periods. For instance, this data can inform decisions about when to push updates or engage users with notifications. By aligning app interactions with user behavior, the app can enhance user satisfaction and increase engagement, leading to higher retention rates.

**2. How many days has it been since the app gave the user any financial guidance?** <br>

&emsp;**Justification:** This question focuses on the app’s ability to provide consistent, personalized financial advice, which is a key aspect of user experience. If users are not receiving timely guidance, it may signal a need for the development team to adjust the app's algorithms or notification system to ensure that users remain engaged and benefit from the app's features. Maintaining regular user engagement through personalized content is crucial for fostering long-term loyalty.

**3. Does the app report to the user about their specific limit every time they surpass it?** <br>

&emsp;**Justification:** This question assesses the effectiveness of the app's notification system in aiding users' financial management. By ensuring that users are promptly informed when they exceed their set limits, the app can help them make better financial decisions. This feature directly impacts the user experience by providing real-time feedback and encouraging responsible spending, which can enhance the perceived value of the app.

**4. Does the app send a notification every time the user is located in an expensive location?** <br>

&emsp;**Justification:** This question explores the app's context-aware functionality, which can significantly enhance user experience by providing timely and relevant notifications. By alerting users in real-time when they are in potentially costly areas, the app adds a layer of proactive financial management, which can be a unique selling point and a critical factor in user satisfaction and retention.


### 1.3. Type 3

**1. How does the frequency of manual expense entry versus automated transaction importing correlate with user retention and overall satisfaction with the app?** <br>

&emsp;**Justification:** This question is designed to analyze the impact of different app features on user engagement and satisfaction. By examining how users interact with manual versus automated features, the development team can identify which methods are more effective in retaining users and ensuring they are satisfied with the app. These insights can guide future development efforts, such as enhancing the most popular features or simplifying less-used ones, to optimize the overall user experience.

**2. How many times a day, on average, do users go between checking their budget statistics in the app?** <br>

&emsp;**Justification:** This question provides insights into user engagement with one of the app's core features—budget tracking. Understanding how frequently users interact with their budget statistics can help the development team assess the feature's value and identify opportunities for improvement. Frequent engagement might indicate that the feature is highly valued, whereas infrequent use could suggest that enhancements are needed to make the feature more user-friendly or informative

**3. Which features of our budgeting tools are used most frequently by users who have successfully reduced their monthly expenses by 10% or more?** <br>

&emsp;**Justification:** By identifying which features are most effective in helping users achieve significant financial goals, this question informs the development team about which aspects of the app to promote or further develop. Understanding successful user behavior allows the team to prioritize features that have a proven impact on users' financial health, thereby enhancing the app's effectiveness and appeal

**4. What percentage of recommendations given based on a person's current location were followed by users in the last month?** <br>

&emsp;**Justification:** This question seeks concrete data on the effectiveness of location-based notifications. Knowing how many recommendations have been followed allows the development team to assess the real impact of this functionality on users' financial decision making. This analysis is key to determine if the feature is meeting its objective, or if it needs to be improved to maximize user interaction and added value.


### 1.4. Type 4

**1. What percentage of our app users show spending patterns indicative of being able to pay for premium features?** <br>

&emsp;**Justification:** This question is crucial for identifying potential revenue opportunities. By analyzing user spending patterns, the app can segment its user base to target those most likely to convert to premium features. This data-driven approach enables the business to optimize its monetization strategy, ensuring that premium offerings are marketed to the users who are most likely to afford and benefit from them.

**2. Which are the top 10 users who have made the most purchases in a specific area of the city in the last 3 months?**

**Justification:** This question allows the app to identify its most active users within a particular geographic zone. By analyzing purchase data, the app can pinpoint these high-value customers and use this information to collaborate with restaurants in that area. The restaurants can then offer exclusive promotions or special gifts to these top users through the app, rewarding loyalty and encouraging continued spending. This strategy can also benefit our revenue model by receiving some commission or payment from the restaurants that can get the users to use those special offers and purchase more from them.

### 1.5. Type 5

**1. How does the frequency of setting and achieving savings goals correlate with user retention rates and overall financial health indicators?** <br>

&emsp;**Justification:** This question combines elements from multiple types, as it not only explores user behavior and engagement (Type 2/3) but also ties these factors to broader business metrics like retention and financial health (Type 4). By analyzing this correlation, the app can identify key drivers of user success and loyalty, which can inform both feature development and marketing strategies. The insights gained can help refine the app’s value proposition, making it more attractive to both existing and potential users

**2.According to the last month of operation, did the use of location-based spending recommendations make an impact in the frequency of user engagement with the app and the app performance in terms of stability and load times?**

**Justification:**
This question combines Type 2 (direct user experience improvement) with Type 1 (app telemetry). It evaluates how providing personalized, location-based spending recommendations (Type 2) influences user engagement, such as how often users interact with the app, while also monitoring the app’s performance metrics like stability and load times (Type 1). This helps the development team know if the app balance is correct by enhancing the user experience with maintaining smooth app performance, ensuring that personalized features don’t lead to performance degradation.


## 2. Analytics Pipeline

## 3. Architectural Design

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

## 4. Analytics Engine and Business Questions

## 6. Business Questions

### 6.1. Type 1

**1. In which platform and OS version has the app experienced the most crashes in the last 30 days?** <br>

&emsp;**Justification:** This question is critical for the development team as it provides actionable insights into the app's stability across different platforms and OS versions. By identifying the specific environments where the app is most prone to crashes, the development team can prioritize troubleshooting efforts, deploy targeted fixes, and optimize performance. This type of telemetry data is indispensable for maintaining the app's reliability and ensuring a seamless user experience, ultimately reducing user churn caused by technical issues. <br>

**2. On which platform and operating system versions has the app experienced the highest number of bugs in the last month?** <br>

&emsp;**Justification:** Knowing in detail the platforms and operating system versions where the app has experienced the most bugs is critical for the development team. This allows prioritizing the solution of specific bugs and optimizing the stability of the application. A quick and efficient response to these issues ensures that users do not experience interruptions, improving their satisfaction and reducing the likelihood of them abandoning the app due to technical issues. This metric can also inform the need for additional testing in certain environments before future upgrades.


### 6.2. Type 2

**1. At which time of the day do users most frequently log into their daily cash expenses?** <br>

&emsp;**Justification:** Understanding the time of day when users are most active allows the development team to tailor the app's user experience to these peak usage periods. For instance, this data can inform decisions about when to push updates or engage users with notifications. By aligning app interactions with user behavior, the app can enhance user satisfaction and increase engagement, leading to higher retention rates.

**2. How many days has it been since the app gave the user any financial guidance?** <br>

&emsp;**Justification:** This question focuses on the app’s ability to provide consistent, personalized financial advice, which is a key aspect of user experience. If users are not receiving timely guidance, it may signal a need for the development team to adjust the app's algorithms or notification system to ensure that users remain engaged and benefit from the app's features. Maintaining regular user engagement through personalized content is crucial for fostering long-term loyalty.

**3. Does the app report to the user about their specific limit every time they surpass it?** <br>

&emsp;**Justification:** This question assesses the effectiveness of the app's notification system in aiding users' financial management. By ensuring that users are promptly informed when they exceed their set limits, the app can help them make better financial decisions. This feature directly impacts the user experience by providing real-time feedback and encouraging responsible spending, which can enhance the perceived value of the app.

**4. Does the app send a notification every time the user is located in an expensive location?** <br>

&emsp;**Justification:** This question explores the app's context-aware functionality, which can significantly enhance user experience by providing timely and relevant notifications. By alerting users in real-time when they are in potentially costly areas, the app adds a layer of proactive financial management, which can be a unique selling point and a critical factor in user satisfaction and retention.


### 6.3. Type 3

**1. How does the frequency of manual expense entry versus automated transaction importing correlate with user retention and overall satisfaction with the app?** <br>

&emsp;**Justification:** This question is designed to analyze the impact of different app features on user engagement and satisfaction. By examining how users interact with manual versus automated features, the development team can identify which methods are more effective in retaining users and ensuring they are satisfied with the app. These insights can guide future development efforts, such as enhancing the most popular features or simplifying less-used ones, to optimize the overall user experience.

**2. How many times a day, on average, do users go between checking their budget statistics in the app?** <br>

&emsp;**Justification:** This question provides insights into user engagement with one of the app's core features—budget tracking. Understanding how frequently users interact with their budget statistics can help the development team assess the feature's value and identify opportunities for improvement. Frequent engagement might indicate that the feature is highly valued, whereas infrequent use could suggest that enhancements are needed to make the feature more user-friendly or informative

**3. Which features of our budgeting tools are used most frequently by users who have successfully reduced their monthly expenses by 10% or more?** <br>

&emsp;**Justification:** By identifying which features are most effective in helping users achieve significant financial goals, this question informs the development team about which aspects of the app to promote or further develop. Understanding successful user behavior allows the team to prioritize features that have a proven impact on users' financial health, thereby enhancing the app's effectiveness and appeal

**4. What percentage of recommendations given based on a person's current location were followed by users in the last month?** <br>

&emsp;**Justification:** This question seeks concrete data on the effectiveness of location-based notifications. Knowing how many recommendations have been followed allows the development team to assess the real impact of this functionality on users' financial decision making. This analysis is key to determine if the feature is meeting its objective, or if it needs to be improved to maximize user interaction and added value.


### 6.4. Type 4

**1. What percentage of our app users show spending patterns indicative of being able to pay for premium features?** <br>

&emsp;**Justification:** This question is crucial for identifying potential revenue opportunities. By analyzing user spending patterns, the app can segment its user base to target those most likely to convert to premium features. This data-driven approach enables the business to optimize its monetization strategy, ensuring that premium offerings are marketed to the users who are most likely to afford and benefit from them.

**2. Which are the top 10 users who have made the most purchases in a specific area of the city in the last 3 months?**

**Justification:** This question allows the app to identify its most active users within a particular geographic zone. By analyzing purchase data, the app can pinpoint these high-value customers and use this information to collaborate with restaurants in that area. The restaurants can then offer exclusive promotions or special gifts to these top users through the app, rewarding loyalty and encouraging continued spending. This strategy can also benefit our revenue model by receiving some commission or payment from the restaurants that can get the users to use those special offers and purchase more from them.

### 6.5. Type 5

**1. How does the frequency of setting and achieving savings goals correlate with user retention rates and overall financial health indicators?** <br>

&emsp;**Justification:** This question combines elements from multiple types, as it not only explores user behavior and engagement (Type 2/3) but also ties these factors to broader business metrics like retention and financial health (Type 4). By analyzing this correlation, the app can identify key drivers of user success and loyalty, which can inform both feature development and marketing strategies. The insights gained can help refine the app’s value proposition, making it more attractive to both existing and potential users

**2.According to the last month of operation, did the use of location-based spending recommendations make an impact in the frequency of user engagement with the app and the app performance in terms of stability and load times?**

**Justification:**
This question combines Type 2 (direct user experience improvement) with Type 1 (app telemetry). It evaluates how providing personalized, location-based spending recommendations (Type 2) influences user engagement, such as how often users interact with the app, while also monitoring the app’s performance metrics like stability and load times (Type 1). This helps the development team know if the app balance is correct by enhancing the user experience with maintaining smooth app performance, ensuring that personalized features don’t lead to performance degradation.




## 5. List of *implemented features*

## 6. Ethics Component
To watch the video [click here](https://youtu.be/nW5l_b4rTsM)