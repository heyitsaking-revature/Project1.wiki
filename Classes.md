* ContactLookUpController
    * Custom controller for finding the current user's contact information, and allow editing.

* contactUtilityClass
   * Utility class for trigger that will create a new address for a newly created user, or update the main address object related to the user if their information is edited.

* DeliveredPackages
   * Extension for standard Packages__c controller for finding packages whose status is currently set to Delivered and for which the current user is the recipient.

* ShippingPackage
   * Extension for standard Packages__c controller for finding packages whose status is currently set to Shipping and for which the current user is the recipient.

* OpenTickets
   * d