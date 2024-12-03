# Transaction Map Connectivity Strategy in SpendiQ

## Overview

SpendiQ's Transaction Map feature implements a robust connectivity strategy that ensures users can view and interact with their transaction locations regardless of their internet connection status. This implementation focuses on providing a seamless experience by maintaining local data synchronization and clear visual indicators of connectivity state.

---

## Connectivity Indicators and States

A connectivity status banner appears at the top of the map view, providing real-time feedback on data synchronization and connection status:

### Online Mode (Hidden Banner):

- **Condition**: User has active internet connection.
- **Behavior**: Real-time transaction updates and map interactions are fully functional.
- **Visual**: Normal map view without status banner.

### Offline Mode (Black Banner):

- **Condition**: No internet connection available.
- **Visual**: Shows "Offline Mode - Showing cached data" with a WiFi-slash icon.
- **Behavior**: Displays locally cached transactions and locations.

### Syncing Mode (Blue Icon):

- **Condition**: Previously offline data is being synchronized.
- **Visual**: Markers show sync status with circular arrows icon.
- **Behavior**: Automatically updates the map with new data.

---

## User Experience Scenarios

### Scenario 1: Normal Online Operation

- **Status**: No banner (online mode).
- **User Action**: Views map and transaction locations.
- **Outcome**:
  - Real-time updates of transaction markers.
  - Color-coded transactions (yellow for income, red for expenses).
  - Immediate reflection of new transactions.

### Scenario 2: User Goes Offline

- **Status**: Black banner with "Offline Mode" message.
- **User Action**: Continues to view map and transactions.
- **Outcome**:
  - Access to previously cached transaction data.
  - Ability to view all stored locations.
  - Visual indicators for cached transactions.

### Scenario 3: Returning Online

- **Status**: Temporarily shows sync status on markers.
- **User Action**: No action required.
- **Outcome**:
  - Automatic synchronization of offline data.
  - Update of any new transactions.
  - Removal of offline mode banner.

---

## Technical Implementation

### Local Storage

- **Functionality**:
  - Caches transaction data using CoreData/Room.
  - Stores location coordinates and transaction details.
  - Maintains sync status for each transaction.

### Synchronization Logic

- **Functionality**:
  - Background thread monitoring of connection status.
  - Automatic sync when connection is restored.
  - Conflict resolution for concurrent updates.

### Visual Feedback

- **Functionality**:
  - Clear status indicators for connection state.
  - Transaction markers showing sync status.
  - Loading indicators during synchronization.

---

## Benefits

- **Uninterrupted Access**: Users can view their transaction map even without internet.
- **Automatic Synchronization**: No manual intervention required for data updates.
- **Clear Status Information**: Users always know the current state of their data.
- **Seamless Transitions**: Smooth handling of connectivity changes.
- **Data Integrity**: Ensures all transaction locations are preserved and synchronized.

---

This connectivity strategy ensures that the Transaction Map feature remains useful and informative regardless of network conditions, providing a reliable tool for users to visualize their financial activities geographically.

