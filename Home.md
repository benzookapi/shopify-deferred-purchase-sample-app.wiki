# Basic usage
[Demo](https://github.com/benzookapi/shopify-deferred-purchase-sample-app/assets/899580/a94e9a3d-6a25-4659-9a5d-34b59b461723)

# Payment error testing with PayPal
<img width="686" alt="Screenshot 2023-09-19 at 22 36 23" src="https://github.com/benzookapi/shopify-deferred-purchase-sample-app/assets/899580/5f70d6c4-407f-48b2-a00c-bc3472947ab9">

## Steps
- You can test the payment mandate error as [another subscription sample app](https://github.com/benzookapi/shopify-subscription-sample-app/wiki#payment-error-testing-with-paypal) does.
- Note that TBYB ships the product first to the customer for their free trial, but the payment mandate which happens on the due date is **NOT guaranteed to charge the amount** because it does not use the autorization at the checkout, but use the vaulted payment info to authorize and capture again. In the situation, pre-orders and subscriptions can pend the fulfillment if their payments fail, but TBYB cannot have the approach, so if the buyer cancel the used payment method as this PayPal example does or they use up the balance of their  prepaid card, etc., the merchant is possible to lose the product if the buyer is malicious ignoring the backup invoice.
