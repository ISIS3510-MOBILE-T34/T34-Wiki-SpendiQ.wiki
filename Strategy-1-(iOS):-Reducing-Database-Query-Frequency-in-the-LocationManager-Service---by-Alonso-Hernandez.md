Here’s the markdown version with centered images and descriptions added using HTML:

---

### Micro-Optimization Strategy for Location-Based Offers in iOS App

---

### Scenario Description

The app provides users with a list of nearby special offers based on their current location. A critical section, "Special Offers," displays all fetched offers within a 1 km radius. The previous implementation fetched all offers every 10 seconds, even when the user remained stationary, leading to unnecessary data traffic and increased system load.

For example, if thousands of offers are available globally, this behavior generates significant network traffic and CPU usage, negatively affecting the app's performance and user experience. This optimization strategy addresses this issue by introducing a **minimum distance threshold** for re-fetching.

---

### Problem Identified

#### Screenshot 1: Special Offers Section

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/540a6da8-c94e-46e1-b718-229121805f9a" alt="Special Offers Section" width="300">
    <p>This section displays fetched offers based on the user's location. Previously, offers were fetched every time the section was opened, regardless of location changes, leading to high data usage and system load.</p>
</div>

#### Screenshot 2: `checkProximityToOffers` Method

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/c01eec78-8610-4062-a60a-75f1ec4db758" alt="Check Proximity to Offers Method" width="300">
    <p>The `checkProximityToOffers` method lacks a filter to determine significant location changes, causing continuous re-fetching of offers, even when the user stays stationary.</p>
</div>

---

### Performance Evaluation (Before Optimization)

#### Screenshot 3: Data Received Before Optimization

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/200d6aec-b470-4ff3-8151-ff485624a234" alt="Data Received Before Optimization" width="300">
    <p>Data usage before optimization: 955.33 KiB fetched during continuous re-fetching. This demonstrates the inefficiency of the original implementation.</p>
</div>

#### Screenshot 4: System Load Before Optimization

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/b50776a0-4c66-47a2-b638-206e23baa201" alt="System Load Before Optimization" width="300">
    <p>System load before optimization: 3.0, indicating high CPU usage due to repeated fetch operations.</p>
</div>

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

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/47d012b7-6ee5-4e8f-83ca-a3708afa7cf9" alt="Data Received After Optimization" width="300">
    <p>Data usage after optimization: 469.15 KiB, a ~51% reduction, demonstrating more efficient data fetching.</p>
</div>

#### Screenshot 6: System Load After Optimization

<div style="text-align: center;">
    <img src="https://github.com/user-attachments/assets/075974c0-c0f4-4989-9583-91c535bfbc19" alt="System Load After Optimization" width="300">
    <p>System load after optimization: 1.0, a ~67% reduction, indicating significantly reduced CPU usage.</p>
</div>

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