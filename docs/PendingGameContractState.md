# PendingGameContractState


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**raw_contract_id** | **int** |  | 
**school_id** | **int** |  | 
**game_intake_state** | **str** |  | 
**pending** | **bool** |  | 
**receipt** | [**PendingGameContractStateReceipt**](PendingGameContractStateReceipt.md) |  | 

## Example

```python
from winthrop_client_python.models.pending_game_contract_state import PendingGameContractState

# TODO update the JSON string below
json = "{}"
# create an instance of PendingGameContractState from a JSON string
pending_game_contract_state_instance = PendingGameContractState.from_json(json)
# print the JSON string representation of the object
print(PendingGameContractState.to_json())

# convert the object into a dict
pending_game_contract_state_dict = pending_game_contract_state_instance.to_dict()
# create an instance of PendingGameContractState from a dict
pending_game_contract_state_from_dict = PendingGameContractState.from_dict(pending_game_contract_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


