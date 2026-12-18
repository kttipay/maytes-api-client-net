# MaytesApiClient.Model.CheckoutPayment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | Use this to refund the payment | 
**Type** | **string** | What the payment is. Several payments can share a type; always target a payment by &#x60;uuid&#x60;. | 
**Status** | **string** |  | 
**Amount** | **int** | What the payer was charged, in minor units | 
**ServiceFeeAmount** | **int** | The part of &#x60;amount&#x60; that is the Maytes service fee; never refunded | 
**CapturedAmount** | **int?** | Null while the payment is only authorised | 
**Currency** | **string** |  | 
**CapturedAt** | **DateTime?** |  | 
**RefundedAmount** | **int** | Completed refunds of this payment | 
**RefundableAmount** | **int** | The most a refund of this payment may take right now | 
**ReceiptNumber** | **string** | The Maytes receipt number (&#x60;MYT-…&#x60;) the payer can quote, shown in the portal. Null until captured. | 
**ProviderPaymentIntentId** | **string** | The Stripe PaymentIntent id on your connected account | 
**ProviderChargeId** | **string** | The Stripe charge id on your connected account | 
**PaymentMethod** | [**CheckoutPaymentMethod**](CheckoutPaymentMethod.md) |  | 
**Payer** | [**CheckoutPaymentPayer**](CheckoutPaymentPayer.md) | Who paid a &#x60;payment_request&#x60;. Null on the buyer&#39;s own payments. | 
**Refunds** | [**List&lt;CheckoutPaymentRefund&gt;**](CheckoutPaymentRefund.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

