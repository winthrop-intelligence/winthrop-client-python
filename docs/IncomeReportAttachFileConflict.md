# IncomeReportAttachFileConflict


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Why the attachment was refused. coach_mismatch and year_mismatch - the report is not the one expected; already_attached - it already has a document (a competing or repeated request included); figures_present - it already holds an amount (0 included) or a reporting period. | 
**errors** | **Dict[str, List[str]]** | Keyed by the report attribute in the way (coach_id, year, raw_contract_id, outside_income_cents, reported_period). | 

## Example

```python
from winthrop_client_python.models.income_report_attach_file_conflict import IncomeReportAttachFileConflict

# TODO update the JSON string below
json = "{}"
# create an instance of IncomeReportAttachFileConflict from a JSON string
income_report_attach_file_conflict_instance = IncomeReportAttachFileConflict.from_json(json)
# print the JSON string representation of the object
print(IncomeReportAttachFileConflict.to_json())

# convert the object into a dict
income_report_attach_file_conflict_dict = income_report_attach_file_conflict_instance.to_dict()
# create an instance of IncomeReportAttachFileConflict from a dict
income_report_attach_file_conflict_from_dict = IncomeReportAttachFileConflict.from_dict(income_report_attach_file_conflict_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


