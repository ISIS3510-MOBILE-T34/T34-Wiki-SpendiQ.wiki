# **First UI/UX Design Decisions**

In this MicroSprint, whose delivery is optional, we will define the value proposal and UI/UX details of our proposal. You can find that information in the following sections:

## 1. SpendiQ Value Propositions
SpendiQ is a personal finance mobile application that can be used by anyone with an active bank account or virtual wallet, but our main target audience is college students and early to middle-aged adults. Our purpose is, through technology, to make users aware of their daily expenses so that, given certain objectives, they can meet financial goals such as controlling weekly expenses, projecting savings or even suggesting places to save money.

Our value proposition is different from the rest of the competition, given that the applications that are used today for the management of accounts and personal finances, are mostly offered by each of the banks or virtual wallets, so at the time of organizing finances, you must be aware of many accounts, taking away the fact that these applications do not have all the same features and facilities. SpendiQ proposes to gather in one place all your money (it will not be used to make payments or transfers), this way, you know in a couple of taps how much money you have in your bank accounts and virtual wallets. 

For the vast majority of transactions made today, banks issue a kind of confirmation to the user's cell phone, informing the type of transaction that has been made, whether it is a deposit or a transfer, etc. SpendiQ will use these text messages to automate these accounts and keep track of our users' income and expenses. In case our user makes any kind of transaction in physical money, he will also be referred to have a “cash” account in order to keep track of his physical purchases. 
Another factor that SpendiQ takes into account is the location of the transactions. So with this information we will be able to detect consumption patterns, and be able to suggest to our users, depending on their goals, places like restaurants, bars or similar supermarkets that help them to save money. 


## 2. UI/UX Design Aspects

For the UI prototype we tried to combine Neumorphism and a flat design as we thought that the neumorphic style was just perfect for a financial app to give the user a tech-modern sensation and the flat style to not overwhelm the user’s eyes in an attempt to create a simple and clean UI.

![image](https://github.com/user-attachments/assets/71224a33-6a44-4cb0-9852-c1df71623437)

### 2.1 Color Palette and Justification of the Choices

1. Primary Color: #4A7AFF (Bright Blue)
Justification: Blue is often associated with trust, stability, and professionalism, making it an excellent choice for a finance app. This bright shade is eye-catching and modern, conveying a sense of innovation and reliability.
2. Secondary Color: #00C896 (Teal Green)
Justification: Green traditionally symbolizes money and growth. This teal shade adds a fresh, contemporary feel while maintaining the financial association. It can be used for positive indicators like savings or income.
3. Background Color: #F5F7FA (Light Gray-Blue)
Justification: This light, neutral color provides a clean backdrop for the app's content. It's easy on the eyes for prolonged use and helps other colors stand out without causing visual fatigue.
4. Text Color: #2D3748 (Dark Blue-Gray)
Justification: This deep, muted color ensures good readability against the light background. It's softer than pure black, reducing eye strain while maintaining sufficient contrast for accessibility.

This palette combines professional blues with fresh greens and warm accents, creating a balanced and trustworthy appearance suitable for a finance app. The colors work well together in both light and dark modes, offering flexibility in design. The combination aims to convey reliability and innovation while providing a pleasant user experience.

### 2.2 Fonts
For SpendiQ, we have selected **Helvetica** as the primary font for the app. Helvetica is a **sans-serif** font, which is ideal for digital interfaces due to its clean, modern, and highly readable design. Here's why Helvetica works perfectly for our app:

- **Legibility**: Helvetica offers great readability at small and large sizes, which is crucial for a mobile-first application like SpendiQ.
- **Neutrality**: Its simple, timeless look allows it to fit seamlessly into the app’s minimalist design without overwhelming the user.
- **Consistency**: Helvetica maintains consistency across different platforms and screen resolutions, ensuring a coherent experience for users.

By using a **sans-serif font** like Helvetica, we emphasize clarity and a modern, approachable style in our UI, contributing to a user-friendly experience.

Get Helvetica at: [MyFonts: Helvetica](https://www.myfonts.com/collections/helvetica-font-linotype?tab=familyPackages&queryId=&eventName=Product%20Clicked&index=universal_search_data&objectIDs=5834499000&positions=3)

![HelveticaSpecimenCH](https://github.com/user-attachments/assets/a6d31bdc-8591-4601-bef5-66e2a2143b05)

Image taken from [Wikipedia: Helvetica](https://en.wikipedia.org/wiki/Helvetica)

### 2.3 Icons and images that will be used in the app

![WhatsApp Image 2024-09-14 at 1 31 12 AM](https://github.com/user-attachments/assets/7737e252-56f5-40d9-97ee-b52bf587355f)

We chose to go with a combination of neumorphism and flat design elements. The purpose of this is to create an intuitive but at the same time eye-catching UI, so the users are kept engaged with the app. As neumorphism provides a soft, tactile feel, making elements look almost touchable, while flat design keeps the interface clean and straightforward. It also makes us unique compared to other finance-management apps, which are usually more flat focused. 

### 2.4 UI Prototype

For the first App prototype, the team tried to divide the main section into three sections, the user accounts resume, the main section for the user to have a view of relevant information regarding its financial habits, goals and transactions recordings. 

| ![Imagen 1](https://github.com/user-attachments/assets/7e02ada3-2794-4f47-9bff-29e1ae643892) | ![Imagen 2](https://github.com/user-attachments/assets/1bcfaf4d-7b21-4690-a6cc-5be5b86503a6) |
|---|---|

The last part but not defined quite well yet, is the CAS related section in where we are planning to give the users some combos, promos or relevant information based on its spatial location (thats why it is not visible yet in the mockup)

We also define 4 main sections for the bottom bar which are, home, promos, accounts and profile which are quite familiar and intuitive to understand what is each of them about. The only new could be the promos section which is again, related to the CAS feature. 

As for the UX we are yet defining all the flows but we’re trying to make every screen reachable within 3 clicks maximum. We also understand the importance of having icons big enough, paddings, margins and colors that generate a better experience for the users and being aware that each platform have safety areas like the notch or Dynamic Island from IOS and the bottom bars or buttons in android.

### 2.4 Navigation Patterns

In this section, we would like to show a common route that a user could take when navigating our App.
For showing this navigation pattern, we will take one of the proposed UI designs by the team, modify it lightly and provide a flow of actions that can be performed and the expected results in terms of the content that the app displays.

In general, we want our app to be very simple to navigate in order for the users to keep using it with high frequency. For this, we want to follow the recommendation of having all information to 3 or 4 clicks of distance.

**Navigation Pattern Example: Checking Detailed Information about 2 Specific Transactions within One Bank Account**

Let's think about an user called Juan David, who opens SpendiQ at 11 a.m. in the morning in order to see his Bancolombia account balance.
At first, he encounters the Main View, with a general overview of the accounts he has linked into SpendiQ along with a Summary of the goals he has for saving money and the application navigation bar.

![image](https://github.com/user-attachments/assets/079cb981-ca97-4c34-a1cb-cc609827f48a)

Now, let's consider that Juan David clicks in the Bancolombia account overview, he is now granted with a bigger section that shows a summary of the Income, Expenses and Last movement of the Bancolombia account.

![image](https://github.com/user-attachments/assets/225e3aa9-815d-43a9-9d73-7c86d1809a1d)

Now that he has seen the total income, outcome and last movement money amount, he would like to see a detailed list of the incomes he has had. To accomplish that, he clicks in the Income section and is presented with a list of well organized movements related to receiving money into his account.

![image](https://github.com/user-attachments/assets/fec0c090-0198-4fcd-96b0-fbeaa9439cd1)

He gets interested in knowing more details about his last money income transaction like: where he was when he received the money, what was the amount received, what's the name of the transaction and when did he receive it. To accomplish that, he does a final click in the first movement that appears in the list and is granted with the following detailed view.

![image](https://github.com/user-attachments/assets/fe0ac0fb-d1dd-4803-9b37-95a785fa262a)

Great. Now let's go back in time and let's imagine that now Juan David wants to know the details about the last movement or transaction that was registered in his SpendiQ App. For that, let's get back to this view:

![image](https://github.com/user-attachments/assets/954c2881-e13b-46e2-8b8a-5174c60b705d)

After Juan David clicks the "Last movement" space, he is shown the following information:

![image](https://github.com/user-attachments/assets/bd07fe6d-bbd3-4244-b6e4-dd3b71cf6338)

Where he will be able to know the specific place where the transaction took place, the total amount of the movement and the date and time when it happened as well.

**Reflection about the Shown Navigation Pattern**

The previous navigation flow can help a user recognize the complete spacial-time context where the transactions in their accounts took place and this can lead to fulfill the main objective of helping the people have a better management of their personal finances without requiring them to manually input the information.




