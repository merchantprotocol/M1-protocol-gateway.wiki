#### Magento Payment Bridge for NMI 

 - Magento 1.9.x 

We need to develop an extension for the NMI payment gateway. We're white-labelling the NMI gateway as Merchant Protocol. So we'll want to eventually incorporate all of the connection types. 

For now we just want to incorporate the  Direct Post process and integrate the customer vault so that we can save customer accounts. This will be the ONLY plugin that the recurring orders and subscriptions will be compatible with in the future.

 - [Integration Documentation](https://merchantprotocol.transactiongateway.com/merchants/resources/integration/integration_portal.php)

#### Test Account Credentials for Gateway

User | testaccountuser
-----|-----
Password | yu54ybger4cf6hw4

#### Feature Requirements

 - Authorize
 - Capture a pre-authorized
 - Authorize & Capture
 - Refund
 - Save multiple cards for a customer
 - Customer can edit each of their cards
 - Customers saved cards show up as a bullet point just like all of the other payment methods do. A bullet point per saved card.