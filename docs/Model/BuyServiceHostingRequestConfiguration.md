# BuyServiceHostingRequestConfiguration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **string** | Domain complete name (with TLD extension), for example: \&quot;example.com\&quot; or \&quot;example.co.uk\&quot;. The TLD must be one we sell, even when the domain is not bought |
**extension** | **string** | TLD extension of the domain, for example: \&quot;com\&quot; or \&quot;co.uk\&quot; |
**buy_domain** | **bool** | Whether to buy the domain with the hosting: registration, transfer or restore, as given by &#x60;domain.strategy&#x60; of &#x60;GET /api/v3/shop/hosting/domain-availability&#x60;. If omitted, true when the domain is free (its registration is required) and false otherwise | [optional]
**dns_management** | **bool** | Whether to buy the DNS management of the domain with the hosting; not together with &#x60;buy_domain&#x60; | [optional] [default to false]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
