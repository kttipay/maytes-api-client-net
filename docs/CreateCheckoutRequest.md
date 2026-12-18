# MaytesApiClient.Model.CreateCheckoutRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**MerchantOrderId** | **string** |  | [optional] 
**MerchantExpiresAt** | **DateTime?** |  | [optional] 
**TotalAmount** | **long** |  | 
**Currency** | **string** |  | 
**ReturnUrl** | **string** |  | 
**CancelUrl** | **string** |  | 
**Items** | [**List&lt;LineItem&gt;**](LineItem.md) |  | 
**Fees** | [**List&lt;CheckoutFee&gt;**](CheckoutFee.md) |  | [optional] 
**Discounts** | [**List&lt;CheckoutDiscount&gt;**](CheckoutDiscount.md) |  | [optional] 
**Tax** | [**Tax**](Tax.md) |  | [optional] 
**ShippingAmount** | **int?** |  | [optional] 
**CustomerData** | [**CustomerData**](CustomerData.md) |  | [optional] 
**Metadata** | **Dictionary&lt;string, Object&gt;** |  | [optional] 
**AllocationModel** | **string** |  | [optional] 
**SiteReference** | **string** | Your own reference of the site this checkout is for, when you sell for several sites, exactly as set up with Maytes (case-sensitive). Get checkout returns that site. Sites must be turned on for your account. | [optional] 
**Friends** | [**CheckoutFriends**](CheckoutFriends.md) | Who the customer is expected to split with. Pre-fills their share and allocation screens; the customer can still change it. Personal data — send it only when you hold it. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

