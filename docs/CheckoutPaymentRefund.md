# MaytesApiClient.Model.CheckoutPaymentRefund

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RefundUuid** | **string** | The refund this belongs to, as listed by the refunds endpoint | 
**Amount** | **int** |  | 
**Method** | **string** | &#x60;hold_reduction&#x60;: taken out of an authorised additional before its capture, with no refund at Stripe | 
**Status** | **string** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned | 
**FailureReason** | **string** |  | 
**ProviderRefundId** | **string** | The Stripe refund id (&#x60;re_…&#x60;) on your connected account | 
**CreatedAt** | **DateTime** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

