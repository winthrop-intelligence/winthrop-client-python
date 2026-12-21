# ReplacePendingRequestedItemRiNoteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ri_note** | [**ReplacePendingRequestedItemRiNoteRequestRiNote**](ReplacePendingRequestedItemRiNoteRequestRiNote.md) |  | 

## Example

```python
from winthrop_client_python.models.replace_pending_requested_item_ri_note_request import ReplacePendingRequestedItemRiNoteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ReplacePendingRequestedItemRiNoteRequest from a JSON string
replace_pending_requested_item_ri_note_request_instance = ReplacePendingRequestedItemRiNoteRequest.from_json(json)
# print the JSON string representation of the object
print(ReplacePendingRequestedItemRiNoteRequest.to_json())

# convert the object into a dict
replace_pending_requested_item_ri_note_request_dict = replace_pending_requested_item_ri_note_request_instance.to_dict()
# create an instance of ReplacePendingRequestedItemRiNoteRequest from a dict
replace_pending_requested_item_ri_note_request_from_dict = ReplacePendingRequestedItemRiNoteRequest.from_dict(replace_pending_requested_item_ri_note_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


