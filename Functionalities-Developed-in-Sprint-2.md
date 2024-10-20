### **1. Functionalities Being Developed in Sprint 2**

---

#### **1.1. Use of Cell Phone Sensors**

- **GPS Sensors:**
  - Utilize GPS sensors to track the user's current position.
  - Compare the user's location with the positions of nearby stores to provide relevant financial insights and recommendations.

- **Biometric Sensors:**
  - Implement biometric authentication methods such as fingerprint or facial recognition.
  - Enable quick and secure user authentication without the need for manual password entry.

---

#### **1.2. Responding to Business Question (BQ) Type 2**

- **Expense Information Visualization:**
  - Provide users with detailed information about their expenses over different time frames, including days, weeks, and months.
  - Utilize graphical representations (charts and graphs) to illustrate spending patterns and trends, enhancing user understanding and financial awareness.

---

#### **1.3. Context-Aware Shopping (CAS)**

- **Purchase Data Collection:**
  - Automatically collect user purchase information through notifications or allow manual entry.
  - Enforce the constraint that users must register their expenses at the exact location where the purchase was made to maintain accurate data tracking.

- **Location-Based Purchase Recording:**
  - Capture the latitude and longitude of each purchase location upon registration.
  - Record the nearest store to the purchase location when possible.

- **Personalized Store Recommendations:**
  - Analyze purchase data across different locations to determine user spending habits at specific stores.
  - Recommend stores with discounts or special offers when the user is detected to be within 1 km of these stores.
  - Send notifications to users when they are near a store offering deals.
  - Display a list of nearby stores in the Offers section, including store names, images, distances, and available offers.

---

#### **1.4. Smart Feature**

- **Machine Learning-Based Recommendations:**
  - Generate store and restaurant recommendations based on the user's current location.
  - Provide justifications for each recommendation, explaining why a particular store or restaurant was suggested.

- **Justification Mechanism:**
  - Utilize a machine learning model to analyze characteristics of stores/restaurants, such as price levels (High, Medium, Low) and descriptive tags.
  - Select the best recommendations within a 1 km radius of the user's position based on this analysis.

- **Display and Notifications:**
  - Present recommendations in the Offers section of the app.
  - Deliver recommendations as notifications to keep users informed about nearby deals and offers.

---

#### **1.5. User Authentication**

- **Sign-In and Registration:**
  - Implement secure sign-in and registration processes for all users.
  - Ensure that users must authenticate with their username and password or via biometric methods to access app functionalities.

---

#### **1.6. Use of External Services**

- **Two-Factor Authentication (2FA):**
  - Enhance security by implementing two-factor authentication.
  - Provide 2FA options through external services such as WhatsApp or Email, sending confirmation codes to verify user identities during sign-in and registration.

---

---

This structured approach ensures that each functionality is clearly defined and aligns with the overall objectives of enhancing user experience, maintaining robust security, and providing valuable financial insights through SpendiQ.