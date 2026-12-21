# ReplacePendingRequestedItemRiNoteRequestRiNote


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**note** | **str** | One line of at most 24 words. | 
**expected_version** | **str** | Exact replacement_version returned by GET for this Pending item. | 

## Example

```python
from winthrop_client_python.models.replace_pending_requested_item_ri_note_request_ri_note import ReplacePendingRequestedItemRiNoteRequestRiNote

# TODO update the JSON string below
json = "{}"
# create an instance of ReplacePendingRequestedItemRiNoteRequestRiNote from a JSON string
replace_pending_requested_item_ri_note_request_ri_note_instance = ReplacePendingRequestedItemRiNoteRequestRiNote.from_json(json)
# print the JSON string representation of the object
print(ReplacePendingRequestedItemRiNoteRequestRiNote.to_json())

# convert the object into a dict
replace_pending_requested_item_ri_note_request_ri_note_dict = replace_pending_requested_item_ri_note_request_ri_note_instance.to_dict()
# create an instance of ReplacePendingRequestedItemRiNoteRequestRiNote from a dict
replace_pending_requested_item_ri_note_request_ri_note_from_dict = ReplacePendingRequestedItemRiNoteRequestRiNote.from_dict(replace_pending_requested_item_ri_note_request_ri_note_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


