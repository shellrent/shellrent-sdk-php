# BuyServiceHostingRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **int** | ID of the hosting Service to buy: one of &#x60;hosting.service_ids&#x60; of &#x60;GET /api/v3/shop/hosting/domain-availability&#x60; for the domain |
**recurrence_id** | **int** | ID of the billing recurrence of the hosting: one of the &#x60;recurrences_available&#x60; of the chosen service, as listed by &#x60;GET /api/v3/shop/hosting&#x60;. If omitted, the default recurrence of the service (&#x60;recurrence&#x60;) is used. The domain and the DNS management have the default recurrence of their service. | [optional]
**account_id** | **int** | ID of the account of the user that will be the owner of the purchase (available to Resellers only) | [optional]
**configuration** | [**\Shellrent\Sdk\Model\BuyServiceHostingRequestConfiguration**](BuyServiceHostingRequestConfiguration.md) |  |
**data** | [**\Shellrent\Sdk\Model\BuyServiceHostingRequestData**](BuyServiceHostingRequestData.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
