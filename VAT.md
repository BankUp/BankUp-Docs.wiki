VAT is tracked automatically when you take any action that should result in VAT calculation. This includes main features like Invoices, Expenses, Vendor Bills, Receipts, and credit memos.

At the end of a period, in order to preview or file your VAT, you will need to **Close a VAT Period** in Accounting > ⚙️ > Closed VAT Periods.

### Collected VAT on Sales

Collected VAT is what is applied when you sell goods or services to your customers with Invoices or Sales Receipts. You were given default Collected VAT rates when you created your account. You can view your list of rates for editing with View VAT in the Sales menu.

When adding a product to a sales document like Invoice, Quote, or Sales Order: VAT rates are set as default on your product. If needed you can adjust the VAT rate per line.

You can also set up your customer with a priority VAT that should overwrite the product VAT, if selected in the customer details.

### Deductible VAT on Purchases

Deductible VAT is what is applied when you buy goods or services from vendors with Expenses or Vendor Bills. You were given default Deductible VAT rates when you created your account. You can view your list of rates for editing with View VAT in either the Expenses or Purchases menu.

When adding a product to a purchasing document like Vendor Bill or Purchase Order: VAT rates are set as default on your product. You can later specify a different rate per line.

### Previewing Period

Before you close any period, you have the possibility to check your tax report.

Go to Reports > VAT/Sales Tax Reports and the suggested period for the closing is shown. In “Show Filters” you can change the period that you wish to close.

Below, you see your various tax rates split by rate and collected vs deducted. You can cIick into each rate to see the invoices, expenses, and other documents that are included in this closing. Do not use these numbers to file your VAT return, wait until you have closed the VAT period. If all looks good, you can proceed to closing the tax period.

### Closing the VAT Period

Closing the VAT period is a required step prior to filing your tax return. Closing the period ‘locks’ the included transactions so that no changes can be made to make your tax return inaccurate down the road.

You can close the period directly from the VAT report.. just click the overflow button and Close Sales Tax/ VAT Period. You can also access it in the Accounting ‘gear’ menu.

The “Close VAT Period” feature will open with the current date period selected. You can adjust that period, and you also have the option to “Include Unclosed Entries” (recommended). This will take any historic unclosed VAT entries prior to the selected period and include them in the closing.

Click “Close this VAT” period to start the closing. You must verify the following:

• Ensure all items such as invoices, bills, expenses, and payment receipts have been entered for this period.

• Ensure that sufficient proof is entered for each transaction, such as attached receipts.

• Ensure all bank accounts that were used during this period are synced and reconciled.
  
### Accrual and Cash basis VAT

VAT Report is calculated differently depending if you file as Accrual basis or Cash basis.

Accrual basis: Invoices are included in the closing period according to the invoice date, whether or not they have been paid yet by your customer. Same goes for bills and planned expense.

Cash basis: Invoices are included in the closing period according to the payment date, only if they have been paid. If it is partially paid, the portion of the VAT that has been paid is included in the report. Same goes fro bills and planned expense.

### Viewing Past VAT Reports

In the Reports menu, you can access prior VAT reports. Just click “Show Filters” and choose the period you want under “VAT Period”. You are able to download the report as PDF or Excel, or export a detailed record of the items included in the report

**Please note:** Once you close the period, you cannot cancel/delete the this transaction. Nevertheless, if you create further transactions for an already closed period, those transactions will be added to the next open tax period for later closing, if you select "Include Unclosed Entries" to "Include Historic" during the closing.

### Changing Account VAT Rates and Labels

Your account was given pre-set VAT rates and labels based on your country when creating your account.

The VAT label (editable in **Company Settings**) is what is printed on your sales documents, but you will see the general label "VAT" inside many screens of the application.

VAT label is updated in Company Settings under "Sales and Purchase Tax Label".

### Setting Default VAT for a Product

When linking your products to a VAT rate, this rate will be used by default but you can override on individual documents.

### Setting Default VAT for a Customer 

Setting a VAT rate on and priority VAT in customer details will override product rates.

### Setting VAT on a Sales or Purchase document

The Sales VAT (collected) is set as a default in your sales documents,  
but of course you will be able to overwrite your VAT, if needed

### Creating a VAT tax rate

In Sales > ⚙️ > Sales Taxes > New Sales Tax, you are able to create a New VAT Rate. To cover both sales and purchase taxing, you will need to set up a tax for each "side", such as Collected and Deductible.

The type "Collected" is for what you charge to your customers and "Deductible" is for what you pay to your vendor.

**Accounting Tip:**

Let OneUp create a separate accounting accounts for each VAT rate so the VAT will be easier to maintain and reports can be reconciled with less effort.

### If you don’t want to show any VAT on your documents

You can disable VAT completely from Company Settings.

If you wish to suppress VAT from a single document, please select "--" or "none" as your VAT rate in the sales or purchase lines. No VAT label and no VAT rate will then appear on printouts.