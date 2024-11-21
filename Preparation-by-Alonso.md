## 1. Eventual Connectivity Strategy Implemented: ECS3 from Wiki - about CAS feature

The app constantly checks the connectivity state of the user with the Implemented Service: ReachabilityManager which is an observable singleton object that publishes the state of the device: offline or online.

This check is mainly done by the monitor: NWPathMonitor()

When offline, notes are shown to inform the user and the caching strategies are used to fulfill the 'Network falling back to cache' strategy chosen. The notes are shown in the bubble offer lists and in the detailed views of the offers.

The OfferViewModel is the main responsible of checking the connectivity status and deciding whether to load cached data or fetch data from Firebase.

## 2. Caching Strategies

### a. Saving into Cache with CoreData and a DataModel created the information of the fetched Offers

When Offline, the cached data is shown completely, including the Offer Detailed view, to not lose the CAS feature value.

Important files: OfferViewModel, OfferBubbleView, OfferDetailView 

### b. Saving the images of the shops into Cache using a shared Singleton of ImageCacheManager 

This is done when a new offer is fetched by using:

cacheDirectory.appendingPathComponent(key) and guard let data = image.jpegData(compressionQuality: 0.8)

both in the list of offers and the Offer detailed view.

Important files: OfferViewModel, OfferBubbleView, OfferDetailView 

## 3. Multi-Threading / Concurrency Strategies

a. Location Manager: Background thread for database (offers documents in FireBase) querying using DispatchQueue.global. This ensures the database fetch operation doesn't block the main thread, and improves app responsiveness.

Code Snippet: "DispatchQueue.global(qos: .userInitiated).async {guard let documents = snapshot?.documents else { return } ... }"

b. Location Manager: Using a background thread for downloading images using URLSession. These images are the one used in the Offers notification to the users. This offloads image download tasks from the main thread, which ensures smooth UI performance.

Code Snippet: "DispatchQueue.global(qos: .utility).async {let dataTask = URLSession.shared.dataTask(with: url) ... } "

## 4. Local Storage Strategies



## 5. Implementation of my New Sprint 3 BQ with a new Feature as well (Feature 7)

![image](https://github.com/user-attachments/assets/a4f33141-44fc-4670-b4ca-8184f56bfab9)


