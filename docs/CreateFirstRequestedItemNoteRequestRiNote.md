# CreateFirstRequestedItemNoteRequestRiNote


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**note** | **str** | One line of up to 24 words with single spaces. | 
**request_id** | **int** |  | 
**school_id** | **int** |  | 
**coach_id** | **int** |  | 
**compensation_id** | **int** |  | 
**year** | **int** |  | 

## Example

```python
from winthrop_client_python.models.create_first_requested_item_note_request_ri_note import CreateFirstRequestedItemNoteRequestRiNote

# TODO update the JSON string below
json = "{}"
# create an instance of CreateFirstRequestedItemNoteRequestRiNote from a JSON string
create_first_requested_item_note_request_ri_note_instance = CreateFirstRequestedItemNoteRequestRiNote.from_json(json)
# print the JSON string representation of the object
print(CreateFirstRequestedItemNoteRequestRiNote.to_json())

# convert the object into a dict
create_first_requested_item_note_request_ri_note_dict = create_first_requested_item_note_request_ri_note_instance.to_dict()
# create an instance of CreateFirstRequestedItemNoteRequestRiNote from a dict
create_first_requested_item_note_request_ri_note_from_dict = CreateFirstRequestedItemNoteRequestRiNote.from_dict(create_first_requested_item_note_request_ri_note_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


