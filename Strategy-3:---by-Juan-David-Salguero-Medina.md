# “Lifecycle Optimization: Removing Redundant Calculations in onAppear for Improved Performance in SwiftUI”

A micro-optimization was implemented by removing redundant calculations in the onAppear lifecycle method of a SwiftUI view. The initialization of the selectedEmoji property was moved to its declaration, ensuring a default value without requiring repeated computation. This change reduced CPU usage by approximately 25%, improving performance and responsiveness, especially on the Main Thread, while also simplifying the code for better maintainability.


## Before MO

Before the micro-optimization, the SwiftUI view exhibited a total CPU usage of 264 ms, with 222 ms (84.1%) of the load concentrated on the Main Thread. Redundant calculations in the onAppear lifecycle method contributed to this overhead, leading to unnecessary resource consumption and slightly slower responsiveness during view rendering and updates. 
<img width="872" alt="Pasted Graphic 2" src="https://github.com/user-attachments/assets/97bdfc2c-ee91-48c5-8dde-02f8ac7baa42">
￼
### Code snippets 
￼
<img width="642" alt="@Environment(V dismiss) var dismiss" src="https://github.com/user-attachments/assets/c15cd12d-1aa6-44e5-a1e6-cf6d1d25838f">
<img width="682" alt=" Initialize form fields for editing" src="https://github.com/user-attachments/assets/f1189bd8-5bb7-4087-875c-06e49ec637db">

￼
## After MO

After the micro-optimization, the total CPU usage decreased to 198 ms, with the Main Thread consuming 176 ms (88.9%). By removing redundant calculations from the onAppear lifecycle method and initializing the selectedEmoji property directly, the CPU load was reduced by approximately 25%, resulting in improved performance and a more responsive user interface. The optimization also streamlined the code, making it more efficient and maintainable.
Despues de la micro

<img width="873" alt="Heaviest Stack Trace" src="https://github.com/user-attachments/assets/ef276522-fe46-4174-92b8-96c2f80efcc1">


### Code snippets
￼
<img width="729" alt="(State private var transactionType String = Expense" src="https://github.com/user-attachments/assets/823788a3-fd08-41f4-adec-3bc2249e5dc2">
<img width="649" alt="1 Initialize form fields for editing" src="https://github.com/user-attachments/assets/21b9aa35-de05-4ce3-87a3-93030812050a">

