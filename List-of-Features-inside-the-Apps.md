## 1. Utilize at least one sensor on the phone: Biometrics Sensor

We will use the biometric sensors of both operating systems. For Android, we will implement fingerprint recognition, while for iOS, we will use Face ID. These will be applied to the login process, making access to SpendIQ (our app) faster and more convenient. This feature aims to enhance the user experience by simplifying the login process. By using the built-in biometric sensors, SpendIQ allows users to bypass the need for manual password entry, making the process faster and more efficient. The goal is to offer a secure yet convenient way for users to access their financial data.

### User Story

As a registered user of SpendIQ, I want to log in using my fingerprint on Android or Face ID on iOS, so that I can access my account quickly and securely without having to manually enter my password every time.

### Functionality Scenarios

**Goal**: Implement smooth biometric login for both Android and iOS.

**Process**: Given that a user with an existing account in SpendIQ has enabled biometric authentication when the user attempts to log in using their fingerprint on Android or Face ID on iOS, the system should immediately verify the biometric data and grant access if the authentication is successful. If the biometric authentication fails, the system should provide the user with an option to enter their PIN or password after a few unsuccessful attempts, ensuring they can still access the app.

**Additional Functionalities**: Users should have the option to enable or disable biometric login within the app settings. Any changes to this setting should prompt the user to re-authenticate for security purposes.

### Feature inside the app

![User Login](https://github.com/user-attachments/assets/dc48a478-8b90-485d-8d78-bca491cf259c)
![Biometrics](https://github.com/user-attachments/assets/758487a4-fdcc-43c8-b78b-669efece3ca9)

## 2.Respond to BQ type 2 questions:
The BQ2 feature will use Firebase to gather data and answer critical questions related to user behavior and app interactions. This functionality focuses on tracking user login patterns, monitoring when financial advice was last provided, ensuring the app promptly reports when spending limits are surpassed, and notifying users when they are in expensive locations. These insights allow SpendIQ to improve its user experience by tailoring interactions, providing timely financial guidance, and helping users manage their finances proactively. By leveraging Firebase, the app can deliver personalized, real-time notifications and recommendations.

### User Story
**As an** university student using SpendIQ, **when** I want to look for my personla info and transaction sumary, **I would like** the app to provide me some valuable information and insigths related to my incomes and expenses when I enter to a statistics page into the app, **so that** I can be mindful of my spending and adjust my behavior accordingly.
### Functional Scenarios
#### Funcional Scenario 1:
A university student opens SpendIQ after a weekend of shopping to check their financial situation. Upon entering the statistics page, the app provides a detailed breakdown of the total income and expenses for the weeek, comparing it to the previous week, along with key insights such as "You've spent 10% more on dining this week." This prompts the student to adjust their budget for the remainder of the week.
#### Funcional Scenario 2:

### Feature inside the app
![Main page](https://github.com/user-attachments/assets/c2b439f1-96ed-4c28-b42e-613ded6362f7)
![Limits   Goals](https://github.com/user-attachments/assets/e22cc514-f760-49be-a72b-c157bb865c30)
![Statistics](https://github.com/user-attachments/assets/2d1f3442-3b73-4d4b-abc3-deb5bc169794)


## 3. Be context-aware: Sales and Deals Notifications Based on Location and Purchases' History

Using another phone sensor, the GPS, the app will send users offers from nearby stores. SpendIQ will detect nearby stores and send users personalized deals based on their location, helping them save money while they shop. The goal is to offer a tailored shopping experience, enhancing user saving experience by delivering relevant offers at the right time and place.

### User Story

**As a** SpendiQ user that wants to access affordable products to avoid wasting an unnecesary amount of money,  
**when** I am near a shopping area in my city, 
**I would like to** receive personalized offers from nearby stores, which need to be organized according to my proximity to them and related to the things I am used to buy,  
**so that** I can take advantage of discounts and save money effortlessly while shopping anywhere.

---

### Functional Scenarios

### **Functional Scenario 1: Receiving Personalized Offers Upon Entering a Shopping Area**

- **As a** SpendiQ user that wants to access affordable products to avoid wasting an unnecesary amount of money,
- **I want to** receive tailored deals when I enter a shopping district,
- **so that** I can immediately access relevant discounts without having to search for offers manually.

**Steps:**
1. The user opens the SpendiQ app while approaching a shopping mall or shopping area.
2. The app automatically detects the user's location using the device's GPS.
3. Based on the user's location and shopping preferences, the app fetches personalized offers from nearby stores.
4. The app displays these offers as push notifications and within the app interface.
5. The user can view, save, or redeem the offers directly from the notifications or the app.

**Value:**
- Enhances user convenience by providing relevant offers at the right time and place.
- Increases the likelihood of users taking advantage of discounts, thereby improving their saving experience.

---

### **Functional Scenario 2: Viewing and Redeeming Offers at Specific Stores**

- **As a** SpendiQ user user that wants to access affordable products to avoid wasting an unnecesary amount of money,
- **I want to** view and redeem personalized offers when I visit a specific store,
- **so that** I can easily utilize discounts that match my shopping habits and preferences.

**Steps:**
1. The user walks into a participating store with the SpendiQ app open.
2. The app recognizes the user's presence at the store through GPS.
3. A personalized offer related to the store is displayed as an in-app alert and a push notification.
4. The user taps on the notification or the in-app alert to view the offer details.
5. The user can choose to redeem the offer by presenting a QR code or using a digital coupon within the app at the store's checkout.

**Value:**
- Provides a seamless and interactive shopping experience by integrating real-time offers with the user's physical location.
- Encourages users to engage more with the app and the participating stores, enhancing overall user satisfaction and retention.

---

### Feature inside the app
![Main page](https://github.com/user-attachments/assets/1d669372-2108-4acd-afda-7952376e3873)
![Special Sales Menu](https://github.com/user-attachments/assets/3b68ead1-f9c8-4465-8a9a-67b5356d75b0)
![Special Sales Map 1](https://github.com/user-attachments/assets/210e564c-96fb-4b8a-b914-c3d4b2b9a310)
![Special Sales Map 2](https://github.com/user-attachments/assets/2f4c126e-4828-4118-a1d8-a529040e91a9)

## 4. Include smart functionalities: Update Transaction Information

When the user receives a notification of a transaction from one of their banks via the phone’s native messaging app, SpendIQ will automatically register this transaction. SpendIQ will intelligently process these notifications, ensuring that users' financial records are always up to date without requiring manual input. The goal is to provide seamless integration with the user’s financial life, making SpendIQ a reliable and efficient tool for managing bank transactions.

### User Story
As a user of SpendiQ that wants to improve their expenses behavior, I want the app to read my SMS messages and automatically detect keywords related to financial transactions,so that transactions are recorded automatically in my account without needing to do it manually.
### Functionality Scenarios

* Given that I have granted the app permission to access my SMS messages and have received an SMS from my bank notifying me of a movement, when the system detects the SMS and identifies a keyword related to a transaction and the transaction amount, the app should automatically classify the transaction, update the account within the app, and notify me that the transaction has been successfully recorded.

* Given that I have granted the app permission to access my SMS messages, received an SMS from my bank notifying me of a movement and the the app recorded the transaction, When I open the app I should be able to see a list of the recorded transactions and the app should give me the option to edit this transaction and update the information on my accounts. 

### Feature inside the app
<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/e7581531-420c-4012-a910-6704cf8a982a" width="200"></td>
    <td><img src="https://github.com/user-attachments/assets/b651b408-6b60-4f59-a456-2b30ea931df2" width="200"></td>
  </tr>
</table>


## 5. Enable user authentication: Firebase

To provide users with a personalized experience and track their financial data, they will need to create an account within SpendIQ. Through Firebase Authentication, users will have a secure way to protect their financial data while accessing personalized features. The goal is to ensure that users can trust the app with their sensitive information, knowing it is securely managed.

### User Story
As Jeison, an 18-year-old university student, I want to create a SpendiQ account and access it securely and quickly, So that I can control my academic and social expenses, save for my post-graduation plans, all while keeping my financial information protected.

### Functional Scenarios
Functional Scenario(1): New Student User Registration and Login given that Jeison, an 18-year-old student in Colombia, has downloaded the SpendiQ app on his latest model iPhone When he opens the app for the first time, then he is presented with options to "Sign Up" or "Log In”, when he taps on "Sign Up”, then he is prompted to enter his university email and create a password. When he completes the registration form and submits it, then the app verifies his email and creates his account with customized budget categories for students and he is automatically logged in, shown a brief introduction to the saving and expense tracking features. When he closes the app and reopens it later, then he is prompted to log in with his email and password. When he enters his credentials correctly, then he successfully logs in and is taken to his personalized dashboard showing a summary of his academic and social expenses.

Functional Scenario(2): Student Password Recovery Process
Given that Jeison, an 18-year-old student in Colombia, has been using the SpendiQ app for tracking his university expenses
When he attempts to log in but realizes he has forgotten his password
Then he taps on the "Forgot your ID or password?" link on the login screen
When Jeison enters his registered email address and requests a password reset
Then the app sends a verification code to his email
When Jeison receives the verification code in his email
And he enters the code in the app's password reset screen
Then the app verifies the code and prompts him to create a new password
When Jeison enters a new password that meets the app's security requirements
And he confirms the new password
Then the app updates his account with the new password
When Jeison attempts to log in with his new password
Then he successfully accesses his account
And he is taken to his personalized dashboard
When Jeison checks his expense tracking features
Then he finds all his previously recorded financial data intact
And he sees a notification reminding him to update his monthly budget
This scenario covers the password recovery process, highlighting the steps a user would go through to regain access to their account, ensuring data continuity, and promoting continued engagement with the app's features.
### Quality Scenario
Scenario name: Secure and Quick Authentication on University Campus Quality attributes involved: Security, Performance, Usability
App status and context: The SpendiQ app is installed on Jeison's latest model iPhone. He is on the university campus.
Changes in the context: Jeison attempts to log into his SpendiQ account while walking between classes.
System reaction:

1. The app uses biometric authentication (Face ID) as a quick and secure alternative, ideal for Jeison's busy student lifestyle.
2. If the connection is lost during login, the app allows Jeison to access basic offline functions, such as viewing his latest expense summary and manually adding new expenses.
3. The app maintains strict security protocols, ensuring Jeison's financial data is encrypted and protected, even on the campus public Wi-Fi network.
4. Once authentication is complete, the app syncs any offline data in the background, prioritizing updates to Jeison's most relevant expense categories (e.g., recent book purchases or social activities).
5. The app offers quick saving tips based on Jeison's recent spending patterns, helping him maintain balance between his academic and social expenses.

### Feature inside the app

![User Login](https://github.com/user-attachments/assets/4e71429f-084f-49b0-80be-775563702403)
![User Registration](https://github.com/user-attachments/assets/398d637a-7c84-4e1e-b68f-2a623cf6fb78)

## 6. Use External Services: Two-step Authentication

This feature is tied to the authentication process. We will implement a two-step authentication system where users will receive a verification code via SMS or WhatsApp to access the app. This ensures the security of their financial data, and it will be implemented using Firebase Authentication services. The goal is to safeguard sensitive information by preventing unauthorized access, making **SpendIQ** a trustworthy platform for managing finances.

### User Story

As a user of SpendIQ, I want to enable two-step authentication so that I can receive a verification code via SMS or WhatsApp to ensure secure access to my financial data.

### Functionality Scenarios

**Goal**: Implement two-step authentication for increased security during the login process.

1. **Scenario 1**: 
   - **Context**: A user is logging into SpendIQ and has enabled two-step authentication.
   - **System Behavior**: When the user enters their email and password, the system should send a verification code via SMS or WhatsApp. Once the user enters the correct code, the system grants access to the app. If the code is incorrect, the system prompts the user to re-enter the code.

2. **Scenario 2**: 
   - **Context**: A user has not enabled two-step authentication.
   - **System Behavior**: When the user logs into SpendIQ using only their email and password, the system will allow access without requiring a verification code.

3. **Scenario 3**: 
   - **Context**: A user chooses to enable or disable two-step authentication from the app settings.
   - **System Behavior**: The system should prompt the user to verify their identity (e.g., by entering a password or using biometrics) to confirm the change. Once verified, two-step authentication will either be enabled or disabled.

4. **Scenario 4**: 
   - **Context**: A user does not receive the verification code.
   - **System Behavior**: The system will allow the user to request a resend of the verification code via SMS or WhatsApp.

## Quality Scenarios

### Scenario #1: Two-step Authentication SMS Delivery Delay

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved**                 | Performance, Resilience, Security                                                                                                                                               |
| **App status and context**                      | The user is logging into the app and waiting for the SMS verification code.                                                                                                     |
| **Changes in the context**                      | The SMS with the verification code takes longer than expected to arrive due to network issues.                                                                                   |
| **System reaction**                             | The system should detect the delay and provide an option to resend the verification code or choose an alternative method (e.g., WhatsApp) without affecting the user's security or access. |

### Scenario #2: Incorrect Verification Code Entered

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved**                 | Security, Usability                                                                                                                                                            |
| **App status and context**                      | The user has received an SMS with the verification code and enters it in the app.                                                                                              |
| **Changes in the context**                      | The user enters an incorrect verification code.                                                                                                                                 |
| **System reaction**                             | The system should immediately inform the user of the incorrect code and prompt them to re-enter or resend the code after a set number of failed attempts, without compromising usability. |

### Scenario #3: User Changes Phone Number Before Login

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved**                 | Resilience, Security                                                                                                                                                           |
| **App status and context**                      | The user has changed their phone number but is attempting to log in using two-step authentication that is still linked to their old number.                                      |
| **Changes in the context**                      | The user tries to log in, but the SMS is sent to their old number, which they no longer have access to.                                                                          |
| **System reaction**                             | The system should allow the user to update their phone number via an alternative verification process (such as email verification), ensuring secure account access.               |

---

### Scenario #4: Account Lockout After Multiple Failed Authentication Attempts

| **Aspect**                                      | **Description**                                                                                                                                                                |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved**                 | Security, Usability, Resilience                                                                                                                                                |
| **App status and context**                      | The user has failed multiple times to enter the correct verification code during two-step authentication.                                                                       |
| **Changes in the context**                      | After repeated failed attempts, the user is locked out of the account for security reasons.                                                                                      |
| **System reaction**                             | The system should lock the account after a set number of failed attempts and prompt the user to use alternative recovery methods (e.g., email verification or support contact) while ensuring the account remains secure. |

### Scenario #5: Processing Multiple SMS Messages from Banks and Financial Services

| **Aspect**| **Description**                                                          |
|-------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Quality attributes involved**| Performance, accuracy, resilience, scalability                                                                                                                                  |
| **App status and context**| The app is running in the background, and the user receives multiple SMS messages from different banks and financial services, all containing transaction details.                |
| **Changes in the context**                      | The user receives several messages within a short period of time. The app needs to detect these messages, extract relevant transaction information (keywords, amounts, etc.), and update the transaction history of the appropriate accounts. |
| **System reaction**                             | The app should process each message within 2 seconds, accurately identifies transaction-related keywords, and updates the appropriate account. The system maintains an error rate of less than 1% in detecting keywords, while ensuring the app's overall performance remains unaffected by the influx of messages. If an error occurs, it queues the message for reprocessing without interrupting the user experience.               |

### Feature inside the app

![Two-step Authentication Feature](https://github.com/user-attachments/assets/cf704db1-1c40-40dd-adfe-d524fade32ae)

