### Micro-Optimization Strategy for Location-Based Offers in iOS App

---

### Scenario Description

The app provides users with a list of nearby special offers based on their current location. A critical section, "Special Offers," displays all fetched offers within a 1 km radius. The previous implementation fetched all offers every 10 seconds, even when the user remained stationary, leading to unnecessary data traffic and increased system load.

For example, if thousands of offers are available globally, this behavior generates significant network traffic and CPU usage, negatively affecting the app's performance and user experience. This optimization strategy addresses this issue by introducing a **minimum distance threshold** for re-fetching.

---

### Problem Identified

#### Screenshot 1: Special Offers Section

<img src="special_offers_screenshot.png" alt="Special Offers Section" width="300">

- This section displays fetched offers based on the user's location.
- **Before Optimization**: The app fetched all offers every time the section was opened, regardless of whether the user's location changed significantly.  
- **Problems**:
  - Excessive network data usage.
  - Increased system load due to continuous fetching.
  - Unnecessary strain on Firebase and device resources.

#### Screenshot 2: `checkProximityToOffers` Method

<img src="check_proximity_method.png" alt="Check Proximity to Offers Method" width="300">

- The `checkProximityToOffers` method is part of the `LocationManager` file.
- **Problem**: This method lacks a filter to determine if the user's location has changed significantly before re-fetching offers. Fetching triggers every 10 seconds regardless of proximity changes.

---

### Performance Evaluation (Before Optimization)

#### Screenshot 3: Data Received Before Optimization

<img src="data_received_before.png" alt="Data Received Before Optimization" width="300">

- **Observations**:
  - 955.33 KiB of data fetched in a single session.
  - This amount is nearly double compared to the optimized code.

#### Screenshot 4: System Load Before Optimization

<img src="system_load_before.png" alt="System Load Before Optimization" width="300">

- **System Load**: 3.0, indicating heavy strain during continuous fetching.
- **Xcode Profiling Tool Context**:
  - High CPU usage due to repeated fetching processes.
  - Performance bottleneck caused by unnecessary operations.

---

### Optimization Strategy

#### Description

1. **Introduce a Minimum Distance Threshold**:  
   - Implement a check to fetch offers only if the user moves beyond a pre-defined distance.
   - Avoid continuous fetching when the user remains stationary or moves insignificantly.

2. **Fetch on Section Re-Entry**:  
   - Prevent automatic re-fetching while the user stays within the "Special Offers" section.
   - Trigger fetching only when the user exits and re-enters the section.

#### Code Implementation (Optimized `checkProximityToOffers`)

```swift
func checkProximityToOffers() {
    let minimumDistance = 100.0 // in meters
    if let lastLocation = self.lastFetchedLocation {
        let distance = currentLocation.distance(from: lastLocation)
        if distance < minimumDistance {
            print("User has not moved significantly. Skipping fetch.")
            return
        }
    }
    self.lastFetchedLocation = currentLocation
    fetchOffersFromFirestore()
}
```

---

### Performance Evaluation (After Optimization)

#### Screenshot 5: Data Received After Optimization

<img src="data_received_after.png" alt="Data Received After Optimization" width="300">

- **Observations**:
  - Data usage reduced to **469.15 KiB**, a decrease of ~51%.
  - Optimization ensures data fetching only when necessary.

#### Screenshot 6: System Load After Optimization

<img src="system_load_after.png" alt="System Load After Optimization" width="300">

- **System Load**: Reduced to **1.0**, a ~67% improvement.
- **Xcode Profiling Tool Context**:
  - Substantially lower CPU usage due to minimized fetching.
  - Improved device resource utilization.

---

### Conclusions

#### Changes Implemented

1. Added a **minimum distance threshold** in the `checkProximityToOffers` method to avoid unnecessary re-fetching.
2. Restricted fetching to occur only when:
   - The user moves significantly beyond a defined threshold.
   - The user re-enters the "Special Offers" section.

#### Impact on Performance

- **Network Data Traffic**:
  - Reduced by ~51% (from 955.33 KiB to 469.15 KiB).
- **System Load**:
  - Reduced by ~67% (from 3.0 to 1.0).
- **User Experience**:
  - Smoother app performance with less resource strain.
  - Faster loading times and reduced battery usage.

These micro-optimizations significantly enhance app efficiency while maintaining seamless functionality for users.