# MaytesApiClient.Model.RefundCheckoutPaymentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Amount** | **long** | Amount to refund, in minor units. At most the payment&#39;s &#x60;refundable_amount&#x60;. | 
**MerchantRefundRef** | **string** | Your own tag for this refund, sent back in the refund webhooks. It may repeat across refunds. | [optional] 
**Reason** | **string** | Free-text reason, sent back in the refund webhooks. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

