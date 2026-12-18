# MaytesApiClient.Model.CheckoutRefund

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | The &#x60;refund_id&#x60; of the refund webhooks | 
**MerchantRefundRef** | **string** |  | 
**Reason** | **string** |  | 
**Status** | **string** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned | 
**Amount** | **int** | Total across the payments refunded, in minor units | 
**Currency** | **string** |  | 
**InitiatedBy** | [**CheckoutRefundInitiatedBy**](CheckoutRefundInitiatedBy.md) |  | 
**CreatedAt** | **DateTime** |  | 
**CompletedAt** | **DateTime?** |  | 
**Payments** | [**List&lt;CheckoutRefundPayment&gt;**](CheckoutRefundPayment.md) | One entry per payment this refund returns money from | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

