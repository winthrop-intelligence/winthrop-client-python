# PendingGameContractReceiptOccurrence


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**occurrence_id** | **str** |  | 
**disposition** | **str** |  | 
**game_ids** | **List[int]** | Only for a write. | [optional] 
**game_contract_id** | **int** | Only for a write. | [optional] 
**reason** | **str** | Only for a skip, the approved reason. | [optional] 

## Example

```python
from winthrop_client_python.models.pending_game_contract_receipt_occurrence import PendingGameContractReceiptOccurrence

# TODO update the JSON string below
json = "{}"
# create an instance of PendingGameContractReceiptOccurrence from a JSON string
pending_game_contract_receipt_occurrence_instance = PendingGameContractReceiptOccurrence.from_json(json)
# print the JSON string representation of the object
print(PendingGameContractReceiptOccurrence.to_json())

# convert the object into a dict
pending_game_contract_receipt_occurrence_dict = pending_game_contract_receipt_occurrence_instance.to_dict()
# create an instance of PendingGameContractReceiptOccurrence from a dict
pending_game_contract_receipt_occurrence_from_dict = PendingGameContractReceiptOccurrence.from_dict(pending_game_contract_receipt_occurrence_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


