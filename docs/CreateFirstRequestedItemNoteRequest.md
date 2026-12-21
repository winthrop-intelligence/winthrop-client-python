# CreateFirstRequestedItemNoteRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ri_note** | [**CreateFirstRequestedItemNoteRequestRiNote**](CreateFirstRequestedItemNoteRequestRiNote.md) |  | 

## Example

```python
from winthrop_client_python.models.create_first_requested_item_note_request import CreateFirstRequestedItemNoteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateFirstRequestedItemNoteRequest from a JSON string
create_first_requested_item_note_request_instance = CreateFirstRequestedItemNoteRequest.from_json(json)
# print the JSON string representation of the object
print(CreateFirstRequestedItemNoteRequest.to_json())

# convert the object into a dict
create_first_requested_item_note_request_dict = create_first_requested_item_note_request_instance.to_dict()
# create an instance of CreateFirstRequestedItemNoteRequest from a dict
create_first_requested_item_note_request_from_dict = CreateFirstRequestedItemNoteRequest.from_dict(create_first_requested_item_note_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


