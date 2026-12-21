# PendingGameContractStateReceipt

The stored receipt (PendingGameContractReceipt without `status`), null while pending.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schema_version** | **str** |  | 
**raw_contract_id** | **int** |  | 
**occurrences** | [**List[PendingGameContractReceiptOccurrence]**](PendingGameContractReceiptOccurrence.md) |  | 

## Example

```python
from winthrop_client_python.models.pending_game_contract_state_receipt import PendingGameContractStateReceipt

# TODO update the JSON string below
json = "{}"
# create an instance of PendingGameContractStateReceipt from a JSON string
pending_game_contract_state_receipt_instance = PendingGameContractStateReceipt.from_json(json)
# print the JSON string representation of the object
print(PendingGameContractStateReceipt.to_json())

# convert the object into a dict
pending_game_contract_state_receipt_dict = pending_game_contract_state_receipt_instance.to_dict()
# create an instance of PendingGameContractStateReceipt from a dict
pending_game_contract_state_receipt_from_dict = PendingGameContractStateReceipt.from_dict(pending_game_contract_state_receipt_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


