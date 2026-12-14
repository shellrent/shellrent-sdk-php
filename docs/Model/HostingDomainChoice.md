# HostingDomainChoice

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**\Shellrent\Sdk\Model\HostingDomainStatus**](HostingDomainStatus.md) | State of the domain. &#x60;MANAGED_BY_PERSON&#x60;: it has a purchase with us of the account. &#x60;MANAGED_BY_OTHERS&#x60;: it has a purchase with us of another account. &#x60;PROHIBITED&#x60;: it cannot be bought or used for a hosting. &#x60;TLD_NOT_TRANSFERABLE&#x60;: it is registered elsewhere and its TLD cannot be transferred. &#x60;AVAILABLE&#x60;: it is free. &#x60;DISMISSED&#x60;: its purchase with us has been dismissed and it can be restored or bought again. &#x60;REGISTERED_ELSEWHERE&#x60;: it is registered elsewhere and can be transferred |
**can_buy** | **bool** | Whether the domain can be bought with the hosting (&#x60;buy_domain: true&#x60;) |
**required** | **bool** | Whether the domain must be bought with the hosting: a free domain is registered with it, as in the control panel |
**strategy** | **string** | How the domain is bought with &#x60;buy_domain&#x60;: &#x60;A&#x60; (registration, or a new purchase of a dismissed domain), &#x60;T&#x60; (transfer) or &#x60;R&#x60; (restore) |
**owned** | **bool** | Whether the domain has a purchase with us of the account, active or dismissed |
**premium** | **bool** | Whether the registry sells the domain at a premium price, which it sets itself |
**premium_prices** | [**\Shellrent\Sdk\Model\DomainPremiumPrices**](DomainPremiumPrices.md) | Our prices for the premium domain; null when the domain is not premium and when the registry gave no price (the domain cannot be bought) |
**reason** | [**\Shellrent\Sdk\Model\HostingDomainRejectionReason**](HostingDomainRejectionReason.md) | Why the domain cannot be bought; null when it can |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
