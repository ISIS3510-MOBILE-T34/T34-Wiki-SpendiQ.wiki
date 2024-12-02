## Overview  
The **OnboardingViewModel** class has been implemented to utilize local storage through **SharedPreferences**. This approach efficiently manages user preferences for the onboarding process without relying on external services.  

---

## Justification  
We chose **SharedPreferences** because it provides a lightweight and straightforward method for storing key-value pairs in Android. This native solution simplifies user preference management, enabling the app to determine whether the onboarding screen should be displayed.  

The primary goal is to enhance the user experience by delivering a seamless onboarding process while maintaining efficient data access.  

---

## Key Features Implemented  

- **isOnboardingShown**:  
  A boolean value stored in **SharedPreferences** that indicates whether the onboarding screen has been shown to the user.  

- **setOnboardingShown**:  
  A method to update the onboarding status in **SharedPreferences**, allowing the app to remember the user's progress.  

---

## Benefits of the Implementation  

### Performance Improvement  
- Quick access to user preferences enables the app to load the onboarding screen conditionally without delays.  

### Offline Functionality  
- Local storage ensures that the onboarding status is accessible even when the device is offline, providing a consistent user experience.  

### Reduced External Dependencies  
- Using **SharedPreferences** simplifies the architecture and minimizes potential points of failure associated with external services.  

### Ease of Maintenance  
- The use of **SharedPreferences** streamlines the onboarding logic, making it easier to manage and update as the app evolves.  

---

## Implementation Details  

### SharedPreferencesManager  
The **SharedPreferencesManager** class handles the storage and retrieval of the onboarding status:  
```kotlin
class SharedPreferencesManager(context: Context) {
    private val preferences = context.getSharedPreferences("AppPrefs", Context.MODE_PRIVATE)

    fun isOnboardingShown(): Boolean {
        return preferences.getBoolean("onboarding_shown", false)
    }

    fun setOnboardingShown(shown: Boolean) {
        preferences.edit().putBoolean("onboarding_shown", shown).apply()
    }
}
```
### OnboardingViewModel
The **OnboardingViewModel** uses the SharedPreferencesManager to manage the onboarding state:
```kotlin
class OnboardingViewModel(private val preferencesManager: SharedPreferencesManager) {
    
    fun shouldShowOnboarding(): Boolean {
        return !preferencesManager.isOnboardingShown()
    }

    fun markOnboardingAsShown() {
        preferencesManager.setOnboardingShown(true)
    }
}
```
## Conclusion
The implementation of SharedPreferences in the OnboardingViewModel provides a robust and efficient method for managing user preferences related to the onboarding process.

This approach enhances the user experience by ensuring the onboarding screen is displayed only when necessary, while also maintaining efficient data access and reducing dependencies on external services.