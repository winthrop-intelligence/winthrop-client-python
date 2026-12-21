# CreateAdminContractRequestRawContract


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uploaded_data** | **bytearray** |  | [optional] 
**school_id** | **int** | The school the PDF is filed under (WINAD-10751). Optional when the coach has a position this season (the coach&#39;s current school is used); required otherwise. Only read when uploaded_data is sent. | [optional] 

## Example

```python
from winthrop_client_python.models.create_admin_contract_request_raw_contract import CreateAdminContractRequestRawContract

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAdminContractRequestRawContract from a JSON string
create_admin_contract_request_raw_contract_instance = CreateAdminContractRequestRawContract.from_json(json)
# print the JSON string representation of the object
print(CreateAdminContractRequestRawContract.to_json())

# convert the object into a dict
create_admin_contract_request_raw_contract_dict = create_admin_contract_request_raw_contract_instance.to_dict()
# create an instance of CreateAdminContractRequestRawContract from a dict
create_admin_contract_request_raw_contract_from_dict = CreateAdminContractRequestRawContract.from_dict(create_admin_contract_request_raw_contract_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


