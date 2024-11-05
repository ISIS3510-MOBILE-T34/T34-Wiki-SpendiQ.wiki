# Android Local Storage
### EncryptedSharedPreferences

We are implementing EncryptedSharedPreferences to safely store the credentials (email and password), the user has to log in to the app, inside the device. This approach allows encrypting the credentials, which gives at the same time a layer to protect sensible data against any unauthorized access. By using EncryptedSharedPreferences, we leverage AES-256 encryption, one of the most robust methods of encryption available, ensuring that even if someone gains physical access to the device, the credentials remain protected.

This strategy is the best solution for our current implementation because it allows us to offer a seamless and frictionless user experience. Users can authenticate quickly using biometrics without the need to enter their credentials every time they access the app. Additionally, by keeping the credentials on the device, we reduce the reliance on external server calls, which can improve the app's performance and availability.

# iOS Local Storage

Related to the behavior of our **Smart Feature** when the user has **No Internet Connection**: