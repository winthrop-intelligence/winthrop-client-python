# Deal


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**school_id** | **int** |  | [optional] 
**vendor_id** | **int** | The legacy single-vendor column. Null on many older deals (WINAD-10860); read &#x60;vendors&#x60; for the deal&#39;s vendors. | [optional] 
**vendor_names** | **List[str]** | The names of the deal&#39;s vendors (WINAD-10860), the same as the &#x60;name&#x60; of each entry in &#x60;vendors&#x60;. | [optional] 
**vendors** | [**List[ContactSearchCoachOptionsCoachesInner]**](ContactSearchCoachOptionsCoachesInner.md) | The deal&#39;s vendors from the deals_vendors list, as in deal_searches (WINAD-10860). Empty for a pending deal. | [optional] 
**start_at** | **datetime** |  | [optional] 
**end_at** | **datetime** |  | [optional] 
**start_on** | **date** | The deal&#39;s start date as a plain calendar date (YYYY-MM-DD): the UTC calendar date of the stored start_at/end_at instant, the same in every reader&#39;s time zone. Additive; the timestamp field next to it is unchanged. | [optional] 
**end_on** | **date** | The deal&#39;s end date as a plain calendar date (YYYY-MM-DD): the UTC calendar date of the stored start_at/end_at instant, the same in every reader&#39;s time zone. Additive; the timestamp field next to it is unchanged. | [optional] 
**signed** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**text** | **str** |  | [optional] 
**autorenew** | **bool** |  | [optional] 
**deal_type_id** | **int** |  | [optional] 
**archived** | **bool** |  | [optional] 
**verified** | **bool** |  | [optional] 
**pending** | **bool** | True for a vendor deal filed as a PDF through POST /deals and not yet published (WINAD-10698). Pending deals are internal-only; a customer never receives one. Independent of archived. | [optional] 
**raw_contract_id** | **int** | The id of the deal&#39;s RawContract (the vendor PDF), if any; null for a caller who cannot show raw contracts. | [optional] 
**raw_contract** | [**RawContractTerms**](RawContractTerms.md) | The linked RawContract&#39;s structured terms (deal show only); null when the deal has no RawContract or the user cannot read it. | [optional] 

## Example

```python
from winthrop_client_python.models.deal import Deal

# TODO update the JSON string below
json = "{}"
# create an instance of Deal from a JSON string
deal_instance = Deal.from_json(json)
# print the JSON string representation of the object
print(Deal.to_json())

# convert the object into a dict
deal_dict = deal_instance.to_dict()
# create an instance of Deal from a dict
deal_from_dict = Deal.from_dict(deal_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


