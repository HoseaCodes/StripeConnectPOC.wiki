## Using Connect with Custom connected accounts

**_We must review and update onboarding requirements at least every six months. _**

A Custom connected account is almost completely invisible to the account holder. You, the platform, are responsible for all interactions with your connected accounts and for collecting all the information needed to verify each account.

With Custom connected accounts, you can modify the connected account’s details and settings through the API, including managing their bank accounts and [payout](https://docs.stripe.com/payouts) schedule. Since Custom connected account holders can’t log into Stripe, it’s up to you to build the onboarding flow, connected account dashboard, reporting functionality, and communication channels.

Creating a Custom connected account involves the following steps:

1. Make sure you meet the [minimum requirements](https://docs.stripe.com/connect/custom-accounts#requirements).
1. Properly identify the [country](https://docs.stripe.com/connect/custom-accounts#country) and any related requirements.
1. [Create](https://docs.stripe.com/connect/custom-accounts#create) the account.
1. Complete the [identity verification](https://docs.stripe.com/connect/custom-accounts#identity-verification) process.

>     Note
>     To comply with French PSD2 regulations, platforms in France [must use account tokens](https://stripe.com/guides/frequently-asked- 
>     questions-about-stripe-connect-and-psd2#regulatory-status-of-connect). An additional benefit of tokens is that the platform doesn’t have 
>     to store PII data, which is transferred from the connected account directly to Stripe. For platforms in other countries, we recommend 
>     using account tokens, but they aren’t required.

## Requirements for creating Custom connected accounts

1. Minimum API version: You must be using an API version at least as recent as 2014-12-17. You can [view and upgrade](https://dashboard.stripe.com/developers) your API version in the Dashboard if needed.
2, Terms of Service update: Creating Custom connected accounts requires an [update to your terms of service](https://docs.stripe.com/connect/updating-service-agreements#tos-acceptance), as it must include a reference to Stripe’s services agreement. Stripe recommends that you consult with your attorneys on whether you should update your terms acceptance language to include reference to Stripe’s terms.
3. Handling information requests: Instead of requesting information—such as a Social Security Number or passport scan—directly from your connected account user, Stripe requests the information it needs from you. You must collect that information from your connected account and provide it to Stripe. **Otherwise, Stripe might disable payouts to the connected account**.
Platform in a supported country: Platforms in Australia, Austria, Belgium, Brazil, Bulgaria, Canada, Cyprus, the Czech Republic, Denmark, Estonia, Finland, France, Germany, Greece, Hong Kong, Hungary, India, Ireland, Italy, Japan, Latvia, Lithuania, Luxembourg, Malta, Mexico, the Netherlands, New Zealand, Norway, Poland, Portugal, Romania, Singapore, Slovakia, Slovenia, Spain, Sweden, Switzerland, Thailand, the United Kingdom, and the United States can create Custom accounts for any country [Stripe supports](https://stripe.com/global). [Contact us](mailto:connect@stripe.com) to be notified when platforms in your country can use Custom connected accounts.
4. Countries that don’t support self-serve: Due to restrictions that apply when using Connect in the [United Arab Emirates](https://support.stripe.com/questions/connect-availability-in-the-uae), [India](https://support.stripe.com/questions/stripe-india-support-for-marketplaces), and [Thailand](https://support.stripe.com/questions/stripe-thailand-support-for-marketplace), platform users in these countries can’t self-serve Custom connected accounts. To begin onboarding for Custom connected accounts in these countries, [contact us](https://stripe.com/contact/sales).
5. Platforms in the UAE: Platforms in the UAE can only use Custom connected accounts based in the UAE with the following charge types: [destination_charges](https://docs.stripe.com/connect/destination-charges) and [separate charges and transfers](https://docs.stripe.com/connect/separate-charges-and-transfers). Destination charges using the [on_behalf_of](https://docs.stripe.com/api/payment_intents/object#payment_intent_object-on_behalf_of) attribute are not yet supported for UAE platforms.
>     Caution
>     Platforms outside of Mexico that want to create Custom connected accounts in Mexico and make them [settlement merchants]. 
>     (https://docs.stripe.com/connect/account-capabilities#card-payments) require further review. [Contact us]. 
>     (https://support.stripe.com/contact) to start the process.
6. Vetting for fraud: Because your platform is responsible for losses incurred by Custom connected accounts, you must scrutinize all accounts that sign up via your platform for potential fraud. Refer to our [risk management best practices guide](https://docs.stripe.com/connect/risk-management/best-practices) for more information.

See [Identity Verification](https://docs.stripe.com/connect/identity-verification)

See [Handling API Verification](https://docs.stripe.com/connect/handling-api-verification)

See [Required Verification Info](https://docs.stripe.com/connect/required-verification-information)

See [Testing Verification](https://docs.stripe.com/connect/testing-verification)