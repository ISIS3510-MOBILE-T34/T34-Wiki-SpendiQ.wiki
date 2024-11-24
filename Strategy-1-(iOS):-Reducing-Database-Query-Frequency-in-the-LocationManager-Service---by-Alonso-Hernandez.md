### Strategy Description

 

### Micro-Optimization Strategy's Target File(s)

This first strategy focuses on optimizing the amount of data fetched from firebase inside the 'LocationManager' file, which is stored inside the 'Services' folder of the application project.

<img src="https://github.com/user-attachments/assets/540a6da8-c94e-46e1-b718-229121805f9a" alt="image" width="200" height="450"/>


### Problem Identified

Currently, the method 'checkProximityToOffers()' fetches all documents from Firestore each time it runs, as it can be seen in the following code:

![image](https://github.com/user-attachments/assets/c01eec78-8610-4062-a60a-75f1ec4db758)

In line 58, there is an operation execution to bring all the documents from the offers collection to the user's device with a Firebase query. The problem with this current implementation is that there may be so many offers all over the world, and this single method can use a lot of memory and CPU resources.

### Current Performance Evaluation with Xcode's Profiling Tool

CPU Performance when Launching the App and Getting inside the Offers Section:

![image](https://github.com/user-attachments/assets/200d6aec-b470-4ff3-8151-ff485624a234)

![image](https://github.com/user-attachments/assets/b50776a0-4c66-47a2-b638-206e23baa201)


### Optimization Opportunity

The problem identified can be optimized by:

1. Caching offers locally and only querying Firestore if the cache is outdated.
2. Using Firestore's 'where' clause to fetch only nearby offers instead of all offers.


### Code Implementation of the Proposed Optimization:

The optimization strategy consists on caching Firestore results and their timestamps locally (e.g., in memory or local storage).
Also, before querying Firestore, checking if the cache is still valid (e.g., within the last 10 minutes).
Finally, using Firestore queries with location-based filters will also prove beneficial to improve app's performance and optimal resources utilization.

The following code shows the new implementation of this strategy:

![image](https://github.com/user-attachments/assets/61fff729-b2b4-4153-a4a4-2eabe939e6bd)

![image](https://github.com/user-attachments/assets/c149af88-ae63-456a-b0c8-a457ce488922)

![image](https://github.com/user-attachments/assets/7dfa3df9-e8c8-4850-807e-fe66b974cbfc)

### Performance Evaluation After the Micro-Optimization with Xcode's Profiling Tool

![image](https://github.com/user-attachments/assets/47d012b7-6ee5-4e8f-83ca-a3708afa7cf9)

![image](https://github.com/user-attachments/assets/075974c0-c0f4-4989-9583-91c535bfbc19)



