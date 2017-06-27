### Check the Status of the system
We can call the below REST URL to see the running status of the system 

Type : GET 
URL  : /admin/checkStatus
 
### Merchant Payment Details Summary

To get the merchant over all payment detail summary

Type : GET 
URL  : /admin/merchant/summary/{merchantId}

### Merchant Payment Details 

To get the merchant over all payment detail as list

Type : GET 
URL  : /admin/merchant/{merchantId}

### Refund

To refund the customer by the given order number

Type : GET 
URL  : /admin/merchant/{merchantId}/refund/{orderno}

### Order Details

To get the details of the given order number 
Type : GET 
URL  : /admin/merchant/{merchantId}/paymentDetails/{orderno}

### Dashboard Summary

To get merchant's  summary details on 
1.Total Transactions
2.Total Subscriptions
3.Total Refunds
4.Total number of Recurring Stopped So far
Type: GET 
URL : /admin/merchant/{merchantId}/dashboard/summary

  ### 

Type : GET 
URL : /admin//merchant/{merchantId}/dashboard/subscriptions


Type : GET 
URL : /admin//merchant/{merchantId}/dashboard/subscriptions









