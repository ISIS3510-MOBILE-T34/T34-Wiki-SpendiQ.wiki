Taking into account that Architectural Patterns offer more specific solutions to common problems within a given context in software architecture and that they are reusable and provide guidelines for solving particular issues, the team decided to implement the following inside the app's design:

1. **Model-View-ViewModel (MVVM)**
2. **Dependency Injection**
3. **Singleton**
4. **Facade**
6. **Observer**

## Explanation and Rationale

The previous list of architectural patterns were implement to contribute to the overall application in the following ways:

1. **MVVM** was chosen as a main way to organize groups of components inside the app independently of the platform (iOS / Kotlin) to separate the user interface (Views) from the bridge components that receive user requests and prepare the UI (viewmodels) and from the business logic and data (Models and Services). This separation enhances testability, maintainability and facilitates a clear organization of code, which ensures a responsive and scalable user experience.

This pattern can be seen in the [Components Diagram](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/blob/main/deliverables/Sprint%202/architectural-diagrams/Components-Diagram.png).

2. **Dependency Injection** promotes loose coupling by providing dependencies externally rather than hardcoding them within components. This approach enhances modularity, because it makes components easier to test, and allows for flexible scalability as the application grows. 

This pattern can be seen inside the components and class diagram, they are indicated as lines between two components or classes, which mean that one of them depends on the other to use their logic to fulfill a goal. For example, the dependency between the Singleton that controls the connection to the Firestore backend and the Firebase Services Facade:

![image](https://github.com/user-attachments/assets/26536186-4750-4ec0-b02d-2351f23232da)

3. The designed **Singleton** pattern ensures that only one instance of the critical component `FirebaseConnection` exists throughout the application. This guarantees consistent access to shared resources, which can optimize the resources usage in the mobile application. This is very important taking into account the hardware limitations of mobile phones.

The previous attached image shows the singleton component inside the components diagram.

4. The **Facade** architectural pattern was included inside the project's architecture to provide a set of simplified interfaces to manage our complex layers like the presentation and business layers, which contain many components. 

Inside the architecture diagrams, it can be seen in the following cases:

- The `BusinessServicesFacade` abstracts the interactions between the multiple viewmodels and the services or models in the business layer.
- The `FirebaseServicesFacade` abstracts the interactions between the multiple models, singleton and services components and the methods that manage data communication with the Firestore instance in the analytics engine.
- The `ExternalServicesFacade` abstracts the interactions between the multiple models, services and the external services like the WhatsApp API.
- The `LocalDatabaselServicesFacade` allows the communication between the models, services and the methods that communicate data with the local device's database.

5. The Observer pattern facilitates reactive updates between ViewModels and Views. When data changes in a ViewModel, subscribed Views automatically receive updates, ensuring the UI remains consistent with the underlying data without manual intervention.

This pattern can be seen in the components diagram, where each model is connected to the viewmodels' layer to send notification of state or data changes but not directly connected to a specific model.

![image](https://github.com/user-attachments/assets/1574d504-fb51-4fef-86ea-32134c408e07)

