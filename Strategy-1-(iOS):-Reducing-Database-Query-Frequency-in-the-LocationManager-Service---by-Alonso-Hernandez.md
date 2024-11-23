### Micro-Optimization Strategy's Target File(s)

This first strategy focuses on optimizing the amount of data fetched from firebase inside the 'LocationManager' file, which is stored inside the 'Services' folder of the application project.


### Problem Identified

Currently, the method 'checkProximityToOffers()' fetches all documents from Firestore each time it runs, as it can be seen in the following code:

![image](https://github.com/user-attachments/assets/c01eec78-8610-4062-a60a-75f1ec4db758)

In line 58, there is an operation execution to bring all the documents from the offers collection to the user's device with a Firebase query. The problem with this current implementation is that there may be so many offers all over the world, and this single method can use a lot of memory and CPU resources.

### Current Performance Evaluation with Xcode's Profiling Tool


### Optimization Opportunity

The problem identified can be optimized by:

1. Caching offers locally and only querying Firestore if the cache is outdated.
2. Using Firestore's 'where' clause to fetch only nearby offers instead of all offers.


### Code Implementation of the Proposed Optimization:

The optimization strategy consists on caching Firestore results and their timestamps locally (e.g., in memory or local storage).
Also, before querying Firestore, checking if the cache is still valid (e.g., within the last 10 minutes).
Finally, using Firestore queries with location-based filters will also prove beneficial to improve app's performance and optimal resources utilization.

The following code shows the new implementation of this strategy:

