### Strategy Description

This strategy focuses on optimizing memory usage and computational efficiency by replacing the default `HashMap` used in the `OffersViewModel` or similar areas with `ArrayMap`. `ArrayMap` is more memory-efficient for datasets with fewer than 1,000 entries, as it minimizes memory overhead compared to `HashMap`. This optimization reduces the app's memory footprint and improves performance by avoiding unnecessary object creation and rehashing operations inherent to `HashMap`.

---

### **Micro-optimization Implementation**

#### Step 1: Replace `HashMap` with `ArrayMap`

Previously, `HashMap` was used for storing key-value pairs related to offers or other similar mappings. The optimization involves replacing `HashMap` with `ArrayMap` to leverage its memory-efficient structure when handling fewer entries.

#### Example Before Optimization
```kotlin
// Using HashMap to store offer data
private val offersMap: HashMap<String, Offer> = HashMap()
```

#### Example After Optimization
```kotlin
// Using ArrayMap to store offer data
private val offersMap: ArrayMap<String, Offer> = ArrayMap()
```

#### Explanation
- **`ArrayMap` vs. `HashMap`**: While `HashMap` uses a hash-based structure with rehashing and bucket allocation, `ArrayMap` internally uses a flat array to store keys and values, which is more efficient for small datasets.
- **Memory Savings**: `ArrayMap` avoids creating extra objects for buckets and uses fewer objects overall, leading to reduced memory usage.
- **Performance Trade-off**: While `ArrayMap` might have slightly slower insertions and deletions compared to `HashMap`, its performance is sufficient for datasets smaller than 1,000 entries.

---

### Performance Evaluation

#### Metric: Memory Usage
The primary evaluation metric is the app's memory footprint, measured in kilobytes (KB) before and after the optimization.
* App in home page (reference page)
![image](https://github.com/user-attachments/assets/f147bb92-937d-4052-800a-497521d2cfe6)
_This image shows the app's memory usage when on the home page, used as a baseline for comparison._
* App in offers page (target page) - Before Optimization
![image](https://github.com/user-attachments/assets/bc40b454-bc0b-4020-9e4b-ddf4912643db)
_The memory usage of the app while displaying the offers page before applying the ArrayMap optimization._
* App in offers page (target page) - After Optimization
![image](https://github.com/user-attachments/assets/0a62217e-647f-4a5d-90cb-3e9364213305)
_The memory usage of the app while displaying the offers page after replacing HashMap with ArrayMap. Notice the reduced memory footprint._

#### Results

| **Metric**                   | **Before Optimization** | **After Optimization** | **Improvement** |
|-------------------------------|-------------------------|-------------------------|-----------------|
| Average Memory Footprint (KB)| 15.3 MB               | 14.9 MB               | 4 MB (2.61%)    |

#### Explanation
By replacing `HashMap` with `ArrayMap`, memory consumption was reduced by **2.61%** for the section managing offer data. The improvement stems from `ArrayMap`'s flat array structure, which avoids creating unnecessary objects and memory overhead inherent to `HashMap`. This optimization is particularly well-suited for managing smaller datasets, ensuring better memory efficiency without compromising functionality.

---

### Conclusions

The replacement of `HashMap` with `ArrayMap` in the `OffersViewModel` demonstrated a modest improvement in memory efficiency. The optimization resulted in a **reduction of 0.4 MB (2.61%)** in memory usage on the offers page. While the improvement may appear small in absolute terms, it highlights the effectiveness of using `ArrayMap` for smaller datasets by avoiding the overhead of hash buckets and rehashing operations.

This optimization is particularly beneficial in scenarios where the dataset size remains below 1,000 entries, allowing the app to utilize memory more efficiently without significant trade-offs in performance. The consistent reduction in memory usage indicates that such micro-optimizations can contribute to maintaining a leaner and more responsive app overall.