# Android Local Storage
### EncryptedSharedPreferences

We are implementing EncryptedSharedPreferences to safely store the credentials (email and password), the user has to log in to the app, inside the device. This approach allows encrypting the credentials, which gives at the same time a layer to protect sensible data against any unauthorized access. By using EncryptedSharedPreferences, we leverage AES-256 encryption, one of the most robust methods of encryption available, ensuring that even if someone gains physical access to the device, the credentials remain protected.

This strategy is the best solution for our current implementation because it allows us to offer a seamless and frictionless user experience. Users can authenticate quickly using biometrics without the need to enter their credentials every time they access the app. Additionally, by keeping the credentials on the device, we reduce the reliance on external server calls, which can improve the app's performance and availability.

# iOS Local Storage

Related to the behavior of our **Smart Feature** when the user has **No Internet Connection**:

### Local Storage Strategy for Offline Expense Analysis in iOS Development

To provide users with immediate expense analysis even when offline, the SpendiQ iOS app employs a local storage strategy that securely holds the last five expenses recorded by the user. This approach enables the app to perform a basic comparison between the new expense and recent spending patterns without requiring internet connectivity. By leveraging iOS-native technologies, we ensure that data storage is efficient, secure, and seamlessly integrated into the user experience.

**Storage Mechanism:**

We utilize **Core Data**, Apple's robust object graph and persistence framework, as our local storage solution. Core Data is ideal for managing complex data models and provides efficient data handling optimized for iOS devices. It allows us to store the recent expenses securely on the device, ensuring quick access for offline analysis while maintaining high performance and low memory usage.

**Data Storage Workflow:**

When a user records a new expense, the app saves the data locally using Core Data. The local storage is limited to the most recent five expenses to optimize storage space and maintain efficiency. If the addition of a new expense exceeds this limit, the app automatically removes the oldest expense from local storage. This cyclical storage ensures that the app has access to relevant recent data for offline analysis without overburdening the device's resources.

**Synchronization Strategy:**

The app continuously monitors network connectivity using iOS's Network framework. Upon detecting the restoration of internet access, it initiates synchronization with the remote server. This process involves uploading any expenses recorded while offline and fetching any updates from the server. Synchronization ensures that the machine learning model can perform comprehensive analysis on all expenses, and the app updates any insights or notifications accordingly.

**Data Security and Privacy:**

To safeguard sensitive financial information, we implement iOS Data Protection APIs, enabling encryption for data stored on the device. Core Data stores are configured to encrypt data when the device is locked, ensuring that expense information remains secure at all times. We strictly adhere to privacy regulations and guidelines, informing users about local data storage practices in our privacy policy and obtaining necessary consents, thereby maintaining user trust and compliance with legal standards.