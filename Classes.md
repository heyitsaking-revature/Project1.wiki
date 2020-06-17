* ContactLookUpController
    * Custom controller for finding the current user's contact information, and allow editing.

* contactUtilityClass
   * Utility class for trigger that will create a new address for a newly created user, or update the main address object related to the user if their information is edited.

* DeliveredPackages
   * Extension for Package__c's standard set controller for finding packages whose status is currently set to Delivered and for which the current user is the recipient.

* OpenTickets
   * Extension for Case's standard set controller for finding the user's current open tickets.

* PackageLookUpController
   * Custom controller for finding a specific Package__c object by it's "tracking number" (i.e their Name field), and clearing the selection for inputting a new one.

* ShippingPackage
   * Extension for Package__c's standard set controller for finding packages whose status is currently set to Shipping and for which the current user is the recipient.