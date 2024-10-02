Taking into consideration that the Architectural Styles define the fundamental organization of a system, including its components, connections, constraints, and interactions and that they provide a high-level structural blueprint, the team decided to consider the following decisions:

## 1. **Implementation of a Multi-tier architectural style.**

**Rationale:** According to the way we imagined and designed our mobile application, as we will be using external services from Firebase, Google / Apple Maps, services related to the device's hardware capabilities like GPS and Authentication, as well as business services to manage data and users' requests, we think it's necessary to have a set of layers that can communicate between them but only with the ones right next to them.

By separating the architectural components between layers, it is easier to divide responsibilities inside the application and understand the need of special components like Facades, which may bring a great improvement in performance.

The designed tiers are the following:

1. Presentation Layer: Which holds the logic for the app's Views and ViewModels
2. Business Layer: Which holds the business logic inside Services and Models instances that request data to a Facade and receive data from the backend.
3. External Services Layer: Which contains the components that do not belong to the SpendiQ app but will be used for functionalities. They include: The Firebase API, the WhatsApp API and the Google Maps / Apple Maps API.
4. Mobile Device Layer: Which has components that live inside the user device's software like the Biometric Services and the Local Storage, which are crucial for SpendiQ's functionalities.

These Tiers can be seen in the [Components Diagram](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/blob/main/deliverables/Sprint%202/architectural-diagrams/Components-Diagram.png).

---

## 2. **Implementation of a Pipes and Filters architectural style.**

We chose Firebase (FireStore Documentary Database) as the engine for our Analytics backend, because it provides a no-SQL way of storing and retrieving data, which can lead to a better horizontal scalability of the app without compromising security. Additionally, it is convenient because it is provided with a clear interface, security features, an analytics section to know about the app's usage, crashlytics and, in general, a clear interface to monitor our app in execution and production.

As we will have FireStore sending us data about users' expenses, incomes, location, registration, sessions, bugs, crashes and more facts, but we will sometimes not need so many information or we will require it in a more structured way to generate knowledge, we decided to implement a Filter component to receive the data retrieved from the database server in Firebase, perform some processes and data filtering and finally giving the information to the components that are requiring it. This way, we don't have to give each individual component which needs the data the responsibility of organizing or filtering the data.

To achieve this, the team designed in the components and class diagram an instance called Firebase Data Processor, which corresponds to the component that will filter the data that comes from the firestore instance (the app's analytics engine) before sending the processed information to the Facade that contains the logic to call methods from the backend.

![image](https://github.com/user-attachments/assets/9027b8b9-a25e-44b1-b3b3-662392841809)

As it can be seen in the previous image, taken from the Components Diagram, the Firebase Data Processor works as an intermediary (in only ONE WAY) between the Firestore instance (the backend) and the Facade that requests the data. By doing this, we are able to decouple the Models from the responsibility of filtering and preparing data, which would make the information flow more complex.
