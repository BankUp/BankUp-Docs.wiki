**Company Settings**
--------------------

#### **Accessing Company Settings**

To access Company Settings, log into OneUp and click on the Settings icon in the top right\-hand corner.

#### **Entering/Changing Contact Information**

Fill in the requisite fields and click “DONE”.

#### **Uploading/Changing Your Company Logo**

Drag and drop or select an image file from your computer

#### **Document Settings**

“Documents” refers to sales documents such as invoices and quotes. OneUp offers default templates that you can edit. You also have the option of creating your own document template.

Scroll down to “Document Settings” and click on “Edit Template” to begin editing.

*   See [Editing Document Templates and Customisation of Sales Documents]

#### **Sales Settings**

Sales Settings allows you to set default expiration period for quotes and to enable cash drawer management.

*   See [Working with Cash Drawers]

#### **Finance Settings**

*   See [Sales and Purchase Tax label]
*   Set your accounting basis to accrual or cash (ask your CPA for details)
*   Track customers and vendors for for Sales Receipt and Expenses
*   Set your working period: this does not necessarily refer to the fiscal year. It is the period in which you allow users to register transactions
*   See [Activate and manage multiple currencies]

#### **Product and Service Settings**

*   See [Activate Pack Units]
*   See [Set Storage Locations]

### Currency activation and set up

Currency management can be activated in company settings ![Capture_d_e_cran_2017-05-30_a__13.44.38.png](/hc/article_attachments/115000490493/Capture_d_e_cran_2017-05-30_a__13.44.38.png):

![Capture_d_e_cran_2017-08-11_a__15.15.58.png](/hc/article_attachments/115001644973/Capture_d_e_cran_2017-08-11_a__15.15.58.png)

*   click on YES to manage multi currency
*   click on "configure multi currencies" to add currencies and maintain the exchange rates
*   click on "add currency" to select the one you need 
*   define the exchange rate

![Capture_d_e_cran_2017-08-11_a__15.14.17.png](/hc/article_attachments/115001652514/Capture_d_e_cran_2017-08-11_a__15.14.17.png)

*   confirm the exchange rate and click DONE to leave the set up wizard

#### Please note:

The sales prices and costs in products and services are in accounting currency. If you wish to sell and purchase in different currencies, please follow the instructions below.

### **Sales and purchase in foreign currencies**

If your customer or vendor always buys or sells in foreign currencies, it makes sense to adjust their data accordingly. Set up the foreign currency in the customer or vendor wizard (advanced \- currency).

As soon as you then link your customer or vendor in any document, the currency will be used.

*   **Please note**: the currency used but the sales or purchase price is not converted. You have to manually adjust the price to your currency.

If you need the price to be correct in the according currency, set up a sales or purchase price list in the currency you need and link it either to the according customer / vendor or let it be valid for all customers/vendors who buy or sell in that currency.

*    The set up of a sales (Sales \- ![Settings_button.png](/hc/article_attachments/115000498774/Settings_button.png)\- Sales Price Lists \- New Sales Price List) or purchase price list (Purchasing \- ![Settings_button.png](/hc/article_attachments/115000498774/Settings_button.png)\- Purchase Price Lists \- New Purchase Price List) in a foreign currency will pull the correct price, if the sales or purchase document header is set to the according currency, also for customers or vendors who are not set up in the according currency  
      
    

### **Receive payments in multiple currencies**

Payments can only be received into bank accounts that are set up in the according currency!

*   Example: invoice is in EUR, customer pays in EUR and you apply a bank account in USD \-\-> does not work

If you do not have a bank account in the payment currency, please create an Offset Bank account that allows you to receive the customer payment in the currency needed.

From this Offset account you can then convert the payment into your "normal" bank account!

*   Example: invoice is in EUR, customer pays in EUR to your EUR Offset Bank account
*   in Banking Bank Transfer, you then convert from your EUR Offset bank account into your USD bank account  
      
    

From Bank account:        your EUR Offset account

To Bank account:            your USD bank account

The conversion rate is taken from your company settings, a gain/loss on exchange is automatically posted (please check your accounting transactions).

**Check accounting transactions in foreign currencies**

To view foreign currency transactions go to Accounting \- More \- Accounting transactions and filter by currency.

#### Balance out Offset Bank Accounts or use Bank transfers for foreign currency into home bank

As your Offset bank accounts are not supposed to show any balances, you will need to transfer the foreign currency amount eventually into your home currency bank. To do so, please do not use any accounting transactions, but bank transfers.

Bank transfers can be created in Accounting \- More \- Bank Transfers \- [New Bank Transfer](https://app.oneup.com/#bank_transfer/new)

"From" Bank account will generate a credit / "To" Bank account will create a debit 

![bank_transfer.png](/attachments/token/HeCnmmatJVHS5OJcj8ZHt2ULq/?name=bank+transfer.png)

### **Updating Exchange Rate**

1\. Use a service such as [XE.com](http://www.xe.com/) or [Oanda.com](https://www.oanda.com/currency/live-exchange-rates/) to find out the current exchange rate.

2\. Open Company Settings and scroll down to "Configure Multi\-currency"

![](/hc/en-us/article_attachments/209798908/multi.PNG)

3\. In "Configure Multi\-currency", select the currency you want to update and click "Update Exchange Rate", update the rate and confirm as well as validate.  

![](/hc/en-us/article_attachments/209880727/update.PNG)

### **What happens when I update my exchange rates?**

When you update your exchange rates in the company settings, OneUp will perform a revaluation of your balance sheet accounts that are used in foreign currency.

Debit adjustments in assets and liabilities that are made due to exchange rate updates, will post against gain of exchange in your profit and loss statement..

Credit adjustments in assets and liabilities that are made due to exchange rate updates, will post against loss of exchange in your profit and loss statement.

Code Customization and Auto Numbering
-------------------------------------




#### Auto Numbering

 Each time you create documents with OneUp, a code is automatically generated for the document.

![](/hc/en-us/article_attachments/210089488/autonumber.PNG)

By default, each type of document has it's own naming convention, and the documents start at #1. So, for example your first invoice is called CINV\-001 (Customer Invoice #1)

#### Code Customization 

With Code Customization, you are able to alter the naming convention and the starting number.  Code customization is available in Company Settings \- Auto Numbering.

![](/hc/en-us/article_attachments/210089628/autonumber.PNG)

Select a document type from the box, As soon as selected, the second box shows what the "last" document was called\-\- and you are allowed to edit it.

On a new account, when you select "Invoice", the box will show CINV\-000, that means the next customer invoice will be numbered CINV\-001.

If you changed this to INVOICE#100, then the next one would be called INVOICE#101