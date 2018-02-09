### Check the Status of the system

We can call the below REST URL to see the running status of the system

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/checkStatus

### Merchant Payment Details Summary

To get the merchant over all payment detail summary

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/summary/{merchantId} .

### Merchant Payment Details

To get the merchant over all payment detail as list

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/{merchantId} .

### Refund

To refund the customer by the given order number

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/{merchantId}/refund/{orderno} .

### Order Details

To get the details of the given order number 

 Type : GET 
 URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/{merchantId}/paymentDetails/{orderno} .

### Dashboard Summary

To get merchant's summary details on 1.Total Transactions 2.Total Subscriptions 3.Total Refunds 4.Total number of Recurring Stopped So far 

Type: GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/{merchantId}/dashboard/summary

### Merchant's Subscriptions

List Merchant's subscription

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/{merchantId}/dashboard/subscriptions

### Merchant's refunds

List Merchant's refunds

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/{merchantId}/dashboard/refunds

### Stop Recurring

To stop the recurring of the given order number

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/{merchantId}/stopRecurring/{orderno}

### List Merchant's Stopped Recurring Transactions

To list merchant's stopped recurring transactions

Type : GET 
URL : http://192.168.0.191:8080/bctpayadmin/admin/merchant/0/dashboard/recurringStoppedTransactions