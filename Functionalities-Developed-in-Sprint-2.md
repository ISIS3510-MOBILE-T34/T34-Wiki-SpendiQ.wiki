# **1. Functionalities Being Developed in Sprint 2**

---

## **1.1. Use of Cell Phone Sensors**

- **GPS Sensors:**
  - Utilize GPS sensors to track the user's current position.
  - Compare the user's location with the positions of nearby stores to provide relevant financial insights and recommendations.

- **Biometric Sensors:**
  - Implement biometric authentication methods such as fingerprint or facial recognition.
  - Enable quick and secure user authentication without the need for manual password entry.

---

## **1.2. Responding to Business Question (BQ) Type 2**

- **Expense Information Visualization:**
  - Provide users with detailed information about their expenses over different time frames, including days, weeks, and months.
  - Utilize graphical representations (charts and graphs) to illustrate spending patterns and trends, enhancing user understanding and financial awareness.

---

## **1.3. Context-Aware Shopping (CAS)**

- **Purchase Data Collection:**
  - The app collects user purchase information either automatically through notifications or manually.
  - Enforce the restriction that users must register their expenses exactly at the location where the purchase was made (not realistic, but assumed for the app's functionality).

- **Location-Based Purchase Recording:**
  - When the user registers a purchase, the app captures the latitude and longitude of the purchase location.
  - Record the nearest store to the purchase location when possible.

- **Personalized Store Recommendations:**
  - Analyze purchase data from different locations on the map to determine how much a person has bought in a store and how much they've spent.
  - Recommend that store or others when they have discounts and when the app detects that the person is within less than 1 km of them.
  - Send notifications to users when they are near a store offering deals.
  - Display a list of nearby stores in the Offers section, including store names, images, distances, and available offers.

---

## **1.4. Smart Feature**

- **Machine Learning-Based Recommendations:**
  - The app's recommendations based on the user's location will be accompanied by a justification of why that store or restaurant was recommended.
  - This justification must result from a machine learning model that analyzes characteristics of a store/restaurant such as 'prices' (High, Medium, Low) and the tags with which they are characterized to choose the best recommendations within less than 1 km of a person's position.

- **Display and Notifications:**
  - These recommendations will appear in the Offers section of the app.
  - Deliver recommendations as notifications to keep users informed about nearby deals and offers.

---

## **1.5. User Authentication**

- **Sign-In and Registration:**
  - Implement secure sign-in and registration processes for all users.
  - Ensure that users must authenticate with their username and password or via biometric methods to access app functionalities.

---

## **1.6. Use of External Services**

- **Two-Factor Authentication (2FA):**
  - Enhance security by implementing two-factor authentication.
  - Provide 2FA options through external services such as WhatsApp or Email, sending confirmation codes to verify user identities during sign-in and registration.
