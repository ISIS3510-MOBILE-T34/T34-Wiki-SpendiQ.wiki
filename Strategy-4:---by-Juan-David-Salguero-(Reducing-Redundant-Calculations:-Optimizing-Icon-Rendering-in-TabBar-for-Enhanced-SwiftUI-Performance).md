# Reducing Redundant Calculations: Optimizing Icon Rendering in TabBar for Enhanced SwiftUI Performance

A micro-optimization was implemented to reduce redundant calculations in the Icon component within the TabBar view. By precomputing values such as circleColor and offsetValue, the rendering process was streamlined, reducing total CPU usage by 6.9% and improving performance in UIKitCore by 6.7%. This optimization made the rendering of icons more efficient, particularly when interacting with the TabBar, and simplified the code for better maintainability. Even though this MO don’t represent a big impact in performance, an accumulation of this MO in the code surely does.

## Before MO

Before the optimization, the Icon component in the TabBar view relied on repeated calculations of derived values, such as isSelected || isSpecial, within its body. These redundant computations contributed to higher CPU usage, with a total of 885 ms, where 701 ms (79.2%) was spent on the Main Thread. The heavy reliance on UIKitCore for rendering (~548 ms) indicated inefficiencies in the rendering process, especially when handling multiple icons or frequent interactions. This created room for improvement in reducing processing overhead and enhancing responsiveness.

<img width="874" alt="Pasted Graphic 8" src="https://github.com/user-attachments/assets/60fa920d-97e2-4cc7-966f-fe4129431699">


### Code snippets
<img width="627" alt="Pasted Graphic 10" src="https://github.com/user-attachments/assets/fb1961c5-5162-483b-a796-600f0c674a89">

￼

## After MO
After the optimization, redundant calculations in the Icon component’s body were replaced with precomputed variables (circleColor and offsetValue), reducing repetitive evaluations of isSelected || isSpecial. This change improved efficiency, lowering total CPU usage from 885 ms to 824 ms (a 6.9% improvement) and decreasing the rendering time in UIKitCore from 548 ms to 511 ms. The Main Thread’s workload also slightly decreased from 701 ms to 690 ms, enhancing overall performance and responsiveness, especially during interactions with the TabBar. Additionally, the code is now more maintainable and easier to read
<img width="873" alt="Pasted Graphic 9" src="https://github.com/user-attachments/assets/d9403457-0b1d-456c-b14f-baff4a9dc6ba">


### Code snippets
<img width="669" alt="Pasted Graphic 11" src="https://github.com/user-attachments/assets/b5a09c79-807b-488a-95e3-3df47871b8b6">

￼
