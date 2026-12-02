# MaytesApiClient.Model.CheckoutFriend

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Mobile** | **string** | Best as E.164, e.g. +61412345678. A national number of your own country is fine. It only pre-fills the customer’s screen, so it is never a reason to refuse the checkout. Leave it out when you only know the name. | [optional] 
**Email** | **string** |  | [optional] 
**Amount** | **long** | This friend’s share in minor units. Give it for every friend or for none. | [optional] 
**Items** | [**List&lt;CheckoutFriendItem&gt;**](CheckoutFriendItem.md) | The cart lines this friend pays for (item_assignment only). Give it for every friend or for none. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

