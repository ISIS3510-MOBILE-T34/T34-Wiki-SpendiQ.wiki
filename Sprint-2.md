## 1. [[Changes Made Since the Sprint 1]]

## 2. [[List of Business Questions and Analytics Engine]]

## 2. [[Analytics Pipeline]]

## 3. [[Architectural Design]]


## 4. Analytics Engine and Business Questions

## 6. Business Questions

### 6.1. Type 1

**1. In which platform and OS version has the app experienced the most crashes in the last 30 days?** <br>

&emsp;**Justification:** This question is critical for the development team as it provides actionable insights into the app's stability across different platforms and OS versions. By identifying the specific environments where the app is most prone to crashes, the development team can prioritize troubleshooting efforts, deploy targeted fixes, and optimize performance. This type of telemetry data is indispensable for maintaining the app's reliability and ensuring a seamless user experience, ultimately reducing user churn caused by technical issues. <br>

**2. On which platform and operating system versions has the app experienced the highest number of bugs in the last month?** <br>

&emsp;**Justification:** Knowing in detail the platforms and operating system versions where the app has experienced the most bugs is critical for the development team. This allows prioritizing the solution of specific bugs and optimizing the stability of the application. A quick and efficient response to these issues ensures that users do not experience interruptions, improving their satisfaction and reducing the likelihood of them abandoning the app due to technical issues. This metric can also inform the need for additional testing in certain environments before future upgrades.


### 6.2. Type 2

**1. At which time of the day do users most frequently log into their daily cash expenses?** <br>

&emsp;**Justification:** Understanding the time of day when users are most active allows the development team to tailor the app's user experience to these peak usage periods. For instance, this data can inform decisions about when to push updates or engage users with notifications. By aligning app interactions with user behavior, the app can enhance user satisfaction and increase engagement, leading to higher retention rates.

**2. How many days has it been since the app gave the user any financial guidance?** <br>

&emsp;**Justification:** This question focuses on the app’s ability to provide consistent, personalized financial advice, which is a key aspect of user experience. If users are not receiving timely guidance, it may signal a need for the development team to adjust the app's algorithms or notification system to ensure that users remain engaged and benefit from the app's features. Maintaining regular user engagement through personalized content is crucial for fostering long-term loyalty.

**3. Does the app report to the user about their specific limit every time they surpass it?** <br>

&emsp;**Justification:** This question assesses the effectiveness of the app's notification system in aiding users' financial management. By ensuring that users are promptly informed when they exceed their set limits, the app can help them make better financial decisions. This feature directly impacts the user experience by providing real-time feedback and encouraging responsible spending, which can enhance the perceived value of the app.

**4. Does the app send a notification every time the user is located in an expensive location?** <br>

&emsp;**Justification:** This question explores the app's context-aware functionality, which can significantly enhance user experience by providing timely and relevant notifications. By alerting users in real-time when they are in potentially costly areas, the app adds a layer of proactive financial management, which can be a unique selling point and a critical factor in user satisfaction and retention.


### 6.3. Type 3

**1. How does the frequency of manual expense entry versus automated transaction importing correlate with user retention and overall satisfaction with the app?** <br>

&emsp;**Justification:** This question is designed to analyze the impact of different app features on user engagement and satisfaction. By examining how users interact with manual versus automated features, the development team can identify which methods are more effective in retaining users and ensuring they are satisfied with the app. These insights can guide future development efforts, such as enhancing the most popular features or simplifying less-used ones, to optimize the overall user experience.

**2. How many times a day, on average, do users go between checking their budget statistics in the app?** <br>

&emsp;**Justification:** This question provides insights into user engagement with one of the app's core features—budget tracking. Understanding how frequently users interact with their budget statistics can help the development team assess the feature's value and identify opportunities for improvement. Frequent engagement might indicate that the feature is highly valued, whereas infrequent use could suggest that enhancements are needed to make the feature more user-friendly or informative

**3. Which features of our budgeting tools are used most frequently by users who have successfully reduced their monthly expenses by 10% or more?** <br>

&emsp;**Justification:** By identifying which features are most effective in helping users achieve significant financial goals, this question informs the development team about which aspects of the app to promote or further develop. Understanding successful user behavior allows the team to prioritize features that have a proven impact on users' financial health, thereby enhancing the app's effectiveness and appeal

**4. What percentage of recommendations given based on a person's current location were followed by users in the last month?** <br>

&emsp;**Justification:** This question seeks concrete data on the effectiveness of location-based notifications. Knowing how many recommendations have been followed allows the development team to assess the real impact of this functionality on users' financial decision making. This analysis is key to determine if the feature is meeting its objective, or if it needs to be improved to maximize user interaction and added value.


### 6.4. Type 4

**1. What percentage of our app users show spending patterns indicative of being able to pay for premium features?** <br>

&emsp;**Justification:** This question is crucial for identifying potential revenue opportunities. By analyzing user spending patterns, the app can segment its user base to target those most likely to convert to premium features. This data-driven approach enables the business to optimize its monetization strategy, ensuring that premium offerings are marketed to the users who are most likely to afford and benefit from them.

**2. Which are the top 10 users who have made the most purchases in a specific area of the city in the last 3 months?**

**Justification:** This question allows the app to identify its most active users within a particular geographic zone. By analyzing purchase data, the app can pinpoint these high-value customers and use this information to collaborate with restaurants in that area. The restaurants can then offer exclusive promotions or special gifts to these top users through the app, rewarding loyalty and encouraging continued spending. This strategy can also benefit our revenue model by receiving some commission or payment from the restaurants that can get the users to use those special offers and purchase more from them.

### 6.5. Type 5

**1. How does the frequency of setting and achieving savings goals correlate with user retention rates and overall financial health indicators?** <br>

&emsp;**Justification:** This question combines elements from multiple types, as it not only explores user behavior and engagement (Type 2/3) but also ties these factors to broader business metrics like retention and financial health (Type 4). By analyzing this correlation, the app can identify key drivers of user success and loyalty, which can inform both feature development and marketing strategies. The insights gained can help refine the app’s value proposition, making it more attractive to both existing and potential users

**2.According to the last month of operation, did the use of location-based spending recommendations make an impact in the frequency of user engagement with the app and the app performance in terms of stability and load times?**

**Justification:**
This question combines Type 2 (direct user experience improvement) with Type 1 (app telemetry). It evaluates how providing personalized, location-based spending recommendations (Type 2) influences user engagement, such as how often users interact with the app, while also monitoring the app’s performance metrics like stability and load times (Type 1). This helps the development team know if the app balance is correct by enhancing the user experience with maintaining smooth app performance, ensuring that personalized features don’t lead to performance degradation.




## 5. List of *implemented features*

## 6. Ethics Component
To watch the video [click here](https://youtu.be/nW5l_b4rTsM)