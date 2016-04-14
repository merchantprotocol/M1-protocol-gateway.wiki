Magento Payment Bridge for NMI 

 - Magento 1.9.x 

We need to develop an extension for the NMI payment gateway. I want to implement the 3-post process that's discussed in their documentation. We are white-labelling the NMI gateway as Merchant Protocol. So we'll want to eventually incorporate all of the connection types. 

For now we just want to incorporate the 3-post process and integrate the customer vault so that we can save customer accounts. This will be the ONLY plugin that the recurring orders and subscriptions will be compatible with in the future.

 - [Integration Documentation](https://merchantprotocol.transactiongateway.com/merchants/resources/integration/integration_portal.php)

#### Test Account Credentials for NMI

User | testaccountuser
-----|-----
Password | yu54ybger4cf6hw4

#### Feature Requirements

 - Customers never leave the checkout process when they are making a purchase.
 - Javascript posts the customers data to NMI to prevent the credit cards from touching our site. This would be nice but I don't know if we can use JSONP with this post process.