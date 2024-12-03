The SpendiQ app includes a Caching Strategy within the new “Featured Offers” feature and the new “Las three months Overview” feature.

**First Caching Strategy:** The new “featured” attribute inside the offers document was included inside the data model of offers that are stored as local storage to retrieve this data following the strategy: Network falling back to Cache (it was presented in Sprint 3).

This way, when there is no internet connection, it is still possible to see the featured offers highlighted and in first place when comparing them with no featured ones.

**Second Caching Strategy:** The new view prepared by Alonso Hernandez, where in the home page, an overview of expenses and incomes in the last 3 months can be seen when clicking the “Current month Overview”.

The strategy consists on storing locally the recently seen or edited documents from Firestore Firebase into the user’s device to allow offline persistency and a synchronization of data when internet connection is recovered.

Firebase answers to the queries that request for data using local cache when the device is offline.