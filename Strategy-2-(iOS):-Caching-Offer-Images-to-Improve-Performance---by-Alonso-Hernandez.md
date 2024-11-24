### Strategy Description

This strategy focuses on reducing the computational workload involved in displaying images for offers within the "Special Offers" section. Previously, the app retrieved the shop image for each offer from its URL every time the section was loaded, requiring the CPU and GPU to handle the full data of the image and render it repeatedly. To address this, an image caching mechanism was introduced to store the images locally, allowing the app to retrieve them from cache rather than downloading them again. This optimization minimizes the load on both the CPU and GPU, thereby improving the app's responsiveness and reducing power consumption.


#### Screenshot 1: Special Offers Section

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/540a6da8-c94e-46e1-b718-229121805f9a" alt="Special Offers Section" width="300">
    <p><i>As it can be seen, in the right part of an Offer description, an image can be found. This image is retrieved from a web URL and painted in the app, which requires CPU and GPU computational resources.</i></p>
</div>

---

### Optimization Strategy Implementation

The optimization was implemented through the creation of an `ImageCacheManager` class, a centralized component responsible for managing the caching of images locally. This class provides methods to save images to cache, retrieve them by a key, and clear outdated entries. Additionally, the `OfferViewModel` was updated to integrate this caching logic, ensuring that offer images are cached when they are initially fetched and retrieved efficiently for subsequent loads.

The following code highlights the key components of this implementation:

#### `ImageCacheManager`

```swift
class ImageCacheManager {
    static let shared = ImageCacheManager() // Singleton instance
    private let cacheDirectory: URL

    private init() {
        let paths = FileManager.default.urls(for: .cachesDirectory, in: .userDomainMask)
        cacheDirectory = paths[0].appendingPathComponent("OfferImages")
        
        if !FileManager.default.fileExists(atPath: cacheDirectory.path) {
            try? FileManager.default.createDirectory(at: cacheDirectory, withIntermediateDirectories: true, attributes: nil)
        }
    }

    func saveImage(_ image: UIImage, forKey key: String) {
        let fileURL = cacheDirectory.appendingPathComponent(key)
        guard let data = image.jpegData(compressionQuality: 0.8) else { return }
        try? data.write(to: fileURL)
    }

    func loadImage(forKey key: String) -> UIImage? {
        let fileURL = cacheDirectory.appendingPathComponent(key)
        guard FileManager.default.fileExists(atPath: fileURL.path) else { return nil }
        return UIImage(contentsOfFile: fileURL.path)
    }

    func clearCache(forKeys keys: [String]) {
        keys.forEach { key in
            let fileURL = cacheDirectory.appendingPathComponent(key)
            try? FileManager.default.removeItem(at: fileURL)
        }
    }
}
```

#### Integration in `OfferViewModel`

```swift
func removeOldOfferImages(newOffers: [Offer]) {
    let newOfferKeys = Set(newOffers.compactMap { $0.id })
    let currentOfferKeys = Set(offers.compactMap { $0.id })
    let removedOffers = currentOfferKeys.subtracting(newOfferKeys)
    ImageCacheManager.shared.clearCache(forKeys: Array(removedOffers))
}

func fetchOffers() {
    db.collection("offers").getDocuments { [weak self] snapshot, error in
        guard let self = self else { return }
        var fetchedOffers: [Offer] = []
        
        for doc in snapshot?.documents ?? [] {
            let data = doc.data()
            guard let id = doc.documentID,
                  let shopImageURL = data["shopImage"] as? String else { continue }
            
            // Fetch or load the image
            let cachedImage = ImageCacheManager.shared.loadImage(forKey: id)
            if cachedImage == nil {
                // Download image and save to cache
                URLSession.shared.dataTask(with: URL(string: shopImageURL)!) { data, _, _ in
                    if let data = data, let image = UIImage(data: data) {
                        ImageCacheManager.shared.saveImage(image, forKey: id)
                    }
                }.resume()
            }

            // Append offer
            fetchedOffers.append(Offer(id: id, shopImage: shopImageURL))
        }

        DispatchQueue.main.async {
            self.removeOldOfferImages(newOffers: fetchedOffers)
            self.offers = fetchedOffers
        }
    }
}
```

---

### Performance Evaluation

#### Screenshot 2: CPU Profiler Before Optimization

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/b716ec4f-3d2f-43ba-b767-3f4bca3cbad8" alt="CPU Profiler Before Optimization" width="800">
    <p><i>The CPU Profiler graph above illustrates the workload generated when opening the "Special Offers" section before the optimization. A significant peak of **243.0% CPU usage over 10 ms** is observed. This indicates the heavy processing required to download and render offer images dynamically. Such high peaks can cause performance degradation, particularly on lower-end devices, leading to poor user experience.</i></p>
</div>

#### Screenshot 3: CPU Profiler After Optimization

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/b8534382-5895-4f50-af00-83b104f64e77" alt="CPU Profiler After Optimization" width="800">
    <p><i>After implementing the caching mechanism, the CPU Profiler shows a reduced peak of **176.5% CPU usage over 10 ms** when opening the same section. This significant reduction demonstrates the effectiveness of caching in reducing the computational load. By avoiding redundant downloads and rendering processes, the app achieves smoother performance and better resource efficiency.</i></p>
</div>

#### Explanation of CPU Profiler and Performance Impact

The CPU Profiler is a tool that measures the percentage of CPU utilization by an app over a specific period. High peaks, such as the one observed before optimization, indicate substantial computational overhead, which can lead to reduced responsiveness, higher power consumption, and increased device heat. Reducing these peaks enhances the scalability of the app, allowing it to handle more users or content without compromising performance.

---

### Conclusions

The introduction of an image caching mechanism resulted in a significant improvement in app performance. By caching shop images locally, the CPU and GPU workload required to download and render images dynamically was minimized. This reduced the CPU utilization peak from **243.0% to 176.5%**, representing a **27.3% decrease in CPU load**. Additionally, the caching mechanism streamlined the user experience, with faster load times and reduced energy consumption on user devices.

This optimization not only improved the app's responsiveness but also increased its scalability, enabling it to handle larger datasets and more users without impacting performance. Such enhancements are critical for delivering a seamless and efficient user experience in a resource-intensive mobile application.