# HostingServiceChoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**can_buy** | **bool** | Whether a hosting can be bought on the domain |
**service_ids** | **int[]** | IDs of the hosting services that can be bought on the domain (&#x60;service_id&#x60; of &#x60;POST /api/v3/shop/hosting&#x60;, services of &#x60;GET /api/v3/shop/hosting&#x60;). A category in which another account already has a hosting on the domain is left out |
**reason** | [**\Shellrent\Sdk\Model\HostingDomainRejectionReason**](HostingDomainRejectionReason.md) | Why no hosting can be bought on the domain; null when one can |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
