# MaytesApiClient.Model.Checkout

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CheckoutUuid** | **string** |  | 
**MerchantOrderId** | **string** |  | 
**Status** | **string** |  | 
**TransactionRef** | **string** | Always null. Will be removed in a future API version. | 
**CheckoutUrl** | **string** |  | 
**RefundUrl** | **string** | The Maytes refund screen for this checkout, for a popup in your own dashboard. Add &#x60;?refund&#x3D;full&#x60; or &#x60;?refund&#x3D;partial&#x60; to open on that step. Your staff sign in to the portal. | 
**MerchantExpiresAt** | **DateTime?** |  | 
**CapturedAt** | **DateTime?** |  | 
**ReturnUrl** | **string** |  | 
**CancelUrl** | **string** |  | 
**Amount** | **int** |  | 
**Currency** | **string** |  | 
**Site** | [**CheckoutSite**](CheckoutSite.md) | The site this checkout is for, or null when it names none. | 
**ServiceFee** | [**Fee**](Fee.md) |  | 
**RefundedAmount** | **int** |  | 
**RemainingAmount** | **int** |  | 
**MerchantProcessorFee** | **int** |  | 
**MerchantServiceFee** | **int** |  | 
**LastRefundAt** | **DateTime?** |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

