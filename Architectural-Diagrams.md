In this section, we present the architectural diagrams, which are part of the technical app design process related to the software components it will be made of. 

The prepared architectural diagrams in the **UML visual modeling language** are:

1. Deployment and Context Diagram
2. Components Diagram
3. Class Diagram

---

## 1. Deployment and Context Diagram

![Deployment and Context Diagram](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/blob/main/deliverables/Sprint%202/architectural-diagrams/Deployment-Diagram.png)

### Rationale

The main deployment node for the app is the one related to the user's mobile device and platform. In our case, the app will only run in iPhone devices from the iPhone X onwards and from the iOS 12 Operating System version, in the Android case, it will run from the Android OS 5.0 version onwards.
The device's operating system node contains an application layer related to the OS, where our App will run, along with a local database to allow the Caching architectural tactic. The SpendiQ app communicates with Services that live inside the device, like the notifications or authentication methods.

The other nodes are related to external services, where Firebase (analytics engine instance), WhatsApp and the Google/Apple Maps are included.

The communication protocols are encripted, and correspond to the HTTPS version 2 protocol. The communication is asynchronous with a retry mechanism that is implemented in the code-level of the related components to assure the accomplishment of the quality attributes described in a further section of the wiki.

---

## 2. Components Diagram

![Components Diagram](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/blob/main/deliverables/Sprint%202/architectural-diagrams/Components-Diagram.png)

Rationale:


---

## 3. Class Diagram

![Class Diagram](https://github.com/ISIS3510-MOBILE-T34/T34-Wiki-SpendiQ/blob/main/deliverables/Sprint%202/architectural-diagrams/Class-Diagram.png)

Rationale: 

---