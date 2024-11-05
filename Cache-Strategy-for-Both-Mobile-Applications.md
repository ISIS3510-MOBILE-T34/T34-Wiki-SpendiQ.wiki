# iOS strategy: Cache fallback

## Strategy description
We implemented a cache fallback strategy. This allows the app to load data quickly from a local cache (using Swift Core Data) and only relies on Firestore if data is missing or outdated. This strategy is beneficial for offline access, faster data retrieval, and reducing network dependency.

### Core Data 
We use Core Data in our app because it provides essential capabilities for managing complex, structured data. Core Data allows us to **persist transaction data locally on the device, ensuring that users can access their transaction history even when offline or if the app is closed.** Unlike basic caching mechanisms (such as NSCache), which store data temporarily in memory, Core Data writes data to disk, allowing for reliable data persistence. This means that user data is retained between app launches, which is critical for providing a seamless, uninterrupted experience.

## Where It Was Implemented
The cache fallback strategy was integrated into the TransactionViewModel class. This ViewModel is responsible for managing transactions by fetching, caching, and synchronizing data between Firestore and Core Data.

## What Was Implemented

1. **Loading Transactions from Cache:** On initialization, transactions are loaded from the cache if available.
2. **Syncing Data with Firestore:** If data is not available in the cache or needs refreshing, transactions are fetched from Firestore.
3. **Caching Transactions Locally:** Transactions are saved in Core Data when fetched from Firestore or updated locally.
4. **Deleting Cached Transactions:** When a transaction is deleted, it’s removed from both Firestore and Core Data to keep data in sync.

## How It Works

The loadTransactionsFromCache() function is called in the initializer to load transactions from Core Data if they exist. This allows the app to display cached transactions immediately, even if offline.
<img width="918" alt="image" src="https://github.com/user-attachments/assets/75a48950-aad8-43d6-bbb0-63bec06b9fde">
<br>
The getTransactionsForAllAccounts(forceRefresh: Bool) method is used to determine if we should load from Firestore or use cached data. If forceRefresh is true, data is fetched from Firestore, otherwise, it defaults to the cached transactions.
<img width="706" alt="image" src="https://github.com/user-attachments/assets/97df15e4-c800-4ab9-82e8-96770489fbb0">
<br>
When transactions are fetched from Firestore, they are cached using the cacheTransaction() function. This ensures that the latest data is stored locally.
<img width="795" alt="image" src="https://github.com/user-attachments/assets/3d302214-e1aa-4155-81ee-e2501d646945">
<br>
When a transaction is deleted, it’s removed from both Firestore and Core Data to maintain data consistency.
<img width="860" alt="image" src="https://github.com/user-attachments/assets/b27b4522-8edf-42d0-aa01-5f54a8bd3e22">

<br>

# Android strategy: Room
Similar to the iOS implementation, for SpendiQ we have implemented a cache fallback strategy in Kotlin. This strategy allows the app to quickly load data from a local cache (using Room as persistent storage on the device) and only rely on Firestore if the data is missing or out of date. This approach is beneficial for offline access, faster data retrieval and reduced network dependency.

## Room
We use Room in our app as it provides essential capabilities for managing and storing complex data in a structured way. Room allows us to persist transaction data locally on the device, ensuring that users can access their transaction history even when they are offline or if the app is closed. Unlike in-memory caches (such as the LruCache class), which store data temporarily, Room writes the data to the device storage, enabling reliable persistence between sessions. This ensures that user data is preserved between application launches, providing a seamless and uninterrupted experience.

## Implementation in the Transaction ViewModel
The fallback cache strategy was integrated into the TransactionViewModel class, which manages transactions by retrieving them, caching them and synchronizing the data between Firestore and Room. On startup, the application loads transactions from Room if they are available. If the data is not cached or needs updating, it is fetched from Firestore and then stored in Room for future reference. When users delete transactions, they are removed from both Room and Firestore to maintain data consistency.
