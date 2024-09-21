## **1. SpendiQ Value Propositions (Complemented)**

SpendiQ is a personal finance mobile application that can be used by anyone with active bank accounts or virtual wallets, but our main target audience is **college students and early to middle-aged adults**, who really struggle to make good spending decisions on a daily basis. Our purpose is, through technology and smart features, to make users aware of their daily expenses so that, given certain objectives, they can meet financial goals such as controlling weekly expenses, projecting savings, or even suggesting places to shop and save money.

What sets SpendiQ apart from the competition is that the applications used today for personal finance management are mostly offered by individual banks or virtual wallets. This means that users have to **juggle** multiple apps to organize their income and expenses, and these apps don’t all offer the same features or facilities. SpendiQ solves this by consolidating all your financial movements **being independent of the different banks** that may be linked to the mobile device and which present notifications of the movements made. It won’t be used to make payments or transfers, but in just a couple of taps, users will be able to easily check how much money they have spent and received in their different bank accounts. 

SpendiQ automates income and expenses tracking by using the text messages that banks send users to confirm their transactions. Whether it's a deposit or transfer, the app can read those SMS notifications to update the user's accounts information in the app automatically. For users who handle physical money, they can also create a “cash” account to track their cash purchases. 

The **"_SmartSaver Insights_"** is one key **smart feature** that SpendiQ offers, which consists on analyzing the user's consumption patterns and, based on this, suggesting them everyday with money-saving options like more affordable restaurants, bars, or supermarkets that align with the user’s financial goals. These recommendations are based on data collected from other users about the amount they use to spend in an specific place to build an approximate budget. 

Another smart feature that SpendiQ offers is one called **"_Tailored Deals_"**. This is another **smart feature** that uses data collected from an user's buying patterns in different stores to share it to businesses and make them realize about potential opportunities to offer personalized special discounts to each person and engage them to visit their stores again or for the first time. By using this data, businesses can improve their number of customers and SpendiQ users can access very good prices that benefit their finances.

In addition, one of the main features that SpendiQ is willing to have available corresponds to a Context Aware System called **"_GeoSmart Alerts_"**, where the users will get notified about discounts and shops/restaurants recommendations depending on the current location where they are. It is considered Context Aware not only because it takes into account the user's preferences about often visited shops or restaurants to make the suggestions, but also because it is constantly checking the current user's phone GPS location to organize the recommendations based on how far the person is.


## 2. Mockups

Each presented mock-up is related to one functionality that the app will implement in its final version. The different functionalities where distributed between the team members and each one made their own figma designs to show the way they will be achieved. The six functionalities that were designed and will be implemented are the following:

1. Notifications about discounts and featured restaurants/shops based on the user's location by their phone GPS (use of a sensor in the phone)
2. Showing information valuable to the user about his recent expenses behavior and recommendations (Type 2 BQs)
3. Giving recommendations of stores and restaurants to visit based on the user's favorite places, type of products, buying patterns and live location (GeoSmart Alerts CAS feature)
4. Analyzing an user's financial goals like saving goals to suggest restaurants and shops based on the data collected about the prices in those places
(Smart Feature)
5. User Authentication screen with the options to sign up or sign in inside SpendiQ (Allowing User Authentication)
6. The User Authentication will have a double factor confirmation method to get inside the application once the user is registered, the users will receive a WhatsApp message with a code to get inside the application (Use of external services)

According to the functionalities stablished, the team divided the design, definition and implementation as follows:

* Functionality 1 was assigned to **Nicolás Diaz**
* Functionality 2 was assigned to **Juan Diego Ortega**
* Functionality 3 was assigned to **Alonso Hernández**
* Functionality 4 was assigned to **Juan David Salguero**
* Functionality 5 was assigned to **Daniel Clavijo**
* Functioanlity 6 was assigned to **Jose Florez**

Now, the team will present the mock ups made to design the way how the implementations of these functionalities will look like:

### 2.1. Home Page & 2.2. Home Page Scroll

| ![Home Page](https://github.com/user-attachments/assets/dcf52c72-70cb-4e1e-b522-3b493978c39a) | ![Home Page Scroll](https://github.com/user-attachments/assets/83dff883-ac8f-463e-b30d-50b07c35defd) |
| :---: | :---: |
| 2.1. Home Page | 2.2. Home Page Scroll |

### 2.3. Account Listing & 2.4. Push Notifications (Home)

| ![Account Listing](https://github.com/user-attachments/assets/2643856c-aec5-45a3-b3eb-b659bee15b81) | ![Push Notifications (Home)](https://github.com/user-attachments/assets/13e06613-2b58-40ed-9fd1-ef641942b964) |
| :---: | :---: |
| 2.3. Account Listing | 2.4. Push Notifications (Home) |

### 2.5. Push Notifications Displayed (Locked Phone Screen) & 2.6. Push Notification Appearing (Unlocked Home Screen)

| ![Push Notifications Displayed (Locked Phone Screen)](https://github.com/user-attachments/assets/2ff690b6-ef87-4d90-9b84-9d37434a6739) | ![Push Notification Appearing (Unlocked Home Screen)](https://github.com/user-attachments/assets/7e597bd0-2783-4c18-8e3c-909d30eb75e2) |
| :---: | :---: |
| 2.5. Push Notifications Displayed (Locked Phone Screen) | 2.6. Push Notification Appearing (Unlocked Home Screen) |

### 2.7. Promotions View List & 2.8. Promotions Detail #1

| ![Promotions Based on the CAS View List](https://github.com/user-attachments/assets/79a61e8a-e350-4662-a0bd-bf52374f67ea) | ![CAS Promotions Detail (GeoSmart Alerts) #1](https://github.com/user-attachments/assets/ea2513e2-9984-4974-9251-3fbe684c61fa) |
| :---: | :---: |
| 2.7. Promotions Based on the CAS View List | 2.8. CAS Promotions Detail (GeoSmart Alerts) #1 |

### 2.9. Promotions Detail #2 & 2.10. Authentication Home

| ![Promotions Detail #2](https://github.com/user-attachments/assets/bd9d226b-fa1f-457a-8858-b05955663d1d) | ![Authentication Home](https://github.com/user-attachments/assets/debfcdaa-35e3-493a-9728-dd329f97ec62) |
| :---: | :---: |
| 2.9. Promotions Detail #2 | 2.10. Authentication Home |

### 2.11. Authentication Login & 2.12. Authentication Fingerprint

| ![Authentication Login](https://github.com/user-attachments/assets/319f7320-8f56-4548-9255-c96b9f0a616f) | ![Authentication Fingerprint](https://github.com/user-attachments/assets/130355de-364c-44d9-9f2a-51ac1ad5dd9e) |
| :---: | :---: |
| 2.11. Authentication Login | 2.12. Authentication Fingerprint |

### 2.13. Authentication Create Account & 2.14. Authentication 2FA

| ![Authentication Create Account](https://github.com/user-attachments/assets/b041499f-45b8-48a2-8b5e-fb406a932497) | ![Authentication 2FA](https://github.com/user-attachments/assets/9da59c58-d520-46bf-8dc9-97022ac01167) |
| :---: | :---: |
| 2.13. Authentication Create Account | 2.14. Authentication 2FA |

### 2.15. Authentication 2FA - SMS & 2.16. Authentication 2FA - Whatsapp

| ![Authentication 2FA - SMS](https://github.com/user-attachments/assets/d1fe579a-6bd0-47e5-8e14-e84f2fc5ddd8) | ![Authentication 2FA - Whatsapp](https://github.com/user-attachments/assets/2d89f6ca-d531-4e3b-a4ed-591721d67be7) |
| :---: | :---: |
| 2.15. Authentication 2FA - SMS | 2.16. Authentication 2FA - Whatsapp |

### 2.17. Account Statistics & 2.18. Account Details

| ![Account Statistics](https://github.com/user-attachments/assets/a27da611-76a6-453a-80f0-1f23e3f7071b) | ![Account Details](https://github.com/user-attachments/assets/2c285f77-3d58-4371-9d6c-75ec7f7fffab) |
| :---: | :---: |
| 2.17. Account Statistics | 2.18. Account Details |


## 3. UI/UX

For the UI prototype we tried to combine Neumorphism and a flat design as we thought that the neumorphic style was just perfect for a financial app to give the user a tech-modern sensation and the flat style to not overwhelm the user’s eyes in an attempt to create a simple and clean UI.

![image](https://github.com/user-attachments/assets/71224a33-6a44-4cb0-9852-c1df71623437)

### 3.1. Color palette

1. Primary Color: #4A7AFF (Bright Blue)
Justification: Blue is often associated with trust, stability, and professionalism, making it an excellent choice for a finance app. This bright shade is eye-catching and modern, conveying a sense of innovation and reliability.
2. Secondary Color: #00C896 (Teal Green)
Justification: Green traditionally symbolizes money and growth. This teal shade adds a fresh, contemporary feel while maintaining the financial association. It can be used for positive indicators like savings or income.
3. Background Color: #F5F7FA (Light Gray-Blue)
Justification: This light, neutral color provides a clean backdrop for the app's content. It's easy on the eyes for prolonged use and helps other colors stand out without causing visual fatigue.
4. Text Color: #2D3748 (Dark Blue-Gray)
Justification: This deep, muted color ensures good readability against the light background. It's softer than pure black, reducing eye strain while maintaining sufficient contrast for accessibility.

This palette combines professional blues with fresh greens and warm accents, creating a balanced and trustworthy appearance suitable for a finance app. The colors work well together in both light and dark modes, offering flexibility in design. The combination aims to convey reliability and innovation while providing a pleasant user experience.

### 3.2. Fonts
For SpendiQ, we have selected **Helvetica** as the primary font for the app. Helvetica is a **sans-serif** font, which is ideal for digital interfaces due to its clean, modern, and highly readable design. Here's why Helvetica works perfectly for our app:

- **Legibility**: Helvetica offers great readability at small and large sizes, which is crucial for a mobile-first application like SpendiQ.
- **Neutrality**: Its simple, timeless look allows it to fit seamlessly into the app’s minimalist design without overwhelming the user.
- **Consistency**: Helvetica maintains consistency across different platforms and screen resolutions, ensuring a coherent experience for users.

By using a **sans-serif font** like Helvetica, we emphasize clarity and a modern, approachable style in our UI, contributing to a user-friendly experience.

Get Helvetica at: [MyFonts: Helvetica](https://www.myfonts.com/collections/helvetica-font-linotype?tab=familyPackages&queryId=&eventName=Product%20Clicked&index=universal_search_data&objectIDs=5834499000&positions=3)

![HelveticaSpecimenCH](https://github.com/user-attachments/assets/a6d31bdc-8591-4601-bef5-66e2a2143b05)

Image taken from [Wikipedia: Helvetica](https://en.wikipedia.org/wiki/Helvetica)

### 3.3. Icons, Images and ilustrations

![Iconos, IMages and Illustrations](https://github.com/user-attachments/assets/6fe783e7-9453-40d4-a643-1ecca5f78eca)

We chose to go with a flat design elements with simple touches of neumorphism. The purpose of this is to create an intuitive but at the same time eye-catching UI, so the users are kept engaged with the app.

### 3.4. UI Prototypes

For the first App prototype, the team tried to divide the main section into three sections, the user accounts resume, the main section for the user to have a view of relevant information regarding its financial habits, goals and transactions recordings. 

| ![Imagen 1](https://github.com/user-attachments/assets/7e02ada3-2794-4f47-9bff-29e1ae643892) | ![Imagen 2](https://github.com/user-attachments/assets/1bcfaf4d-7b21-4690-a6cc-5be5b86503a6) |
|---|---|

The last part but not defined quite well yet, is the CAS related section in where we are planning to give the users some combos, promos or relevant information based on its spatial location (thats why it is not visible yet in the mockup)

We also define 4 main sections for the bottom bar which are, home, promos, accounts and profile which are quite familiar and intuitive to understand what is each of them about. The only new could be the promos section which is again, related to the CAS feature. 

As for the UX we are yet defining all the flows but we’re trying to make every screen reachable within 3 clicks maximum. We also understand the importance of having icons big enough, paddings, margins and colors that generate a better experience for the users and being aware that each platform have safety areas like the notch or Dynamic Island from IOS and the bottom bars or buttons in android.

### 3.5. Navigational patterns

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

