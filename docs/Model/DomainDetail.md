# DomainDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **int** |  |
**purchase_id** | **int** | Id of the purchase of the domain, with its renewal, automatic renewal and prices (&#x60;GET /api/v3/purchases/{purchase_id}&#x60;) |
**tld_id** | **int** | Id of the TLD of the domain (&#x60;GET /api/v3/tlds/{tld_id}&#x60;) |
**domain_name** | [**\Shellrent\Sdk\Model\DomainName**](DomainName.md) |  |
**date_expiry** | **\DateTime** | Expiry of the domain service: the date by which the domain must be renewed (&#x60;date_expiry&#x60; of the purchase). It can differ from &#x60;domain_data.registry_expiry&#x60;, the expiry at the registry, because of rules of the registries: some renew the domain automatically and update their expiry independently of the service, others require the renewal before the expiry. Null until the purchase is activated, for example while the domain is being registered |
**dns_type** | [**\Shellrent\Sdk\Model\DnsType**](DnsType.md) |  |
**dns_account** | **string** | Email of the Cloudflare account that manages the DNS zone, with the Cloudflare nameservers; null with the other nameserver types, and when the zone is on our own Cloudflare account |
**nameservers** | [**\Shellrent\Sdk\Model\DomainNameserver[]**](DomainNameserver.md) | Nameservers of the domain; &#x60;sort&#x60; gives their order |
**domain_data** | [**\Shellrent\Sdk\Model\DomainData**](DomainData.md) | Data of the domain at the registry; null when there are none, for example while the domain is being registered, or some days after the registrar no longer has the domain (for example after an outgoing transfer) |
**contacts_count** | **int** | Number of active contacts of the domain |
**dnssec_enabled** | **bool** | DNSSEC is enabled on the DNS zone of the domain, or the domain has active external DNSSEC keys. Always false for DNS types other than internal and external |
**date_info_last** | **\DateTime** | When the data of the domain were last requested from the registry |
**date_dns_check** | **\DateTime** | When the DNS zone and the DNSSEC of the domain were last checked |
**vanity_nameserver_enabled** | **bool** | Whether the domain uses vanity nameservers: our nameservers with hostnames of the domain itself (for example &#x60;ns1.example.com&#x60;) |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
