## Options: 

1) Integrate with one of the big guys like a Chase Paymentech or Vantiv and create your own Payment Service Provider (PSP). You'd be a WePay, Stripe or Paypal and you'd have ultimate control over payments. The downside is that it's really expensive to set up and you'd have to hire a bunch of people to get this done. Your go live time frame would not be short. This is very painful.


2) You could go to a merchant account solution. Popular ones are authorize or braintree. This would allow you to set up a merchant account and accept payments on behalf of your merchants/users. You'd have to find a way to settle funds to the merchants through ACH or by issuing a check. You'd have a lot of control over the user experience, but the three things you have to deal with are: 1) settlement to the merchant, 2) legal/operational complexity and 3) fraud/chargebacks. If you're someone like Uber, you view payments as completely integral to your product offering. You're willing to live with the additional burden of building infrastructure and ultimately owning the fraud/chargeback liability. For a lot of other companies, this is not a desirable option. For instance, a website builder would never take on the financial liability of their merchants.

3) Finally, there are P2P API's out there. There are several, including WePay, Stripe, Paypal...etc. The big difference here is that these API's allow a consumer to make a payment directly to a merchant. The platform/application is facilitating the payments but isn't accepting the payments directly. A lot of companies prefer this to option 2 b/c of: 1) instant settlement to the merchant. You don't have to cut thousands of checks per week to your merchants. 2) The payment processor takes on the burden of underwriting your merchants and taking on that financial liability for fraud; and 3) you can borrow a lot of the infrastructure of these payment processors and not have to build your own. Lastly, there are a lot of regulatory concerns that are reduced by using a P2P model.
   - Stripe: Stripe provides robust APIs for payments, including peer-to-peer transfers.
   - PayPal: PayPal offers APIs for peer-to-peer payments that you could integrate into your product.
   - Venmo: Venmo's API allows for peer-to-peer payments within its platform.
   - Square: Square also provides APIs for processing payments, including peer-to-peer transfers.

From a very practical stand point, this is what we see in the market:

If you're really big and you have the resources and money to invest, you probably gravitate to option 1. This is a very short list.

Option 2 is really easy to do in the short run. A lot of start-ups choose this option b/c there's less development work involved. However, as they scale and operations become more important, we see a lot of these folks migrate to Option 3.

Option 3 solves the critical problems of settlement, operations, and regulatory complexity. We see maturing start-ups with traction migrating to Option 3 b/c they need a scalable way of handling payments. Also, they really don't want payments to be a core feature of their business. It's a lot of work. They'd rather partner in this area w an expert. Some start ups with no traction may also find this attractive b/c they fundamentally don't want to own payments.

There are a lot of options out there. For anyone looking to integrate payments, you just need to be thoughtful on the stage of your business and your payments strategy. These factors tend to drive decision making from what I've seen.


Other considerations:

- On a legal level, this would constitute as a money transmitter business, so hence you would need a money transmitter license in 44 states (so far) that require you to be licensed for money transmitter services. You can see a list for example by PayPal here: https://www.paypal-media.com/state_licenses.cfm

- Here is a blog that I usually follow with regards to the legal aspects of money transmission business - http://www.perkinscoie.com/news/newspubs.aspx (also view their publications list).

- Here is a good question that was asked on [Quora (product)](https://www.quora.com/topic/Quora-product) on [How hard is it to get a money transmitter license?](https://www.quora.com/How-hard-is-it-to-get-a-money-transmitter-license)

- You also want to pay attention to the FinCEN (Financial Crimes Enforcement Unit) - http://www.fincen.gov/financial_institutions/msb/ - you will have to do checks/reporting like: SAR, CTR, AML, KYC, OFAC, etc.

- From a monetary processing angle, you would need a merchant account to process the card related transactions, especially cash advance transactions

- Depending on your model, you might also want ACH processing

- You also need to be careful not to be 'holding' money into any escrow account, as that would require a banking license if you are holding on to the deposits.

- On a Technical level, it is so nascent to describe, without having some detailed information about your payment processing (paying/receiving processes) and how you have modeled them.

https://www.quora.com/Which-payment-APIs-could-I-use-to-build-a-peer-to-peer-money-transfer-product
https://stackoverflow.com/questions/66272494/wallet-system-for-react-application
https://www.reddit.com/r/PaymentProcessing/comments/zyntwe/stripe_account_closed_and_stripe_refunded_all/
https://www.reddit.com/r/stripe/comments/zz1u75/is_stripe_a_good_choice_for_peertopeer_apps/
https://www.reddit.com/r/androiddev/comments/aqzrix/is_there_any_peer_to_peer_payment_apis/