# IncomeReportAttachedFile

The income report after POST /income_reports/{incomeReportId}/attach_file (WINAD-10844), as GET /income_reports/{incomeReportId} shows it plus the name of its status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | 
**coach_id** | **int** |  | 
**raw_contract_id** | **int** | The attached document. Send null to detach it. | 
**year** | **int** |  | 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**notes** | **str** |  | [optional] 
**contract_status_id** | **int** |  | [optional] 
**outside_income_cents** | **int** | Total athletically related cash income the form reports, in cents. 0 when the form says no income; null when the form has not been read yet. | [optional] 
**reported_period** | **str** | The period exactly as the form states it, for example July 1, 2022 - June 30, 2023 or calendar 2022. Null when not read. | [optional] 
**contract_status** | **str** | The name of the report&#39;s contract status (ContractStatus name, not its display text); COMPLETE once the document is linked. | 

## Example

```python
from winthrop_client_python.models.income_report_attached_file import IncomeReportAttachedFile

# TODO update the JSON string below
json = "{}"
# create an instance of IncomeReportAttachedFile from a JSON string
income_report_attached_file_instance = IncomeReportAttachedFile.from_json(json)
# print the JSON string representation of the object
print(IncomeReportAttachedFile.to_json())

# convert the object into a dict
income_report_attached_file_dict = income_report_attached_file_instance.to_dict()
# create an instance of IncomeReportAttachedFile from a dict
income_report_attached_file_from_dict = IncomeReportAttachedFile.from_dict(income_report_attached_file_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


