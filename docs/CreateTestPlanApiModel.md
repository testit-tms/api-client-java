

# CreateTestPlanApiModel


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** | Test plan name |  |
|**projectId** | **UUID** | Project unique identifier |  |
|**attributes** | **Map&lt;String, Object&gt;** | Key value pair of test plan custom attributes |  |
|**tags** | [**List&lt;TagApiModel&gt;**](TagApiModel.md) | Test plan tag names collection |  [optional] |
|**startDate** | **OffsetDateTime** | Date and time of test plan start |  [optional] |
|**endDate** | **OffsetDateTime** | Date and time of test plan end |  [optional] |
|**description** | **String** | Test plan description |  [optional] |
|**build** | **String** | Build of the application on which test plan is executed |  [optional] |
|**productName** | **String** | Name of the testing product |  [optional] |
|**hasAutomaticDurationTimer** | **Boolean** | Boolean flag defines if test plan has automatic duration timer |  [optional] |
|**url** | **String** | Url of the task-tracker issue linked to the test plan. Null creates the test plan without a link. |  [optional] |
|**bindDefectsToExternalIssueEnabled** | **Boolean** | Indicates whether created defects are linked to the test plan external issue. Null leaves the existing setting unchanged; when set to true, Url must be specified as well; false disables the linking and removes the existing relation, and removes the linked issue Url too when Url is not specified. |  [optional] |
|**testSuite** | [**TestSuiteTestPlanApiModel**](TestSuiteTestPlanApiModel.md) |  |  [optional] |



