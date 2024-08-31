# 2. IOS app review
**App name:** CodeEdit for macOS
<br>
**repository link:** https://github.com/CodeEditApp/CodeEdit?tab=readme-ov-file
<br/>
## App description
### Problem and motivation
This app is very well documented and so for that they describe the problem and the motivation they had to propose this idea.
<br/>
<br/>
**Problem:** Most editors in use today rely on Electron or other cross-platform frameworks, limiting their ability to fully utilize system resources. While Xcode provides a native experience, it is specifically designed for projects targeting Apple platforms.
<br/>
<br/>
**intention:** We think developers working on projects not written for Apple platforms deserve that same macOS-native experience we get with Xcode while unlocking the full potential of the Mac.
<br/>
<br/>
The idea they are generating is CodeEdit: a code editor that allow users to have a native experience in MacOS even if they are not doing an IOS-oriented project

### features

We think the main feature is ofcourse, supporting not IOS-oriented projects but added to that is the capability to transition from a lightweight experience like TextEdit to a complete rich-feature experience like Xcode.
![image](https://github.com/user-attachments/assets/d6951b8f-5764-4989-80c9-68eb02e1d9f6)
According to the app's community included features are:
- syntax highlighting
- code completion
- project find and replace
- snippets, terminal
- task running
- debugging
- git integration
- code review
- extensions
<br/>
Here is a more Xcode experience but notice how the files are not Swift files but jsx
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/06f54ee9-2c79-435a-80c2-bba1097d6c4a">
<br/>
<br/>
In this image the usage is more simple as the UI is more similar to the native TextEdit app 
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/daad91fc-f200-4767-883a-b2a03d60aae3">

### Revenue Model

This is an open source project so people is able to contributte freely but in case they want to financially support the project, anyone can pay a monthly fee to gain different badges, priorization in code issues and other benefits. Otherwise people can make a one-time support if they don't want to be an official sponsor.
<br/>
(here you can view the different benefits according to the monthly fee and in case you want, the leading team)
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/08b816dd-6877-4884-8ff8-e4ccd59c29aa">
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/9faffbf1-24d3-474a-8f3c-fcad67ea6167">
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/76b124d9-72ce-427d-bb0c-5da73e961ec5">
(All photos were taken from the GitHub page from this project)

### Downloads
Currently, this repository has 20.8k starts, 997 forks, and 33 releases. also, the last commit was a week ago, indicating that this is an active project and people are working on it.
<br/>
<br/>
It may be relevant to mention that the project has currently 10 sponsors and 40 past sponsors. 
<br/>
<br/>
What we find interesting about this repository is how well-organized it is. it seems to be a very serious project in which the leading team is trying to achieve the purpose they initially had and have a very clear path on how to do it. 

## Repository description
As we already said, this is a very well-organized repository with a readme file that contains images, descriptions, and everything a new user needs to know to understand both the project and the community. 
### Statistics
As for the languages used:
<br/>
1. Swift: 98.5%
2. Shell: 1.2%
3. Other: 0.3%
This is a good indicator that this is a native IOS app

***

As for the repository, the main stats are:
1. 2049 commits (the last one from a week ago)
2. 19 branches
3. 20.8 starts
4. 997 forks
5. 33 releases (the last one from a week ago)
6. 5 v.x releases and 28 from alpha versions
7. 126 contributors
8. 219 issues (they can be from UI, Architecture/API, or Editor view)
9. 987 pull requests (10 open and 977 closed)

***

Here we can see some GitHub insights to prove that the contributions to this project are consistent
<br/>
Code Frequency
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/a705d403-4ab7-4802-bd52-602d0cddab91">
Pulse
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/f250854b-a789-4ab4-9340-7e9e039b5223">
Contributors
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/9f5c915d-4d29-46e8-8675-8e561245d5ad">

***
They also have a very complete wiki that explains everything in more detail than the readme file in the main page
<img width="1512" alt="image" src="https://github.com/user-attachments/assets/8c1292ea-c7d0-46b6-8cf8-9300e597bfe3">



## Bussines Questions
**Type 2: Direct User Experience Improvement**
<br/>

**BQ 1:** _How many times has the user used the 'Find and Replace' feature in the last week?_

a. The data source would primarily come from the app’s event logs. Each time a user engages with the "Find and Replace" functionality, an event is recorded in these logs, capturing not just the action but also relevant metadata such as timestamps, the context of usage, and potentially the type of file or document being edited. This data could be accumulated in an internal analytics system, or it might be integrated with an external analytics service like Google Analytics, provided data privacy is maintained. Additionally, telemetry data plays a crucial role here by continuously tracking usage patterns across different sessions, which can then be stored in a centralized database for further analysis. If the app supports offline usage, some of this data might be temporarily cached locally on the user’s device before syncing with the server, ensuring that even offline interactions are accounted for when the data is aggregated and analyzed.

b. This information is displayed on the mobile app in a user-friendly dashboard under a "Usage Statistics" section. The app present this data in the form of a simple bar chart or list that shows the frequency of use for different features, including "Find and Replace." This not only allows users to see their recent activity but also helps them understand which tools they rely on the most, potentially improving their workflow by highlighting underused features that could be beneficial.



**BQ 2:** _How much time does a typical user spend using the 'Split View' functionality compared to other features?_

a. The data would be sourced from various tracking mechanisms within the app. Specifically, session tracking would be implemented to measure the duration of time the "Split View" is active, starting when the user engages the feature and stopping when they navigate away or close the application. The app might also collect detailed user interaction data, monitoring which UI components are actively in use and for how long. This data would be sent to a backend service that is designed to handle large volumes of time-series data, making it possible to analyze patterns over time. Cloud-based analytics tools like AWS CloudWatch could be employed to log this information, providing an in-depth understanding of how long users engage with "Split View" relative to other features, and enabling the identification of potential areas for UX/UI improvement.

b. The app could display this data as part of a broader "Time Spent" analysis. Within a dedicated section of the app, users see pie timelines that break down their session time by feature, with "Split View" highlighted alongside other commonly used tools. This visual representation enable users to gain insights into their productivity patterns and adjust their usage to maximize efficiency, perhaps by prioritizing features that save them the most time.

**Type 4: Benefits from Data**
<br/>

**BQ 3:** _During which hours of the day are CodeEdit’s advanced features, such as Git integration or the built-in terminal, used the most?_

a. The data source would consist of detailed user activity logs, which capture every interaction with these advanced features along with precise timestamps. Server-side logging would be particularly useful here, especially for actions that require communication with external servers, such as Git commands that involve pulling or pushing code. These server logs can provide a clear picture of peak usage times by aggregating data on when these commands are most frequently executed. Moreover, the app’s telemetry system would continuously monitor and collect granular data on the usage of advanced features, correlating this data with specific times of day. This telemetry data might then be stored in a data warehouse, where it can be analyzed alongside external factors like industry trends or user demographics, providing deeper insights that could inform business decisions, such as optimizing the app’s performance during peak hours or identifying prime times for targeted promotions.

c. By analyzing peak usage times, the app’s developers can optimize performance during those hours, ensuring that the app runs smoothly when user activity is highest. Additionally, this information can be leveraged for strategic business decisions, such as timing the release of new features or updates when users are most active, or for placing targeted promotions and in-app messages that align with user habits. Ultimately, this data-driven approach can lead to improved user satisfaction, better retention rates, and the potential for increased revenue through targeted marketing and premium feature upsells.



