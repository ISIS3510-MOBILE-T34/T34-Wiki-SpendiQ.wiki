Taking into consideration that the Architectural Styles define the fundamental organization of a system, including its components, connections, constraints, and interactions and that they provide a high-level structural blueprint, the team decided to consider the following decisions:

## 1. **Implement a Multi-tier architectural style.**

Rationale: According to the way we imagined and designed our mobile application, as we will be using external services from Firebase, Google / Apple Maps, services related to the device's hardware capabilities like GPS and Authentication, as well as business services to manage data and users' requests, we think it's necessary to have a set of layers that can communicate between them but only with the ones right next to them.

By separating the architectural components between layers, it is easier to divide responsibilities inside the application and understand the need of special components like Facades, which may bring a great improvement in performance.


## 2. **Implement a Pipes and Filters architectural style.**

We chose Firebase (FireStore Documentary Database) as the engine for our Analytics backend, because it provides a no-SQL way of storing and retrieving data, which can lead to a better horizontal scalability of the app without compromising security. Additionally, it is convenient because it is provided with a clear interface, security features, an analytics section to know about the app's usage, crashlytics and, in general, a clear interface to monitor our app in execution and production.

As we will have FireStore sending us data about users' expenses, incomes, location, registration, sessions, bugs, crashes and more facts, but we will sometimes not need so many information or we will require it in a more structured way to generate knowledge, we decided to implement a Filter component to receive the data retrieved from the database server in Firebase, perform some processes and data filtering and finally giving the information to the components that are requiring it. This way, we don't have to give each individual component which needs the data the responsibility of organizing or filtering the data.
