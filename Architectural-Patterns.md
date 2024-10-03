Taking into account that Architectural Patterns offer more specific solutions to common problems within a given context in software architecture and that they are reusable and provide guidelines for solving particular issues, the team decided to implement the following inside the app's design:

1. **Model-View-ViewModel (MVVM)**
2. **Dependency Injection**
3. **Singleton**
4. **Facade**
6. **Observer**

## Explanation and Rationale

The previous list of architectural patterns were implement to contribute to the overall application in the following ways:

1. MVVM was chosen as a main way to organize groups of components inside the app independently of the platform (iOS / Kotlin) to separate the user interface (Views) from the bridge components that receive user requests and prepare the UI (viewmodels) and from the business logic and data (Models and Services). This separation enhances testability, maintainability and facilitates a clear organization of code, which ensures a responsive and scalable user experience.

This pattern can be seen in the [Components Diagram](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/blob/main/deliverables/Sprint%202/architectural-diagrams/Components-Diagram.png).

2. Dependency Injection promotes loose coupling by providing dependencies externally rather than hardcoding them within components. This approach enhances modularity, because it makes components easier to test, and allows for flexible scalability as the application grows. 

This pattern can be seen inside the components and class diagram, they are indicated as lines between two components or classes, which mean that one of them depends on the other to use their logic to fulfill a goal. For example, the dependency between the Singleton that controls the connection to the Firestore backend and the Firebase Services Facade:

![image](https://github.com/user-attachments/assets/26536186-4750-4ec0-b02d-2351f23232da)


