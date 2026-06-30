# Service Layer API Reference

This document is intended to provide all APIs exposed by Service Layer for users to reference during programming.
The exposures covers all entities and actions.
The API follows [OData protocol Version 3 and 4](http://www.odata.org/documentation), which defines a uniform REST way to manipulate service data,
thus making it technically feasible for users to leverage [OData libraries](http://www.odata.org/libraries/) (e.g. ODataLib) to consume data service provided by Service Layer.


As of SAP Business One FP 2405, OData Version 3 is deprecated and OData Version 4 is the primary protocol supported in Service Layer.
This document is only for OData Version 4. For OData Version 3, please go to the archived [link](https://help.sap.com/doc/056f69366b5345a386bb8149f1700c19/10.0/en-US/Service%20Layer%20API%20Reference%20(Archive).html).
While OData Version 3 continues to be supported for backward compatibility, we strongly advocate transitioning to OData Version 4 for better supportability, maintainability and new feature availability.


SAP Business One Service Layer and SAP Business One DI API share the majority of their metadata. For detailed information on the DI API, please refer to [DI API Reference](https://help.sap.com/doc/089315d8d0f8475a9fc84fb919b501a3/10.0/en-US/SDKHelp/SAPbobsCOM_P.html).


## Actions and functions:

Actions and functions are used to extend the set of operations that are able to be performed on services or entities.
For example, the standard CRUD (create/read/update/delete) operations cannot be applied to cancel a sales order,
but cancel action defined on orders service allows to easily implement it.
In SAP Business One, actions and functions are defined in the manner of business services.


- ## AccountCategoryService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AccountCategoryService'.


  - ### GET AccountCategoryService\_GetCategoryList





      Invoke the method 'GetCategoryList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccountCategoryService_GetCategoryList
      ```

  - ### POST AccountCategoryService\_GetCategoryList





      Invoke the method 'GetCategoryList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AccountCategoryService_GetCategoryList
      ```

- ## AccountsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AccountsService'.


  - ### POST AccountsService\_CreateOpenBalance





      Invoke the method 'CreateOpenBalance' on this service by specifying the payload 'OpenningBalanceAccount,GLAccounts' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AccountsService_CreateOpenBalance

      {
          "GLAccounts": {
              "Code": "test"
          },
          "OpenningBalanceAccount": {
              "Date": "2016-08-29"
          }
      }
      ```

- ## AccrualTypesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AccrualTypesService'.


  - ### GET AccrualTypesService\_GetAccrualTypeList





      Invoke the method 'GetAccrualTypeList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccrualTypesService_GetAccrualTypeList
      ```

  - ### POST AccrualTypesService\_GetAccrualTypeList





      Invoke the method 'GetAccrualTypeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AccrualTypesService_GetAccrualTypeList
      ```

- ## ActivitiesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ActivitiesService'.


  - ### POST ActivitiesService\_GetActivityList





      Invoke the method 'GetActivityList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivitiesService_GetActivityList
      ```

  - ### POST ActivitiesService\_GetSingleInstanceFromSeries





      Invoke the method 'GetSingleInstanceFromSeries' on this service by specifying the payload 'ActivityInstanceParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivitiesService_GetSingleInstanceFromSeries

      {
          "ActivityInstanceParams": {
              "ActivityCode": "3",
              "InstanceDate": "2016-08-30"
          }
      }
      ```

  - ### POST ActivitiesService\_UpdateSingleInstanceInSeries





      Invoke the method 'UpdateSingleInstanceInSeries' on this service by specifying the payload 'Activity' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivitiesService_UpdateSingleInstanceInSeries

      {
          "Activity": {
              "ActivityDate": "2016-08-30",
              "ActivityTime": "08:13:00",
              "CardCode": "C01",
              "DocEntry": "3",
              "DocNum": "1",
              "DocType": "17",
              "Duration": 15,
              "DurationType": "du_Minuts",
              "EndDueDate": "2016-08-30",
              "EndTime": "08:28:00",
              "Reminder": "tYES",
              "ReminderPeriod": 15,
              "ReminderType": "du_Minuts",
              "StartDate": "2016-08-30",
              "StartTime": "08:13:00"
          }
      }
      ```

  - ### POST ActivitiesService\_DeleteSingleInstanceFromSeries





      Invoke the method 'DeleteSingleInstanceFromSeries' on this service by specifying the payload 'ActivityInstanceParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivitiesService_DeleteSingleInstanceFromSeries

      {
          "ActivityInstanceParams": {
              "ActivityCode": "3",
              "InstanceDate": "2016-08-30"
          }
      }
      ```

  - ### POST ActivitiesService\_GetTopNActivityInstances





      Invoke the method 'GetTopNActivityInstances' on this service by specifying the payload 'ActivityInstancesListParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivitiesService_GetTopNActivityInstances

      {
          "ActivityInstancesListParams": {
              "ActivityInstancesListParams": {
                  "StartDate": "2016-08-30"
              }
          }
      }
      ```

- ## ActivityRecipientListsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ActivityRecipientListsService'.


  - ### GET ActivityRecipientListsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityRecipientListsService_GetList
      ```

  - ### POST ActivityRecipientListsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivityRecipientListsService_GetList
      ```

- ## AddressService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AddressService'.


  - ### POST AddressService\_GetFullAddress





      Invoke the method 'GetFullAddress' on this service by specifying the payload 'AddressParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AddressService_GetFullAddress

      {
          "AddressParams": {
              "Block": "1001",
              "City": "Shanghai",
              "Country": "CN",
              "Street": "Chenhui"
          }
      }
      ```

- ## AlternativeItemsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AlternativeItemsService'.


  - ### POST AlternativeItemsService\_AddItem





      Invoke the method 'AddItem' on this service by specifying the payload 'OriginalItem' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlternativeItemsService_AddItem

      {
          "OriginalItem": {
              "AlternativeItems": [\
                  {\
                      "AlternativeItemCode": "B001",\
                      "MatchFactor": 100,\
                      "Remarks": "B001"\
                  },\
                  {\
                      "AlternativeItemCode": "I002",\
                      "MatchFactor": 100,\
                      "Remarks": "I002"\
                  },\
                  {\
                      "AlternativeItemCode": "I003",\
                      "MatchFactor": 100,\
                      "Remarks": "I003"\
                  }\
              ],
              "ItemCode": "I001",
              "ItemName": null
          }
      }
      ```

  - ### POST AlternativeItemsService\_UpdateItem





      Invoke the method 'UpdateItem' on this service by specifying the payload 'OriginalItem' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlternativeItemsService_UpdateItem

      {
          "OriginalItem": {
              "AlternativeItems": [\
                  {\
                      "AlternativeItemCode": "B001",\
                      "MatchFactor": 100,\
                      "Remarks": "B001"\
                  },\
                  {\
                      "AlternativeItemCode": "I002",\
                      "MatchFactor": 100,\
                      "Remarks": "I002"\
                  },\
                  {\
                      "AlternativeItemCode": "I003",\
                      "MatchFactor": 100,\
                      "Remarks": "I003"\
                  }\
              ],
              "ItemCode": "I001",
              "ItemName": null
          }
      }
      ```

  - ### POST AlternativeItemsService\_DeleteItem





      Invoke the method 'DeleteItem' on this service by specifying the payload 'OriginalItemParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlternativeItemsService_DeleteItem

      {
          "OriginalItem": {
              "ItemCode": "I001",
              "ItemName": "I001"
          }
      }
      ```

  - ### POST AlternativeItemsService\_GetItem





      Invoke the method 'GetItem' on this service by specifying the payload 'OriginalItemParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlternativeItemsService_GetItem

      {
          "OriginalItem": {
              "ItemCode": "I001",
              "ItemName": "I001"
          }
      }
      ```

- ## ApprovalRequestsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ApprovalRequestsService'.


  - ### POST ApprovalRequestsService\_GetApprovalRequestList





      Invoke the method 'GetApprovalRequestList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalRequestsService_GetApprovalRequestList
      ```

  - ### POST ApprovalRequestsService\_GetOpenApprovalRequestList





      Invoke the method 'GetOpenApprovalRequestList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalRequestsService_GetOpenApprovalRequestList
      ```

  - ### POST ApprovalRequestsService\_GetAllApprovalRequestsList





      Invoke the method 'GetAllApprovalRequestsList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalRequestsService_GetAllApprovalRequestsList
      ```

- ## ApprovalStagesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ApprovalStagesService'.


  - ### POST ApprovalStagesService\_GetApprovalStageList





      Invoke the method 'GetApprovalStageList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalStagesService_GetApprovalStageList
      ```

- ## ApprovalTemplatesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ApprovalTemplatesService'.


  - ### POST ApprovalTemplatesService\_GetApprovalTemplateList





      Invoke the method 'GetApprovalTemplateList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalTemplatesService_GetApprovalTemplateList
      ```

- ## AssetCapitalizationCreditMemoService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetCapitalizationCreditMemoService'.


  - ### POST AssetCapitalizationCreditMemoService\_Cancel





      Invoke the method 'Cancel' on this service by specifying the payload 'AssetDocumentParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemoService_Cancel

      {
          "AssetDocumentParams": {
              "CancellationOption": "coByCurrentSystemDate",
              "Code": "1"
          }
      }
      ```

  - ### GET AssetCapitalizationCreditMemoService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemoService_GetList
      ```

  - ### POST AssetCapitalizationCreditMemoService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemoService_GetList
      ```

- ## AssetCapitalizationService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetCapitalizationService'.


  - ### POST AssetCapitalizationService\_Cancel





      Invoke the method 'Cancel' on this service by specifying the payload 'AssetDocumentParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetCapitalizationService_Cancel

      {
          "AssetDocumentParams": {
              "CancellationOption": "coByCurrentSystemDate",
              "Code": "1"
          }
      }
      ```

  - ### GET AssetCapitalizationService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetCapitalizationService_GetList
      ```

  - ### POST AssetCapitalizationService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetCapitalizationService_GetList
      ```

- ## AssetClassesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetClassesService'.


  - ### GET AssetClassesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetClassesService_GetList
      ```

  - ### POST AssetClassesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetClassesService_GetList
      ```

- ## AssetDepreciationGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetDepreciationGroupsService'.


  - ### GET AssetDepreciationGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetDepreciationGroupsService_GetList
      ```

  - ### POST AssetDepreciationGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetDepreciationGroupsService_GetList
      ```

- ## AssetGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetGroupsService'.


  - ### GET AssetGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetGroupsService_GetList
      ```

  - ### POST AssetGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetGroupsService_GetList
      ```

- ## AssetManualDepreciationService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetManualDepreciationService'.


  - ### POST AssetManualDepreciationService\_Cancel





      Invoke the method 'Cancel' on this service by specifying the payload 'AssetDocumentParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetManualDepreciationService_Cancel

      {
          "AssetDocumentParams": {
              "CancellationOption": "coByCurrentSystemDate",
              "Code": "2"
          }
      }
      ```

  - ### GET AssetManualDepreciationService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetManualDepreciationService_GetList
      ```

  - ### POST AssetManualDepreciationService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetManualDepreciationService_GetList
      ```

- ## AssetRetirementService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetRetirementService'.


  - ### POST AssetRetirementService\_Cancel





      Invoke the method 'Cancel' on this service by specifying the payload 'AssetDocumentParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetRetirementService_Cancel

      {
          "AssetDocumentParams": {
              "CancellationOption": "coByCurrentSystemDate",
              "Code": "9"
          }
      }
      ```

  - ### GET AssetRetirementService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetRetirementService_GetList
      ```

  - ### POST AssetRetirementService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetRetirementService_GetList
      ```

- ## AssetTransferService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AssetTransferService'.


  - ### POST AssetTransferService\_Cancel





      Invoke the method 'Cancel' on this service by specifying the payload 'AssetDocumentParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetTransferService_Cancel

      {
          "AssetDocumentParams": {
              "CancellationOption": "coByOriginalDocumentDate",
              "Code": "2"
          }
      }
      ```

  - ### GET AssetTransferService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetTransferService_GetList
      ```

  - ### POST AssetTransferService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetTransferService_GetList
      ```

- ## AttributeGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'AttributeGroupsService'.


  - ### GET AttributeGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AttributeGroupsService_GetList
      ```

  - ### POST AttributeGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AttributeGroupsService_GetList
      ```

- ## BankChargesAllocationCodesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BankChargesAllocationCodesService'.


  - ### POST BankChargesAllocationCodesService\_GetBankChargesAllocationCodeList





      Invoke the method 'GetBankChargesAllocationCodeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BankChargesAllocationCodesService_GetBankChargesAllocationCodeList
      ```

- ## BankStatementsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BankStatementsService'.


  - ### POST BankStatementsService\_GetBankStatementList





      Invoke the method 'GetBankStatementList' on this service by specifying the payload 'BankStatementsFilter' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BankStatementsService_GetBankStatementList

      {
          "BankStatementsFilter": {
              "Account": "111",
              "Bank": "10000000",
              "Country": "DE"
          }
      }
      ```

- ## BarCodesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BarCodesService'.


  - ### GET BarCodesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BarCodesService_GetList
      ```

  - ### POST BarCodesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BarCodesService_GetList
      ```

- ## BEMReplicationPeriodService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BEMReplicationPeriodService'.


  - ### GET BEMReplicationPeriodService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BEMReplicationPeriodService_GetList
      ```

  - ### POST BEMReplicationPeriodService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BEMReplicationPeriodService_GetList
      ```

- ## BinLocationAttributesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BinLocationAttributesService'.


  - ### POST BinLocationAttributesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BinLocationAttributesService_GetList
      ```

- ## BinLocationFieldsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BinLocationFieldsService'.


  - ### POST BinLocationFieldsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BinLocationFieldsService_GetList
      ```

- ## BinLocationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BinLocationsService'.


  - ### POST BinLocationsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BinLocationsService_GetList
      ```

- ## BlanketAgreementsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BlanketAgreementsService'.



  - ### POST BlanketAgreementsService\_GetBlanketAgreementList






      Invoke the method 'GetBlanketAgreementList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BlanketAgreementsService_GetBlanketAgreementList
      ```

- ## BOEDocumentTypesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BOEDocumentTypesService'.



  - ### POST BOEDocumentTypesService\_GetBOEDocumentTypeList






      Invoke the method 'GetBOEDocumentTypeList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BOEDocumentTypesService_GetBOEDocumentTypeList
      ```

- ## BOEInstructionsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BOEInstructionsService'.



  - ### POST BOEInstructionsService\_GetBOEInstructionList






      Invoke the method 'GetBOEInstructionList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BOEInstructionsService_GetBOEInstructionList
      ```

- ## BOELinesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BOELinesService'.



  - ### POST BOELinesService\_GetBOELine






      Invoke the method 'GetBOELine' on this service by specifying the payload 'BOELineParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BOELinesService_GetBOELine

      {
          "BOELineParams": {
              "BOEKey": "1"
          }
      }
      ```

- ## BOEPortfoliosService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BOEPortfoliosService'.



  - ### POST BOEPortfoliosService\_GetBOEPortfolioList






      Invoke the method 'GetBOEPortfolioList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BOEPortfoliosService_GetBOEPortfolioList
      ```

- ## BPOpeningBalanceService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BPOpeningBalanceService'.



  - ### POST BPOpeningBalanceService\_CreateOpenBalance






      Invoke the method 'CreateOpenBalance' on this service by specifying the payload 'OpenningBalanceAccount,BPCodes' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BPOpeningBalanceService_CreateOpenBalance

      {
          "BPCodes": [\
              {\
                  "Code": "C01",\
                  "Debit": "1000"\
              },\
              {\
                  "Code": "V01",\
                  "Debit": "1000"\
              }\
          ],
          "OpenningBalanceAccount": {
              "Details": "Transfer balance to BP",
              "OpenBalanceAccount": "999100"
          }
      }
      ```

- ## BranchesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BranchesService'.


  - ### POST BranchesService\_GetBranchList





      Invoke the method 'GetBranchList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BranchesService_GetBranchList
      ```

- ## BrazilBeverageIndexersService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BrazilBeverageIndexersService'.



  - ### POST BrazilBeverageIndexersService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilBeverageIndexersService_GetList
      ```

- ## BrazilFuelIndexersService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'BrazilFuelIndexersService'.



  - ### POST BrazilFuelIndexersService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilFuelIndexersService_GetList
      ```

- ## BusinessPartnerPropertiesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BusinessPartnerPropertiesService'.


  - ### POST BusinessPartnerPropertiesService\_GetBusinessPartnerPropertyList





      Invoke the method 'GetBusinessPartnerPropertyList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BusinessPartnerPropertiesService_GetBusinessPartnerPropertyList
      ```

- ## BusinessPartnersService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'BusinessPartnersService'.


  - ### POST BusinessPartnersService\_CreateOpenBalance





      Invoke the method 'CreateOpenBalance' on this service by specifying the payload 'OpenningBalanceAccount,BPCodes' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BusinessPartnersService_CreateOpenBalance

      {
          "BPCodes": [\
              {\
                  "Code": "HU1006",\
                  "Credit": 300\
              },\
              {\
                  "Code": "HU1007",\
                  "Credit": 300\
              }\
          ],
          "OpenningBalanceAccount": {
              "Date": "2016-09-19",
              "Details": "Bp Accounts Opening Balance",
              "OpenBalanceAccount": "_SYS00000000078"
          }
      }
      ```

- ## CampaignResponseTypeService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'CampaignResponseTypeService'.



  - ### POST CampaignResponseTypeService\_GetResponseTypeList






      Invoke the method 'GetResponseTypeList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CampaignResponseTypeService_GetResponseTypeList
      ```

- ## CampaignsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'CampaignsService'.



  - ### GET CampaignsService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CampaignsService_GetList
      ```

  - ### POST CampaignsService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CampaignsService_GetList
      ```

- ## CashDiscountsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CashDiscountsService'.


  - ### POST CashDiscountsService\_GetCashDiscountList





      Invoke the method 'GetCashDiscountList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CashDiscountsService_GetCashDiscountList
      ```

- ## CashFlowLineItemsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CashFlowLineItemsService'.


  - ### POST CashFlowLineItemsService\_GetCashFlowLineItemList





      Invoke the method 'GetCashFlowLineItemList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CashFlowLineItemsService_GetCashFlowLineItemList
      ```

- ## CertificateSeriesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CertificateSeriesService'.


  - ### POST CertificateSeriesService\_GetCertificateSeriesList





      Invoke the method 'GetCertificateSeriesList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CertificateSeriesService_GetCertificateSeriesList
      ```

- ## ChangeLogsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ChangeLogsService'.


  - ### POST ChangeLogsService\_GetChangeLog





      Invoke the method 'GetChangeLog' on this service by specifying the payload 'GetChangeLogParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ChangeLogsService_GetChangeLog

      {
          "GetChangeLogParams": {
              "Object": "clPurchaseOrders",
              "PrimaryKey": "7",
              "UDOObjectCode": "3"
          }
      }
      ```

  - ### POST ChangeLogsService\_GetChangeLogDifferences





      Invoke the method 'GetChangeLogDifferences' on this service by specifying the payload 'ShowDifferenceParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ChangeLogsService_GetChangeLogDifferences

      {
          "ShowDifferenceParams": {
              "LogInstance": 1,
              "LogInstance2": 2,
              "Object": "clPurchaseOrders",
              "PrimaryKey": "7",
              "UDOObjectCode": "3"
          }
      }
      ```

- ## CheckLinesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'CheckLinesService'.



  - ### POST CheckLinesService\_GetCheckLine






      Invoke the method 'GetCheckLine' on this service by specifying the payload 'CheckLineParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CheckLinesService_GetCheckLine

      {
          "CheckLinesParams": [\
              {\
                  "CheckKey": 1\
              }\
          ]
      }
      ```

  - ### POST CheckLinesService\_GetValidCheckLineList






      Invoke the method 'GetValidCheckLineList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CheckLinesService_GetValidCheckLineList
      ```

- ## CockpitsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CockpitsService'.


  - ### POST CockpitsService\_GetCockpitList





      Invoke the method 'GetCockpitList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CockpitsService_GetCockpitList
      ```

  - ### POST CockpitsService\_PublishCockpit





      Invoke the method 'PublishCockpit' on this service by specifying the payload 'Cockpit' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CockpitsService_PublishCockpit

      {
          "Cockpit": {}
      }
      ```

  - ### POST CockpitsService\_GetUserCockpitList





      Invoke the method 'GetUserCockpitList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CockpitsService_GetUserCockpitList
      ```

  - ### POST CockpitsService\_GetTemplateCockpitList





      Invoke the method 'GetTemplateCockpitList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CockpitsService_GetTemplateCockpitList
      ```

- ## CompanyService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CompanyService'.


  - ### GET CompanyService\_GetCompanyInfo





      Invoke the method 'GetCompanyInfo' on this service. It returns the 'CompanyInfo' data structure, including initial parameters related to the company. The default values of some of the properties vary according to the country localization.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CompanyService_GetCompanyInfo
      ```

  - ### POST CompanyService\_GetCompanyInfo





      Invoke the method 'GetCompanyInfo' on this service. It returns the 'CompanyInfo' data structure, including initial parameters related to the company. The default values of some of the properties vary according to the country localization.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetCompanyInfo
      ```

  - ### POST CompanyService\_UpdateCompanyInfo





      Invoke the method 'UpdateCompanyInfo' on this service by specifying the payload 'CompanyInfo' in the JSON format. It includes the initial parameters related to the company. The default values of some of the properties vary according to the country localization.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_UpdateCompanyInfo

      {
          "CompanyInfo": {
              "EnableAccountSegmentation": "tYES",
              "EnableExpensesManagement": "tYES",
              "MaxRecordsInChooseFromList": 0,
              "MinimumAmountForAnnualList": 0,
              "MinimumAmountForAppndixOP": 0,
              "MinimumBaseAmountPerDoc": 0,
              "PercentOfTotalAcquisition": 0,
              "Version": "910190"
          }
      }
      ```

  - ### GET CompanyService\_GetAdminInfo





      Invoke the method 'GetAdminInfo' on this service. It Returns the 'AdminInfo' data structure, including administration properties for system initialization and various definitions, such as financials and banking.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CompanyService_GetAdminInfo
      ```

  - ### POST CompanyService\_GetAdminInfo





      Invoke the method 'GetAdminInfo' on this service. It Returns the 'AdminInfo' data structure, including administration properties for system initialization and various definitions, such as financials and banking.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetAdminInfo
      ```

  - ### POST CompanyService\_UpdateAdminInfo





      Invoke the method 'UpdateAdminInfo' on this service by specifying the payload 'AdminInfo' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_UpdateAdminInfo

      {
          "AdminInfo": {
              "CalculateBudget": "tYES",
              "ChangeDefReconAPAccounts": "tYES",
              "ChangeDefReconARAccounts": "tYES",
              "ChartofAccountsTemplate": "C",
              "Code": 1,
              "CompanyName": "USTest",
              "ContinuousStockManagement": "tYES",
              "Country": "US",
              "CreditBalancewithMinusSign": "tYES",
              "DefaultWarehouse": "01",
              "ExtendedAdminInfo": {},
              "LocalCurrency": "$",
              "MultiLanguageSupportEnable": "tYES",
              "RoundingMethod": "tYES",
              "SetItemsWarehouses": "tYES",
              "SplitPO": "tYES",
              "SystemCurrency": "$",
              "UniqueSerialNo": "usn_MfrSerialNumber"
          }
      }
      ```

  - ### POST CompanyService\_CreatePeriod






      Invoke the method 'CreatePeriod' on this service by specifying the payload 'PeriodCategory' in the JSON format.
      It returns the 'PeriodCategoryParams' identification key based on the 'PeriodCategory' data structure.
      The 'PeriodCategory' object provides two types of properties:
      1.Properties that access existing Accounts and function as foreign keys to the ChartOfAccounts object.
      2.Properties that define new accounts by using Posting and Sub-Period definitions.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_CreatePeriod

      {
          "PeriodCategory": {
              "BeginningofFinancialYear": "2010-01-01",
              "NumberOfPeriods": 1,
              "PeriodCategory": "2010",
              "PeriodName": "2010",
              "SubPeriodType": "spt_Year"
          }
      }
      ```

  - ### GET CompanyService\_GetPeriods






      Invoke the method 'GetPeriods' on this service.
      It returns the 'PeriodCategoryParamsCollection', which is a collection of 'PeriodCategoryParams' identification keys.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CompanyService_GetPeriods
      ```

  - ### GET CompanyService\_GetPeriods






      Invoke the method 'GetPeriods' on this service.
      It returns the 'PeriodCategoryParamsCollection', which is a collection of 'PeriodCategoryParams' identification keys.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CompanyService_GetPeriods
      ```

  - ### POST CompanyService\_GetPeriod






      Invoke the method 'GetPeriod' on this service by specifying the payload 'PeriodCategoryParams' in the JSON format.
      It returns the 'PeriodCategory' data structure according to the specified period category key parameters.
      The 'PeriodCategory' object provides two types of properties:
      1.Properties that access existing Accounts and function as foreign keys to the ChartOfAccounts object.
      2.Properties that define new accounts by using Posting and Sub-Period definitions.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetPeriod

      {
          "PeriodCategoryParams": {}
      }
      ```

  - ### POST CompanyService\_UpdatePeriod





      Invoke the method 'UpdatePeriod' on this service by specifying the payload 'PeriodCategory' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_UpdatePeriod

      {
          "PeriodCategory": {
              "AbsoluteEntry": 1,
              "AccountforCashReceipt": "_SYS00000000003",
              "BeginningofFinancialYear": "2015-01-01",
              "NumberOfPeriods": 12,
              "PeriodCategory": "2015",
              "SubPeriodType": "spt_Months"
          }
      }
      ```

  - ### POST CompanyService\_GetFinancePeriods






      Invoke the method 'GetFinancePeriods' on this service by specifying the payload 'PeriodCategoryParams' in the JSON format.
      It returns the 'FinancePeriods' collection according to the specified period category key parameters.
      The object is used to identify and define a new 'FinancePeriods'.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetFinancePeriods

      {
          "PeriodCategoryParams": {
              "AbsoluteEntry": 1
          }
      }
      ```

  - ### POST CompanyService\_GetFinancePeriod






      Invoke the method 'GetFinancePeriod' on this service by specifying the payload 'FinancePeriodParams' in the JSON format.
      It returns a 'FinancePeriod' data structure according to the specified finance period key parameters.
      The object is used to identify and define a new 'FinancePeriod'.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetFinancePeriod

      {
          "FinancePeriodParams": {}
      }
      ```

  - ### POST CompanyService\_UpdateFinancePeriod





      Invoke the method 'UpdateFinancePeriod' on this service by specifying the payload 'FinancePeriod' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_UpdateFinancePeriod

      {
          "FinancePeriod": {
              "AbsoluteEntry": 6,
              "ActiveforFeed": "tNO",
              "PeriodCode": "2015-06",
              "PeriodName": "2015-06",
              "PostingDateFrom": "2015-06-01",
              "PostingDateTo": "2015-06-30",
              "TaxDateFrom": "2015-01-01",
              "TaxDateTo": "2015-12-31",
              "ValueDateFrom": "2015-01-01",
              "ValueDateTo": "2015-12-31"
          }
      }
      ```

  - ### POST CompanyService\_RemoveFinancePeriod





      Invoke the method 'RemoveFinancePeriod' on this service by specifying the payload 'FinancePeriodParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_RemoveFinancePeriod

      {
          "FinancePeriods": [\
              {\
                  "AbsoluteEntry": "1"\
              }\
          ]
      }
      ```

  - ### POST CompanyService\_CreatePeriodWithFinanceParams






      Invoke the method 'CreatePeriodWithFinanceParams' on this service by specifying the payload 'PeriodCategory' in the JSON format.
      It returns a 'PeriodCategoryParams' identification key, extended with finance parameters derived by the 'FinancePeriodParams' identification key (system number, period indicator).
      The PeriodCategory object provides two types of properties:
      1.Properties that access existing Accounts and function as foreign keys to the 'ChartOfAccounts' object.
      2.Properties that define new accounts by using Posting and Sub-Period definitions.
      The 'FinancePeriodParams' specifies the identification key(system number, period indicator ) to which the 'CompanyService' is related.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_CreatePeriodWithFinanceParams

      {
          "FinancePeriodParams": {
              "PeriodIndicator": "Default"
          },
          "PeriodCategory": {
              "BeginningofFinancialYear": "2010-01-01",
              "NumberOfPeriods": 1,
              "PeriodCategory": "2010",
              "PeriodName": "2010",
              "SubPeriodType": "spt_Year"
          }
      }
      ```

  - ### GET CompanyService\_GetFeaturesStatus






      Invoke the method 'GetFeaturesStatus' on this service.
      It returns the 'FeatureStatusCollection'. A feature status can be either blocked or not.
      This object represents the status of a specified feature in the application, whether it is blocked or not according to the installation type: new 2007 release installation or upgrade installation prior to 2007 release.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CompanyService_GetFeaturesStatus
      ```

  - ### POST CompanyService\_GetFeaturesStatus






      Invoke the method 'GetFeaturesStatus' on this service.
      It returns the 'FeatureStatusCollection'. A feature status can be either blocked or not.
      This object represents the status of a specified feature in the application, whether it is blocked or not according to the installation type: new 2007 release installation or upgrade installation prior to 2007 release.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetFeaturesStatus
      ```

  - ### GET CompanyService\_GetPathAdmin





      Invoke the method 'GetPathAdmin' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CompanyService_GetPathAdmin
      ```

  - ### POST CompanyService\_GetPathAdmin





      Invoke the method 'GetPathAdmin' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetPathAdmin
      ```

  - ### POST CompanyService\_UpdatePathAdmin





      Invoke the method 'UpdatePathAdmin' on this service by specifying the payload 'PathAdmin' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_UpdatePathAdmin

      {
          "PathAdmin": {
              "AttachmentsFolderPath": "/usr/sap/SAPBusinessOne/ServiceLayer/modules",
              "ExtensionsFolderPath": null,
              "PicturesFolderPath": null,
              "PrintId": "USBO",
              "WordTemplateFolderPath": null
          }
      }
      ```

  - ### POST CompanyService\_RoundDecimal






      Invoke the method 'RoundDecimal' on this service by specifying the payload 'DecimalData' in the JSON format.
      It rounds data to a specified number of decimal places or to a whole number if no decimal places are specified.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_RoundDecimal

      {
          "DecimalData": {
              "Context": "rcPrice",
              "Currency": "$",
              "Value": 12.345
          }
      }
      ```

  - ### POST CompanyService\_GetItemPrice






      Invoke the method 'GetItemPrice' on this service by specifying the payload 'ItemPriceParams' in the JSON format.
      It returns a business object that contains the item price for specified business partner and item, based on the amount and transaction date.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetItemPrice

      {
          "ItemPriceParams": {
              "CardCode": "Customer",
              "ItemCode": "Item"
          }
      }
      ```

  - ### POST CompanyService\_GetAdvancedGLAccount





      Invoke the method 'GetAdvancedGLAccount' on this service by specifying the payload 'AdvancedGLAccountParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_GetAdvancedGLAccount

      {
          "AdvancedGLAccountParams": {}
      }
      ```

  - ### POST CompanyService\_LogLoginAction






      Invoke the method 'LogLoginAction' on this service by specifying the payload 'UserAccessLog' and 'SupportUserLoginRecord' in the JSON format.
      1\. SupportUserLoginRecord is only used in 'On Premise' mode. For 'On Demand' mode, there is no need to provide 'SupportUserLoginRecord'. For 'On Premise' mode, there is no need to provide 'ReasonID' and 'ReasonDesc'.
      2\. 'SessionID' can be retrieved from DB server.
      3\. Must use DB server time for 'ActionDate' and 'ActionTime'.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_LogLoginAction

      {
          "SupportUserLoginRecord": {
              "ID": 21,
              "LogDetail": "Log detail",
              "LogReason": "J",
              "RealName": "Real name"
          },
          "UserAccessLog": {
              "Action": "I",
              "ActionBy": "Support",
              "ActionDate": "2021-06-23",
              "ActionTime": 102959,
              "ClientIP": "10.10.10.10",
              "ClientName": "SERVER01A",
              "ProcName": "Web Client.jar",
              "ProcessID": 10592,
              "ReasonDesc": "Reason desc",
              "ReasonID": 51,
              "SessionID": 65,
              "Source": "SBO_Web_Client",
              "UserCode": "Support",
              "UserID": 4,
              "WinSessnID": -1,
              "WinUsrName": "b1admin"
          }
      }
      ```

  - ### POST CompanyService\_LogLogoffAction






      Invoke the method 'LogLogoffAction' on this service by specifying the payload 'UserAccessLog' and 'SupportUserLoginRecord' in the JSON format.
      1\. SupportUserLoginRecord is only used in 'On Premise' mode. For 'On Demand' mode, there is no need to provide 'SupportUserLoginRecord'. For 'On Premise' mode, there is no need to provide 'ReasonID' and 'ReasonDesc'.
      2\. 'SessionID' can be retrieved from DB server.
      3\. 'ActionDate' and 'ActionTime' must be the same value as those in LogLoginAction.
      4\. 'ID' of 'SupportUserLoginRecord' comes from LogLoginAction.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CompanyService_LogLogoffAction

      {
          "SupportUserLoginRecord": {
              "ID": 21,
              "LogDetail": "Log detail",
              "LogReason": "J",
              "RealName": "Real name"
          },
          "UserAccessLog": {
              "Action": "O",
              "ActionBy": "Support",
              "ActionDate": "2021-06-23",
              "ActionTime": 102959,
              "ClientIP": "10.10.10.10",
              "ClientName": "SERVER01A",
              "ProcName": "Web Client.jar",
              "ProcessID": 10592,
              "ReasonDesc": "Reason desc",
              "ReasonID": 51,
              "SessionID": 65,
              "Source": "SBO_Web_Client",
              "UserCode": "Support",
              "UserID": 4,
              "WinSessnID": -1,
              "WinUsrName": "b1admin"
          }
      }
      ```

- ## CorrectionInvoiceReversalService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CorrectionInvoiceReversalService'.


  - ### POST CorrectionInvoiceReversalService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceReversalService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "Comments": "add correction invoice reversal based on correction invoice",
              "DocDate": "2014-12-06",
              "DocDueDate": "2014-12-06",
              "InternalCorrectedDocNum": "10"
          }
      }
      ```

  - ### POST CorrectionInvoiceReversalService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceReversalService_HandleApprovalRequest
      ```

- ## CorrectionInvoiceService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CorrectionInvoiceService'.


  - ### POST CorrectionInvoiceService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "Comments": "Added by Service Layer",
              "DocumentLines": [\
                  {\
                      "CorrectionInvoiceItem": "ciis_ShouldBe",\
                      "ItemCode": "item01",\
                      "Price": "310",\
                      "Quantity": "10",\
                      "VatGroup": "B4"\
                  },\
                  {\
                      "CorrectionInvoiceItem": "ciis_Was",\
                      "ItemCode": "item01",\
                      "Price": "110",\
                      "Quantity": "10",\
                      "VatGroup": "B4"\
                  }\
              ]
          }
      }
      ```

  - ### POST CorrectionInvoiceService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceService_HandleApprovalRequest
      ```

- ## CorrectionPurchaseInvoiceReversalService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CorrectionPurchaseInvoiceReversalService'.


  - ### POST CorrectionPurchaseInvoiceReversalService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversalService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "v001",
              "Comments": "add correction invoice reversal based on correction invoice",
              "DocDate": "2014-12-06",
              "DocDueDate": "2014-12-06",
              "InternalCorrectedDocNum": "8"
          }
      }
      ```

  - ### POST CorrectionPurchaseInvoiceReversalService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversalService_HandleApprovalRequest
      ```

- ## CorrectionPurchaseInvoiceService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CorrectionPurchaseInvoiceService'.


  - ### POST CorrectionPurchaseInvoiceService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "v001",
              "Comments": "Added by Service Layer",
              "DocumentLines": [\
                  {\
                      "CorrectionInvoiceItem": "ciis_ShouldBe",\
                      "ItemCode": "item01",\
                      "Price": "310",\
                      "Quantity": "10",\
                      "VatGroup": "B4"\
                  },\
                  {\
                      "CorrectionInvoiceItem": "ciis_Was",\
                      "ItemCode": "item01",\
                      "Price": "110",\
                      "Quantity": "10",\
                      "VatGroup": "B4"\
                  }\
              ]
          }
      }
      ```

  - ### POST CorrectionPurchaseInvoiceService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceService_HandleApprovalRequest
      ```

- ## CostCenterTypesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CostCenterTypesService'.


  - ### POST CostCenterTypesService\_GetCostCenterTypeList





      Invoke the method 'GetCostCenterTypeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CostCenterTypesService_GetCostCenterTypeList
      ```

- ## CostElementService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CostElementService'.


  - ### POST CostElementService\_GetCostElementList





      Invoke the method 'GetCostElementList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CostElementService_GetCostElementList
      ```

- ## CountiesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CountiesService'.


  - ### POST CountiesService\_GetCountyList





      Invoke the method 'GetCountyList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CountiesService_GetCountyList
      ```

- ## CountriesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'CountriesService'.



  - ### POST CountriesService\_GetCountryList






      Invoke the method 'GetCountryList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CountriesService_GetCountryList
      ```

- ## CreditLinesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'CreditLinesService'.



  - ### POST CreditLinesService\_GetCreditLine






      Invoke the method 'GetCreditLine' on this service by specifying the payload 'CreditLineParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditLinesService_GetCreditLine

      {
          "CreditLinesParams": [\
              {\
                  "AbsId": 1\
              }\
          ]
      }
      ```

  - ### POST CreditLinesService\_GetValidCreditLineList






      Invoke the method 'GetValidCreditLineList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditLinesService_GetValidCreditLineList
      ```

- ## CreditNotesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CreditNotesService'.


  - ### POST CreditNotesService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotesService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Price": 100,\
                      "Quantity": 1,\
                      "TaxCode": "T1"\
                  }\
              ]
          }
      }
      ```

  - ### POST CreditNotesService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotesService_HandleApprovalRequest
      ```

  - ### POST CreditNotesService\_RequestApproveCancellation





      Invoke the method 'RequestApproveCancellation' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotesService_RequestApproveCancellation

      {
          "Document": {
              "DocEntry": "123"
          }
      }
      ```

  - ### POST CreditNotesService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotesService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## CycleCountDeterminationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'CycleCountDeterminationsService'.


  - ### POST CycleCountDeterminationsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CycleCountDeterminationsService_GetList
      ```

- ## DashboardPackagesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DashboardPackagesService'.


  - ### POST DashboardPackagesService\_ImportDashboardPackage





      Invoke the method 'ImportDashboardPackage' on this service by specifying the payload 'DashboardPackageImportParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DashboardPackagesService_ImportDashboardPackage

      {
          "DashboardPackageImportParams": {}
      }
      ```

- ## DeductibleTaxService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DeductibleTaxService'.


  - ### POST DeductibleTaxService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeductibleTaxService_GetList
      ```

- ## DeductionTaxSubGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DeductionTaxSubGroupsService'.


  - ### POST DeductionTaxSubGroupsService\_GetDeductionTaxSubGroupList





      Invoke the method 'GetDeductionTaxSubGroupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeductionTaxSubGroupsService_GetDeductionTaxSubGroupList
      ```

- ## DeliveryNotesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DeliveryNotesService'.


  - ### POST DeliveryNotesService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotesService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST DeliveryNotesService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotesService_HandleApprovalRequest
      ```

  - ### POST DeliveryNotesService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotesService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## DepartmentsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DepartmentsService'.


  - ### POST DepartmentsService\_GetDepartmentList





      Invoke the method 'GetDepartmentList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepartmentsService_GetDepartmentList
      ```

- ## DepositsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'DepositsService'.



  - ### POST DepositsService\_GetDepositList






      Invoke the method 'GetDepositList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepositsService_GetDepositList
      ```

  - ### POST DepositsService\_CancelCheckRow






      Invoke the method 'CancelCheckRow' on this service by specifying the payload 'CancelCheckRowParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepositsService_CancelCheckRow

      {
          "CancelCheckRowParams": {
              "CheckID": 1,
              "DepositID": 11
          }
      }
      ```

  - ### POST DepositsService\_CancelCheckRowbyCurrentSystemDate






      Invoke the method 'CancelCheckRowbyCurrentSystemDate' on this service by specifying the payload 'CancelCheckRowParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepositsService_CancelCheckRowbyCurrentSystemDate

      {
          "CancelCheckRowParams": {
              "CheckID": 2,
              "DepositID": 11
          }
      }
      ```

- ## DepreciationAreasService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DepreciationAreasService'.


  - ### POST DepreciationAreasService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepreciationAreasService_GetList
      ```

- ## DepreciationTypePoolsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DepreciationTypePoolsService'.


  - ### GET DepreciationTypePoolsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DepreciationTypePoolsService_GetList
      ```

  - ### POST DepreciationTypePoolsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepreciationTypePoolsService_GetList
      ```

- ## DepreciationTypesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DepreciationTypesService'.


  - ### POST DepreciationTypesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepreciationTypesService_GetList
      ```

- ## DeterminationCriteriasService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'DeterminationCriteriasService'.



  - ### POST DeterminationCriteriasService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeterminationCriteriasService_GetList
      ```

- ## DimensionsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DimensionsService'.


  - ### POST DimensionsService\_GetDimensionList





      Invoke the method 'GetDimensionList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DimensionsService_GetDimensionList
      ```

- ## DistributionRulesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DistributionRulesService'.


  - ### POST DistributionRulesService\_GetDistributionRuleList





      Invoke the method 'GetDistributionRuleList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DistributionRulesService_GetDistributionRuleList
      ```

- ## DNFCodeSetupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DNFCodeSetupService'.


  - ### POST DNFCodeSetupService\_GetDNFCodeSetupList





      Invoke the method 'GetDNFCodeSetupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DNFCodeSetupService_GetDNFCodeSetupList
      ```

- ## DownPaymentsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DownPaymentsService'.


  - ### POST DownPaymentsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DownPaymentsService_GetApprovalTemplates

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ],
          "DownPaymentType": "dptInvoice"
      }
      ```

  - ### POST DownPaymentsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DownPaymentsService_HandleApprovalRequest
      ```

- ## DraftsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'DraftsService'. It represents the preliminary version of a document or report.


  - ### POST DraftsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DraftsService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocObjectCode": "23",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST DraftsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DraftsService_HandleApprovalRequest
      ```

  - ### POST DraftsService\_SaveDraftToDocument





      Invoke the method 'SaveDraftToDocument' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DraftsService_SaveDraftToDocument

      {
          "Document": {
              "DocDueDate": "2017-01-28",
              "DocEntry": "3"
          }
      }
      ```

- ## DunningTermsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'DunningTermsService'.



  - ### POST DunningTermsService\_GetDunningTermList






      Invoke the method 'GetDunningTermList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DunningTermsService_GetDunningTermList
      ```

- ## ElectronicCommunicationActionService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ElectronicCommunicationActionService'. This API is deprecated while 'ElectronicCommunicationActionsService' is recommended. As such, this object would be removed and not exposed in the future patches.


  - ### POST ElectronicCommunicationActionService\_GetAction





      Invoke the method 'GetAction' on this service by specifying the payload 'ECMCodeParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionService_GetAction

      {
          "ECMCodeParams": {}
      }
      ```

  - ### POST ElectronicCommunicationActionService\_UpdateAction





      Invoke the method 'UpdateAction' on this service by specifying the payload 'ECMActionStatusData' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionService_UpdateAction

      {
          "ECMActionStatusData": {}
      }
      ```

  - ### POST ElectronicCommunicationActionService\_ConfirmSuccessOfCommunication





      Invoke the method 'ConfirmSuccessOfCommunication' on this service by specifying the payload 'ECMCodeParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionService_ConfirmSuccessOfCommunication

      {
          "ECMCodeParams": {}
      }
      ```

  - ### POST ElectronicCommunicationActionService\_ReportErrorAndContinue





      Invoke the method 'ReportErrorAndContinue' on this service by specifying the payload 'ECMCodeParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionService_ReportErrorAndContinue

      {
          "ECMCodeParams": {}
      }
      ```

  - ### POST ElectronicCommunicationActionService\_ReportErrorAndStop





      Invoke the method 'ReportErrorAndStop' on this service by specifying the payload 'ECMCodeParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionService_ReportErrorAndStop

      {
          "ECMCodeParams": {}
      }
      ```

- ## ElectronicCommunicationActionsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ElectronicCommunicationActionsService'. This API depends on EFM runtime.


  - ### POST ElectronicCommunicationActionsService\_GetEcmAction





      Invoke the method 'GetEcmAction' on this service by specifying the payload 'EcmActionParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_GetEcmAction

      {
          "EcmActionParams": {}
      }
      ```

  - ### POST ElectronicCommunicationActionsService\_AddEcmAction





      Invoke the method 'AddEcmAction' on this service by specifying the payload 'EcmAction' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_AddEcmAction

      {
          "EcmAction": {}
      }
      ```

  - ### POST ElectronicCommunicationActionsService\_UpdateEcmAction





      Invoke the method 'UpdateEcmAction' on this service by specifying the payload 'EcmAction' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_UpdateEcmAction

      {
          "EcmAction": {}
      }
      ```

  - ### POST ElectronicCommunicationActionsService\_DeleteEcmAction





      Invoke the method 'DeleteEcmAction' on this service by specifying the payload 'EcmAction' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_DeleteEcmAction

      {
          "EcmAction": {}
      }
      ```

  - ### POST ElectronicCommunicationActionsService\_GetEcmActionByDoc





      Invoke the method 'GetEcmActionByDoc' on this service by specifying the payload 'EcmActionDocParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_GetEcmActionByDoc

      {
          "EcmActionDocParams": {}
      }
      ```

  - ### POST ElectronicCommunicationActionsService\_GetEcmActionLogList





      Invoke the method 'GetEcmActionLogList' on this service by specifying the payload 'EcmAction' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_GetEcmActionLogList

      {
          "EcmAction": {}
      }
      ```

  - ### POST ElectronicCommunicationActionsService\_GetEcmActionLog





      Invoke the method 'GetEcmActionLog' on this service by specifying the payload 'EcmActionLogParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_GetEcmActionLog

      {
          "EcmActionLogParams": {}
      }
      ```

  - ### POST ElectronicCommunicationActionsService\_AddEcmActionLog





      Invoke the method 'AddEcmActionLog' on this service by specifying the payload 'EcmActionLog' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicCommunicationActionsService_AddEcmActionLog

      {
          "EcmActionLog": {}
      }
      ```

- ## ElectronicFileFormatsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ElectronicFileFormatsService'.


  - ### POST ElectronicFileFormatsService\_GetElectronicFileFormatList





      Invoke the method 'GetElectronicFileFormatList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicFileFormatsService_GetElectronicFileFormatList
      ```

- ## EmailGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EmailGroupsService'.


  - ### POST EmailGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmailGroupsService_GetList
      ```

- ## EmployeeIDTypeService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EmployeeIDTypeService'.


  - ### POST EmployeeIDTypeService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeIDTypeService_GetList
      ```

- ## EmployeePositionService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EmployeePositionService'.


  - ### POST EmployeePositionService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeePositionService_GetList
      ```

- ## EmployeeRolesSetupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EmployeeRolesSetupService'.


  - ### POST EmployeeRolesSetupService\_GetEmployeeRoleSetupList





      Invoke the method 'GetEmployeeRoleSetupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeRolesSetupService_GetEmployeeRoleSetupList
      ```

- ## EmployeeStatusService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EmployeeStatusService'.


  - ### POST EmployeeStatusService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeStatusService_GetList
      ```

- ## EmployeeTransfersService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EmployeeTransfersService'.


  - ### POST EmployeeTransfersService\_GetEmployeeTransferList





      Invoke the method 'GetEmployeeTransferList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeTransfersService_GetEmployeeTransferList
      ```

- ## EmploymentCategoryService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EmploymentCategoryService'.


  - ### POST EmploymentCategoryService\_GetEmploymentCategoryList





      Invoke the method 'GetEmploymentCategoryList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmploymentCategoryService_GetEmploymentCategoryList
      ```

- ## EnhancedDiscountGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'EnhancedDiscountGroupsService'.


  - ### POST EnhancedDiscountGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EnhancedDiscountGroupsService_GetList
      ```

- ## ExceptionalEventService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ExceptionalEventService'.


  - ### POST ExceptionalEventService\_GetExceptionalEventList





      Invoke the method 'GetExceptionalEventList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExceptionalEventService_GetExceptionalEventList
      ```

- ## ExtendedTranslationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ExtendedTranslationsService'.


  - ### POST ExtendedTranslationsService\_GetExtendedTranslationList





      Invoke the method 'GetExtendedTranslationList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExtendedTranslationsService_GetExtendedTranslationList
      ```

- ## ExternalCallsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ExternalCallsService'.


  - ### POST ExternalCallsService\_SendCall





      Invoke the method 'SendCall' on this service by specifying the payload 'ExternalCall' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExternalCallsService_SendCall

      {
          "ExternalCall": {}
      }
      ```

  - ### POST ExternalCallsService\_UpdateCall





      Invoke the method 'UpdateCall' on this service by specifying the payload 'ExternalCall' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExternalCallsService_UpdateCall

      {
          "ExternalCall": {}
      }
      ```

  - ### POST ExternalCallsService\_GetCall





      Invoke the method 'GetCall' on this service by specifying the payload 'ExternalCallParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExternalCallsService_GetCall

      {
          "ExternalCallParams": {}
      }
      ```

- ## ExternalReconciliationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ExternalReconciliationsService'.


  - ### POST ExternalReconciliationsService\_Reconcile





      Invoke the method 'Reconcile' on this service by specifying the payload 'ExternalReconciliation' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExternalReconciliationsService_Reconcile

      {
          "ExternalReconciliation": {
              "ReconciliationAccountType": "rat_BusinessPartner",
              "ReconciliationBankStatementLines": [\
                  {\
                      "BankStatementAccountCode": "C1",\
                      "Sequence": 1\
                  },\
                  {\
                      "BankStatementAccountCode": "C1",\
                      "Sequence": 2\
                  }\
              ],
              "ReconciliationJournalEntryLines": [\
                  {\
                      "LineNumber": 1,\
                      "TransactionNumber": 1\
                  },\
                  {\
                      "LineNumber": 2,\
                      "TransactionNumber": 2\
                  }\
              ]
          }
      }
      ```

  - ### POST ExternalReconciliationsService\_GetReconciliation






      Invoke the method 'GetReconciliation' on this service by specifying the payload 'ExternalReconciliationParams' in the JSON format. It retrieves an external reconciliation.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExternalReconciliationsService_GetReconciliation

      {
          "ExternalReconciliationParams": {
              "AccountCode": "_SYS00000000001",
              "ReconciliationNo": 1
          }
      }
      ```

  - ### POST ExternalReconciliationsService\_CancelReconciliation





      Invoke the method 'CancelReconciliation' on this service by specifying the payload 'ExternalReconciliationParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExternalReconciliationsService_CancelReconciliation

      {
          "ExternalReconciliationParams": {
              "AccountCode": "_SYS00000000001",
              "ReconciliationNo": 1
          }
      }
      ```

  - ### POST ExternalReconciliationsService\_GetReconciliationList






      Invoke the method 'GetReconciliationList' on this service by specifying the payload 'ExternalReconciliationFilterParams' in the JSON format.
      It returns the 'ExternalReconciliationsParamsCollection' data collection that identifies all eternal reconciliations with the optional filter payload.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExternalReconciliationsService_GetReconciliationList


      POST https://localhost:50000/b1s/v2/ExternalReconciliationsService_GetReconciliationList

      {
          "ExternalReconciliationFilterParams": {
              "AccountCodeFrom": "_SYS00000000001",
              "AccountCodeTo": "_SYS00000000002",
              "ReconciliationAccountType": "rat_GLAccount",
              "ReconciliationDateFrom": "2016-05-03",
              "ReconciliationDateTo": "2016-12-03",
              "ReconciliationNoFrom": 1,
              "ReconciliationNoTo": 2
          }
      }
      ```

- ## FAAccountDeterminationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'FAAccountDeterminationsService'.


  - ### POST FAAccountDeterminationsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FAAccountDeterminationsService_GetList
      ```

- ## FinancialYearsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'FinancialYearsService'.


  - ### POST FinancialYearsService\_GetFinancialYearList





      Invoke the method 'GetFinancialYearList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FinancialYearsService_GetFinancialYearList
      ```

- ## FiscalPrinterService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'FiscalPrinterService'.


  - ### POST FiscalPrinterService\_GetFiscalPrinterList





      Invoke the method 'GetFiscalPrinterList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FiscalPrinterService_GetFiscalPrinterList
      ```

- ## FixedAssetItemsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'FixedAssetItemsService'.


  - ### POST FixedAssetItemsService\_GetAssetValuesList





      Invoke the method 'GetAssetValuesList' on this service by specifying the payload 'FixedAssetValuesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FixedAssetItemsService_GetAssetValuesList

      {
          "FixedAssetValuesParams": {}
      }
      ```

  - ### POST FixedAssetItemsService\_GetAssetEndBalance





      Invoke the method 'GetAssetEndBalance' on this service by specifying the payload 'FixedAssetValuesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FixedAssetItemsService_GetAssetEndBalance

      {
          "FixedAssetValuesParams": {}
      }
      ```

  - ### POST FixedAssetItemsService\_UpdateAssetEndBalance





      Invoke the method 'UpdateAssetEndBalance' on this service by specifying the payload 'FixedAssetValuesParams,FixedAssetEndBalance' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FixedAssetItemsService_UpdateAssetEndBalance

      {
          "FixedAssetEndBalance": {},
          "FixedAssetValuesParams": {}
      }
      ```

- ## GLAccountAdvancedRulesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'GLAccountAdvancedRulesService'.


  - ### POST GLAccountAdvancedRulesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GLAccountAdvancedRulesService_GetList
      ```

- ## GoodsReturnRequestService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'GoodsReturnRequestService'.


  - ### POST GoodsReturnRequestService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequestService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST GoodsReturnRequestService\_Preview





      Invoke the method 'Preview' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequestService_Preview

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST GoodsReturnRequestService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequestService_HandleApprovalRequest
      ```

- ## GovPayCodesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'GovPayCodesService'.


  - ### POST GovPayCodesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GovPayCodesService_GetList
      ```

- ## GTIsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'GTIsService'.


  - ### POST GTIsService\_Import





      Invoke the method 'Import' on this service by specifying the payload 'GTIParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GTIsService_Import

      {
          "GTIParams": {}
      }
      ```

- ## IndiaHsnService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'IndiaHsnService'.


  - ### POST IndiaHsnService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IndiaHsnService_GetList
      ```

- ## IntegrationPackagesConfigureService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'IntegrationPackagesConfigureService'.


  - ### POST IntegrationPackagesConfigureService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IntegrationPackagesConfigureService_GetList
      ```

- ## InternalReconciliationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InternalReconciliationsService'.


  - ### POST InternalReconciliationsService\_GetOpenTransactions





      Invoke the method 'GetOpenTransactions' on this service by specifying the payload 'InternalReconciliationOpenTransParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InternalReconciliationsService_GetOpenTransactions

      {
          "InternalReconciliationOpenTransParams": {
              "CardOrAccount": "coaCard",
              "InternalReconciliationBPs": [\
                  {\
                      "BPCode": "v01"\
                  }\
              ],
              "ReconDate": "2017-11-15"
          }
      }
      ```

  - ### POST InternalReconciliationsService\_Cancel





      Invoke the method 'Cancel' on this service by specifying the payload 'InternalReconciliationParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InternalReconciliationsService_Cancel

      {
          "InternalReconciliationParams": {
              "ReconNum": "4"
          }
      }
      ```

  - ### POST InternalReconciliationsService\_RequestApproveCancellation





      Invoke the method 'RequestApproveCancellation' on this service by specifying the payload 'InternalReconciliationParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InternalReconciliationsService_RequestApproveCancellation

      {
          "InternalReconciliationParams": {
              "ReconNum": "4"
          }
      }
      ```

- ## IntrastatConfigurationService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'IntrastatConfigurationService'.


  - ### POST IntrastatConfigurationService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IntrastatConfigurationService_GetList
      ```

- ## InventoryCountingsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InventoryCountingsService'.


  - ### POST InventoryCountingsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryCountingsService_GetList
      ```

- ## InventoryGenEntryService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InventoryGenEntryService'.


  - ### POST InventoryGenEntryService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenEntryService_GetApprovalTemplates

      {
          "Document": {
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "UnitPrice": "1"\
                  }\
              ]
          }
      }
      ```

  - ### POST InventoryGenEntryService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenEntryService_HandleApprovalRequest
      ```

- ## InventoryGenExitService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InventoryGenExitService'.


  - ### POST InventoryGenExitService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenExitService_GetApprovalTemplates

      {
          "Document": {
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100"\
                  }\
              ]
          }
      }
      ```

  - ### POST InventoryGenExitService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenExitService_HandleApprovalRequest
      ```

- ## InventoryOpeningBalancesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InventoryOpeningBalancesService'.


  - ### POST InventoryOpeningBalancesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryOpeningBalancesService_GetList
      ```

- ## InventoryPostingsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InventoryPostingsService'.


  - ### POST InventoryPostingsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryPostingsService_GetList
      ```

  - ### POST InventoryPostingsService\_SetCopyOption





      Invoke the method 'SetCopyOption' on this service by specifying the payload 'InventoryPostingCopyOption' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryPostingsService_SetCopyOption

      {
          "InventoryPostingCopyOption": {}
      }
      ```

- ## InventoryTransferRequestsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InventoryTransferRequestsService'.


  - ### POST InventoryTransferRequestsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'StockTransfer' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryTransferRequestsService_GetApprovalTemplates

      {
          "StockTransfer": {
              "StockTransferLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "UnitPrice": "100",\
                      "WarehouseCode": "w001"\
                  }\
              ]
          }
      }
      ```

  - ### POST InventoryTransferRequestsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryTransferRequestsService_HandleApprovalRequest
      ```

- ## InvoicesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'InvoicesService'.


  - ### POST InvoicesService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InvoicesService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST InvoicesService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InvoicesService_HandleApprovalRequest
      ```

  - ### POST InvoicesService\_RequestApproveCancellation





      Invoke the method 'RequestApproveCancellation' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InvoicesService_RequestApproveCancellation

      {
          "Document": {
              "DocEntry": "123"
          }
      }
      ```

  - ### POST InvoicesService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InvoicesService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## JournalEntryDocumentTypeService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'JournalEntryDocumentTypeService'.


  - ### POST JournalEntryDocumentTypeService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/JournalEntryDocumentTypeService_GetList
      ```

- ## JournalVouchersService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'JournalVouchersService'.


  - ### POST JournalVouchersService\_Add





      Invoke the method 'Add' on this service by specifying the payload 'Collection(JournalEntry)' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/JournalVouchersService_Add

      {
          "JournalVoucher": {
              "JournalEntry": {
                  "DueDate": "2014-12-06",
                  "JournalEntryLines": [\
                      {\
                          "AccountCode": "_SYS00000000094",\
                          "Credit": "0",\
                          "Debit": "123"\
                      },\
                      {\
                          "AccountCode": "_SYS00000000019",\
                          "Credit": "123",\
                          "Debit": "0"\
                      }\
                  ],
                  "ReferenceDate": "2014-12-06"
              }
          }
      }
      ```

- ## KPIsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'KPIsService'.


  - ### POST KPIsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/KPIsService_GetList
      ```

- ## LandedCostsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'LandedCostsService'.


  - ### POST LandedCostsService\_GetLandedCostList





      Invoke the method 'GetLandedCostList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LandedCostsService_GetLandedCostList
      ```

- ## LicenseService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'LicenseService'.


  - ### POST LicenseService\_GetInstallationNumber





      Invoke the method 'GetInstallationNumber' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LicenseService_GetInstallationNumber
      ```

- ## Login



  - Show/Hide

  - List Operations

  - Expand Operations



Log in Service Layer with the specified credentials. Generally it is the first step to using the Service Layer API. Calling the Service Layer API without a login will result in failure. After logging in successfully, one session ID will be returned in HTTP response body.
At the same time, two HTTP cookie items named "B1SESSION" and "ROUTEID" will be set. You do not need to relate to them if calling the Service Layer API in a browser because the browser will send them to Service Layer automatically in subsequent HTTP requests.
You do need to add the cookie item "B1SESSION" to your HTTP header in a subsequent Service Layer API call. Otherwise, Service Layer will consider them as a bad request without a login. The cookie item "ROUTEID" is optional. It ensures the session stickiness and optimizes performance through efficient load balancing.



  - ### POST Login





      Login Service Layer with the specified credentials.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Login

      {
          "CompanyDB": "SBODEMOUS",
          "Password": "1234",
          "UserName": "manager"
      }
      ```

- ## Logout



  - Show/Hide

  - List Operations

  - Expand Operations



By default, a login session will expire and the user will be logged out automatically if there is no new request within 30 minutes.
You can change the default expire time by modifying the value of the "SessionTimeout" property in file "{USER\_INSTALL\_DIR}/ServiceLayer/conf/b1s.conf".
Here, "{USER\_INSTALL\_DIR}" stands for the installation folder.



  - ### POST Logout





      Logout.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Logout
      ```

- ## MaterialGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'MaterialGroupsService'.


  - ### POST MaterialGroupsService\_GetMaterialGroupList





      Invoke the method 'GetMaterialGroupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MaterialGroupsService_GetMaterialGroupList
      ```

- ## MaterialRevaluationFIFOService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'MaterialRevaluationFIFOService'.


  - ### POST MaterialRevaluationFIFOService\_GetMaterialRevaluationFIFO





      Invoke the method 'GetMaterialRevaluationFIFO' on this service by specifying the payload 'MaterialRevaluationFIFOParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MaterialRevaluationFIFOService_GetMaterialRevaluationFIFO

      {
          "MaterialRevaluationFIFOParams": {
              "ItemCode": "I001",
              "LocationCode": null,
              "LocationType": null,
              "ShowIssuedLayers": "tNO"
          }
      }
      ```

- ## MaterialRevaluationSNBService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'MaterialRevaluationSNBService'.


  - ### POST MaterialRevaluationSNBService\_GetList





      Invoke the method 'GetList' on this service by specifying the payload 'MaterialRevaluationSNBParam' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MaterialRevaluationSNBService_GetList

      {
          "MaterialRevaluationSNBParam": {}
      }
      ```

- ## MessagesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'MessagesService'.
To be specific, this service enables to manage the inbox and outbox messages, and to send messages.



  - ### POST MessagesService\_GetInbox





      Invoke the method 'GetInbox' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MessagesService_GetInbox
      ```

  - ### POST MessagesService\_GetOutbox





      Invoke the method 'GetOutbox' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MessagesService_GetOutbox
      ```

  - ### POST MessagesService\_GetSentMessages





      Invoke the method 'GetSentMessages' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MessagesService_GetSentMessages
      ```

- ## MobileAddOnSettingService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'MobileAddOnSettingService'.


  - ### POST MobileAddOnSettingService\_GetMobileAddOnSettingList





      Invoke the method 'GetMobileAddOnSettingList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAddOnSettingService_GetMobileAddOnSettingList
      ```

- ## MobileAppService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'MobileAppService'.



  - ### POST MobileAppService\_GetCurrentServerDateTime






      Invoke the method 'GetCurrentServerDateTime' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetCurrentServerDateTime
      ```

  - ### POST MobileAppService\_GetDppChangeParams






      Invoke the method 'GetDppChangeParams' on this service by specifying the payload 'DppChangeParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetDppChangeParams

      {
          "DppChangeParams": {
              "FromDate": "2018-03-30",
              "FromTime": "17:30:00"
          }
      }
      ```

  - ### POST MobileAppService\_GetTechnicianSchedulings






      Invoke the method 'GetTechnicianSchedulings' on this service by specifying the payload 'TechnicianSchedulingsParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetTechnicianSchedulings

      {
          "TechnicianSchedulingsParams": {
              "EndDate": "2017-12-31",
              "StartDate": "2017-08-10",
              "Technician": "2"
          }
      }
      ```

  - ### POST MobileAppService\_GetEmployeeFullNames






      Invoke the method 'GetEmployeeFullNames' on this service by specifying the payload 'EmployeeFullNamesParamsCollection' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetEmployeeFullNames

      {
          "EmployeeFullNamesParamsCollection": [\
              {\
                  "EmployeeFullName": "",\
                  "EmployeeID": 2\
              },\
              {\
                  "EmployeeFullName": "",\
                  "EmployeeID": 3\
              }\
          ]
      }
      ```

  - ### POST MobileAppService\_GetTechnicianSettings






      Invoke the method 'GetTechnicianSettings' on this service by specifying the payload 'TechnicianSettingsParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetTechnicianSettings

      {
          "TechnicianSettingsParams": {}
      }
      ```

  - ### POST MobileAppService\_UpdateTechnicianSettings






      Invoke the method 'UpdateTechnicianSettings' on this service by specifying the payload 'TechnicianSettings' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_UpdateTechnicianSettings

      {
          "TechnicianSettings": {}
      }
      ```

  - ### POST MobileAppService\_GetTechnicianSettingsGroup






      Invoke the method 'GetTechnicianSettingsGroup' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetTechnicianSettingsGroup

      {
          "TechnicianSettingsGroupParams": {
              "Code": -1,
              "Name": "TEST1"
          }
      }
      ```

  - ### POST MobileAppService\_UpdateTechnicianSettingsGroup






      Invoke the method 'UpdateTechnicianSettingsGroup' on this service by specifying the payload 'TechnicianSettingsGroup' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_UpdateTechnicianSettingsGroup

      {
          "AdvancedDashBoard": -4,
          "Code": -1,
          "CustomizedGroup": "tNO",
          "EnableActualDuration": "tNO",
          "EnableEditTime": "tNO",
          "EnableFollowup": "tNO",
          "EnableReject": "tNO",
          "EnableResign": "tNO",
          "EnableSignature": "tNO",
          "EnableStarRating": "tNO",
          "Name": "TESTCODE-1"
      }
      ```

  - ### POST MobileAppService\_GetSalesAppSetting






      Invoke the method 'GetSalesAppSetting' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetSalesAppSetting

      {
          "SalesAppSettingParams": {
              "Code": -1,
              "Name": "TEST1"
          }
      }
      ```

  - ### POST MobileAppService\_UpdateSalesAppSetting






      Invoke the method 'UpdateSalesAppSetting' on this service by specifying the payload 'SalesAppSetting' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_UpdateSalesAppSetting

      {
          "AdvancedDashBoard": -1,
          "Code": -1,
          "CustomerAdvancedDashBoard": -2,
          "Name": "TESTCODE-1"
      }
      ```

  - ### POST MobileAppService\_GetServiceAppReportContent






      Invoke the method 'GetServiceAppReportContent' on this service by specifying the payload 'ServiceAppReportParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetServiceAppReportContent

      {
          "ServiceAppReportParams": {
              "Code": -1,
              "ReportChoice": "marCustomizedReport"
          }
      }
      ```

  - ### POST MobileAppService\_UpdateServiceAppReportContent






      Invoke the method 'UpdateServiceAppReportContent' on this service by specifying the payload 'ServiceAppReportParams,ServiceAppReportContent' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_UpdateServiceAppReportContent

      {
          "ServiceAppReportContent": {
              "ReportContent": ""
          },
          "ServiceAppReportParams": {
              "Code": -1,
              "ReportChoice": "marCustomizedReport"
          }
      }
      ```

  - ### POST MobileAppService\_GetServiceAppReport






      Invoke the method 'GetServiceAppReport' on this service by specifying the payload 'ServiceAppReportParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_GetServiceAppReport

      {
          "ServiceAppReportParams": {
              "Code": -1,
              "ReportChoice": "S"
          }
      }
      ```

  - ### POST MobileAppService\_UpdateServiceAppReport






      Invoke the method 'UpdateServiceAppReport' on this service by specifying the payload 'ServiceAppReport' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAppService_UpdateServiceAppReport

      {
          "ServiceAppReport": {
              "Code": -1,
              "ReportChoice": "marCustomizedReport"
          }
      }
      ```

- ## NatureOfAssesseesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'NatureOfAssesseesService'.


  - ### POST NatureOfAssesseesService\_GetNatureOfAssesseeList





      Invoke the method 'GetNatureOfAssesseeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NatureOfAssesseesService_GetNatureOfAssesseeList
      ```

- ## NCMCodesSetupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'NCMCodesSetupService'.


  - ### POST NCMCodesSetupService\_GetNCMCodeSetupList





      Invoke the method 'GetNCMCodeSetupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NCMCodesSetupService_GetNCMCodeSetupList
      ```

- ## NFModelsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'NFModelsService'.


  - ### POST NFModelsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NFModelsService_GetList
      ```

- ## NFTaxCategoriesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'NFTaxCategoriesService'.


  - ### POST NFTaxCategoriesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NFTaxCategoriesService_GetList
      ```

- ## OccurrenceCodesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'OccurrenceCodesService'.



  - ### POST OccurrenceCodesService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/OccurrenceCodesService_GetList
      ```

- ## OrdersService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'OrdersService'.


  - ### POST OrdersService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/OrdersService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocDueDate": "2014-04-04",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST OrdersService\_Preview





      Invoke the method 'Preview' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/OrdersService_Preview

      {
          "Document": {
              "CardCode": "c001",
              "DocDueDate": "2014-04-04",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST OrdersService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/OrdersService_HandleApprovalRequest
      ```

- ## PartnersSetupsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'PartnersSetupsService'.



  - ### POST PartnersSetupsService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PartnersSetupsService_GetList
      ```

- ## PaymentBlocksService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'PaymentBlocksService'.



  - ### POST PaymentBlocksService\_GetPaymentBlockList






      Invoke the method 'GetPaymentBlockList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentBlocksService_GetPaymentBlockList
      ```

- ## PaymentCalculationService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'PaymentCalculationService'.



  - ### POST PaymentCalculationService\_GetPaymentAmount






      Invoke the method 'GetPaymentAmount' on this service by specifying the payload 'PaymentBPCode,PaymentInvoiceEntries' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentCalculationService_GetPaymentAmount

      {
          "PaymentBPCode": {
              "BPCode": "C01",
              "Date": "2016-08-30"
          },
          "PaymentInvoiceEntries": [\
              {\
                  "DocEntry": "12",\
                  "DocType": "itARInvoice"\
              }\
          ]
      }
      ```

- ## PaymentReasonCodeService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PaymentReasonCodeService'.


  - ### POST PaymentReasonCodeService\_GetPaymentReasonCodeList





      Invoke the method 'GetPaymentReasonCodeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentReasonCodeService_GetPaymentReasonCodeList
      ```

- ## PaymentTermsTypesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PaymentTermsTypesService'.


  - ### POST PaymentTermsTypesService\_UpdateWithBPs





      Invoke the method 'UpdateWithBPs' on this service by specifying the payload 'PaymentTermsType' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentTermsTypesService_UpdateWithBPs

      {
          "PaymentTermsType": {}
      }
      ```

- ## PickListsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PickListsService'.


  - ### POST PickListsService\_Close





      Invoke the method 'Close' on this service by specifying the payload 'PickList' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PickListsService_Close

      {
          "PickList": {
              "Absoluteentry": 3
          }
      }
      ```

  - ### POST PickListsService\_UpdateReleasedAllocation





      Invoke the method 'UpdateReleasedAllocation' on this service by specifying the payload 'PickList' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PickListsService_UpdateReleasedAllocation

      {
          "PickList": {
              "Absoluteentry": 3,
              "Name": "manager",
              "ObjectType": "156",
              "OwnerCode": 1,
              "PickDate": "2016-08-25",
              "PickListsLines": [\
                  {\
                      "AbsoluteEntry": 3,\
                      "BaseObjectType": 17,\
                      "DocumentLinesBinAllocations": [\
                          {\
                              "BinAbsEntry": 2,\
                              "Quantity": 1,\
                              "SerialAndBatchNumbersBaseLine": 0\
                          }\
                      ],\
                      "LineNumber": 0,\
                      "OrderEntry": 9,\
                      "OrderRowID": 0,\
                      "PickStatus": "ps_Released",\
                      "PickedQuantity": 0,\
                      "PreviouslyReleasedQuantity": 1,\
                      "ReleasedQuantity": 1,\
                      "SerialNumbers": [\
                          {\
                              "InternalSerialNumber": 4,\
                              "ManufacturerSerialNumber": 4,\
                              "Quantity": 1\
                          }\
                      ]\
                  }\
              ],
              "Status": "ps_Released",
              "UseBaseUnits": "tNO"
          }
      }
      ```

- ## PredefinedTextsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'PredefinedTextsService'.



  - ### POST PredefinedTextsService\_GetPredefinedTextList






      Invoke the method 'GetPredefinedTextList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PredefinedTextsService_GetPredefinedTextList
      ```

- ## ProfitCentersService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ProfitCentersService'.


  - ### POST ProfitCentersService\_GetProfitCenterList





      Invoke the method 'GetProfitCenterList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProfitCentersService_GetProfitCenterList
      ```

- ## ProjectManagementConfigurationService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'ProjectManagementConfigurationService'.



  - ### POST ProjectManagementConfigurationService\_GetSubprojectTypes






      Invoke the method 'GetSubprojectTypes' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_GetSubprojectTypes
      ```

  - ### POST ProjectManagementConfigurationService\_AddSubprojectTypes






      Invoke the method 'AddSubprojectTypes' on this service by specifying the payload 'Collection(PMC\_SubprojectTypeData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_AddSubprojectTypes

      {
          "PMC_SubprojectTypeData": {
              "SubprojectTypeID": "1",
              "SubprojectTypeName": "subproject 01"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_UpdateSubprojectTypes






      Invoke the method 'UpdateSubprojectTypes' on this service by specifying the payload 'Collection(PMC\_SubprojectTypeData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_UpdateSubprojectTypes

      {
          "PMC_SubprojectTypeData": {
              "SubprojectTypeID": "1",
              "SubprojectTypeName": "changed subproject 01 name"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_DeleteSubprojectTypes






      Invoke the method 'DeleteSubprojectTypes' on this service by specifying the payload 'Collection(PMC\_SubprojectTypeData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_DeleteSubprojectTypes

      {
          "PMC_SubprojectTypeData": {
              "SubprojectTypeID": "1"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_GetStageTypes






      Invoke the method 'GetStageTypes' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_GetStageTypes
      ```

  - ### POST ProjectManagementConfigurationService\_AddStageTypes






      Invoke the method 'AddStageTypes' on this service by specifying the payload 'Collection(PMC\_StageTypeData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_AddStageTypes

      {
          "PMC_StageTypeData": {
              "StageDescription": "stage 01",
              "StageName": "stage01"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_UpdateStageTypes






      Invoke the method 'UpdateStageTypes' on this service by specifying the payload 'Collection(PMC\_StageTypeData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_UpdateStageTypes

      {
          "PMC_StageTypeData": {
              "StageDescription": "update stage 01 description",
              "StageID": 6,
              "StageName": "stage01"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_DeleteStageTypes






      Invoke the method 'DeleteStageTypes' on this service by specifying the payload 'Collection(PMC\_StageTypeData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_DeleteStageTypes

      {
          "PMC_StageTypeData": {
              "StageID": 6
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_GetAreas






      Invoke the method 'GetAreas' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_GetAreas
      ```

  - ### POST ProjectManagementConfigurationService\_AddAreas






      Invoke the method 'AddAreas' on this service by specifying the payload 'Collection(PMC\_AreaData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_AddAreas

      {
          "PMC_AreaData": {
              "AreaName": "area 1"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_UpdateAreas






      Invoke the method 'UpdateAreas' on this service by specifying the payload 'Collection(PMC\_AreaData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_UpdateAreas

      {
          "PMC_AreaData": {
              "AreaID": "1",
              "AreaName": "update area 1 name"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_DeleteAreas






      Invoke the method 'DeleteAreas' on this service by specifying the payload 'Collection(PMC\_AreaData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_DeleteAreas

      {
          "PMC_AreaData": {
              "AreaID": "1"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_GetPriorities






      Invoke the method 'GetPriorities' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_GetPriorities
      ```

  - ### POST ProjectManagementConfigurationService\_AddPriorities






      Invoke the method 'AddPriorities' on this service by specifying the payload 'Collection(PMC\_PriorityData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_AddPriorities

      {
          "PMC_PriorityData": {
              "PriorityName": "Middle level"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_UpdatePriorities






      Invoke the method 'UpdatePriorities' on this service by specifying the payload 'Collection(PMC\_PriorityData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_UpdatePriorities

      {
          "PMC_PriorityData": {
              "PriorityID": 1,
              "PriorityName": "Lowest level"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_DeletePriorities






      Invoke the method 'DeletePriorities' on this service by specifying the payload 'Collection(PMC\_PriorityData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_DeletePriorities

      {
          "PMC_PriorityData": {
              "PriorityID": 1,
              "PriorityName": "Lowest level"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_GetActivities






      Invoke the method 'GetActivities' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_GetActivities
      ```

  - ### POST ProjectManagementConfigurationService\_AddActivities






      Invoke the method 'AddActivities' on this service by specifying the payload 'Collection(PMC\_ActivityData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_AddActivities

      {
          "PMC_ActivityData": {
              "ActivityType": "calls",
              "IsChargeable": "tYES"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_UpdateActivities






      Invoke the method 'UpdateActivities' on this service by specifying the payload 'Collection(PMC\_ActivityData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_UpdateActivities

      {
          "PMC_ActivityData": {
              "ActivityID": 1,
              "ActivityType": "email"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_DeleteActivities






      Invoke the method 'DeleteActivities' on this service by specifying the payload 'Collection(PMC\_ActivityData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_DeleteActivities

      {
          "PMC_ActivityData": {
              "ActivityID": 1,
              "ActivityType": "calls"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_GetTasks






      Invoke the method 'GetTasks' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_GetTasks
      ```

  - ### POST ProjectManagementConfigurationService\_AddTasks






      Invoke the method 'AddTasks' on this service by specifying the payload 'Collection(PMC\_TaskData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_AddTasks

      {
          "PMC_TaskData": {
              "TaskName": "plans"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_UpdateTasks






      Invoke the method 'UpdateTasks' on this service by specifying the payload 'Collection(PMC\_TaskData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_UpdateTasks

      {
          "PMC_TaskData": {
              "TaskName": "change plans"
          }
      }
      ```

  - ### POST ProjectManagementConfigurationService\_DeleteTasks






      Invoke the method 'DeleteTasks' on this service by specifying the payload 'Collection(PMC\_TaskData)' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementConfigurationService_DeleteTasks

      {
          "PMC_TaskData": {
              "TaskID": 2,
              "TaskName": "change plans"
          }
      }
      ```

- ## ProjectManagementService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'ProjectManagementService'.



  - ### POST ProjectManagementService\_GetSubprojectsList






      Invoke the method 'GetSubprojectsList' on this service by specifying the payload 'PM\_SubprojectParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementService_GetSubprojectsList

      {
          "PM_SubprojectParams": {
              "AbsEntry": 2
          }
      }
      ```

  - ### POST ProjectManagementService\_GetSubproject






      Invoke the method 'GetSubproject' on this service by specifying the payload 'PM\_SubprojectDocumentParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementService_GetSubproject

      {
          "PM_SubprojectDocumentParams": {
              "AbsEntry": 1
          }
      }
      ```

  - ### POST ProjectManagementService\_AddSubproject






      Invoke the method 'AddSubproject' on this service by specifying the payload 'PM\_SubprojectDocumentData' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementService_AddSubproject

      {
          "PM_SubprojectDocumentData": {
              "Owner": 2,
              "PMS_StagesCollection": [\
                  {\
                      "CloseDate": "2016-08-31",\
                      "StageType": 7,\
                      "StartDate": "2016-08-31"\
                  }\
              ],
              "ProjectID": "2",
              "StartDate": "2016-08-31",
              "SubprojectEndDate": "2016-08-31",
              "SubprojectName": "subProject1"
          }
      }
      ```

  - ### POST ProjectManagementService\_UpdateSubproject






      Invoke the method 'UpdateSubproject' on this service by specifying the payload 'PM\_SubprojectDocumentData' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementService_UpdateSubproject

      {
          "PM_SubprojectDocumentData": {
              "AbsEntry": 1,
              "ProjectID": "2",
              "StartDate": "2016-08-30",
              "SubprojectName": "new subProject1"
          }
      }
      ```

  - ### POST ProjectManagementService\_DeleteSubproject






      Invoke the method 'DeleteSubproject' on this service by specifying the payload 'PM\_SubprojectDocumentParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementService_DeleteSubproject

      {
          "PM_SubprojectDocumentParams": {
              "AbsEntry": 1
          }
      }
      ```

- ## ProjectsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ProjectsService'.


  - ### POST ProjectsService\_GetProjectList





      Invoke the method 'GetProjectList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectsService_GetProjectList
      ```

- ## PurchaseCreditNotesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseCreditNotesService'.


  - ### POST PurchaseCreditNotesService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotesService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST PurchaseCreditNotesService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotesService_HandleApprovalRequest
      ```

  - ### POST PurchaseCreditNotesService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotesService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## PurchaseDeliveryNotesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseDeliveryNotesService'.


  - ### POST PurchaseDeliveryNotesService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotesService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "c001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST PurchaseDeliveryNotesService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotesService_HandleApprovalRequest
      ```

  - ### POST PurchaseDeliveryNotesService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotesService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## PurchaseDownPaymentsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseDownPaymentsService'.


  - ### POST PurchaseDownPaymentsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDownPaymentsService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ],
              "DownPaymentType": "dptInvoice"
          }
      }
      ```

  - ### POST PurchaseDownPaymentsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDownPaymentsService_HandleApprovalRequest
      ```

- ## PurchaseInvoicesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseInvoicesService'.


  - ### POST PurchaseInvoicesService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoicesService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST PurchaseInvoicesService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoicesService_HandleApprovalRequest
      ```

  - ### POST PurchaseInvoicesService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoicesService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## PurchaseOrdersService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseOrdersService'.


  - ### POST PurchaseOrdersService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseOrdersService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST PurchaseOrdersService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseOrdersService_HandleApprovalRequest
      ```

- ## PurchaseQuotationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseQuotationsService'.


  - ### POST PurchaseQuotationsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseQuotationsService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ],
              "RequriedDate": "2014-04-04"
          }
      }
      ```

  - ### POST PurchaseQuotationsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseQuotationsService_HandleApprovalRequest
      ```

- ## PurchaseRequestService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseRequestService'.


  - ### POST PurchaseRequestService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseRequestService_GetApprovalTemplates

      {
          "Document": {
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "LineVendor": "v001",\
                      "Quantity": "11"\
                  }\
              ],
              "RequriedDate": "2014-03-18"
          }
      }
      ```

  - ### POST PurchaseRequestService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseRequestService_HandleApprovalRequest
      ```

- ## PurchaseReturnsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'PurchaseReturnsService'.


  - ### POST PurchaseReturnsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturnsService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST PurchaseReturnsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturnsService_HandleApprovalRequest
      ```

  - ### POST PurchaseReturnsService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturnsService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## QRCodeService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'QRCodeService'.


  - ### POST QRCodeService\_AddOrUpdateQRCode





      Invoke the method 'AddOrUpdateQRCode' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/QRCodeService_AddOrUpdateQRCode

      {
          "QRCodeData": {
              "FieldName": "QRCodeSrc",
              "ObjectAbsEntry": "1",
              "ObjectType": "22",
              "QRCodeText": "This is QR code text."
          }
      }
      ```

- ## QueryService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'QueryService'.


  - ### POST QueryService\_PostQuery





      Invoke the method 'PostQuery' on this service. To fully comply with OData, Service Layer exposes a new query service for the row level filter, which is implemented based on the $crossjoin capabilities by separating the QueryPath and QueryOption in the query URL.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/QueryService_PostQuery

      {
          "QueryOption": "$expand=Orders($select=DocEntry, DocNum),Orders/DocumentLines($select=ItemCode,LineNum)&$filter=Orders/DocEntry eq Orders/DocumentLines/DocEntry and Orders/DocEntry ge 3 and Orders/DocumentLines/LineNum eq 0",
          "QueryPath": "$crossjoin(Orders,Orders/DocumentLines)"
      }
      ```

- ## QuotationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'QuotationsService'.


  - ### POST QuotationsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/QuotationsService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "30"\
                  }\
              ]
          }
      }
      ```

  - ### POST QuotationsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/QuotationsService_HandleApprovalRequest
      ```

- ## RecurringTransactionService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'RecurringTransactionService'.


  - ### POST RecurringTransactionService\_GetAvailableRecurringTransactions





      Invoke the method 'GetAvailableRecurringTransactions' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RecurringTransactionService_GetAvailableRecurringTransactions
      ```

  - ### POST RecurringTransactionService\_DeleteRecurringTransactions





      Invoke the method 'DeleteRecurringTransactions' on this service by specifying the payload 'RclRecurringTransactionParamsCollection' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RecurringTransactionService_DeleteRecurringTransactions

      {
          "RclRecurringTransactionParamsCollection": [\
              {},\
              {}\
          ]
      }
      ```

  - ### POST RecurringTransactionService\_GetRecurringTransaction





      Invoke the method 'GetRecurringTransaction' on this service by specifying the payload 'RclRecurringTransactionParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RecurringTransactionService_GetRecurringTransaction

      {
          "RclRecurringTransactionParams": {}
      }
      ```

  - ### POST RecurringTransactionService\_ExecuteRecurringTransactions





      Invoke the method 'ExecuteRecurringTransactions' on this service by specifying the payload 'RclRecurringTransactionParamsCollection,RclRecurringExecutionParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RecurringTransactionService_ExecuteRecurringTransactions

      {
          "RclRecurringExecutionParams": {},
          "RclRecurringTransactionParamsCollection": [\
              {},\
              {}\
          ]
      }
      ```

- ## ReportFilterService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'ReportFilterService'.



  - ### POST ReportFilterService\_GetTaxReportFilterList






      Invoke the method 'GetTaxReportFilterList' on this service by specifying the payload 'TaxReportFilterParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportFilterService_GetTaxReportFilterList

      {
          "TaxReportFilterParams": {
              "Code": 1
          }
      }
      ```

- ## ReportLayoutsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'ReportLayoutsService'.



  - ### POST ReportLayoutsService\_SetDefaultReport






      Invoke the method 'SetDefaultReport' on this service by specifying the payload 'DefaultReportParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_SetDefaultReport

      {
          "DefaultReportParams": {
              "LayoutCode": "POR10007",
              "ReportCode": "POR1"
          }
      }
      ```

  - ### POST ReportLayoutsService\_GetDefaultReport






      Invoke the method 'GetDefaultReport' on this service by specifying the payload 'ReportParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_GetDefaultReport

      {
          "ReportParams": {
              "ReportCode": "POR1"
          }
      }
      ```

  - ### POST ReportLayoutsService\_AddReportLayout






      Invoke the method 'AddReportLayout' on this service by specifying the payload 'ReportLayout' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_AddReportLayout

      {
          "ReportLayout": {
              "LayoutCode": "POR10007",
              "Name": "layout 123",
              "TypeCode": "POR1"
          }
      }
      ```

  - ### POST ReportLayoutsService\_UpdatePrinterSettings






      Invoke the method 'UpdatePrinterSettings' on this service by specifying the payload 'ReportLayout' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_UpdatePrinterSettings

      {
          "ReportLayout": {
              "LayoutCode": "POR10007",
              "Name": "aaaaaa",
              "Printer": "Fax",
              "TypeCode": "POR1"
          }
      }
      ```

  - ### POST ReportLayoutsService\_DeleteReportLayout






      Invoke the method 'DeleteReportLayout' on this service by specifying the payload 'ReportLayoutParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_DeleteReportLayout

      {
          "ReportLayoutParams": {
              "LayoutCode": "POR10007"
          }
      }
      ```

  - ### POST ReportLayoutsService\_GetReportLayout






      Invoke the method 'GetReportLayout' on this service by specifying the payload 'ReportLayoutParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_GetReportLayout

      {
          "ReportLayoutParams": {
              "LayoutCode": "POR10007"
          }
      }
      ```

  - ### POST ReportLayoutsService\_GetDefaultReportLayout






      Invoke the method 'GetDefaultReportLayout' on this service by specifying the payload 'ReportParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_GetDefaultReportLayout

      {
          "ReportParams": {
              "ReportCode": "POR1"
          }
      }
      ```

  - ### POST ReportLayoutsService\_GetReportLayoutList






      Invoke the method 'GetReportLayoutList' on this service by specifying the payload 'ReportParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_GetReportLayoutList

      {
          "ReportParams": {
              "ReportCode": "POR1"
          }
      }
      ```

  - ### POST ReportLayoutsService\_UpdateLanguageReport






      Invoke the method 'UpdateLanguageReport' on this service by specifying the payload 'ReportLayout' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_UpdateLanguageReport

      {
          "ReportLayout": {
              "LayoutCode": "POR10007",
              "language": 35
          }
      }
      ```

  - ### POST ReportLayoutsService\_AddReportLayoutToMenu






      Invoke the method 'AddReportLayoutToMenu' on this service by specifying the payload 'ReportLayout,ReportInputParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_AddReportLayoutToMenu

      {
          "ReportInputParams": {
              "ReportLayoutMenuID": 1
          },
          "ReportLayout": {
              "AllignFooterToBottom": "tNO",
              "Author": null,
              "B1Version": null,
              "BottomMargin": 10,
              "CRVersion": null,
              "Category": "rlcPLD",
              "ChangeFontSizeForEMail": -1,
              "ChangeFontSizeInPreview": -1,
              "ConvertFontForEMail": "tNO",
              "ConvertFontInPrintPreview": "tNO",
              "EMailFont": "Arial",
              "Editable": "tYES",
              "ExtensionErrorAction": "eeaStop",
              "ExtensionName": null,
              "FollowUpReport": null,
              "ForeignLanguageReport": "tNO",
              "GridSize": 10,
              "GridType": "gtCombination",
              "Height": 842,
              "ImpExpObjCode": 0,
              "LayoutCode": "POR10005",
              "LeaderReport": null,
              "LeftMargin": 10,
              "Localization": null,
              "Name": "layout 125",
              "NumberOfCopies": 1,
              "Orientation": "ortVertical",
              "PaperSize": "A4",
              "Picture": null,
              "PreviewPrintingFont": "Arial",
              "Printer": null,
              "PrinterFirstPage": null,
              "Query": null,
              "QueryType": "qtRegular",
              "Remarks": null,
              "RepetitiveAreasNumber": 0,
              "ReportLayoutItems": [],
              "ReportLayout_TranslationLines": [],
              "RightMargin": 30,
              "ShowGrid": "tYES",
              "SnapToGrid": "tYES",
              "Sortable": "tYES",
              "TopMargin": 10,
              "TypeCode": "POR1",
              "TypeDetail": null,
              "UseFirstPrinter": "tNO",
              "Width": 595,
              "language": 31
          }
      }
      ```

  - ### POST ReportLayoutsService\_DeleteReportLayoutAndMenu






      Invoke the method 'DeleteReportLayoutAndMenu' on this service by specifying the payload 'ReportLayoutParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportLayoutsService_DeleteReportLayoutAndMenu

      {
          "ReportLayoutParams": {
              "LayoutCode": "POR10007"
          }
      }
      ```

- ## ReportTypesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'ReportTypesService'.



  - ### POST ReportTypesService\_GetReportTypeList






      Invoke the method 'GetReportTypeList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportTypesService_GetReportTypeList
      ```

- ## ResourceCapacitiesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ResourceCapacitiesService'.


  - ### POST ResourceCapacitiesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ResourceCapacitiesService_GetList
      ```

  - ### POST ResourceCapacitiesService\_GetListWithFilter





      Invoke the method 'GetListWithFilter' on this service by specifying the payload 'ResourceCapacityWithFilterParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ResourceCapacitiesService_GetListWithFilter

      {
          "ResourceCapacityWithFilterParams": {}
      }
      ```

- ## ResourceGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ResourceGroupsService'.


  - ### POST ResourceGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ResourceGroupsService_GetList
      ```

- ## ResourcePropertiesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ResourcePropertiesService'.


  - ### POST ResourcePropertiesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ResourcePropertiesService_GetList
      ```

- ## ResourcesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ResourcesService'.


  - ### POST ResourcesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ResourcesService_GetList
      ```

- ## RetornoCodesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'RetornoCodesService'.


  - ### POST RetornoCodesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RetornoCodesService_GetList
      ```

- ## ReturnRequestService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ReturnRequestService'.


  - ### POST ReturnRequestService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequestService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST ReturnRequestService\_Preview





      Invoke the method 'Preview' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequestService_Preview

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST ReturnRequestService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequestService_HandleApprovalRequest
      ```

- ## ReturnsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ReturnsService'.


  - ### POST ReturnsService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnsService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST ReturnsService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnsService_HandleApprovalRequest
      ```

  - ### POST ReturnsService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnsService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## RouteStagesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'RouteStagesService'.


  - ### POST RouteStagesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RouteStagesService_GetList
      ```

- ## SalesOpportunityCompetitorsSetupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SalesOpportunityCompetitorsSetupService'.


  - ### POST SalesOpportunityCompetitorsSetupService\_GetSalesOpportunityCompetitorSetupList





      Invoke the method 'GetSalesOpportunityCompetitorSetupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetupService_GetSalesOpportunityCompetitorSetupList
      ```

- ## SalesOpportunityInterestsSetupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SalesOpportunityInterestsSetupService'.


  - ### POST SalesOpportunityInterestsSetupService\_GetSalesOpportunityInterestSetupList





      Invoke the method 'GetSalesOpportunityInterestSetupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetupService_GetSalesOpportunityInterestSetupList
      ```

- ## SalesOpportunityReasonsSetupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SalesOpportunityReasonsSetupService'.


  - ### POST SalesOpportunityReasonsSetupService\_GetSalesOpportunityReasonSetupList





      Invoke the method 'GetSalesOpportunityReasonSetupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetupService_GetSalesOpportunityReasonSetupList
      ```

- ## SalesOpportunitySourcesSetupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SalesOpportunitySourcesSetupService'.


  - ### POST SalesOpportunitySourcesSetupService\_GetSalesOpportunitySourceSetupList





      Invoke the method 'GetSalesOpportunitySourceSetupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetupService_GetSalesOpportunitySourceSetupList
      ```

- ## SBOBobService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SBOBobService'.


  - ### POST SBOBobService\_GetSystemPermission





      Invoke the method 'GetSystemPermission' on this service by specifying the payload 'UserCode,PermissionID' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_GetSystemPermission

      {
          "PermissionID": "142",
          "UserCode": "manager"
      }
      ```

  - ### POST SBOBobService\_GetSystemCurrency





      Invoke the method 'GetSystemCurrency' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_GetSystemCurrency
      ```

  - ### POST SBOBobService\_GetDueDate





      Invoke the method 'GetDueDate' on this service by specifying the payload 'CardCode,RefDate' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_GetDueDate

      {
          "CardCode": "c001",
          "RefDate": "20151001"
      }
      ```

  - ### POST SBOBobService\_GetLocalCurrency





      Invoke the method 'GetLocalCurrency' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_GetLocalCurrency
      ```

  - ### POST SBOBobService\_GetCurrencyRate





      Invoke the method 'GetCurrencyRate' on this service by specifying the payload 'Currency,Date' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_GetCurrencyRate

      {
          "Currency": "eur",
          "Date": "20151001"
      }
      ```

  - ### POST SBOBobService\_GetIndexRate





      Invoke the method 'GetIndexRate' on this service by specifying the payload 'Index,Date' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_GetIndexRate

      {
          "Date": "20151001",
          "Index": "1"
      }
      ```

  - ### POST SBOBobService\_Format\_MoneyToString





      Invoke the method 'Format\_MoneyToString' on this service by specifying the payload 'InMoney,InPrecision' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_Format_MoneyToString

      {
          "InMoney": "1234.458",
          "InPrecision": "mpt_Sum"
      }
      ```

  - ### POST SBOBobService\_SetCurrencyRate





      Invoke the method 'SBOBobService\_SetCurrencyRate' on this service by specifying the payload 'RateDate,Currency,Rate' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_SetCurrencyRate

      {
          "Currency": "EUR",
          "Rate": "4.8",
          "RateDate": "20161129"
      }
      ```

  - ### POST SBOBobService\_SetSystemPermission





      Invoke the method 'SetSystemPermission' on this service by specifying the payload 'UserCode,PermissionID and Permission' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SBOBobService_SetSystemPermission

      {
          "Permission": 2,
          "PermissionID": "57",
          "UserCode": "andy"
      }
      ```

- ## SectionsService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'SectionsService'.



  - ### POST SectionsService\_GetSectionList






      Invoke the method 'GetSectionList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SectionsService_GetSectionList
      ```

- ## SelfCreditMemoService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SelfCreditMemoService'.


  - ### POST SelfCreditMemoService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemoService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST SelfCreditMemoService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemoService_HandleApprovalRequest
      ```

  - ### POST SelfCreditMemoService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemoService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## SelfInvoiceService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SelfInvoiceService'.


  - ### POST SelfInvoiceService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'Document' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoiceService_GetApprovalTemplates

      {
          "Document": {
              "CardCode": "c001",
              "DocumentLines": [\
                  {\
                      "ItemCode": "i001",\
                      "Quantity": "100",\
                      "TaxCode": "T1",\
                      "UnitPrice": "50"\
                  }\
              ]
          }
      }
      ```

  - ### POST SelfInvoiceService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoiceService_HandleApprovalRequest
      ```

  - ### POST SelfInvoiceService\_Cancel2





      Invoke the method 'Cancel2' on this service by specifying the payload 'Document' in the JSON format. This method allows you to change some properties before cancelling one document.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoiceService_Cancel2

      {
          "Document": {
              "Comments": "via SL.",
              "DocEntry": 123
          }
      }
      ```

- ## SeriesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'SeriesService'.


  - ### POST SeriesService\_AddSeries





      Invoke the method 'AddSeries' on this service by specifying the payload 'Series' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_AddSeries

      {
          "Series": {
              "ATDocumentType": null,
              "BPLID": null,
              "DigitNumber": 2,
              "Document": "2",
              "DocumentSubType": "C",
              "GroupCode": "sg_Group1",
              "InitialNumber": 21,
              "IsDigitalSeries": "tNO",
              "IsElectronicCommEnabled": "tNO",
              "LastNumber": 30,
              "Locked": "tNO",
              "Name": "New2",
              "NextNumber": 21,
              "PeriodIndicator": "Default",
              "Prefix": "S",
              "Remarks": "test",
              "Series": 70,
              "SeriesType": "stBusinessPartner",
              "Suffix": "b"
          }
      }
      ```

  - ### POST SeriesService\_RemoveSeries





      Invoke the method 'RemoveSeries' on this service by specifying the payload 'SeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_RemoveSeries

      {
          "Series": {
              "ATDocumentType": null,
              "BPLID": null,
              "DigitNumber": 2,
              "Document": "2",
              "DocumentSubType": "C",
              "GroupCode": "sg_Group1",
              "InitialNumber": 21,
              "IsDigitalSeries": "tNO",
              "IsElectronicCommEnabled": "tNO",
              "LastNumber": 30,
              "Locked": "tNO",
              "Name": "New2",
              "NextNumber": 21,
              "PeriodIndicator": "Default",
              "Prefix": "S",
              "Remarks": "test",
              "Series": 70,
              "SeriesType": "stBusinessPartner",
              "Suffix": "b"
          }
      }
      ```

  - ### POST SeriesService\_AttachSeriesToDocument





      Invoke the method 'AttachSeriesToDocument' on this service by specifying the payload 'DocumentSeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_AttachSeriesToDocument

      {
          "DocumentSeriesParams": {}
      }
      ```

  - ### POST SeriesService\_UnattachSeriesFromDocument





      Invoke the method 'UnattachSeriesFromDocument' on this service by specifying the payload 'DocumentSeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_UnattachSeriesFromDocument

      {
          "DocumentSeriesParams": {}
      }
      ```

  - ### POST SeriesService\_SetDefaultSeriesForAllUsers





      Invoke the method 'SetDefaultSeriesForAllUsers' on this service by specifying the payload 'DocumentSeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_SetDefaultSeriesForAllUsers

      {
          "DocumentSeriesParams": {}
      }
      ```

  - ### POST SeriesService\_SetDefaultSeriesForCurrentUser





      Invoke the method 'SetDefaultSeriesForCurrentUser' on this service by specifying the payload 'DocumentSeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_SetDefaultSeriesForCurrentUser

      {
          "DocumentSeriesParams": {}
      }
      ```

  - ### POST SeriesService\_SetDefaultSeriesForUser





      Invoke the method 'SetDefaultSeriesForUser' on this service by specifying the payload 'DocumentSeriesUserParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_SetDefaultSeriesForUser

      {
          "DocumentSeriesUserParams": {}
      }
      ```

  - ### POST SeriesService\_UpdateSeries





      Invoke the method 'UpdateSeries' on this service by specifying the payload 'Series' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_UpdateSeries

      {
          "Series": {}
      }
      ```

  - ### POST SeriesService\_GetDefaultSeries





      Invoke the method 'GetDefaultSeries' on this service by specifying the payload 'DocumentTypeParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_GetDefaultSeries

      {
          "DocumentTypeParams": {}
      }
      ```

  - ### POST SeriesService\_GetDocumentSeries





      Invoke the method 'GetDocumentSeries' on this service by specifying the payload 'DocumentTypeParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_GetDocumentSeries

      {
          "DocumentTypeParams": {
              "Document": "2",
              "DocumentSubType": "C"
          }
      }
      ```

  - ### POST SeriesService\_GetSeries





      Invoke the method 'GetSeries' on this service by specifying the payload 'SeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_GetSeries

      {
          "SeriesParams": {}
      }
      ```

  - ### POST SeriesService\_GetDocumentChangedMenuName





      Invoke the method 'GetDocumentChangedMenuName' on this service by specifying the payload 'DocumentTypeParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_GetDocumentChangedMenuName

      {
          "DocumentTypeParams": {}
      }
      ```

  - ### POST SeriesService\_ChangeDocumentMenuName





      Invoke the method 'ChangeDocumentMenuName' on this service by specifying the payload 'DocumentChangeMenuName' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_ChangeDocumentMenuName

      {
          "DocumentChangeMenuName": {}
      }
      ```

  - ### POST SeriesService\_GetElectronicSeries





      Invoke the method 'GetElectronicSeries' on this service by specifying the payload 'ElectronicSeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_GetElectronicSeries

      {
          "ElectronicSeriesParams": {}
      }
      ```

  - ### POST SeriesService\_AddElectronicSeries





      Invoke the method 'AddElectronicSeries' on this service by specifying the payload 'ElectronicSeries' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_AddElectronicSeries

      {
          "ElectronicSeries": {}
      }
      ```

  - ### POST SeriesService\_RemoveElectronicSeries





      Invoke the method 'RemoveElectronicSeries' on this service by specifying the payload 'ElectronicSeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_RemoveElectronicSeries

      {
          "ElectronicSeriesParams": {}
      }
      ```

  - ### POST SeriesService\_UpdateElectronicSeries





      Invoke the method 'UpdateElectronicSeries' on this service by specifying the payload 'ElectronicSeries' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_UpdateElectronicSeries

      {
          "ElectronicSeries": {}
      }
      ```

  - ### POST SeriesService\_GetDefaultElectronicSeries





      Invoke the method 'GetDefaultElectronicSeries' on this service by specifying the payload 'SeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_GetDefaultElectronicSeries

      {
          "SeriesParams": {}
      }
      ```

  - ### POST SeriesService\_SetDefaultElectronicSeries





      Invoke the method 'SetDefaultElectronicSeries' on this service by specifying the payload 'DefaultElectronicSeriesParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SeriesService_SetDefaultElectronicSeries

      {
          "DefaultElectronicSeriesParams": {}
      }
      ```

- ## ServiceCallOriginsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceCallOriginsService'.


  - ### POST ServiceCallOriginsService\_GetServiceCallOriginList





      Invoke the method 'GetServiceCallOriginList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallOriginsService_GetServiceCallOriginList
      ```

- ## ServiceCallProblemSubTypesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceCallProblemSubTypesService'.


  - ### POST ServiceCallProblemSubTypesService\_GetServiceCallProblemSubTypeList





      Invoke the method 'GetServiceCallProblemSubTypeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallProblemSubTypesService_GetServiceCallProblemSubTypeList
      ```

- ## ServiceCallProblemTypesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceCallProblemTypesService'.


  - ### POST ServiceCallProblemTypesService\_GetServiceCallProblemTypeList





      Invoke the method 'GetServiceCallProblemTypeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallProblemTypesService_GetServiceCallProblemTypeList
      ```

- ## ServiceCallSolutionStatusService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceCallSolutionStatusService'.


  - ### POST ServiceCallSolutionStatusService\_GetServiceCallSolutionStatusList





      Invoke the method 'GetServiceCallSolutionStatusList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallSolutionStatusService_GetServiceCallSolutionStatusList
      ```

- ## ServiceCallStatusService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceCallStatusService'.


  - ### POST ServiceCallStatusService\_GetServiceCallStatusList





      Invoke the method 'GetServiceCallStatusList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallStatusService_GetServiceCallStatusList
      ```

- ## ServiceCallTypesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceCallTypesService'.


  - ### POST ServiceCallTypesService\_GetServiceCallTypeList





      Invoke the method 'GetServiceCallTypeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallTypesService_GetServiceCallTypeList
      ```

- ## ServiceGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceGroupsService'.


  - ### POST ServiceGroupsService\_GetServiceGroupList





      Invoke the method 'GetServiceGroupList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceGroupsService_GetServiceGroupList
      ```

- ## ServiceTaxPostingService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ServiceTaxPostingService'.


  - ### POST ServiceTaxPostingService\_PostServiceTax





      Invoke the method 'PostServiceTax' on this service by specifying the payload 'ServiceTaxPostingParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceTaxPostingService_PostServiceTax

      {
          "ServiceTaxPostingParams": {
              "DocEntry": 5
          }
      }
      ```

  - ### POST ServiceTaxPostingService\_GetTaxableDeliveries





      Invoke the method 'GetTaxableDeliveries' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceTaxPostingService_GetTaxableDeliveries
      ```

- ## ShortLinkMappingsService



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ShortLinkMappingsService'.


  - ### POST ShortLinkMappingsService\_BatchDelete





      Invoke the method 'BatchDelete' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ShortLinkMappingsService_BatchDelete
      ```

- ## StatesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'StatesService'.


  - ### POST StatesService\_GetStateList





      Invoke the method 'GetStateList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StatesService_GetStateList
      ```

- ## StockTransferDraftService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'StockTransferDraftService'.


  - ### POST StockTransferDraftService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'StockTransfer' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferDraftService_GetApprovalTemplates

      {
          "StockTransfer": {}
      }
      ```

  - ### POST StockTransferDraftService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferDraftService_HandleApprovalRequest
      ```

- ## StockTransferService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'StockTransferService'.


  - ### POST StockTransferService\_GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this service by specifying the payload 'StockTransfer' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferService_GetApprovalTemplates

      {
          "StockTransfer": {
              "CardCode": "C001",
              "StockTransferLines": [\
                  {\
                      "DocDate": "2016-08-31",\
                      "ItemCode": "I001",\
                      "WarehouseCode": "10"\
                  }\
              ]
          }
      }
      ```

  - ### POST StockTransferService\_HandleApprovalRequest





      Invoke the method 'HandleApprovalRequest' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferService_HandleApprovalRequest
      ```

- ## TargetGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'TargetGroupsService'.


  - ### POST TargetGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TargetGroupsService_GetList
      ```

- ## TaxCodeDeterminationsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'TaxCodeDeterminationsService'.


  - ### POST TaxCodeDeterminationsService\_GetTaxCodeDeterminationList





      Invoke the method 'GetTaxCodeDeterminationList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxCodeDeterminationsService_GetTaxCodeDeterminationList
      ```

- ## TaxCodeDeterminationsTCDService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'TaxCodeDeterminationsTCDService'.


  - ### POST TaxCodeDeterminationsTCDService\_GetTaxCodeDeterminationTCDList





      Invoke the method 'GetTaxCodeDeterminationTCDList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxCodeDeterminationsTCDService_GetTaxCodeDeterminationTCDList
      ```

- ## TaxWebSitesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'TaxWebSitesService'.


  - ### POST TaxWebSitesService\_GetTaxWebSiteList





      Invoke the method 'GetTaxWebSiteList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxWebSitesService_GetTaxWebSiteList
      ```

  - ### POST TaxWebSitesService\_GetDefaultWebSite





      Invoke the method 'GetDefaultWebSite' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxWebSitesService_GetDefaultWebSite
      ```

- ## TerminationReasonService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'TerminationReasonService'.



  - ### POST TerminationReasonService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TerminationReasonService_GetList
      ```

- ## TrackingNotesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'TrackingNotesService'.



  - ### POST TrackingNotesService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TrackingNotesService_GetList
      ```

- ## TransactionCodesService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'TransactionCodesService'.



  - ### POST TransactionCodesService\_GetList






      Invoke the method 'GetList' on this service.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TransactionCodesService_GetList
      ```

- ## TSRExceptionalEventService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'TSRExceptionalEventService'.


  - ### POST TSRExceptionalEventService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TSRExceptionalEventService_GetList
      ```

- ## UnitOfMeasurementGroupsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'UnitOfMeasurementGroupsService'.


  - ### POST UnitOfMeasurementGroupsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UnitOfMeasurementGroupsService_GetList
      ```

- ## UnitOfMeasurementsService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'UnitOfMeasurementsService'.


  - ### POST UnitOfMeasurementsService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UnitOfMeasurementsService_GetList
      ```

- ## UserMenuService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'UserMenuService'.


  - ### POST UserMenuService\_GetCurrentUserMenu





      Invoke the method 'GetCurrentUserMenu' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserMenuService_GetCurrentUserMenu
      ```

  - ### POST UserMenuService\_UpdateCurrentUserMenu





      Invoke the method 'UpdateCurrentUserMenu' on this service by specifying the payload 'Collection(UserMenuItem)' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserMenuService_UpdateCurrentUserMenu

      {
          "UserMenuItems": [\
              {\
                  "LinkedFormMenuID": "11",\
                  "LinkedFormNum": null,\
                  "LinkedObjKey": null,\
                  "LinkedObjType": null,\
                  "Name": "Forms",\
                  "Position": 1,\
                  "ReportPath": "11",\
                  "Type": "umitFolder"\
              },\
              {\
                  "LinkedFormMenuID": null,\
                  "LinkedFormNum": null,\
                  "LinkedObjKey": null,\
                  "LinkedObjType": null,\
                  "Name": "Reports",\
                  "Position": 2,\
                  "ReportPath": "",\
                  "Type": "umitFolder"\
              },\
              {\
                  "LinkedFormMenuID": null,\
                  "LinkedFormNum": null,\
                  "LinkedObjKey": null,\
                  "LinkedObjType": null,\
                  "Name": "Queries",\
                  "Position": 3,\
                  "ReportPath": "",\
                  "Type": "umitFolder"\
              },\
              {\
                  "LinkedFormMenuID": null,\
                  "LinkedFormNum": null,\
                  "LinkedObjKey": null,\
                  "LinkedObjType": null,\
                  "Name": "Links",\
                  "Position": 4,\
                  "ReportPath": "",\
                  "Type": "umitFolder"\
              }\
          ]
      }
      ```

  - ### POST UserMenuService\_GetUserMenu





      Invoke the method 'GetUserMenu' on this service by specifying the payload 'UserMenuParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserMenuService_GetUserMenu

      {
          "UserMenuParams": {}
      }
      ```

  - ### POST UserMenuService\_UpdateUserMenu





      Invoke the method 'UpdateUserMenu' on this service by specifying the payload 'UserMenuParams' in the JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserMenuService_UpdateUserMenu

      {
          "UserMenuParams": {}
      }
      ```

- ## UsersService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'UsersService'.


  - ### POST UsersService\_GetCurrentUser





      Invoke the method 'GetCurrentUser' on this service to get the current user information.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UsersService_GetCurrentUser
      ```

- ## ValueMappingService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'ValueMappingService'.


  - ### POST ValueMappingService\_GetMappedB1Value





      Invoke the method 'GetMappedB1Value' on this service by specifying the payload 'VM\_B1ValuesData' in the JSON format.
      Retreives value from Business One universe, that is mapped to specific 3th party value.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ValueMappingService_GetMappedB1Value

      {
          "ObjectId": 37,
          "VM_ThirdPartyValuesData": {
              "ThirdPartySystemId": 1,
              "ThirdPartyValue": "AED"
          }
      }
      ```

  - ### POST ValueMappingService\_GetThirdPartyValuesForB1Value





      Invoke the method 'GetThirdPartyValuesForB1Value' on this service by specifying the payload 'VM\_B1ValuesData' in the JSON format.
      Retrieves all 3th party values for the specific value from Business One universe.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ValueMappingService_GetThirdPartyValuesForB1Value

      {
          "ObjectAbsEntry": "CHF",
          "ObjectId": 37
      }
      ```

  - ### POST ValueMappingService\_RemoveMappedValue





      Invoke the method 'RemoveMappedValue' on this service by specifying the payload 'VM\_ThirdPartyValuesData' in the JSON format.
      Removes one 3th party value from the collection of mapped values to one specific value from Business One universe.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ValueMappingService_RemoveMappedValue

      {
          "AbsEntry": 6,
          "LineId": 2,
          "ThirdPartySystemId": 1
      }
      ```

- ## WarehouseSublevelCodesService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WarehouseSublevelCodesService'.


  - ### POST WarehouseSublevelCodesService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WarehouseSublevelCodesService_GetList
      ```

- ## WebClientBookmarkTileService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientBookmarkTileService'.


  - ### POST WebClientBookmarkTileService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientBookmarkTileService_GetList
      ```

- ## WebClientDashboardService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientDashboardService'.


  - ### POST WebClientDashboardService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientDashboardService_GetList
      ```

- ## WebClientFormSettingService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientFormSettingService'.


  - ### POST WebClientFormSettingService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientFormSettingService_GetList
      ```

- ## WebClientLaunchpadService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientLaunchpadService'.


  - ### POST WebClientLaunchpadService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientLaunchpadService_GetList
      ```

- ## WebClientListviewFilterService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientListviewFilterService'.


  - ### POST WebClientListviewFilterService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientListviewFilterService_GetList
      ```

- ## WebClientNotificationService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientNotificationService'.


  - ### POST WebClientNotificationService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientNotificationService_GetList
      ```

- ## WebClientPreferenceService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientPreferenceService'.


  - ### POST WebClientPreferenceService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientPreferenceService_GetList
      ```

- ## WebClientRecentActivityService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientRecentActivityService'.


  - ### POST WebClientRecentActivityService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientRecentActivityService_GetList
      ```

- ## WebClientVariantGroupService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientVariantGroupService'.


  - ### POST WebClientVariantGroupService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientVariantGroupService_GetList
      ```

- ## WebClientVariantService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WebClientVariantService'.


  - ### POST WebClientVariantService\_GetList





      Invoke the method 'GetList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientVariantService_GetList
      ```

- ## WorkflowTaskService



  - Show/Hide

  - List Operations

  - Expand Operations



This API enables you to invoke the interfaces defined on 'WorkflowTaskService'.



  - ### POST WorkflowTaskService\_Complete






      Invoke the method 'Complete' on this service by specifying the payload 'WorkflowTaskCompleteParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WorkflowTaskService_Complete

      {
          "WorkflowTaskCompleteParams": {
              "Note": "Default Comment",
              "TaskID": "4",
              "TriggerParams": "<Params><Param><Key>Result</Key><Value Type="string">1</Value></Param></Params>"
          }
      }
      ```

  - ### POST WorkflowTaskService\_GetApprovalTaskList






      Invoke the method 'GetApprovalTaskList' on this service by specifying the payload 'WorkflowApprovalTaskListParams' in the JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WorkflowTaskService_GetApprovalTaskList

      {
          "WorkflowApprovalTaskListParams": {
              "Status": "G|W"
          }
      }
      ```

- ## WTaxTypeCodeService



  - Show/Hide

  - List Operations

  - Expand Operations


This API enables you to invoke the interfaces defined on 'WTaxTypeCodeService'.


  - ### POST WTaxTypeCodeService\_GetWTaxTypeCodeList





      Invoke the method 'GetWTaxTypeCodeList' on this service.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WTaxTypeCodeService_GetWTaxTypeCodeList
      ```

## Entities:

Entities represent the individual instances of objects (such as BusinessPartners and Orders).
An entity type defines the category to which an entity belongs.
Entity properties describe some aspects of the entity. A key must be supplied for one entity type to uniquely identify each instance of the entity type.


Basically, almost all entities support POST/GET/PATCH/DELETE operations, except for some special entities due to the special business logic.
Besides, as Service Layer is based on OData protocol, OData query can be applied to both collection of entities and single entity via the HTTP method GET, but differs in the aspect of query options.



- - ### GET Entities





        #### Query Options on entities





        |     |     |
        | --- | --- |
        | $filter | Restrict the set of business objects returned. |
        | $orderby | Specify the order in which business objects are returned from the service. |
        | $select | Restrict the service to return only the properties requested by the client. |
        | $skip | Specify that the result excludes the first n entities. |
        | $top | Specify that only the first n records should be returned. |

- - ### GET Entity(id)





        #### Query Options on single entity





        |     |     |
        | --- | --- |
        | $select | Restrict the service to return only the properties requested by the client. |


- ## AccountCategory



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AccountCategory'.


  - ### GET AccountCategory(id)





      Retrieve all or some selected properties from an instance of 'AccountCategory' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccountCategory(1)


      GET https://localhost:50000/b1s/v2/AccountCategory(1)?$select=CategoryCode,CategoryName,CategorySource
      ```

  - ### GET AccountCategory





      Retrieve a collection of 'AccountCategory' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccountCategory


      GET https://localhost:50000/b1s/v2/AccountCategory?$select=CategoryCode,CategoryName,CategorySource&$filter=CategoryCode ge 123 &$orderby=CategoryCode&$top=10&$skip=1
      ```

  - ### POST AccountCategory





      Create an instance of 'AccountCategory' with the given payload of type 'AccountCategory' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AccountCategory

      {
          "CategoryCode": 1,
          "CategoryName": "test1"
      }
      ```

  - ### PATCH AccountCategory(id)





      Update an instance of 'AccountCategory' with the given payload of type 'AccountCategory' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AccountCategory(1)

      {
          "CategoryCode": 1,
          "CategoryName": "test123"
      }
      ```

  - ### DELETE AccountCategory(id)





      Delete an instance of 'AccountCategory' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AccountCategory(1)
      ```

- ## AccountSegmentationCategories



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AccountSegmentationCategories'. It represents the categories under each of the account segments.


  - ### GET AccountSegmentationCategories(id)





      Retrieve all or some selected properties from an instance of 'AccountSegmentationCategories' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccountSegmentationCategories(SegmentID=123,Code='abc')


      GET https://localhost:50000/b1s/v2/AccountSegmentationCategories(SegmentID=123,Code='abc')?$select=SegmentID,Code,Name
      ```

  - ### GET AccountSegmentationCategories





      Retrieve a collection of 'AccountSegmentationCategories' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccountSegmentationCategories


      GET https://localhost:50000/b1s/v2/AccountSegmentationCategories?$select=SegmentID,Code,Name&$filter=SegmentID ge 123 and startswith(Code, 'a') &$orderby=SegmentID,Code&$top=10&$skip=1
      ```

  - ### POST AccountSegmentationCategories





      Create an instance of 'AccountSegmentationCategories' with the given payload of type 'AccountSegmentationCategory' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AccountSegmentationCategories

      {
          "Code": "50",
          "Name": "Sales Department",
          "SegmentID": "3",
          "ShortName": "SD"
      }
      ```

  - ### PATCH AccountSegmentationCategories(id)





      Update an instance of 'AccountSegmentationCategories' with the given payload of type 'AccountSegmentationCategory' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AccountSegmentationCategories(SegmentID=3,Code='50')

      {
          "Name": "General Administration"
      }
      ```

  - ### DELETE AccountSegmentationCategories(id)





      Delete an instance of 'AccountSegmentationCategories' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AccountSegmentationCategories(SegmentID=3,Code='50')
      ```

- ## AccountSegmentations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AccountSegmentations'.


  - ### GET AccountSegmentations(id)





      Retrieve all or some selected properties from an instance of 'AccountSegmentations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccountSegmentations(123)


      GET https://localhost:50000/b1s/v2/AccountSegmentations(123)?$select=Numerator,Name,Size
      ```

  - ### GET AccountSegmentations





      Retrieve a collection of 'AccountSegmentations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccountSegmentations


      GET https://localhost:50000/b1s/v2/AccountSegmentations?$select=Numerator,Name,Size&$filter=Numerator ge 123 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST AccountSegmentations





      Create an instance of 'AccountSegmentations' with the given payload of type 'AccountSegmentation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AccountSegmentations

      {
          "AccountSegmentationsCategories": [\
              {\
                  "Code": "50",\
                  "Name": "Sales Department",\
                  "SegmentID": "3",\
                  "ShortName": "SD"\
              }\
          ],
          "Name": "Division2",
          "Size": 2,
          "Type": "ast_Alphanumeric"
      }
      ```

  - ### PATCH AccountSegmentations(id)





      Update an instance of 'AccountSegmentations' with the given payload of type 'AccountSegmentation' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AccountSegmentations(123)

      {
          "Name": "Division3"
      }
      ```

  - ### DELETE AccountSegmentations(id)





      Delete an instance of 'AccountSegmentations' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AccountSegmentations(123)
      ```

- ## AccrualTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AccrualTypes'.


  - ### GET AccrualTypes(id)





      Retrieve all or some selected properties from an instance of 'AccrualTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccrualTypes('Accrual1')


      GET https://localhost:50000/b1s/v2/AccrualTypes('Accrual1')?$select=Code,Name,PostingAccount
      ```

  - ### GET AccrualTypes





      Retrieve a collection of 'AccrualTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AccrualTypes


      GET https://localhost:50000/b1s/v2/AccrualTypes?$select=Code,Name,PostingAccount&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST AccrualTypes





      Create an instance of 'AccrualTypes' with the given payload of type 'AccrualType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AccrualTypes

      {
          "CalculationAccount": "2110",
          "Code": "Accrual1",
          "InterimAccount": "2120",
          "Name": "Accrual1",
          "PostingAccount": "2107"
      }
      ```

  - ### PATCH AccrualTypes(id)





      Update an instance of 'AccrualTypes' with the given payload of type 'AccrualType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AccrualTypes('Accrual1')

      {
          "PostingAccount": "2140"
      }
      ```

  - ### DELETE AccrualTypes(id)





      Delete an instance of 'AccrualTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AccrualTypes('Accrual1')
      ```

- ## Activities



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Activities'.


  - ### GET Activities(id)





      Retrieve all or some selected properties from an instance of 'Activities' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Activities(2)


      GET https://localhost:50000/b1s/v2/Activities(2)?$select=ActivityCode,CardCode,Notes
      ```

  - ### GET Activities





      Retrieve a collection of 'Activities' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Activities


      GET https://localhost:50000/b1s/v2/Activities?$select=ActivityCode,CardCode,Notes&$filter=ActivityCode ge 2 &$orderby=ActivityCode&$top=10&$skip=1
      ```

  - ### POST Activities





      Create an instance of 'Activities' with the given payload of type 'Activity' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Activities

      {
          "ActivityDate": "2016-08-30",
          "ActivityTime": "08:13:00",
          "CardCode": "C01",
          "DocEntry": "3",
          "DocNum": "1",
          "DocType": "17",
          "Duration": 15,
          "DurationType": "du_Minuts",
          "EndDueDate": "2016-08-30",
          "EndTime": "08:28:00",
          "Reminder": "tYES",
          "ReminderPeriod": 15,
          "ReminderType": "du_Minuts",
          "StartDate": "2016-08-30",
          "StartTime": "08:13:00"
      }
      ```

  - ### PATCH Activities(id)





      Update an instance of 'Activities' with the given payload of type 'Activity' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Activities(2)

      {
          "StartTime": "12:00:00"
      }
      ```

  - ### DELETE Activities(id)





      Delete an instance of 'Activities' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Activities(2)
      ```

- ## ActivityLocations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ActivityLocations'. It represents locations where activities with your business partners take place.


  - ### GET ActivityLocations(id)





      Retrieve all or some selected properties from an instance of 'ActivityLocations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityLocations(1)


      GET https://localhost:50000/b1s/v2/ActivityLocations(1)?$select=Code,Name
      ```

  - ### GET ActivityLocations





      Retrieve a collection of 'ActivityLocations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityLocations


      GET https://localhost:50000/b1s/v2/ActivityLocations?$select=Code,Name&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ActivityLocations





      Create an instance of 'ActivityLocations' with the given payload of type 'ActivityLocation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivityLocations

      {
          "Name": "SH Room1"
      }
      ```

  - ### PATCH ActivityLocations(id)





      Update an instance of 'ActivityLocations' with the given payload of type 'ActivityLocation' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ActivityLocations(1)

      {
          "Name": "SH Room1 updated"
      }
      ```

- ## ActivityRecipientLists



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'ActivityRecipientLists'.



  - ### GET ActivityRecipientLists(id)






      Retrieve all or some selected properties from an instance of 'ActivityRecipientLists' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityRecipientLists(123)


      GET https://localhost:50000/b1s/v2/ActivityRecipientLists(123)?$select=Code,Name,Active
      ```

  - ### GET ActivityRecipientLists






      Retrieve a collection of 'ActivityRecipientLists' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityRecipientLists


      GET https://localhost:50000/b1s/v2/ActivityRecipientLists?$select=Code,Name,Active&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ActivityRecipientLists






      Create an instance of 'ActivityRecipientLists' with the given payload of type 'ActivityRecipientList' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivityRecipientLists

      {
          "Active": "tYES",
          "ActivityRecipientCollection": [\
              {\
                  "LineNumber": 1,\
                  "RecipientCode": "2",\
                  "RecipientType": "rtUser"\
              },\
              {\
                  "LineNumber": 2,\
                  "RecipientCode": "4",\
                  "RecipientType": "rtUser"\
              }\
          ],
          "Code": 1,
          "IsMultiple": "tNO",
          "Name": "RP1"
      }
      ```

  - ### PATCH ActivityRecipientLists(id)






      Update an instance of 'ActivityRecipientLists' with the given payload of type 'ActivityRecipientList' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ActivityRecipientLists(123)

      {}
      ```

  - ### DELETE ActivityRecipientLists(id)






      Delete an instance of 'ActivityRecipientLists' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ActivityRecipientLists(123)
      ```

- ## ActivityStatuses



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'ActivityStatuses'. It is a business object that enables to define statuses for Task type activities in the Business Partners module.



  - ### GET ActivityStatuses(id)





      Retrieve all or some selected properties from an instance of 'ActivityStatuses' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityStatuses(1)


      GET https://localhost:50000/b1s/v2/ActivityStatuses(1)?$select=StatusDescription,StatusId,StatusName
      ```

  - ### GET ActivityStatuses





      Retrieve a collection of 'ActivityStatuses' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityStatuses


      GET https://localhost:50000/b1s/v2/ActivityStatuses?$select=StatusDescription,StatusId,StatusName&$filter=StatusId ge 1 &$orderby=StatusId&$top=10&$skip=1
      ```

  - ### POST ActivityStatuses





      Create an instance of 'ActivityStatuses' with the given payload of type 'ActivityStatus' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivityStatuses

      {
          "StatusDescription": "Task in progress",
          "StatusName": "In Progress"
      }
      ```

  - ### PATCH ActivityStatuses(id)





      Update an instance of 'ActivityStatuses' with the given payload of type 'ActivityStatus' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ActivityStatuses(1)

      {
          "StatusDescription": "Finished"
      }
      ```

  - ### DELETE ActivityStatuses(id)





      Delete an instance of 'ActivityStatuses' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ActivityStatuses(1)
      ```

- ## ActivityTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ActivityTypes'. You may have different activities with your business partners, for example, phone calls and meetings.


  - ### GET ActivityTypes(id)





      Retrieve all or some selected properties from an instance of 'ActivityTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityTypes(123)


      GET https://localhost:50000/b1s/v2/ActivityTypes(123)?$select=Code,Name
      ```

  - ### GET ActivityTypes





      Retrieve a collection of 'ActivityTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ActivityTypes


      GET https://localhost:50000/b1s/v2/ActivityTypes?$select=Code,Name&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ActivityTypes





      Create an instance of 'ActivityTypes' with the given payload of type 'ActivityType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ActivityTypes

      {
          "Name": "Special"
      }
      ```

  - ### PATCH ActivityTypes(id)





      Update an instance of 'ActivityTypes' with the given payload of type 'ActivityType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ActivityTypes(123)

      {
          "Name": "Others"
      }
      ```

  - ### DELETE ActivityTypes(id)





      Delete an instance of 'ActivityTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ActivityTypes(123)
      ```

- ## AdditionalExpenses



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'AdditionalExpenses'. It represents additional expenses for transporting freight or delivering services, such as delivery fees and tax deposits.



  - ### GET AdditionalExpenses(id)





      Retrieve all or some selected properties from an instance of 'AdditionalExpenses' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AdditionalExpenses(123)


      GET https://localhost:50000/b1s/v2/AdditionalExpenses(123)?$select=Name,RevenuesAccount,ExpenseAccount
      ```

  - ### GET AdditionalExpenses





      Retrieve a collection of 'AdditionalExpenses' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AdditionalExpenses


      GET https://localhost:50000/b1s/v2/AdditionalExpenses?$select=Name,RevenuesAccount,ExpenseAccount&$filter=ExpensCode ge 123 &$orderby=ExpensCode&$top=10&$skip=1
      ```

  - ### POST AdditionalExpenses





      Create an instance of 'AdditionalExpenses' with the given payload of type 'AdditionalExpense' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AdditionalExpenses

      {
          "DistributionMethod": "aed_None",
          "ExpenseAccount": "_SYS00000000002",
          "FixedAmountExpenses": "20",
          "FixedAmountRevenues": "10",
          "Name": "road fee",
          "RevenuesAccount": "_SYS00000000082"
      }
      ```

  - ### PATCH AdditionalExpenses(id)





      Update an instance of 'AdditionalExpenses' with the given payload of type 'AdditionalExpense' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AdditionalExpenses(123)

      {
          "DistributionMethod": "aed_Equally"
      }
      ```

  - ### DELETE AdditionalExpenses(id)





      Delete an instance of 'AdditionalExpenses' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AdditionalExpenses(123)
      ```

- ## AlertManagements



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'AlertManagements'.
For each alert, you need to define its priority, the users and documents to which the alert applies, and the conditions that trigger the alert. In addition to activating system alerts, you can also add alerts based on user-defined queries.



  - ### GET AlertManagements(id)





      Retrieve all or some selected properties from an instance of 'AlertManagements' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AlertManagements(123)


      GET https://localhost:50000/b1s/v2/AlertManagements(123)?$select=Code,Name,Type
      ```

  - ### GET AlertManagements





      Retrieve a collection of 'AlertManagements' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AlertManagements


      GET https://localhost:50000/b1s/v2/AlertManagements?$select=Code,Name,Type&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST AlertManagements





      Create an instance of 'AlertManagements' with the given payload of type 'AlertManagement' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlertManagements

      {
          "Active": "tYES",
          "AlertManagementRecipients": [\
              {\
                  "SendInternal": "tYES",\
                  "UserCode": "1"\
              }\
          ],
          "FrequencyInterval": "1",
          "FrequencyType": "atfi_Hours",
          "Name": "task alert",
          "Priority": "atp_Normal",
          "QueryID": "282"
      }
      ```

  - ### PATCH AlertManagements(id)





      Update an instance of 'AlertManagements' with the given payload of type 'AlertManagement' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AlertManagements(123)

      {
          "FrequencyType": "atfi_Weeks"
      }
      ```

  - ### DELETE AlertManagements(id)





      Delete an instance of 'AlertManagements' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AlertManagements(123)
      ```

  - ### POST AlertManagements(id)/GetAlertManagement





      Invoke the method 'GetAlertManagement' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlertManagements(123)/GetAlertManagement
      ```

  - ### POST AlertManagements(id)/GetAlertManagementList





      Invoke the method 'GetAlertManagementList' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlertManagements(123)/GetAlertManagementList
      ```

- ## AlternateCatNum



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AlternateCatNum'. It represents the alternative catalog numbers in the Business Partners module.


  - ### GET AlternateCatNum(id)





      Retrieve all or some selected properties from an instance of 'AlternateCatNum' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AlternateCatNum(ItemCode='item01',CardCode='c001',Substitute='BP01')


      GET https://localhost:50000/b1s/v2/AlternateCatNum(ItemCode='item01',CardCode='c001',Substitute='BP01')?$select=ItemCode,CardCode,Substitute
      ```

  - ### GET AlternateCatNum





      Retrieve a collection of 'AlternateCatNum' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AlternateCatNum


      GET https://localhost:50000/b1s/v2/AlternateCatNum?$select=ItemCode,CardCode,Substitute&$filter=startswith(ItemCode, 'i') and startswith(CardCode, 'c') and startswith(Substitute, 'b') &$orderby=ItemCode,CardCode,Substitute&$top=10&$skip=1
      ```

  - ### POST AlternateCatNum





      Create an instance of 'AlternateCatNum' with the given payload of type 'AlternateCatNum' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AlternateCatNum

      {
          "CardCode": "c001",
          "DisplayBPCatalogNumber": "tNO",
          "ItemCode": "item01",
          "Substitute": "BP01"
      }
      ```

  - ### PATCH AlternateCatNum(id)





      Update an instance of 'AlternateCatNum' with the given payload of type 'AlternateCatNum' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AlternateCatNum(ItemCode='item01',CardCode='c001',Substitute='BP01')

      {
          "DisplayBPCatalogNumber": "tYES"
      }
      ```

  - ### DELETE AlternateCatNum(id)





      Delete an instance of 'AlternateCatNum' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AlternateCatNum(ItemCode='item01',CardCode='c001',Substitute='BP01')
      ```

- ## ApprovalRequests



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ApprovalRequests' and retrieve approval requests for various approval processes.


  - ### GET ApprovalRequests(id)





      Retrieve all or some selected properties from an instance of 'ApprovalRequests' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ApprovalRequests(123)


      GET https://localhost:50000/b1s/v2/ApprovalRequests(123)?$select=Code,ObjectType,IsDraft
      ```

  - ### GET ApprovalRequests





      Retrieve a collection of 'ApprovalRequests' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ApprovalRequests


      GET https://localhost:50000/b1s/v2/ApprovalRequests?$select=Code,ObjectType,IsDraft&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### PATCH ApprovalRequests(id)





      Update an instance of 'ApprovalRequests' with the given payload of type 'ApprovalRequest' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ApprovalRequests(123)

      {
          "ApprovalRequestLines": [\
              {\
                  "StageCode": 3,\
                  "Status": "ardPending",\
                  "UserID": 1\
              }\
          ],
          "CurrentStage": 3,
          "IsDraft": "Y",
          "ObjectEntry": 14,
          "ObjectType": "112",
          "OriginatorID": 38,
          "Remarks": "Please Approve, dear Master",
          "Status": "arsPending"
      }
      ```

- ## ApprovalStages



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ApprovalStages'.


  - ### GET ApprovalStages(id)





      Retrieve all or some selected properties from an instance of 'ApprovalStages' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ApprovalStages(123)


      GET https://localhost:50000/b1s/v2/ApprovalStages(123)?$select=Code,Name,NoOfApproversRequired
      ```

  - ### GET ApprovalStages





      Retrieve a collection of 'ApprovalStages' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ApprovalStages


      GET https://localhost:50000/b1s/v2/ApprovalStages?$select=Code,Name,NoOfApproversRequired&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ApprovalStages





      Create an instance of 'ApprovalStages' with the given payload of type 'ApprovalStage' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalStages

      {
          "ApprovalStageApprovers": [\
              {\
                  "UserID": "1"\
              }\
          ],
          "Name": "stage01",
          "NoOfApproversRequired": "1",
          "Remarks": "Approved by Manager"
      }
      ```

  - ### PATCH ApprovalStages(id)





      Update an instance of 'ApprovalStages' with the given payload of type 'ApprovalStage' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ApprovalStages(123)

      {
          "Remarks": "Approved by Director"
      }
      ```

  - ### DELETE ApprovalStages(id)





      Delete an instance of 'ApprovalStages' with the specified id. However, you are not allowed to remove the stage that is linked to an approval template.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ApprovalStages(123)
      ```

  - ### POST ApprovalStages(id)/GetApprovalStage





      Invoke the method 'GetApprovalStage' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalStages(123)/GetApprovalStage
      ```

  - ### POST ApprovalStages(id)/RemoveApprovalStage





      Invoke the method 'RemoveApprovalStage' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalStages(123)/RemoveApprovalStage
      ```

- ## ApprovalTemplates



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ApprovalTemplates'. Each template specifies an approval procedure, and the users and transactions to which the procedure applies.


  - ### GET ApprovalTemplates(id)





      Retrieve all or some selected properties from an instance of 'ApprovalTemplates' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ApprovalTemplates(123)


      GET https://localhost:50000/b1s/v2/ApprovalTemplates(123)?$select=Code,Name,Remarks
      ```

  - ### GET ApprovalTemplates





      Retrieve a collection of 'ApprovalTemplates' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ApprovalTemplates


      GET https://localhost:50000/b1s/v2/ApprovalTemplates?$select=Code,Name,Remarks&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ApprovalTemplates





      Create an instance of 'ApprovalTemplates' with the given payload of type 'ApprovalTemplate' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalTemplates

      {
          "ApprovalTemplateDocuments": [\
              {\
                  "DocumentType": "atdtDelivery"\
              }\
          ],
          "ApprovalTemplateStages": [\
              {\
                  "ApprovalStageCode": "3",\
                  "SortID": "1"\
              }\
          ],
          "ApprovalTemplateUsers": [\
              {\
                  "UserID": "1"\
              }\
          ],
          "Name": "ShipDocTemp",
          "Remarks": "Delivery approval"
      }
      ```

  - ### PATCH ApprovalTemplates(id)





      Update an instance of 'ApprovalTemplates' with the given payload of type 'ApprovalTemplate' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ApprovalTemplates(123)

      {
          "Remarks": "Shipping"
      }
      ```

  - ### DELETE ApprovalTemplates(id)





      Delete an instance of 'ApprovalTemplates' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ApprovalTemplates(123)
      ```

  - ### POST ApprovalTemplates(id)/GetApprovalTemplate





      Invoke the method 'GetApprovalTemplate' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalTemplates(123)/GetApprovalTemplate
      ```

  - ### POST ApprovalTemplates(id)/RemoveApprovalTemplate





      Invoke the method 'RemoveApprovalTemplate' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ApprovalTemplates(123)/RemoveApprovalTemplate
      ```

- ## AssetCapitalization



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetCapitalization'.


  - ### GET AssetCapitalization(id)





      Retrieve all or some selected properties from an instance of 'AssetCapitalization' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetCapitalization(2)


      GET https://localhost:50000/b1s/v2/AssetCapitalization(2)?$select=DocEntry,DocNum,Series
      ```

  - ### GET AssetCapitalization





      Retrieve a collection of 'AssetCapitalization' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetCapitalization


      GET https://localhost:50000/b1s/v2/AssetCapitalization?$select=DocEntry,DocNum,Series&$filter=DocEntry ge 2 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST AssetCapitalization





      Create an instance of 'AssetCapitalization' with the given payload of type 'AssetDocument' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetCapitalization

      {
          "AssetDocumentLineCollection": [\
              {\
                  "AssetNumber": "FA1",\
                  "Quantity": 1,\
                  "TotalLC": 1000\
              }\
          ],
          "AssetValueDate": "2016-08-29",
          "DocumentDate": "2016-08-29",
          "PostingDate": "2016-08-29"
      }
      ```

  - ### PATCH AssetCapitalization(id)





      Update an instance of 'AssetCapitalization' with the given payload of type 'AssetDocument' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetCapitalization(2)

      {
          "AssetDocumentLineCollection": [\
              {\
                  "LineNumber": 1,\
                  "Remarks": "Remark is 0"\
              }\
          ]
      }
      ```

- ## AssetCapitalizationCreditMemo



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetCapitalizationCreditMemo'.


  - ### GET AssetCapitalizationCreditMemo(id)





      Retrieve all or some selected properties from an instance of 'AssetCapitalizationCreditMemo' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemo(1)


      GET https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemo(1)?$select=DocEntry,DocNum,Series
      ```

  - ### GET AssetCapitalizationCreditMemo





      Retrieve a collection of 'AssetCapitalizationCreditMemo' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemo


      GET https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemo?$select=DocEntry,DocNum,Series&$filter=DocEntry ge 1 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST AssetCapitalizationCreditMemo





      Create an instance of 'AssetCapitalizationCreditMemo' with the given payload of type 'AssetDocument' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemo

      {
          "AssetDocumentLineCollection": [\
              {\
                  "AssetNumber": "FA1",\
                  "Quantity": 1,\
                  "TotalLC": 1000\
              }\
          ],
          "AssetValueDate": "2016-08-29",
          "DocumentDate": "2016-08-29",
          "PostingDate": "2016-08-29"
      }
      ```

  - ### PATCH AssetCapitalizationCreditMemo(id)





      Update an instance of 'AssetCapitalizationCreditMemo' with the given payload of type 'AssetDocument' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetCapitalizationCreditMemo(1)

      {
          "AssetDocumentLineCollection": [\
              {\
                  "LineNumber": 1,\
                  "Remarks": "Remark is 0"\
              }\
          ]
      }
      ```

- ## AssetClasses



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetClasses'.


  - ### GET AssetClasses(id)





      Retrieve all or some selected properties from an instance of 'AssetClasses' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetClasses('TEST')


      GET https://localhost:50000/b1s/v2/AssetClasses('TEST')?$select=Code,Description,AssetType
      ```

  - ### GET AssetClasses





      Retrieve a collection of 'AssetClasses' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetClasses


      GET https://localhost:50000/b1s/v2/AssetClasses?$select=Code,Description,AssetType&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST AssetClasses





      Create an instance of 'AssetClasses' with the given payload of type 'AssetClass' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetClasses

      {
          "AssetClassCollection": [\
              {\
                  "AccountDetermination": "1001",\
                  "ActiveStatus": "tYES",\
                  "Code": "TEST",\
                  "DepreciationAreaID": "100",\
                  "DepreciationTypeID": "LINP",\
                  "LineNumber": 0,\
                  "UseLife": 36\
              },\
              {\
                  "AccountDetermination": null,\
                  "ActiveStatus": "tYES",\
                  "Code": "TEST",\
                  "DepreciationAreaID": "300",\
                  "DepreciationTypeID": "LINP",\
                  "LineNumber": 1,\
                  "UseLife": 36\
              }\
          ],
          "AssetType": "atAssetTypeGeneral",
          "Code": "TEST",
          "Description": "test AssetClasses"
      }
      ```

  - ### PATCH AssetClasses(id)





      Update an instance of 'AssetClasses' with the given payload of type 'AssetClass' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetClasses('TEST')

      {
          "AssetType": "atAssetTypeLowValueAsset",
          "Description": "test AssetClasses",
          "ValueLimitFrom": "600",
          "ValueLimitTo": "2000"
      }
      ```

  - ### DELETE AssetClasses(id)





      Delete an instance of 'AssetClasses' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AssetClasses('TEST')
      ```

- ## AssetDepreciationGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetDepreciationGroups'.


  - ### GET AssetDepreciationGroups(id)





      Retrieve all or some selected properties from an instance of 'AssetDepreciationGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetDepreciationGroups('ADG')


      GET https://localhost:50000/b1s/v2/AssetDepreciationGroups('ADG')?$select=Code,Description,Group
      ```

  - ### GET AssetDepreciationGroups





      Retrieve a collection of 'AssetDepreciationGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetDepreciationGroups


      GET https://localhost:50000/b1s/v2/AssetDepreciationGroups?$select=Code,Description,Group&$filter=startswith(Code, 'ADG') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST AssetDepreciationGroups





      Create an instance of 'AssetDepreciationGroups' with the given payload of type 'AssetDepreciationGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetDepreciationGroups

      {
          "Code": "ADG",
          "Description": "AssetDepreciationGroups",
          "Group": "Group1"
      }
      ```

  - ### PATCH AssetDepreciationGroups(id)





      Update an instance of 'AssetDepreciationGroups' with the given payload of type 'AssetDepreciationGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetDepreciationGroups('ADG')

      {
          "Description": "test",
          "Group": "Group123"
      }
      ```

  - ### DELETE AssetDepreciationGroups(id)





      Delete an instance of 'AssetDepreciationGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AssetDepreciationGroups('ADG')
      ```

- ## AssetGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetGroups'.


  - ### GET AssetGroups(id)





      Retrieve all or some selected properties from an instance of 'AssetGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetGroups('AG')


      GET https://localhost:50000/b1s/v2/AssetGroups('AG')?$select=Code,Description
      ```

  - ### GET AssetGroups





      Retrieve a collection of 'AssetGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetGroups


      GET https://localhost:50000/b1s/v2/AssetGroups?$select=Code,Description&$filter=startswith(Code, 'AG') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST AssetGroups





      Create an instance of 'AssetGroups' with the given payload of type 'AssetGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetGroups

      {
          "Code": "AG",
          "Description": "AssetGroups"
      }
      ```

  - ### PATCH AssetGroups(id)





      Update an instance of 'AssetGroups' with the given payload of type 'AssetGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetGroups('AG')

      {
          "Description": "test1"
      }
      ```

  - ### DELETE AssetGroups(id)





      Delete an instance of 'AssetGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AssetGroups('AG')
      ```

- ## AssetManualDepreciation



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetManualDepreciation'.


  - ### GET AssetManualDepreciation(id)





      Retrieve all or some selected properties from an instance of 'AssetManualDepreciation' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetManualDepreciation(2)


      GET https://localhost:50000/b1s/v2/AssetManualDepreciation(2)select=DocEntry,DocNum,Series
      ```

  - ### GET AssetManualDepreciation





      Retrieve a collection of 'AssetManualDepreciation' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetManualDepreciation


      GET https://localhost:50000/b1s/v2/AssetManualDepreciation?$select=DocEntry,DocNum,Series&$filter=DocEntry ge 2 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST AssetManualDepreciation





      Create an instance of 'AssetManualDepreciation' with the given payload of type 'AssetDocument' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetManualDepreciation

      {
          "AssetDocumentLineCollection": [\
              {\
                  "AssetNumber": "FA1",\
                  "GLAccount": null,\
                  "Quantity": 0,\
                  "Remarks": "test1",\
                  "TotalFC": 0,\
                  "TotalLC": 100,\
                  "TotalSC": 100\
              }\
          ],
          "AssetValueDate": "2016-08-31",
          "DepreciationArea": "*",
          "DocumentDate": "2016-08-31",
          "DocumentTotal": 100,
          "DocumentType": "adtUnplannedDepreciation",
          "PostingDate": "2016-08-31",
          "SummerizeByDistributionRules": "tYES",
          "SummerizeByProjects": "tYES"
      }
      ```

  - ### PATCH AssetManualDepreciation(id)





      Update an instance of 'AssetManualDepreciation' with the given payload of type 'AssetDocument' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetManualDepreciation(2)

      {
          "AssetDocumentLineCollection": [\
              {\
                  "LineNumber": 1,\
                  "Remarks": "123"\
              }\
          ]
      }
      ```

- ## AssetRetirement



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetRetirement'.


  - ### GET AssetRetirement(id)





      Retrieve all or some selected properties from an instance of 'AssetRetirement' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetRetirement(9)


      GET https://localhost:50000/b1s/v2/AssetRetirement(9)?$select=DocEntry,DocNum,Series
      ```

  - ### GET AssetRetirement





      Retrieve a collection of 'AssetRetirement' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetRetirement


      GET https://localhost:50000/b1s/v2/AssetRetirement?$select=DocEntry,DocNum,Series&$filter=DocEntry ge 9 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST AssetRetirement





      Create an instance of 'AssetRetirement' with the given payload of type 'AssetDocument' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetRetirement

      {
          "AssetDocumentLineCollection": [\
              {\
                  "AssetNumber": "FA1",\
                  "Quantity": 1,\
                  "TotalLC": 1000\
              }\
          ],
          "AssetValueDate": "2016-08-29",
          "DocumentDate": "2016-08-29",
          "PostingDate": "2016-08-29"
      }
      ```

  - ### PATCH AssetRetirement(id)





      Update an instance of 'AssetRetirement' with the given payload of type 'AssetDocument' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetRetirement(9)

      {
          "AssetDocumentLineCollection": [\
              {\
                  "LineNumber": 1,\
                  "Remarks": "Remark is 0"\
              }\
          ]
      }
      ```

- ## AssetTransfer



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AssetTransfer'.


  - ### GET AssetTransfer(id)





      Retrieve all or some selected properties from an instance of 'AssetTransfer' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetTransfer(2)


      GET https://localhost:50000/b1s/v2/AssetTransfer(2)?$select=DocEntry,DocNum,Series
      ```

  - ### GET AssetTransfer





      Retrieve a collection of 'AssetTransfer' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AssetTransfer


      GET https://localhost:50000/b1s/v2/AssetTransfer?$select=DocEntry,DocNum,Series&$filter=DocEntry ge 2 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST AssetTransfer





      Create an instance of 'AssetTransfer' with the given payload of type 'AssetDocument' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AssetTransfer

      {
          "AssetDocumentLineCollection": [\
              {\
                  "AssetNumber": "FA4",\
                  "NewAssetNumber": "FA3"\
              }\
          ],
          "AssetValueDate": "2017-01-01",
          "DepreciationArea": "*",
          "DocumentDate": "2017-01-01",
          "DocumentType": "adtAssetTransfer",
          "PostingDate": "2017-01-01"
      }
      ```

  - ### PATCH AssetTransfer(id)





      Update an instance of 'AssetTransfer' with the given payload of type 'AssetDocument' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AssetTransfer(2)

      {
          "AssetDocumentLineCollection": [\
              {\
                  "LineNumber": 1,\
                  "Remarks": "Remark is 0"\
              }\
          ]
      }
      ```

- ## Attachments2



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Attachments2'.


  - ### GET Attachments2(id)





      Retrieve all or some selected properties from an instance of 'Attachments2' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Attachments2(123)


      GET https://localhost:50000/b1s/v2/Attachments2(123)?$select=AbsoluteEntry,Attachments2_Lines
      ```

  - ### GET Attachments2





      Retrieve a collection of 'Attachments2' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Attachments2


      GET https://localhost:50000/b1s/v2/Attachments2?$select=AbsoluteEntry,Attachments2_Lines&$filter=AbsoluteEntry ge 123 &$orderby=AbsoluteEntry&$top=10&$skip=1
      ```

  - ### POST Attachments2





      Create an instance of 'Attachments2' with the given payload of type 'Attachments2' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Attachments2

      {
          "Attachments2_Lines": [\
              {\
                  "FileExtension": "so",\
                  "FileName": "mod_negotiation",\
                  "SourcePath": "/usr/sap/SAPBusinessOne/ServiceLayer/modules",\
                  "UserID": "1"\
              }\
          ]
      }
      ```

  - ### PATCH Attachments2(id)





      Update an instance of 'Attachments2' with the given payload of type 'Attachments2' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Attachments2(123)

      {
          "Attachments2_Lines": [\
              {\
                  "FileExtension": "so",\
                  "FileName": "mod_negotiation",\
                  "SourcePath": "/usr/sap/SAPBusinessOne/ServiceLayer/modules",\
                  "UserID": "1"\
              },\
              {\
                  "FileExtension": "so",\
                  "FileName": "mod_negotiation2",\
                  "SourcePath": "/usr/sap/SAPBusinessOne/ServiceLayer/modules",\
                  "UserID": "1"\
              }\
          ]
      }
      ```

  - ### DELETE Attachments2(id)





      Delete an instance of 'Attachments2' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Attachments2(123)
      ```

- ## AttributeGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'AttributeGroups'.


  - ### GET AttributeGroups(id)





      Retrieve all or some selected properties from an instance of 'AttributeGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AttributeGroups(1)


      GET https://localhost:50000/b1s/v2/AttributeGroups(1)?$select=Code,Name,Locked
      ```

  - ### GET AttributeGroups





      Retrieve a collection of 'AttributeGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/AttributeGroups


      GET https://localhost:50000/b1s/v2/AttributeGroups?$select=Code,Name,Locked&$filter=Code ge 1 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST AttributeGroups





      Create an instance of 'AttributeGroups' with the given payload of type 'AttributeGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/AttributeGroups

      {
          "AttributeGroupCollection": [\
              {\
                  "AttributeID": 1,\
                  "AttributeName": "test 1",\
                  "DefaultValue": "5"\
              },\
              {\
                  "AttributeID": 2,\
                  "AttributeName": "test 2",\
                  "DefaultValue": "6"\
              }\
          ],
          "Code": 1,
          "Name": "test Attribute"
      }
      ```

  - ### PATCH AttributeGroups(id)





      Update an instance of 'AttributeGroups' with the given payload of type 'AttributeGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/AttributeGroups(1)

      {
          "AttributeGroupCollection": [\
              {\
                  "AttributeID": 1,\
                  "AttributeName": "test 123",\
                  "DefaultValue": "123",\
                  "SortNumber": 1\
              }\
          ]
      }
      ```

  - ### DELETE AttributeGroups(id)





      Delete an instance of 'AttributeGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/AttributeGroups(1)
      ```

- ## B1Sessions



  - Show/Hide

  - List Operations

  - Expand Operations


This entity is just used to enable Service Layer to be able to work with WCF. Currently, it has no practical usage and does not support CURD.


- ## BankChargesAllocationCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BankChargesAllocationCodes'.


  - ### GET BankChargesAllocationCodes(id)





      Retrieve all or some selected properties from an instance of 'BankChargesAllocationCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BankChargesAllocationCodes('001')


      GET https://localhost:50000/b1s/v2/BankChargesAllocationCodes('001')?$select=Code,Description
      ```

  - ### GET BankChargesAllocationCodes





      Retrieve a collection of 'BankChargesAllocationCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BankChargesAllocationCodes


      GET https://localhost:50000/b1s/v2/BankChargesAllocationCodes?$select=Code,Description&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST BankChargesAllocationCodes





      Create an instance of 'BankChargesAllocationCodes' with the given payload of type 'BankChargesAllocationCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BankChargesAllocationCodes

      {
          "Code": "001",
          "Description": "bank charge allocation 001"
      }
      ```

  - ### PATCH BankChargesAllocationCodes(id)





      Update an instance of 'BankChargesAllocationCodes' with the given payload of type 'BankChargesAllocationCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BankChargesAllocationCodes('001')

      {
          "Description": "updated by Service Layer"
      }
      ```

  - ### DELETE BankChargesAllocationCodes(id)





      Delete an instance of 'BankChargesAllocationCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BankChargesAllocationCodes('001')
      ```

  - ### POST BankChargesAllocationCodes(id)/SetDefaultBankChargesAllocationCode





      Invoke the method 'SetDefaultBankChargesAllocationCode' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BankChargesAllocationCodes('001')/SetDefaultBankChargesAllocationCode
      ```

- ## BankPages



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BankPages'. It represents external bank statements in the Banking module.


  - ### GET BankPages(id)





      Retrieve all or some selected properties from an instance of 'BankPages' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BankPages(AccountCode='abc',Sequence=123)


      GET https://localhost:50000/b1s/v2/BankPages(AccountCode='abc',Sequence=123)?$select=AccountCode,Sequence,AccountName
      ```

  - ### GET BankPages





      Retrieve a collection of 'BankPages' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BankPages


      GET https://localhost:50000/b1s/v2/BankPages?$select=AccountCode,Sequence,AccountName&$filter=startswith(AccountCode, 'a') and Sequence ge 123 &$orderby=AccountCode,Sequence&$top=10&$skip=1
      ```

  - ### POST BankPages





      Create an instance of 'BankPages' with the given payload of type 'BankPage' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BankPages

      {
          "AccountCode": "_SYS00000000001",
          "CardCode": "c001",
          "CreditAmount": "111",
          "DocNumberType": "bpdt_DocNum",
          "PaymentReference": "first pay"
      }
      ```

  - ### PATCH BankPages(id)





      Update an instance of 'BankPages' with the given payload of type 'BankPage' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BankPages(AccountCode='abc',Sequence=123)

      {
          "PaymentReference": "Pay reference 01"
      }
      ```

  - ### DELETE BankPages(id)





      Delete an instance of 'BankPages' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BankPages(AccountCode='abc',Sequence=123)
      ```

- ## Banks



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Banks'.


  - ### GET Banks(id)





      Retrieve all or some selected properties from an instance of 'Banks' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Banks(123)


      GET https://localhost:50000/b1s/v2/Banks(123)?$select=BankCode,BankName,AccountforOutgoingChecks
      ```

  - ### GET Banks





      Retrieve a collection of 'Banks' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Banks


      GET https://localhost:50000/b1s/v2/Banks?$select=BankCode,BankName,AccountforOutgoingChecks&$filter=AbsoluteEntry ge 123 &$orderby=AbsoluteEntry&$top=10&$skip=1
      ```

  - ### POST Banks





      Create an instance of 'Banks' with the given payload of type 'Bank' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Banks

      {
          "BankCode": "b001",
          "BankName": "US National Bank",
          "CountryCode": "US",
          "SwiftNo": "123456789"
      }
      ```

  - ### PATCH Banks(id)





      Update an instance of 'Banks' with the given payload of type 'Bank' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Banks(123)

      {
          "BankName": "US Bank"
      }
      ```

  - ### DELETE Banks(id)





      Delete an instance of 'Banks' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Banks(123)
      ```

- ## BankStatements



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BankStatements'.


  - ### GET BankStatements(id)





      Retrieve all or some selected properties from an instance of 'BankStatements' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BankStatements(2)


      GET https://localhost:50000/b1s/v2/BankStatements(2)?$select=InternalNumber,BankAccountKey,StatementNumber
      ```

  - ### GET BankStatements





      Retrieve a collection of 'BankStatements' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BankStatements


      GET https://localhost:50000/b1s/v2/BankStatements?$select=InternalNumber,BankAccountKey,StatementNumber&$filter=InternalNumber ge 2 &$orderby=InternalNumber&$top=10&$skip=1
      ```

  - ### POST BankStatements





      Create an instance of 'BankStatements' with the given payload of type 'BankStatement' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BankStatements

      {
          "BankAccountKey ": 1,
          "BankStatementRows": [\
              {\
                  "ExternalCode": "E1"\
              }\
          ],
          "MultiplePayments": [\
              {\
                  "AmountFC": 20,\
                  "IsDebit": "tYES"\
              }\
          ]
      }
      ```

  - ### PATCH BankStatements(id)





      Update an instance of 'BankStatements' with the given payload of type 'BankStatement' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BankStatements(2)

      {
          "Currency": "USD"
      }
      ```

  - ### DELETE BankStatements(id)





      Delete an instance of 'BankStatements' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BankStatements(2)
      ```

- ## BarCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BarCodes'.


  - ### GET BarCodes(id)





      Retrieve all or some selected properties from an instance of 'BarCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BarCodes(123)


      GET https://localhost:50000/b1s/v2/BarCodes(123)?$select=AbsEntry,ItemNo,UoMEntry
      ```

  - ### GET BarCodes





      Retrieve a collection of 'BarCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BarCodes


      GET https://localhost:50000/b1s/v2/BarCodes?$select=AbsEntry,ItemNo,UoMEntry&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST BarCodes





      Create an instance of 'BarCodes' with the given payload of type 'BarCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BarCodes

      {
          "AbsEntry": 1,
          "Barcode": "1000001",
          "FreeText": "01",
          "ItemNo": "I001",
          "UoMEntry": -1
      }
      ```

  - ### PATCH BarCodes(id)





      Update an instance of 'BarCodes' with the given payload of type 'BarCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BarCodes(123)

      {
          "Barcode": "500001"
      }
      ```

  - ### DELETE BarCodes(id)





      Delete an instance of 'BarCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BarCodes(123)
      ```

- ## BatchNumberDetails



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BatchNumberDetails'.


  - ### GET BatchNumberDetails(id)





      Retrieve all or some selected properties from an instance of 'BatchNumberDetails' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BatchNumberDetails(123)


      GET https://localhost:50000/b1s/v2/BatchNumberDetails(123)?$select=DocEntry,ItemCode,ItemDescription
      ```

  - ### GET BatchNumberDetails





      Retrieve a collection of 'BatchNumberDetails' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BatchNumberDetails


      GET https://localhost:50000/b1s/v2/BatchNumberDetails?$select=DocEntry,ItemCode,ItemDescription&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### PATCH BatchNumberDetails(id)





      Update an instance of 'BatchNumberDetails' with the given payload of type 'BatchNumberDetail' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BatchNumberDetails(123)

      {
          "Status": "bdsStatus_Locked"
      }
      ```

- ## BEMReplicationPeriods



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BEMReplicationPeriods'.


  - ### GET BEMReplicationPeriods(id)





      Retrieve all or some selected properties from an instance of 'BEMReplicationPeriods' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BEMReplicationPeriods(1)


      GET https://localhost:50000/b1s/v2/BEMReplicationPeriods(1)?$select=ScopeKey,ScopeName,Periodic,StartDate,Status,UpdateDate
      ```

  - ### GET BEMReplicationPeriods





      Retrieve a collection of 'BEMReplicationPeriods' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BEMReplicationPeriods


      GET https://localhost:50000/b1s/v2/BEMReplicationPeriods?$select=ScopeName,StartDate,Status&$filter=startswith(ScopeName,'a')&$orderby=StartDate&$top=10&$skip=1
      ```

  - ### POST BEMReplicationPeriods





      Create an instance of 'BEMReplicationPeriods' with the given payload of type 'BEMReplicationPeriod' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BEMReplicationPeriods

      {
          "Periodic": "bemPeriodic_Month",
          "ScopeKey": "f053fa97-66cd-407e-8a85-e8a8040ef65e",
          "ScopeName": "BEM Scope 1",
          "StartDate": "2022-01-01",
          "Status": "bemStatus_New"
      }
      ```

  - ### PATCH BEMReplicationPeriods(id)





      Update an instance of 'BEMReplicationPeriods' with the given payload of type 'BEMReplicationPeriod' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BEMReplicationPeriods(1)

      {
          "Status": "bemStatus_InProcess",
          "UpdateDate": "2022-02-01"
      }
      ```

- ## BillOfExchangeTransactions



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BillOfExchangeTransactions'.


  - ### GET BillOfExchangeTransactions(id)





      Retrieve all or some selected properties from an instance of 'BillOfExchangeTransactions' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BillOfExchangeTransactions(123)


      GET https://localhost:50000/b1s/v2/BillOfExchangeTransactions(123)?$select=StatusFrom,StatusTo,TransactionDate
      ```

  - ### GET BillOfExchangeTransactions





      Retrieve a collection of 'BillOfExchangeTransactions' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BillOfExchangeTransactions


      GET https://localhost:50000/b1s/v2/BillOfExchangeTransactions?$select=StatusFrom,StatusTo,TransactionDate&$filter=BOETransactionkey ge 123 &$orderby=BOETransactionkey&$top=10&$skip=1
      ```

  - ### POST BillOfExchangeTransactions





      Create an instance of 'BillOfExchangeTransactions' with the given payload of type 'BillOfExchangeTransactions' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BillOfExchangeTransactions

      {
          "BillOfExchangeTransactionLines": [\
              {\
                  "BillOfExchangeDueDate": "2014-12-10",\
                  "BillOfExchangeNo": 1,\
                  "BillOfExchangeType": "bobt_Outgoing"\
              }\
          ],
          "IsBoeReconciled": "tNO",
          "StatusFrom": "btfs_Generated",
          "StatusTo": "btts_Paid"
      }
      ```

- ## BinLocationAttributes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BinLocationAttributes'.


  - ### GET BinLocationAttributes(id)





      Retrieve all or some selected properties from an instance of 'BinLocationAttributes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BinLocationAttributes(123)


      GET https://localhost:50000/b1s/v2/BinLocationAttributes(123)?$select=Attribute,Code,AbsEntry
      ```

  - ### GET BinLocationAttributes





      Retrieve a collection of 'BinLocationAttributes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BinLocationAttributes


      GET https://localhost:50000/b1s/v2/BinLocationAttributes?$select=Attribute,Code,AbsEntry&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST BinLocationAttributes





      Create an instance of 'BinLocationAttributes' with the given payload of type 'BinLocationAttribute' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BinLocationAttributes

      {
          "AbsEntry": 3,
          "Attribute": 5,
          "Code": "BinAttr03"
      }
      ```

  - ### PATCH BinLocationAttributes(id)





      Update an instance of 'BinLocationAttributes' with the given payload of type 'BinLocationAttribute' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BinLocationAttributes(123)

      {
          "Code": "BinAttr0212"
      }
      ```

  - ### DELETE BinLocationAttributes(id)





      Delete an instance of 'BinLocationAttributes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BinLocationAttributes(123)
      ```

- ## BinLocationFields



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BinLocationFields'.


  - ### GET BinLocationFields(id)





      Retrieve all or some selected properties from an instance of 'BinLocationFields' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BinLocationFields(123)


      GET https://localhost:50000/b1s/v2/BinLocationFields(123)?$select=AbsEntry,FieldType,FieldNumber
      ```

  - ### GET BinLocationFields





      Retrieve a collection of 'BinLocationFields' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BinLocationFields


      GET https://localhost:50000/b1s/v2/BinLocationFields?$select=AbsEntry,FieldType,FieldNumber&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### PATCH BinLocationFields(id)





      Update an instance of 'BinLocationFields' with the given payload of type 'BinLocationField' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BinLocationFields(123)

      {
          "DefaultFieldName": "default_field"
      }
      ```

- ## BinLocations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BinLocations'.


  - ### GET BinLocations(id)





      Retrieve all or some selected properties from an instance of 'BinLocations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BinLocations(123)


      GET https://localhost:50000/b1s/v2/BinLocations(123)?$select=AbsEntry,Warehouse,Sublevel1
      ```

  - ### GET BinLocations





      Retrieve a collection of 'BinLocations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BinLocations


      GET https://localhost:50000/b1s/v2/BinLocations?$select=AbsEntry,Warehouse,Sublevel1&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST BinLocations





      Create an instance of 'BinLocations' with the given payload of type 'BinLocation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BinLocations

      {
          "BinCode": "02-PVG",
          "Description": null,
          "Inactive": "tNO",
          "ReceivingBinLocation": "tNO",
          "RestrictedItemType": "briNone",
          "RestrictedUoMType": "bruNone",
          "Sublevel1": "PVG",
          "Warehouse": "02"
      }
      ```

  - ### PATCH BinLocations(id)





      Update an instance of 'BinLocations' with the given payload of type 'BinLocation' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BinLocations(123)

      {
          "Description": "updated from sl"
      }
      ```

  - ### DELETE BinLocations(id)





      Delete an instance of 'BinLocations' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BinLocations(123)
      ```

- ## BlanketAgreements



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BlanketAgreements'.



  - ### GET BlanketAgreements(id)






      Retrieve all or some selected properties from an instance of 'BlanketAgreements' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BlanketAgreements(123)


      GET https://localhost:50000/b1s/v2/BlanketAgreements(123)?$select=AgreementNo,BPCode,BPName
      ```

  - ### GET BlanketAgreements






      Retrieve a collection of 'BlanketAgreements' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BlanketAgreements


      GET https://localhost:50000/b1s/v2/BlanketAgreements?$select=AgreementNo,BPCode,BPName&$filter=AgreementNo ge 123 &$orderby=AgreementNo&$top=10&$skip=1
      ```

  - ### POST BlanketAgreements






      Create an instance of 'BlanketAgreements' with the given payload of type 'BlanketAgreement' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BlanketAgreements

      {
          "AgreementType": "atGeneral",
          "BPCode": "C01",
          "BlanketAgreements_ItemsLines": [\
              {\
                  "ItemNo": "I01",\
                  "PlannedQuantity": 100,\
                  "UnitPrice": 100\
              },\
              {\
                  "ItemNo": "I02",\
                  "PlannedQuantity": 100,\
                  "UnitPrice": 100\
              }\
          ],
          "EndDate": "2016-08-29",
          "Status": "asDraft"
      }
      ```

  - ### PATCH BlanketAgreements(id)






      Update an instance of 'BlanketAgreements' with the given payload of type 'BlanketAgreement' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BlanketAgreements(123)

      {
          "BlanketAgreements_ItemsLines": [\
              {\
                  "ItemNo": "I03",\
                  "PlannedQuantity": 100,\
                  "UnitPrice": 100\
              }\
          ],
          "Description": "Add a new item",
          "EndDate": "2016-12-30",
          "Status": "asApproved"
      }
      ```

  - ### POST BlanketAgreements(id)/CancelBlanketAgreement






      Invoke the method 'CancelBlanketAgreement' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BlanketAgreements(123)/CancelBlanketAgreement
      ```

  - ### POST BlanketAgreements(id)/GetRelatedDocuments






      Invoke the method 'GetRelatedDocuments' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BlanketAgreements(123)/GetRelatedDocuments
      ```

- ## BOEDocumentTypes



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BOEDocumentTypes'.



  - ### GET BOEDocumentTypes(id)






      Retrieve all or some selected properties from an instance of 'BOEDocumentTypes' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BOEDocumentTypes(1)


      GET https://localhost:50000/b1s/v2/BOEDocumentTypes(1)?$select=DocEntry,DocType,DocDescription
      ```

  - ### GET BOEDocumentTypes






      Retrieve a collection of 'BOEDocumentTypes' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BOEDocumentTypes


      GET https://localhost:50000/b1s/v2/BOEDocumentTypes?$select=DocEntry,DocType,DocDescription&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST BOEDocumentTypes






      Create an instance of 'BOEDocumentTypes' with the given payload of type 'BOEDocumentType' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BOEDocumentTypes

      {
          "DocDescription": "testing",
          "DocType": "11"
      }
      ```

  - ### PATCH BOEDocumentTypes(id)






      Update an instance of 'BOEDocumentTypes' with the given payload of type 'BOEDocumentType' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BOEDocumentTypes(1)

      {
          "DocDescription": "testing",
          "DocType": "11"
      }
      ```

  - ### DELETE BOEDocumentTypes(id)






      Delete an instance of 'BOEDocumentTypes' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BOEDocumentTypes(1)
      ```

- ## BOEInstructions



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BOEInstructions'.



  - ### GET BOEInstructions(id)






      Retrieve all or some selected properties from an instance of 'BOEInstructions' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BOEInstructions(1)


      GET https://localhost:50000/b1s/v2/BOEInstructions(1)?$select=InstructionEntry,InstructionCode,InstructionDesc
      ```

  - ### GET BOEInstructions






      Retrieve a collection of 'BOEInstructions' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BOEInstructions


      GET https://localhost:50000/b1s/v2/BOEInstructions?$select=InstructionEntry,InstructionCode,InstructionDesc&$filter=InstructionEntry ge 123 &$orderby=InstructionEntry&$top=10&$skip=1
      ```

  - ### POST BOEInstructions






      Create an instance of 'BOEInstructions' with the given payload of type 'BOEInstruction' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BOEInstructions

      {
          "InstructionCode": "01",
          "InstructionDesc": "01",
          "IsCancelInstruction": "tYES"
      }
      ```

  - ### PATCH BOEInstructions(id)






      Update an instance of 'BOEInstructions' with the given payload of type 'BOEInstruction' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BOEInstructions(1)

      {
          "InstructionCode": "02",
          "InstructionDesc": "02",
          "IsCancelInstruction": "tNO"
      }
      ```

  - ### DELETE BOEInstructions(id)






      Delete an instance of 'BOEInstructions' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BOEInstructions(1)
      ```

- ## BOEPortfolios



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BOEPortfolios'.



  - ### GET BOEPortfolios(id)






      Retrieve all or some selected properties from an instance of 'BOEPortfolios' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BOEPortfolios(123)


      GET https://localhost:50000/b1s/v2/BOEPortfolios(123)?$select=PortfolioEntry,PortfolioID,PortfolioCode
      ```

  - ### GET BOEPortfolios






      Retrieve a collection of 'BOEPortfolios' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BOEPortfolios


      GET https://localhost:50000/b1s/v2/BOEPortfolios?$select=PortfolioEntry,PortfolioID,PortfolioCode&$filter=PortfolioEntry ge 123 &$orderby=PortfolioEntry&$top=10&$skip=1
      ```

  - ### POST BOEPortfolios






      Create an instance of 'BOEPortfolios' with the given payload of type 'BOEPortfolio' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BOEPortfolios

      {
          "PortfolioCode": "01",
          "PortfolioDescription": "01",
          "PortfolioID": "01",
          "PortfolioNum": "01"
      }
      ```

  - ### PATCH BOEPortfolios(id)






      Update an instance of 'BOEPortfolios' with the given payload of type 'BOEPortfolio' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BOEPortfolios(123)

      {
          "PortfolioCode": "02",
          "PortfolioDescription": "02",
          "PortfolioID": "02",
          "PortfolioNum": "02"
      }
      ```

  - ### DELETE BOEPortfolios(id)






      Delete an instance of 'BOEPortfolios' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BOEPortfolios(123)
      ```

- ## BPFiscalRegistryID



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BPFiscalRegistryID'.


  - ### GET BPFiscalRegistryID(id)





      Retrieve all or some selected properties from an instance of 'BPFiscalRegistryID' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BPFiscalRegistryID(123)


      GET https://localhost:50000/b1s/v2/BPFiscalRegistryID(123)?$select=Numerator,CNAECode,Description
      ```

  - ### GET BPFiscalRegistryID





      Retrieve a collection of 'BPFiscalRegistryID' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BPFiscalRegistryID


      GET https://localhost:50000/b1s/v2/BPFiscalRegistryID?$select=Numerator,CNAECode,Description&$filter=Numerator ge 123 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST BPFiscalRegistryID





      Create an instance of 'BPFiscalRegistryID' with the given payload of type 'BPFiscalRegistryID' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BPFiscalRegistryID

      {
          "CNAECode": "0330",
          "Description": "CNAE codes"
      }
      ```

  - ### PATCH BPFiscalRegistryID(id)





      Update an instance of 'BPFiscalRegistryID' with the given payload of type 'BPFiscalRegistryID' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BPFiscalRegistryID(123)

      {
          "Description": "CNAE RegistryID"
      }
      ```

  - ### DELETE BPFiscalRegistryID(id)





      Delete an instance of 'BPFiscalRegistryID' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BPFiscalRegistryID(123)
      ```

- ## BPPriorities



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BPPriorities'.


  - ### GET BPPriorities(id)





      Retrieve all or some selected properties from an instance of 'BPPriorities' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BPPriorities(123)


      GET https://localhost:50000/b1s/v2/BPPriorities(123)?$select=Priority,PriorityDescription
      ```

  - ### GET BPPriorities





      Retrieve a collection of 'BPPriorities' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BPPriorities


      GET https://localhost:50000/b1s/v2/BPPriorities?$select=Priority,PriorityDescription&$filter=Priority ge 123 &$orderby=Priority&$top=10&$skip=1
      ```

  - ### POST BPPriorities





      Create an instance of 'BPPriorities' with the given payload of type 'BPPriority' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BPPriorities

      {
          "Priority": "P4",
          "PriorityDescription": "Third"
      }
      ```

  - ### PATCH BPPriorities(id)





      Update an instance of 'BPPriorities' with the given payload of type 'BPPriority' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BPPriorities(123)

      {
          "PriorityDescription": "HighPri"
      }
      ```

  - ### DELETE BPPriorities(id)





      Delete an instance of 'BPPriorities' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BPPriorities(123)
      ```

- ## Branches



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Branches'.


  - ### GET Branches(id)





      Retrieve all or some selected properties from an instance of 'Branches' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Branches(123)


      GET https://localhost:50000/b1s/v2/Branches(123)?$select=Code,Name,Description
      ```

  - ### GET Branches





      Retrieve a collection of 'Branches' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Branches


      GET https://localhost:50000/b1s/v2/Branches?$select=Code,Name,Description&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Branches





      Create an instance of 'Branches' with the given payload of type 'Branch' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Branches

      {
          "Description": "Main Branch",
          "Name": "Branch2"
      }
      ```

  - ### PATCH Branches(id)





      Update an instance of 'Branches' with the given payload of type 'Branch' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Branches(123)

      {
          "Description": "Main Branch updated"
      }
      ```

  - ### DELETE Branches(id)





      Delete an instance of 'Branches' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Branches(123)
      ```

- ## BrazilBeverageIndexers



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BrazilBeverageIndexers'.



  - ### GET BrazilBeverageIndexers(id)






      Retrieve all or some selected properties from an instance of 'BrazilBeverageIndexers' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilBeverageIndexers(847)


      GET https://localhost:50000/b1s/v2/BrazilBeverageIndexers(847)?$select=BeverageGroupCode,BeverageTableCode,BeverageCommercialBrandCode
      ```

  - ### GET BrazilBeverageIndexers






      Retrieve a collection of 'BrazilBeverageIndexers' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilBeverageIndexers


      GET https://localhost:50000/b1s/v2/BrazilBeverageIndexers?$select=BeverageGroupCode,BeverageTableCode,BeverageCommercialBrandCode&$filter=BeverageID ge 847 &$orderby=BeverageID&$top=10&$skip=1
      ```

  - ### POST BrazilBeverageIndexers






      Create an instance of 'BrazilBeverageIndexers' with the given payload of type 'BrazilBeverageIndexer' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilBeverageIndexers

      {
          "BeverageCommercialBrandCode": 52,
          "BeverageGroupCode": "13",
          "BeverageTableCode": "07"
      }
      ```

  - ### DELETE BrazilBeverageIndexers(id)






      Delete an instance of 'BrazilBeverageIndexers' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BrazilBeverageIndexers(847)
      ```

- ## BrazilFuelIndexers



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BrazilFuelIndexers'.



  - ### GET BrazilFuelIndexers(id)






      Retrieve all or some selected properties from an instance of 'BrazilFuelIndexers' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilFuelIndexers(797)


      GET https://localhost:50000/b1s/v2/BrazilFuelIndexers(797)?$select=FuelID,FuelGroupCode,FuelCode
      ```

  - ### GET BrazilFuelIndexers






      Retrieve a collection of 'BrazilFuelIndexers' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilFuelIndexers


      GET https://localhost:50000/b1s/v2/BrazilFuelIndexers?$select=FuelID,FuelGroupCode,FuelCode&$filter=FuelID ge 797 &$orderby=FuelID&$top=10&$skip=1
      ```

  - ### POST BrazilFuelIndexers






      Create an instance of 'BrazilFuelIndexers' with the given payload of type 'BrazilFuelIndexer' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilFuelIndexers

      {
          "Description": "999999999-Description",
          "FuelCode": "999999999",
          "FuelGroupCode": "1"
      }
      ```

  - ### DELETE BrazilFuelIndexers(id)






      Delete an instance of 'BrazilFuelIndexers' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BrazilFuelIndexers(797)
      ```

- ## BrazilMultiIndexers



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BrazilMultiIndexers'.



  - ### GET BrazilMultiIndexers(id)






      Retrieve all or some selected properties from an instance of 'BrazilMultiIndexers' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilMultiIndexers(670)


      GET https://localhost:50000/b1s/v2/BrazilMultiIndexers(670)?$select=ID,IndexerType,Code
      ```

  - ### GET BrazilMultiIndexers






      Retrieve a collection of 'BrazilMultiIndexers' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilMultiIndexers


      GET https://localhost:50000/b1s/v2/BrazilMultiIndexers?$select=ID,IndexerType,Code&$filter=ID ge 670 &$orderby=ID&$top=10&$skip=1
      ```

  - ### POST BrazilMultiIndexers






      Create an instance of 'BrazilMultiIndexers' with the given payload of type 'BrazilMultiIndexer' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilMultiIndexers

      {
          "Code": "1114",
          "Description": "Gasolinas, Exceto Gasolina de Avia\u00c3\u00a7\u00c3\u00a3o",
          "FirstRefIndexerCode": "1",
          "IndexerType": "bmitIncomeNature",
          "SecondRefIndexerCode": "101",
          "ThirdRefIndexerCode": null
      }
      ```

  - ### DELETE BrazilMultiIndexers(id)






      Delete an instance of 'BrazilMultiIndexers' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BrazilMultiIndexers(670)
      ```

  - ### POST BrazilMultiIndexers(id)/GetIndexerTypeList






      Invoke the method 'GetIndexerTypeList' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilMultiIndexers(670)/GetIndexerTypeList
      ```

- ## BrazilNumericIndexers



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BrazilNumericIndexers'.



  - ### GET BrazilNumericIndexers(id)






      Retrieve all or some selected properties from an instance of 'BrazilNumericIndexers' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilNumericIndexers(1119)


      GET https://localhost:50000/b1s/v2/BrazilNumericIndexers(1119)?$select=IndexerType,Code,Description
      ```

  - ### GET BrazilNumericIndexers






      Retrieve a collection of 'BrazilNumericIndexers' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilNumericIndexers


      GET https://localhost:50000/b1s/v2/BrazilNumericIndexers?$select=IndexerType,Code,Description&$filter=ID ge 1119 &$orderby=ID&$top=10&$skip=1
      ```

  - ### POST BrazilNumericIndexers






      Create an instance of 'BrazilNumericIndexers' with the given payload of type 'BrazilNumericIndexer' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilNumericIndexers

      {
          "Code": "15",
          "Description": "Sociedade empres\u00c3\u00a1ria em geral",
          "IndexerType": "bnitNatureOfCompany"
      }
      ```

  - ### DELETE BrazilNumericIndexers(id)






      Delete an instance of 'BrazilNumericIndexers' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BrazilNumericIndexers(1119)
      ```

  - ### POST BrazilNumericIndexers(id)/GetIndexerTypeList






      Invoke the method 'GetIndexerTypeList' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilNumericIndexers(1119)/GetIndexerTypeList
      ```

- ## BrazilStringIndexers



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'BrazilStringIndexers'.



  - ### GET BrazilStringIndexers(id)






      Retrieve all or some selected properties from an instance of 'BrazilStringIndexers' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilStringIndexers(849)


      GET https://localhost:50000/b1s/v2/BrazilStringIndexers(849)?$select=IndexerType,Code,Description
      ```

  - ### GET BrazilStringIndexers






      Retrieve a collection of 'BrazilStringIndexers' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BrazilStringIndexers


      GET https://localhost:50000/b1s/v2/BrazilStringIndexers?$select=IndexerType,Code,Description&$filter=ID ge 849 &$orderby=ID&$top=10&$skip=1
      ```

  - ### POST BrazilStringIndexers






      Create an instance of 'BrazilStringIndexers' with the given payload of type 'BrazilStringIndexer' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilStringIndexers

      {
          "Code": "3",
          "Description": "aaaaaaaa",
          "IndexerType": "bsitIPIPeriod"
      }
      ```

  - ### DELETE BrazilStringIndexers(id)






      Delete an instance of 'BrazilStringIndexers' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BrazilStringIndexers(849)
      ```

  - ### POST BrazilStringIndexers(id)/GetIndexerTypeList






      Invoke the method 'GetIndexerTypeList' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BrazilStringIndexers(849)/GetIndexerTypeList
      ```

- ## BudgetDistributions



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BudgetDistributions'.


  - ### GET BudgetDistributions(id)





      Retrieve all or some selected properties from an instance of 'BudgetDistributions' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BudgetDistributions(123)


      GET https://localhost:50000/b1s/v2/BudgetDistributions(123)?$select=September,August,July
      ```

  - ### GET BudgetDistributions





      Retrieve a collection of 'BudgetDistributions' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BudgetDistributions


      GET https://localhost:50000/b1s/v2/BudgetDistributions?$select=September,August,July&$filter=DivisionCode ge 123 &$orderby=DivisionCode&$top=10&$skip=1
      ```

  - ### POST BudgetDistributions





      Create an instance of 'BudgetDistributions' with the given payload of type 'BudgetDistribution' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BudgetDistributions

      {
          "BudgetAmount": 1.0,
          "Description": "DisRule",
          "September": 1.0
      }
      ```

  - ### PATCH BudgetDistributions(id)





      Update an instance of 'BudgetDistributions' with the given payload of type 'BudgetDistribution' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BudgetDistributions(123)

      {
          "Description": "Budget Distribution"
      }
      ```

  - ### DELETE BudgetDistributions(id)





      Delete an instance of 'BudgetDistributions' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BudgetDistributions(123)
      ```

- ## Budgets



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Budgets' based on G/L accounts.


  - ### GET Budgets(id)





      Retrieve all or some selected properties from an instance of 'Budgets' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Budgets(123)


      GET https://localhost:50000/b1s/v2/Budgets(123)?$select=FutureAnnualExpensesCreditSys,FutureAnnualExpensesCreditLoc,FutureAnnualExpensesDebitSys
      ```

  - ### GET Budgets





      Retrieve a collection of 'Budgets' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Budgets


      GET https://localhost:50000/b1s/v2/Budgets?$select=FutureAnnualExpensesCreditSys,FutureAnnualExpensesCreditLoc,FutureAnnualExpensesDebitSys&$filter=Numerator ge 123 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST Budgets





      Create an instance of 'Budgets' with the given payload of type 'Budget' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Budgets

      {
          "AccountCode": "_SYS00000000220",
          "StartofFiscalYear": "2014-01-01",
          "TotalAnnualBudgetDebitLoc": "0.894"
      }
      ```

  - ### PATCH Budgets(id)





      Update an instance of 'Budgets' with the given payload of type 'Budget' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Budgets(123)

      {
          "TotalAnnualBudgetDebitLoc": "12.345"
      }
      ```

  - ### DELETE Budgets(id)





      Delete an instance of 'Budgets' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Budgets(123)
      ```

- ## BudgetScenarios



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BudgetScenarios'.


  - ### GET BudgetScenarios(id)





      Retrieve all or some selected properties from an instance of 'BudgetScenarios' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BudgetScenarios(123)


      GET https://localhost:50000/b1s/v2/BudgetScenarios(123)?$select=Name,InitialRatioPercentage,StartofFiscalYear
      ```

  - ### GET BudgetScenarios





      Retrieve a collection of 'BudgetScenarios' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BudgetScenarios


      GET https://localhost:50000/b1s/v2/BudgetScenarios?$select=Name,InitialRatioPercentage,StartofFiscalYear&$filter=Numerator ge 123 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST BudgetScenarios





      Create an instance of 'BudgetScenarios' with the given payload of type 'BudgetScenario' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BudgetScenarios

      {
          "BasicBudget": "1",
          "InitialRatioPercentage": "100",
          "Name": "newScenario",
          "RoundingMethod": "borm_NoRounding",
          "StartofFiscalYear": "2014-01-01"
      }
      ```

  - ### PATCH BudgetScenarios(id)





      Update an instance of 'BudgetScenarios' with the given payload of type 'BudgetScenario' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BudgetScenarios(123)

      {
          "Name": "new2014"
      }
      ```

  - ### DELETE BudgetScenarios(id)





      Delete an instance of 'BudgetScenarios' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BudgetScenarios(123)
      ```

- ## BusinessPartnerGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BusinessPartnerGroups'. It represents the setup of customer and vendor groups. Used for classifying business partners according to different criteria, such as sector or size.


  - ### GET BusinessPartnerGroups(id)





      Retrieve all or some selected properties from an instance of 'BusinessPartnerGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPartnerGroups(123)


      GET https://localhost:50000/b1s/v2/BusinessPartnerGroups(123)?$select=Code,Name,Type
      ```

  - ### GET BusinessPartnerGroups





      Retrieve a collection of 'BusinessPartnerGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPartnerGroups


      GET https://localhost:50000/b1s/v2/BusinessPartnerGroups?$select=Code,Name,Type&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST BusinessPartnerGroups





      Create an instance of 'BusinessPartnerGroups' with the given payload of type 'BusinessPartnerGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BusinessPartnerGroups

      {
          "Name": "newGroup",
          "Type": "bbpgt_CustomerGroup"
      }
      ```

  - ### PATCH BusinessPartnerGroups(id)





      Update an instance of 'BusinessPartnerGroups' with the given payload of type 'BusinessPartnerGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BusinessPartnerGroups(123)

      {
          "Name": "bigCustomer"
      }
      ```

  - ### DELETE BusinessPartnerGroups(id)





      Delete an instance of 'BusinessPartnerGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BusinessPartnerGroups(123)
      ```

- ## BusinessPartnerProperties



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BusinessPartnerProperties'.


  - ### GET BusinessPartnerProperties(id)





      Retrieve all or some selected properties from an instance of 'BusinessPartnerProperties' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPartnerProperties(1)


      GET https://localhost:50000/b1s/v2/BusinessPartnerProperties(1)?$select=PropertyCode,PropertyName
      ```

  - ### GET BusinessPartnerProperties





      Retrieve a collection of 'BusinessPartnerProperties' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPartnerProperties


      GET https://localhost:50000/b1s/v2/BusinessPartnerProperties?$select=PropertyCode,PropertyName&$filter=PropertyCode ge 1 &$orderby=PropertyCode&$top=10&$skip=1
      ```

  - ### PATCH BusinessPartnerProperties(id)





      Update an instance of 'BusinessPartnerProperties' with the given payload of type 'BusinessPartnerProperty' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BusinessPartnerProperties(1)

      {
          "PropertyName": "test"
      }
      ```

- ## BusinessPartners



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BusinessPartners'. It represents the business partners master data in the Business Partners module. You can use this data to record and retrieve business partner (customers, vendors, and leads) information and schedule business partner activities.


  - ### GET BusinessPartners(id)





      Retrieve all or some selected properties from an instance of 'BusinessPartners' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPartners('c001')


      GET https://localhost:50000/b1s/v2/BusinessPartners('c001')?$select=CardCode,CardName,CardType
      ```

  - ### GET BusinessPartners





      Retrieve a collection of 'BusinessPartners' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPartners


      GET https://localhost:50000/b1s/v2/BusinessPartners?$select=CardCode,CardName,CardType&$filter=startswith(CardCode, 'a') &$orderby=CardCode&$top=10&$skip=1
      ```

  - ### POST BusinessPartners





      Create an instance of 'BusinessPartners' with the given payload of type 'BusinessPartner' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BusinessPartners

      {
          "CardCode": "c001",
          "CardName": "c001",
          "CardType": "C"
      }
      ```

  - ### PATCH BusinessPartners(id)





      Update an instance of 'BusinessPartners' with the given payload of type 'BusinessPartner' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BusinessPartners('c001')

      {
          "CardName": "Updated customer name"
      }
      ```

  - ### DELETE BusinessPartners(id)





      Delete an instance of 'BusinessPartners' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BusinessPartners('c001')
      ```

- ## BusinessPlaces



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'BusinessPlaces'. It represents a company's business locations.


  - ### GET BusinessPlaces(id)





      Retrieve all or some selected properties from an instance of 'BusinessPlaces' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPlaces(123)


      GET https://localhost:50000/b1s/v2/BusinessPlaces(123)?$select=BPLID,BPLName,BPLNameForeign
      ```

  - ### GET BusinessPlaces





      Retrieve a collection of 'BusinessPlaces' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/BusinessPlaces


      GET https://localhost:50000/b1s/v2/BusinessPlaces?$select=BPLID,BPLName,BPLNameForeign&$filter=BPLID ge 123 &$orderby=BPLID&$top=10&$skip=1
      ```

  - ### POST BusinessPlaces





      Create an instance of 'BusinessPlaces' with the given payload of type 'BusinessPlace' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/BusinessPlaces

      {
          "Address": "No. 1001 Chenghui road",
          "BPLName": "LG",
          "BPLNameForeign": "LG",
          "Industry": "manufacture",
          "RepName": "new LG",
          "VATRegNum": "222-33-47528"
      }
      ```

  - ### PATCH BusinessPlaces(id)





      Update an instance of 'BusinessPlaces' with the given payload of type 'BusinessPlace' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/BusinessPlaces(123)

      {
          "Address": "No. 101 Huaxia Road"
      }
      ```

  - ### DELETE BusinessPlaces(id)





      Delete an instance of 'BusinessPlaces' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/BusinessPlaces(123)
      ```

- ## CampaignResponseType



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'CampaignResponseType'.



  - ### GET CampaignResponseType(id)






      Retrieve all or some selected properties from an instance of 'CampaignResponseType' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CampaignResponseType('01')


      GET https://localhost:50000/b1s/v2/CampaignResponseType('01')?$select=ResponseTypeDescription,ResponseType,IsActive
      ```

  - ### GET CampaignResponseType






      Retrieve a collection of 'CampaignResponseType' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CampaignResponseType


      GET https://localhost:50000/b1s/v2/CampaignResponseType?$select=ResponseTypeDescription,ResponseType,IsActive&$filter=startswith(ResponseType, '') &$orderby=ResponseType&$top=10&$skip=1
      ```

  - ### POST CampaignResponseType






      Create an instance of 'CampaignResponseType' with the given payload of type 'CampaignResponseType' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CampaignResponseType

      {
          "IsActive": "tYES",
          "ResponseType": "01",
          "ResponseTypeDescription": "001"
      }
      ```

  - ### PATCH CampaignResponseType(id)






      Update an instance of 'CampaignResponseType' with the given payload of type 'CampaignResponseType' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CampaignResponseType('01')

      {
          "IsActive": "tNO"
      }
      ```

  - ### DELETE CampaignResponseType(id)






      Delete an instance of 'CampaignResponseType' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CampaignResponseType('01')
      ```

- ## Campaigns



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'Campaigns'.



  - ### GET Campaigns(id)






      Retrieve all or some selected properties from an instance of 'Campaigns' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Campaigns(1)


      GET https://localhost:50000/b1s/v2/Campaigns(1)?$select=CampaignNumber,CampaignName,CampaignType
      ```

  - ### GET Campaigns






      Retrieve a collection of 'Campaigns' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Campaigns


      GET https://localhost:50000/b1s/v2/Campaigns?$select=CampaignNumber,CampaignName,CampaignType&$filter=CampaignNumber ge 1 &$orderby=CampaignNumber&$top=10&$skip=1
      ```

  - ### POST Campaigns






      Create an instance of 'Campaigns' with the given payload of type 'Campaign' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Campaigns

      {
          "CampaignBusinessPartners": [\
              {\
                  "BPCode": "C01"\
              },\
              {\
                  "BPCode": "V01"\
              }\
          ],
          "CampaignName": "Party",
          "CampaignType": "ctEmail",
          "StartDate": "2016-12-30"
      }
      ```

  - ### PATCH Campaigns(id)






      Update an instance of 'Campaigns' with the given payload of type 'Campaign' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Campaigns(1)

      {
          "StartDate": "2016-10-30"
      }
      ```

  - ### DELETE Campaigns(id)






      Delete an instance of 'Campaigns' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Campaigns(1)
      ```

  - ### POST Campaigns(id)/Cancel






      Invoke the method 'Cancel' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Campaigns(1)/Cancel
      ```

- ## CashDiscounts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CashDiscounts'.


  - ### GET CashDiscounts(id)





      Retrieve all or some selected properties from an instance of 'CashDiscounts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CashDiscounts('EPDiscount')


      GET https://localhost:50000/b1s/v2/CashDiscounts('EPDiscount')?$select=Code,Name,ByDate
      ```

  - ### GET CashDiscounts





      Retrieve a collection of 'CashDiscounts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CashDiscounts


      GET https://localhost:50000/b1s/v2/CashDiscounts?$select=Code,Name,ByDate&$filter=startswith(Code, '') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST CashDiscounts





      Create an instance of 'CashDiscounts' with the given payload of type 'CashDiscount' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CashDiscounts

      {
          "ByDate": "tNO",
          "Code": "EPDiscount",
          "DiscountLines": [\
              {\
                  "Discount": 15,\
                  "DiscountCode": "EPDiscount",\
                  "LineId": 0,\
                  "NumOfDays": 10\
              },\
              {\
                  "Discount": 25,\
                  "DiscountCode": "EPDiscount",\
                  "LineId": 1,\
                  "NumOfDays": 15\
              }\
          ],
          "Freight": "tYES",
          "Name": "Early Pay Discount",
          "Tax": "tYES"
      }
      ```

  - ### PATCH CashDiscounts(id)





      Update an instance of 'CashDiscounts' with the given payload of type 'CashDiscount' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CashDiscounts('EPDiscount')

      {
          "DiscountLines": [\
              {\
                  "Discount": 20,\
                  "LineId": 0,\
                  "NumOfDays": 20\
              },\
              {\
                  "Discount": 30,\
                  "LineId": 1,\
                  "NumOfDays": 25\
              },\
              {\
                  "Discount": 35,\
                  "LineId": 2,\
                  "NumOfDays": 35\
              }\
          ],
          "Name": "Early Pay changed"
      }
      ```

  - ### DELETE CashDiscounts(id)





      Delete an instance of 'CashDiscounts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CashDiscounts('EPDiscount')
      ```

- ## CashFlowLineItems



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CashFlowLineItems'.


  - ### GET CashFlowLineItems(id)





      Retrieve all or some selected properties from an instance of 'CashFlowLineItems' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CashFlowLineItems(2)


      GET https://localhost:50000/b1s/v2/CashFlowLineItems(2)?$select=LineItemID,LineItemName,ActiveLineItem
      ```

  - ### GET CashFlowLineItems





      Retrieve a collection of 'CashFlowLineItems' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CashFlowLineItems


      GET https://localhost:50000/b1s/v2/CashFlowLineItems?$select=LineItemID,LineItemName,ActiveLineItem&$filter=LineItemID ge 2 &$orderby=LineItemID&$top=10&$skip=1
      ```

- ## CertificateSeries



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CertificateSeries'.


  - ### GET CertificateSeries(id)





      Retrieve all or some selected properties from an instance of 'CertificateSeries' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CertificateSeries(123)


      GET https://localhost:50000/b1s/v2/CertificateSeries(123)?$select=AbsEntry,Code,Section
      ```

  - ### GET CertificateSeries





      Retrieve a collection of 'CertificateSeries' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CertificateSeries


      GET https://localhost:50000/b1s/v2/CertificateSeries?$select=AbsEntry,Code,Section&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST CertificateSeries





      Create an instance of 'CertificateSeries' with the given payload of type 'CertificateSeries' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CertificateSeries

      {
          "AbsEntry": 1,
          "Code": "D1",
          "DefaultSeries": 0,
          "Location": -1,
          "Section": 1,
          "SeriesLines": [\
              {\
                  "FirstNum": 1,\
                  "LastNum": null,\
                  "NextNum": 1,\
                  "Prefix": "D",\
                  "Series": 0\
              }\
          ]
      }
      ```

  - ### PATCH CertificateSeries(id)





      Update an instance of 'CertificateSeries' with the given payload of type 'CertificateSeries' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CertificateSeries(123)

      {
          "Code": "C123"
      }
      ```

  - ### DELETE CertificateSeries(id)





      Delete an instance of 'CertificateSeries' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CertificateSeries(123)
      ```

- ## CESTCodes



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'CESTCodes'.



  - ### GET CESTCodes(id)






      Retrieve all or some selected properties from an instance of 'CESTCodes' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CESTCodes(2)


      GET https://localhost:50000/b1s/v2/CESTCodes(2)?$select=AbsEntry,Code,Description
      ```

  - ### GET CESTCodes






      Retrieve a collection of 'CESTCodes' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CESTCodes


      GET https://localhost:50000/b1s/v2/CESTCodes?$select=AbsEntry,Code,Description&$filter=AbsEntry ge 2 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST CESTCodes






      Create an instance of 'CESTCodes' with the given payload of type 'CESTCode' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CESTCodes

      {
          "Code": "99.999.00",
          "Description": "ca\u00c3\u00a7amba"
      }
      ```

  - ### PATCH CESTCodes(id)






      Update an instance of 'CESTCodes' with the given payload of type 'CESTCode' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CESTCodes(3)

      {
          "Code": "01.003.00",
          "Description": "Protetores de ca\u00c3\u00a7amba 2"
      }
      ```

  - ### DELETE CESTCodes(id)






      Delete an instance of 'CESTCodes' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CESTCodes(2)
      ```

- ## ChartOfAccounts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ChartOfAccounts'. It represents the General Ledger (G/L) accounts in the Finance module. The Chart of Accounts is an index of all G/L accounts that are used by one or more companies. For every G/L account there is an account number, an account description, and information that determines the function of the account.


  - ### GET ChartOfAccounts(id)





      Retrieve all or some selected properties from an instance of 'ChartOfAccounts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ChartOfAccounts('abc')


      GET https://localhost:50000/b1s/v2/ChartOfAccounts('abc')?$select=Code,Name,Balance
      ```

  - ### GET ChartOfAccounts





      Retrieve a collection of 'ChartOfAccounts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ChartOfAccounts


      GET https://localhost:50000/b1s/v2/ChartOfAccounts?$select=Code,Name,Balance&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ChartOfAccounts





      Create an instance of 'ChartOfAccounts' with the given payload of type 'ChartOfAccount' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ChartOfAccounts

      {
          "FatherAccountKey": "100000000000000k",
          "FormatCode": "100000000100101",
          "Name": "Test Account"
      }
      ```

  - ### PATCH ChartOfAccounts(id)





      Update an instance of 'ChartOfAccounts' with the given payload of type 'ChartOfAccount' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ChartOfAccounts('abc')

      {
          "Name": "Updated Account"
      }
      ```

  - ### DELETE ChartOfAccounts(id)





      Delete an instance of 'ChartOfAccounts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ChartOfAccounts('abc')
      ```

- ## ChecksforPayment



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ChecksforPayment'. It represents checks payable that are not tied to a document.


  - ### GET ChecksforPayment(id)





      Retrieve all or some selected properties from an instance of 'ChecksforPayment' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ChecksforPayment(123)


      GET https://localhost:50000/b1s/v2/ChecksforPayment(123)?$select=CheckKey,CheckNumber,BankCode
      ```

  - ### GET ChecksforPayment





      Retrieve a collection of 'ChecksforPayment' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ChecksforPayment


      GET https://localhost:50000/b1s/v2/ChecksforPayment?$select=CheckKey,CheckNumber,BankCode&$filter=CheckKey ge 123 &$orderby=CheckKey&$top=10&$skip=1
      ```

  - ### POST ChecksforPayment





      Create an instance of 'ChecksforPayment' with the given payload of type 'ChecksforPayment' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ChecksforPayment

      {
          "AccountNumber": "11123456",
          "BankCode": "bank01",
          "Branch": "123",
          "CardOrAccount": "cfp_Account",
          "ChecksforPaymentLines": [\
              {\
                  "RowTotal": "315"\
              }\
          ],
          "CountryCode": "US",
          "CustomerAccountCode": "_SYS00000000052",
          "Details": "Add checks for payment",
          "VendorCode": "_SYS00000000006"
      }
      ```

  - ### PATCH ChecksforPayment(id)





      Update an instance of 'ChecksforPayment' with the given payload of type 'ChecksforPayment' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ChecksforPayment(123)

      {
          "Details": "update check payment"
      }
      ```

- ## ChooseFromList



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ChooseFromList'.


  - ### GET ChooseFromList(id)





      Retrieve all or some selected properties from an instance of 'ChooseFromList' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ChooseFromList('ITM1')


      GET https://localhost:50000/b1s/v2/ChooseFromList('ITM1')?$select=ObjectName,ChooseFromList_Lines
      ```

  - ### GET ChooseFromList





      Retrieve a collection of 'ChooseFromList' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ChooseFromList


      GET https://localhost:50000/b1s/v2/ChooseFromList?$select=ObjectName,ChooseFromList_Lines&$filter=startswith(ObjectName, 'a') &$orderby=ObjectName&$top=10&$skip=1
      ```

  - ### POST ChooseFromList





      Create an instance of 'ChooseFromList' with the given payload of type 'ChooseFromList' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ChooseFromList

      {
          "ChooseFromList_Lines": [\
              {\
                  "DisplayedName": "Weight",\
                  "FieldNo": "1",\
                  "ShowType": "tYES",\
                  "SortOrder": "soAscending",\
                  "Visible": "tNO"\
              }\
          ],
          "ObjectName": "ITM1"
      }
      ```

  - ### PATCH ChooseFromList(id)





      Update an instance of 'ChooseFromList' with the given payload of type 'ChooseFromList' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ChooseFromList('ITM1')

      {
          "ChooseFromList_Lines": [\
              {\
                  "FieldNo": "1",\
                  "Visible": "tYES"\
              }\
          ]
      }
      ```

  - ### DELETE ChooseFromList(id)





      Delete an instance of 'ChooseFromList' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ChooseFromList('ITM1')
      ```

- ## ClosingDateProcedure



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ClosingDateProcedure'.


  - ### GET ClosingDateProcedure(id)





      Retrieve all or some selected properties from an instance of 'ClosingDateProcedure' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ClosingDateProcedure(123)


      GET https://localhost:50000/b1s/v2/ClosingDateProcedure(123)?$select=ClosingDateNum,ClosingDateCode,BaselineDate
      ```

  - ### GET ClosingDateProcedure





      Retrieve a collection of 'ClosingDateProcedure' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ClosingDateProcedure


      GET https://localhost:50000/b1s/v2/ClosingDateProcedure?$select=ClosingDateNum,ClosingDateCode,BaselineDate&$filter=ClosingDateNum ge 123 &$orderby=ClosingDateNum&$top=10&$skip=1
      ```

- ## Cockpits



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Cockpits'.


  - ### GET Cockpits(id)





      Retrieve all or some selected properties from an instance of 'Cockpits' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Cockpits(123)


      GET https://localhost:50000/b1s/v2/Cockpits(123)?$select=AbsEntry,Code,Name
      ```

  - ### GET Cockpits





      Retrieve a collection of 'Cockpits' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Cockpits


      GET https://localhost:50000/b1s/v2/Cockpits?$select=AbsEntry,Code,Name&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST Cockpits





      Create an instance of 'Cockpits' with the given payload of type 'Cockpit' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Cockpits

      {
          "AbsEntry": 4,
          "CockpitType": "cptt_UserCockpit",
          "Code": 1,
          "Date": null,
          "Description": null,
          "Manufacturer": "SAP",
          "Name": "Home11",
          "Publisher": null,
          "Time": null,
          "UserSignature": 1
      }
      ```

  - ### PATCH Cockpits(id)





      Update an instance of 'Cockpits' with the given payload of type 'Cockpit' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Cockpits(123)

      {
          "Description": "test"
      }
      ```

  - ### DELETE Cockpits(id)





      Delete an instance of 'Cockpits' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Cockpits(123)
      ```

- ## CommissionGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CommissionGroups'. It defines commission groups for a sales employee, an item, or a customer.


  - ### GET CommissionGroups(id)





      Retrieve all or some selected properties from an instance of 'CommissionGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CommissionGroups(123)


      GET https://localhost:50000/b1s/v2/CommissionGroups(123)?$select=CommissionGroupCode,CommissionGroupName,CommissionPercentage
      ```

  - ### GET CommissionGroups





      Retrieve a collection of 'CommissionGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CommissionGroups


      GET https://localhost:50000/b1s/v2/CommissionGroups?$select=CommissionGroupCode,CommissionGroupName,CommissionPercentage&$filter=CommissionGroupCode ge 123 &$orderby=CommissionGroupCode&$top=10&$skip=1
      ```

  - ### POST CommissionGroups





      Create an instance of 'CommissionGroups' with the given payload of type 'CommissionGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CommissionGroups

      {
          "CommissionGroupName": "Medium Commission",
          "CommissionPercentage": "10"
      }
      ```

  - ### PATCH CommissionGroups(id)





      Update an instance of 'CommissionGroups' with the given payload of type 'CommissionGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CommissionGroups(123)

      {
          "CommissionPercentage": "28"
      }
      ```

  - ### DELETE CommissionGroups(id)





      Delete an instance of 'CommissionGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CommissionGroups(123)
      ```

- ## Contacts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Contacts'. It represents the activities carried out with customers and vendors.


  - ### GET Contacts(id)





      Retrieve all or some selected properties from an instance of 'Contacts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Contacts(123)


      GET https://localhost:50000/b1s/v2/Contacts(123)?$select=CardCode,Notes,ContactDate
      ```

  - ### GET Contacts





      Retrieve a collection of 'Contacts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Contacts


      GET https://localhost:50000/b1s/v2/Contacts?$select=CardCode,Notes,ContactDate&$filter=ContactCode ge 123 &$orderby=ContactCode&$top=10&$skip=1
      ```

  - ### POST Contacts





      Create an instance of 'Contacts' with the given payload of type 'Contact' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Contacts

      {
          "Activity": "cn_Meeting",
          "CardCode": "v001",
          "Details": "create meeting type activity"
      }
      ```

  - ### PATCH Contacts(id)





      Update an instance of 'Contacts' with the given payload of type 'Contact' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Contacts(123)

      {
          "Details": "follow up meeting"
      }
      ```

  - ### DELETE Contacts(id)





      Delete an instance of 'Contacts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Contacts(123)
      ```

- ## ContractTemplates



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ContractTemplates'.


  - ### GET ContractTemplates(id)





      Retrieve all or some selected properties from an instance of 'ContractTemplates' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ContractTemplates('newTemplate')


      GET https://localhost:50000/b1s/v2/ContractTemplates('newTemplate')?$select=TemplateName,TemplateIsDeleted,TemplateIsRenewal
      ```

  - ### GET ContractTemplates





      Retrieve a collection of 'ContractTemplates' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ContractTemplates


      GET https://localhost:50000/b1s/v2/ContractTemplates?$select=TemplateName,TemplateIsDeleted,TemplateIsRenewal&$filter=startswith(TemplateName, 'a') &$orderby=TemplateName&$top=10&$skip=1
      ```

  - ### POST ContractTemplates





      Create an instance of 'ContractTemplates' with the given payload of type 'ContractTemplate' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ContractTemplates

      {
          "ContractType": "ct_SerialNumber",
          "Description": "for service",
          "MondayEnabled": "tNO",
          "Remarks": "Create new Contract Template",
          "TemplateName": "newTemplate"
      }
      ```

  - ### PATCH ContractTemplates(id)





      Update an instance of 'ContractTemplates' with the given payload of type 'ContractTemplate' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ContractTemplates('newTemplate')

      {
          "Details": "new service contract template"
      }
      ```

  - ### DELETE ContractTemplates(id)





      Delete an instance of 'ContractTemplates' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ContractTemplates('newTemplate')
      ```

- ## CorrectionInvoice



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CorrectionInvoice'.


  - ### GET CorrectionInvoice(id)





      Retrieve all or some selected properties from an instance of 'CorrectionInvoice' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionInvoice(123)


      GET https://localhost:50000/b1s/v2/CorrectionInvoice(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET CorrectionInvoice





      Retrieve a collection of 'CorrectionInvoice' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionInvoice


      GET https://localhost:50000/b1s/v2/CorrectionInvoice?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST CorrectionInvoice





      Create an instance of 'CorrectionInvoice' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoice

      {
          "CardCode": "c001",
          "Comments": "Added by Service Layer",
          "DocumentLines": [\
              {\
                  "CorrectionInvoiceItem": "ciis_ShouldBe",\
                  "ItemCode": "item01",\
                  "Price": "310",\
                  "Quantity": "10",\
                  "VatGroup": "B4"\
              },\
              {\
                  "CorrectionInvoiceItem": "ciis_Was",\
                  "ItemCode": "item01",\
                  "Price": "110",\
                  "Quantity": "10",\
                  "VatGroup": "B4"\
              }\
          ]
      }
      ```

  - ### PATCH CorrectionInvoice(id)





      Update an instance of 'CorrectionInvoice' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CorrectionInvoice(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST CorrectionInvoice(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoice(123)/Close
      ```

  - ### POST CorrectionInvoice(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoice(123)/Cancel
      ```

  - ### POST CorrectionInvoice(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoice(123)/Reopen
      ```

  - ### POST CorrectionInvoice(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoice(123)/CreateCancellationDocument
      ```

- ## CorrectionInvoiceReversal



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CorrectionInvoiceReversal'. It is used to reverse the correction invoice.


  - ### GET CorrectionInvoiceReversal(id)





      Retrieve all or some selected properties from an instance of 'CorrectionInvoiceReversal' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionInvoiceReversal(123)


      GET https://localhost:50000/b1s/v2/CorrectionInvoiceReversal(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET CorrectionInvoiceReversal





      Retrieve a collection of 'CorrectionInvoiceReversal' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionInvoiceReversal


      GET https://localhost:50000/b1s/v2/CorrectionInvoiceReversal?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST CorrectionInvoiceReversal





      Create an instance of 'CorrectionInvoiceReversal' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceReversal

      {
          "CardCode": "c001",
          "Comments": "add correction invoice reversal based on correction invoice",
          "DocDate": "2014-12-06",
          "DocDueDate": "2014-12-06",
          "InternalCorrectedDocNum": "10"
      }
      ```

  - ### PATCH CorrectionInvoiceReversal(id)





      Update an instance of 'CorrectionInvoiceReversal' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CorrectionInvoiceReversal(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST CorrectionInvoiceReversal(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceReversal(123)/Close
      ```

  - ### POST CorrectionInvoiceReversal(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceReversal(123)/Cancel
      ```

  - ### POST CorrectionInvoiceReversal(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceReversal(123)/Reopen
      ```

  - ### POST CorrectionInvoiceReversal(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionInvoiceReversal(123)/CreateCancellationDocument
      ```

- ## CorrectionPurchaseInvoice



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CorrectionPurchaseInvoice'. It is used to correct the purchase invoice.


  - ### GET CorrectionPurchaseInvoice(id)





      Retrieve all or some selected properties from an instance of 'CorrectionPurchaseInvoice' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice(123)


      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET CorrectionPurchaseInvoice





      Retrieve a collection of 'CorrectionPurchaseInvoice' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice


      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST CorrectionPurchaseInvoice





      Create an instance of 'CorrectionPurchaseInvoice' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice

      {
          "CardCode": "v001",
          "Comments": "Added by Service Layer",
          "DocumentLines": [\
              {\
                  "CorrectionInvoiceItem": "ciis_ShouldBe",\
                  "ItemCode": "item01",\
                  "Price": "310",\
                  "Quantity": "10",\
                  "VatGroup": "B4"\
              },\
              {\
                  "CorrectionInvoiceItem": "ciis_Was",\
                  "ItemCode": "item01",\
                  "Price": "110",\
                  "Quantity": "10",\
                  "VatGroup": "B4"\
              }\
          ]
      }
      ```

  - ### PATCH CorrectionPurchaseInvoice(id)





      Update an instance of 'CorrectionPurchaseInvoice' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST CorrectionPurchaseInvoice(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice(123)/Close
      ```

  - ### POST CorrectionPurchaseInvoice(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice(123)/Cancel
      ```

  - ### POST CorrectionPurchaseInvoice(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice(123)/Reopen
      ```

  - ### POST CorrectionPurchaseInvoice(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoice(123)/CreateCancellationDocument
      ```

- ## CorrectionPurchaseInvoiceReversal



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CorrectionPurchaseInvoiceReversal'. It is used to reverse the correction purchase invoice.


  - ### GET CorrectionPurchaseInvoiceReversal(id)





      Retrieve all or some selected properties from an instance of 'CorrectionPurchaseInvoiceReversal' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal(123)


      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET CorrectionPurchaseInvoiceReversal





      Retrieve a collection of 'CorrectionPurchaseInvoiceReversal' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal


      GET https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST CorrectionPurchaseInvoiceReversal





      Create an instance of 'CorrectionPurchaseInvoiceReversal' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal

      {
          "CardCode": "v001",
          "Comments": "add correction invoice reversal based on correction invoice",
          "DocDate": "2014-12-06",
          "DocDueDate": "2014-12-06",
          "InternalCorrectedDocNum": "8"
      }
      ```

  - ### PATCH CorrectionPurchaseInvoiceReversal(id)





      Update an instance of 'CorrectionPurchaseInvoiceReversal' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST CorrectionPurchaseInvoiceReversal(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal(123)/Close
      ```

  - ### POST CorrectionPurchaseInvoiceReversal(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal(123)/Cancel
      ```

  - ### POST CorrectionPurchaseInvoiceReversal(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal(123)/Reopen
      ```

  - ### POST CorrectionPurchaseInvoiceReversal(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CorrectionPurchaseInvoiceReversal(123)/CreateCancellationDocument
      ```

- ## CostCenterTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CostCenterTypes'.


  - ### GET CostCenterTypes(id)





      Retrieve all or some selected properties from an instance of 'CostCenterTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CostCenterTypes('test')


      GET https://localhost:50000/b1s/v2/CostCenterTypes('test')?$select=CostCenterTypeCode,CostCenterTypeName
      ```

  - ### GET CostCenterTypes





      Retrieve a collection of 'CostCenterTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CostCenterTypes


      GET https://localhost:50000/b1s/v2/CostCenterTypes?$select=CostCenterTypeCode,CostCenterTypeName&$filter=startswith(CostCenterTypeCode, 'test') &$orderby=CostCenterTypeCode&$top=10&$skip=1
      ```

  - ### POST CostCenterTypes





      Create an instance of 'CostCenterTypes' with the given payload of type 'CostCenterType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CostCenterTypes

      {
          "CostCenterTypeCode": "test",
          "CostCenterTypeName": "123"
      }
      ```

  - ### PATCH CostCenterTypes(id)





      Update an instance of 'CostCenterTypes' with the given payload of type 'CostCenterType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CostCenterTypes('test')

      {
          "CostCenterTypeName": "123"
      }
      ```

  - ### DELETE CostCenterTypes(id)





      Delete an instance of 'CostCenterTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CostCenterTypes('test')
      ```

- ## CostElements



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CostElements'.


  - ### GET CostElements(id)





      Retrieve all or some selected properties from an instance of 'CostElements' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CostElements('abc')


      GET https://localhost:50000/b1s/v2/CostElements('abc')?$select=Code,Description,IsActive
      ```

  - ### GET CostElements





      Retrieve a collection of 'CostElements' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CostElements


      GET https://localhost:50000/b1s/v2/CostElements?$select=Code,Description,IsActive&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST CostElements





      Create an instance of 'CostElements' with the given payload of type 'CostElement' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CostElements

      {
          "Code": "CE 01",
          "Description": "Cost Element 001",
          "IsActive": "tYES"
      }
      ```

  - ### PATCH CostElements(id)





      Update an instance of 'CostElements' with the given payload of type 'CostElement' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CostElements('CE 01')

      {
          "Description": "Cost Element 000001",
          "IsActive": "tNO"
      }
      ```

  - ### DELETE CostElements(id)





      Delete an instance of 'CostElements' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CostElements('abc')
      ```

- ## Counties



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Counties'.


  - ### GET Counties(id)





      Retrieve all or some selected properties from an instance of 'Counties' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Counties(123)


      GET https://localhost:50000/b1s/v2/Counties(123)?$select=AbsId,Code,Country
      ```

  - ### GET Counties





      Retrieve a collection of 'Counties' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Counties


      GET https://localhost:50000/b1s/v2/Counties?$select=AbsId,Code,Country&$filter=AbsId ge 123 &$orderby=AbsId&$top=10&$skip=1
      ```

  - ### POST Counties





      Create an instance of 'Counties' with the given payload of type 'County' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Counties

      {
          "Code": "00199",
          "Country": "BR",
          "GiaCode": "0",
          "IbgeCode": "2700102",
          "Name": "Agua Branca",
          "State": "AL",
          "TaxZone": "tNO"
      }
      ```

  - ### PATCH Counties(id)





      Update an instance of 'Counties' with the given payload of type 'County' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Counties(123)

      {
          "Name": "abc"
      }
      ```

  - ### DELETE Counties(id)





      Delete an instance of 'Counties' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Counties(123)
      ```

- ## Countries



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Countries'. It manages the settings of each country, such as country code, country name and address format.


  - ### GET Countries(id)





      Retrieve all or some selected properties from an instance of 'Countries' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Countries('NC')


      GET https://localhost:50000/b1s/v2/Countries('NC')?$select=Code,Name,CodeForReports
      ```

  - ### GET Countries





      Retrieve a collection of 'Countries' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Countries


      GET https://localhost:50000/b1s/v2/Countries?$select=Code,Name,CodeForReports&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Countries





      Create an instance of 'Countries' with the given payload of type 'Country' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Countries

      {
          "Code": "NC",
          "Name": "New Country"
      }
      ```

  - ### PATCH Countries(id)





      Update an instance of 'Countries' with the given payload of type 'Country' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Countries('NC')

      {
          "Details": "created new country"
      }
      ```

  - ### DELETE Countries(id)





      Delete an instance of 'Countries' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Countries('NC')
      ```

- ## CreditCardPayments



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CreditCardPayments'. It defines dates on which the credit card company credits the cardholder.


  - ### GET CreditCardPayments(id)





      Retrieve all or some selected properties from an instance of 'CreditCardPayments' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditCardPayments('code01')


      GET https://localhost:50000/b1s/v2/CreditCardPayments('code01')?$select=DueDateCode,DueDateName,DueDatesType
      ```

  - ### GET CreditCardPayments





      Retrieve a collection of 'CreditCardPayments' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditCardPayments


      GET https://localhost:50000/b1s/v2/CreditCardPayments?$select=DueDateCode,DueDateName,DueDatesType&$filter=startswith(DueDateCode, 'a') &$orderby=DueDateCode&$top=10&$skip=1
      ```

  - ### POST CreditCardPayments





      Create an instance of 'CreditCardPayments' with the given payload of type 'CreditCardPayment' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditCardPayments

      {
          "DueDateCode": "code01",
          "DueDateName": "10 days"
      }
      ```

  - ### PATCH CreditCardPayments(id)





      Update an instance of 'CreditCardPayments' with the given payload of type 'CreditCardPayment' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CreditCardPayments('code01')

      {
          "DueDateName": "15 days"
      }
      ```

  - ### DELETE CreditCardPayments(id)





      Delete an instance of 'CreditCardPayments' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CreditCardPayments('code01')
      ```

- ## CreditCards



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CreditCards'. It defines credit cards that the company can use for incoming and outgoing payments.


  - ### GET CreditCards(id)





      Retrieve all or some selected properties from an instance of 'CreditCards' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditCards(123)


      GET https://localhost:50000/b1s/v2/CreditCards(123)?$select=CreditCardCode,CreditCardName,GLAccount
      ```

  - ### GET CreditCards





      Retrieve a collection of 'CreditCards' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditCards


      GET https://localhost:50000/b1s/v2/CreditCards?$select=CreditCardCode,CreditCardName,GLAccount&$filter=CreditCardCode ge 123 &$orderby=CreditCardCode&$top=10&$skip=1
      ```

  - ### POST CreditCards





      Create an instance of 'CreditCards' with the given payload of type 'CreditCard' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditCards

      {
          "CompanyID": "123456789",
          "CreditCardName": "Test",
          "GLAccount": "_SYS00000000004",
          "Telephone": "61087839"
      }
      ```

  - ### PATCH CreditCards(id)





      Update an instance of 'CreditCards' with the given payload of type 'CreditCard' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CreditCards(123)

      {
          "CreditCardName": "Updated Name"
      }
      ```

  - ### DELETE CreditCards(id)





      Delete an instance of 'CreditCards' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CreditCards(123)
      ```

- ## CreditNotes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CreditNotes'. It is the clearing document for invoices and returns. If the goods were delivered to the customer and an invoice has already been created, you can partially or completely reverse the transaction by creating a credit note.


  - ### GET CreditNotes(id)





      Retrieve all or some selected properties from an instance of 'CreditNotes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditNotes(123)


      GET https://localhost:50000/b1s/v2/CreditNotes(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET CreditNotes





      Retrieve a collection of 'CreditNotes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditNotes


      GET https://localhost:50000/b1s/v2/CreditNotes?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST CreditNotes





      Create an instance of 'CreditNotes' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotes

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Price": 100,\
                  "Quantity": 1,\
                  "TaxCode": "T1"\
              }\
          ]
      }
      ```

  - ### PATCH CreditNotes(id)





      Update an instance of 'CreditNotes' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CreditNotes(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE CreditNotes(id)





      Delete an instance of 'CreditNotes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CreditNotes(123)
      ```

  - ### POST CreditNotes(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotes(123)/Close
      ```

  - ### POST CreditNotes(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotes(123)/Cancel
      ```

  - ### POST CreditNotes(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotes(123)/Reopen
      ```

  - ### POST CreditNotes(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditNotes(123)/CreateCancellationDocument
      ```

- ## CreditPaymentMethods



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CreditPaymentMethods'. It defines credit card payment methods.


  - ### GET CreditPaymentMethods(id)





      Retrieve all or some selected properties from an instance of 'CreditPaymentMethods' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditPaymentMethods(123)


      GET https://localhost:50000/b1s/v2/CreditPaymentMethods(123)?$select=PaymentMethodCode,Name,AssignedtoCreditCard
      ```

  - ### GET CreditPaymentMethods





      Retrieve a collection of 'CreditPaymentMethods' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CreditPaymentMethods


      GET https://localhost:50000/b1s/v2/CreditPaymentMethods?$select=PaymentMethodCode,Name,AssignedtoCreditCard&$filter=PaymentMethodCode ge 123 &$orderby=PaymentMethodCode&$top=10&$skip=1
      ```

  - ### POST CreditPaymentMethods





      Create an instance of 'CreditPaymentMethods' with the given payload of type 'CreditPaymentMethod' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CreditPaymentMethods

      {
          "Name": "Default 20D",
          "PaymentCode": "20D"
      }
      ```

  - ### PATCH CreditPaymentMethods(id)





      Update an instance of 'CreditPaymentMethods' with the given payload of type 'CreditPaymentMethod' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CreditPaymentMethods(123)

      {
          "MinimumPaymentAmount": "100.11"
      }
      ```

  - ### DELETE CreditPaymentMethods(id)





      Delete an instance of 'CreditPaymentMethods' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CreditPaymentMethods(123)
      ```

- ## Currencies



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Currencies'. It represents the currency codes in the Administration module.


  - ### GET Currencies(id)





      Retrieve all or some selected properties from an instance of 'Currencies' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Currencies('CNY')


      GET https://localhost:50000/b1s/v2/Currencies('CNY')?$select=Code,Name,DocumentsCode
      ```

  - ### GET Currencies





      Retrieve a collection of 'Currencies' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Currencies


      GET https://localhost:50000/b1s/v2/Currencies?$select=Code,Name,DocumentsCode&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Currencies





      Create an instance of 'Currencies' with the given payload of type 'Currency' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Currencies

      {
          "Code": "CNY",
          "DocumentsCode": "CNY",
          "InternationalDescription": "CN Yuan",
          "Name": "CNY"
      }
      ```

  - ### PATCH Currencies(id)





      Update an instance of 'Currencies' with the given payload of type 'Currency' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Currencies('CNY')

      {
          "Name": "UpdatedCurrencyName"
      }
      ```

  - ### DELETE Currencies(id)





      Delete an instance of 'Currencies' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Currencies('CNY')
      ```

- ## CustomerEquipmentCards



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CustomerEquipmentCards'. It represents the customer equipment cards. For each item sold and managed by a serial number, you can create a customer equipment card to track the after-sales services provided for this item.


  - ### GET CustomerEquipmentCards(id)





      Retrieve all or some selected properties from an instance of 'CustomerEquipmentCards' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CustomerEquipmentCards(123)


      GET https://localhost:50000/b1s/v2/CustomerEquipmentCards(123)?$select=EquipmentCardNum,CustomerCode,CustomerName
      ```

  - ### GET CustomerEquipmentCards





      Retrieve a collection of 'CustomerEquipmentCards' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CustomerEquipmentCards


      GET https://localhost:50000/b1s/v2/CustomerEquipmentCards?$select=EquipmentCardNum,CustomerCode,CustomerName&$filter=EquipmentCardNum ge 123 &$orderby=EquipmentCardNum&$top=10&$skip=1
      ```

  - ### POST CustomerEquipmentCards





      Create an instance of 'CustomerEquipmentCards' with the given payload of type 'CustomerEquipmentCard' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CustomerEquipmentCards

      {
          "CustomerCode": "C30000",
          "InstallLocation": "US location",
          "InternalSerialNum": "A6-000005",
          "ItemCode": "A00006",
          "ManufacturerSerialNum": "S1-000001"
      }
      ```

  - ### PATCH CustomerEquipmentCards(id)





      Update an instance of 'CustomerEquipmentCards' with the given payload of type 'CustomerEquipmentCard' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CustomerEquipmentCards(123)

      {
          "InstallLocation": "new US Location"
      }
      ```

  - ### DELETE CustomerEquipmentCards(id)





      Delete an instance of 'CustomerEquipmentCards' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CustomerEquipmentCards(123)
      ```

- ## CustomsDeclaration



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CustomsDeclaration'.


  - ### GET CustomsDeclaration(id)





      Retrieve all or some selected properties from an instance of 'CustomsDeclaration' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CustomsDeclaration('2')


      GET https://localhost:50000/b1s/v2/CustomsDeclaration('2')?$select=CCDNum,Date,CustomsBroker
      ```

  - ### GET CustomsDeclaration





      Retrieve a collection of 'CustomsDeclaration' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CustomsDeclaration


      GET https://localhost:50000/b1s/v2/CustomsDeclaration?$select=CCDNum,Date,CustomsBroker&$filter=startswith(CCDNum, '2') &$orderby=CCDNum&$top=10&$skip=1
      ```

  - ### POST CustomsDeclaration





      Create an instance of 'CustomsDeclaration' with the given payload of type 'CustomsDeclaration' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CustomsDeclaration

      {
          "CCDNum": "2",
          "CustomsBroker": "C01",
          "CustomsTerminal": "C01",
          "Date": "2016-08-31",
          "DocDate": "2016-08-31",
          "DocNum": "Exp./Imp. Doc. No.",
          "PaymentKey": "PID",
          "SupplyDate": "2016-08-31",
          "SupplyNum": "Supply Agreement Num"
      }
      ```

  - ### PATCH CustomsDeclaration(id)





      Update an instance of 'CustomsDeclaration' with the given payload of type 'CustomsDeclaration' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CustomsDeclaration('2')

      {
          "DocNum": "123"
      }
      ```

- ## CustomsGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CustomsGroups'. It defines custom groups, which specify the customs duty for items purchased abroad that are liable for customs.


  - ### GET CustomsGroups(id)





      Retrieve all or some selected properties from an instance of 'CustomsGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CustomsGroups(123)


      GET https://localhost:50000/b1s/v2/CustomsGroups(123)?$select=Code,Name,Number
      ```

  - ### GET CustomsGroups





      Retrieve a collection of 'CustomsGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CustomsGroups


      GET https://localhost:50000/b1s/v2/CustomsGroups?$select=Code,Name,Number&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST CustomsGroups





      Create an instance of 'CustomsGroups' with the given payload of type 'CustomsGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/CustomsGroups

      {
          "Customs": "10",
          "CustomsAllocationAccount": "_SYS00000000051",
          "CustomsExpenseAccount": "_SYS00000000085",
          "Name": "Exempt",
          "Other": "30",
          "Purchase": "20"
      }
      ```

  - ### PATCH CustomsGroups(id)





      Update an instance of 'CustomsGroups' with the given payload of type 'CustomsGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CustomsGroups(123)

      {
          "Name": "Custom exempt"
      }
      ```

  - ### DELETE CustomsGroups(id)





      Delete an instance of 'CustomsGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/CustomsGroups(123)
      ```

- ## CycleCountDeterminations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'CycleCountDeterminations'.


  - ### GET CycleCountDeterminations(id)





      Retrieve all or some selected properties from an instance of 'CycleCountDeterminations' with the given warehouse code.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CycleCountDeterminations('abc')


      GET https://localhost:50000/b1s/v2/CycleCountDeterminations('abc')?$select=WarehouseCode,CycleBy,CycleCountDeterminationSetupCollection
      ```

  - ### GET CycleCountDeterminations





      Retrieve a collection of 'CycleCountDeterminations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/CycleCountDeterminations


      GET https://localhost:50000/b1s/v2/CycleCountDeterminations?$select=WarehouseCode,CycleBy,CycleCountDeterminationSetupCollection&$filter=startswith(WarehouseCode, 'a') &$orderby=WarehouseCode&$top=10&$skip=1
      ```

  - ### PATCH CycleCountDeterminations(id)





      Update an instance of 'CycleCountDeterminations' with the given payload of type 'CycleCountDetermination' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/CycleCountDeterminations('abc')

      {
          "CycleBy": "ccdcbItemGroup"
      }
      ```

- ## DeductibleTaxes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DeductibleTaxes'.


  - ### GET DeductibleTaxes(id)





      Retrieve all or some selected properties from an instance of 'DeductibleTaxes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductibleTaxes('abc')


      GET https://localhost:50000/b1s/v2/DeductibleTaxes('abc')?$select=Code,Name,Inactive
      ```

  - ### GET DeductibleTaxes





      Retrieve a collection of 'DeductibleTaxes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductibleTaxes


      GET https://localhost:50000/b1s/v2/DeductibleTaxes?$select=Code,Name,Inactive&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST DeductibleTaxes





      Create an instance of 'DeductibleTaxes' with the given payload of type 'DeductibleTax' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeductibleTaxes

      {
          "Category": "bovcInputTax",
          "Code": "Z6",
          "DeductibleTaxRate": 10.0,
          "Inactive": "tNO",
          "Name": "Z6 name"
      }
      ```

  - ### PATCH DeductibleTaxes(id)





      Update an instance of 'DeductibleTaxes' with the given payload of type 'DeductibleTax' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DeductibleTaxes('abc')

      {
          "Category": "bovcInputTax",
          "DeductibleTaxRate": 7.0,
          "Inactive": "tYES",
          "Name": "Z6 updated name"
      }
      ```

  - ### DELETE DeductibleTaxes(id)





      Delete an instance of 'DeductibleTaxes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DeductibleTaxes('abc')
      ```

- ## DeductionTaxGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DeductionTaxGroups'. It represents withholding tax deduction groups.


  - ### GET DeductionTaxGroups(id)





      Retrieve all or some selected properties from an instance of 'DeductionTaxGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductionTaxGroups(123)


      GET https://localhost:50000/b1s/v2/DeductionTaxGroups(123)?$select=GroupKey,GroupCode,GroupName
      ```

  - ### GET DeductionTaxGroups





      Retrieve a collection of 'DeductionTaxGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductionTaxGroups


      GET https://localhost:50000/b1s/v2/DeductionTaxGroups?$select=GroupKey,GroupCode,GroupName&$filter=GroupKey ge 123 &$orderby=GroupKey&$top=10&$skip=1
      ```

  - ### POST DeductionTaxGroups





      Create an instance of 'DeductionTaxGroups' with the given payload of type 'DeductionTaxGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeductionTaxGroups

      {
          "GroupExtendedCode": "01",
          "GroupName": "Group 01",
          "MaxRedin": 0.7746
      }
      ```

  - ### PATCH DeductionTaxGroups(id)





      Update an instance of 'DeductionTaxGroups' with the given payload of type 'DeductionTaxGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DeductionTaxGroups(123)

      {
          "GroupName": "Group 02"
      }
      ```

  - ### DELETE DeductionTaxGroups(id)





      Delete an instance of 'DeductionTaxGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DeductionTaxGroups(123)
      ```

- ## DeductionTaxHierarchies



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DeductionTaxHierarchies'. It defines taxation levels to withhold from payments to vendors.


  - ### GET DeductionTaxHierarchies(id)





      Retrieve all or some selected properties from an instance of 'DeductionTaxHierarchies' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductionTaxHierarchies(123)


      GET https://localhost:50000/b1s/v2/DeductionTaxHierarchies(123)?$select=AbsEntry,BPCode,HierarchyCode
      ```

  - ### GET DeductionTaxHierarchies





      Retrieve a collection of 'DeductionTaxHierarchies' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductionTaxHierarchies


      GET https://localhost:50000/b1s/v2/DeductionTaxHierarchies?$select=AbsEntry,BPCode,HierarchyCode&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST DeductionTaxHierarchies





      Create an instance of 'DeductionTaxHierarchies' with the given payload of type 'DeductionTaxHierarchy' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeductionTaxHierarchies

      {
          "BPCode": "v001",
          "DeductionTaxHierarchies_Lines": [\
              {\
                  "DeductionPercent": "12",\
                  "MaximumTotal": "10000"\
              }\
          ],
          "HierarchyCode": "G01",
          "HierarchyName": "new hierarchy group",
          "ValidFrom": "2014-01-01",
          "ValidUntil": "2014-12-31"
      }
      ```

  - ### PATCH DeductionTaxHierarchies(id)





      Update an instance of 'DeductionTaxHierarchies' with the given payload of type 'DeductionTaxHierarchy' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DeductionTaxHierarchies(123)

      {
          "HierarchyName": "vendor hierarchy group"
      }
      ```

  - ### DELETE DeductionTaxHierarchies(id)





      Delete an instance of 'DeductionTaxHierarchies' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DeductionTaxHierarchies(123)
      ```

- ## DeductionTaxSubGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DeductionTaxSubGroups'.


  - ### GET DeductionTaxSubGroups(id)





      Retrieve all or some selected properties from an instance of 'DeductionTaxSubGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductionTaxSubGroups('99')


      GET https://localhost:50000/b1s/v2/DeductionTaxSubGroups('99')?$select=GroupCode,GroupName
      ```

  - ### GET DeductionTaxSubGroups





      Retrieve a collection of 'DeductionTaxSubGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeductionTaxSubGroups


      GET https://localhost:50000/b1s/v2/DeductionTaxSubGroups?$select=GroupCode,GroupName&$filter=startswith(GroupCode, '99') &$orderby=GroupCode&$top=10&$skip=1
      ```

  - ### POST DeductionTaxSubGroups





      Create an instance of 'DeductionTaxSubGroups' with the given payload of type 'DeductionTaxSubGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeductionTaxSubGroups

      {
          "GroupCode": "99",
          "GroupName": "test"
      }
      ```

  - ### PATCH DeductionTaxSubGroups(id)





      Update an instance of 'DeductionTaxSubGroups' with the given payload of type 'DeductionTaxSubGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DeductionTaxSubGroups('99')

      {
          "GroupName": "123"
      }
      ```

- ## DeliveryNotes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DeliveryNotes'. It is a legally binding document indicating that the shipment of goods or the delivery of services has occurred.



  - ### GET DeliveryNotes(id)





      Retrieve all or some selected properties from an instance of 'DeliveryNotes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeliveryNotes(123)


      GET https://localhost:50000/b1s/v2/DeliveryNotes(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET DeliveryNotes





      Retrieve a collection of 'DeliveryNotes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeliveryNotes


      GET https://localhost:50000/b1s/v2/DeliveryNotes?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST DeliveryNotes





      Create an instance of 'DeliveryNotes' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotes

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ]
      }
      ```

  - ### PATCH DeliveryNotes(id)





      Update an instance of 'DeliveryNotes' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DeliveryNotes(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE DeliveryNotes(id)





      Delete an instance of 'DeliveryNotes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DeliveryNotes(123)
      ```

  - ### POST DeliveryNotes(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotes(123)/Close
      ```

  - ### POST DeliveryNotes(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotes(123)/Cancel
      ```

  - ### POST DeliveryNotes(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotes(123)/Reopen
      ```

  - ### POST DeliveryNotes(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DeliveryNotes(123)/CreateCancellationDocument
      ```

- ## Departments



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Departments'.


  - ### GET Departments(id)





      Retrieve all or some selected properties from an instance of 'Departments' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Departments(123)


      GET https://localhost:50000/b1s/v2/Departments(123)?$select=Code,Name,Description
      ```

  - ### GET Departments





      Retrieve a collection of 'Departments' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Departments


      GET https://localhost:50000/b1s/v2/Departments?$select=Code,Name,Description&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Departments





      Create an instance of 'Departments' with the given payload of type 'Department' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Departments

      {
          "Code": 1,
          "Description": "General Department001",
          "Name": "General001"
      }
      ```

  - ### PATCH Departments(id)





      Update an instance of 'Departments' with the given payload of type 'Department' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Departments(123)

      {
          "Description": "General Department001"
      }
      ```

  - ### DELETE Departments(id)





      Delete an instance of 'Departments' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Departments(123)
      ```

- ## Deposits



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'Deposits'.



  - ### GET Deposits(id)






      Retrieve all or some selected properties from an instance of 'Deposits' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Deposits(123)


      GET https://localhost:50000/b1s/v2/Deposits(123)?$select=DepositNumber,AbsEntry,DepositType
      ```

  - ### GET Deposits






      Retrieve a collection of 'Deposits' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Deposits


      GET https://localhost:50000/b1s/v2/Deposits?$select=DepositNumber,AbsEntry,DepositType&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST Deposits






      Create an instance of 'Deposits' with the given payload of type 'Deposit' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Deposits

      {
          "CreditLines": [\
              {\
                  "AbsId": 1\
              }\
          ],
          "DepositAccount": "10000",
          "DepositType": "dtCredit",
          "VoucherAccount": "10100"
      }
      ```

  - ### PATCH Deposits(id)






      Update an instance of 'Deposits' with the given payload of type 'Deposit' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Deposits(123)

      {
          "JournalRemarks": "Updating existing deposit"
      }
      ```

  - ### POST Deposits(id)/CancelDeposit






      Invoke the method 'CancelDeposit' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Deposits(123)/CancelDeposit
      ```

  - ### POST Deposits(id)/CancelDepositbyCurrentSystemDate






      Invoke the method 'CancelDepositbyCurrentSystemDate' on this EntitySet with the specified id.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Deposits(123)/CancelDepositbyCurrentSystemDate
      ```

- ## DepreciationAreas



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DepreciationAreas'.


  - ### GET DepreciationAreas(id)





      Retrieve all or some selected properties from an instance of 'DepreciationAreas' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DepreciationAreas('test')


      GET https://localhost:50000/b1s/v2/DepreciationAreas('test')?$select=Code,Description,PostingOfDepreciation
      ```

  - ### GET DepreciationAreas





      Retrieve a collection of 'DepreciationAreas' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DepreciationAreas


      GET https://localhost:50000/b1s/v2/DepreciationAreas?$select=Code,Description,PostingOfDepreciation&$filter=startswith(Code, 'test') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST DepreciationAreas





      Create an instance of 'DepreciationAreas' with the given payload of type 'DepreciationArea' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepreciationAreas

      {
          "AreaType": "atPostingtoGL",
          "Code": "test",
          "Description": "test Description",
          "PostingOfDepreciation": "podIndirectPosting",
          "RetirementMethod": "rmGross"
      }
      ```

  - ### PATCH DepreciationAreas(id)





      Update an instance of 'DepreciationAreas' with the given payload of type 'DepreciationArea' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DepreciationAreas('test')

      {
          "Description": "123"
      }
      ```

  - ### DELETE DepreciationAreas(id)





      Delete an instance of 'DepreciationAreas' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DepreciationAreas('test')
      ```

- ## DepreciationTypePools



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DepreciationTypePools'.


  - ### GET DepreciationTypePools(id)





      Retrieve all or some selected properties from an instance of 'DepreciationTypePools' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DepreciationTypePools('1')


      GET https://localhost:50000/b1s/v2/DepreciationTypePools('1')?$select=Code,Description
      ```

  - ### GET DepreciationTypePools





      Retrieve a collection of 'DepreciationTypePools' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DepreciationTypePools


      GET https://localhost:50000/b1s/v2/DepreciationTypePools?$select=Code,Description&$filter=startswith(Code, '1') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST DepreciationTypePools





      Create an instance of 'DepreciationTypePools' with the given payload of type 'DepreciationTypePool' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepreciationTypePools

      {
          "Code": "1",
          "Description": "test"
      }
      ```

  - ### PATCH DepreciationTypePools(id)





      Update an instance of 'DepreciationTypePools' with the given payload of type 'DepreciationTypePool' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DepreciationTypePools('1')

      {
          "Description": "test123"
      }
      ```

  - ### DELETE DepreciationTypePools(id)





      Delete an instance of 'DepreciationTypePools' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DepreciationTypePools('1')
      ```

- ## DepreciationTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DepreciationTypes'.


  - ### GET DepreciationTypes(id)





      Retrieve all or some selected properties from an instance of 'DepreciationTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DepreciationTypes('test')


      GET https://localhost:50000/b1s/v2/DepreciationTypes('test')?$select=Code,Description,DepreciationMethod
      ```

  - ### GET DepreciationTypes





      Retrieve a collection of 'DepreciationTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DepreciationTypes


      GET https://localhost:50000/b1s/v2/DepreciationTypes?$select=Code,Description,DepreciationMethod&$filter=startswith(Code, 'test') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST DepreciationTypes





      Create an instance of 'DepreciationTypes' with the given payload of type 'DepreciationType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DepreciationTypes

      {
          "AcquisitionPeriodControl": "apcProRataTemporis",
          "AcquisitionProRataType": "aprtExactlyDailyBase",
          "CalculationBase": "cbYearly",
          "Code": "test",
          "DepreciationMethod": "dmNoDepreciation",
          "Description": "Test DepreciationTypes",
          "IncludeSalvageInDepreciation": "tNO",
          "MinimumDepreciatedValue": 0,
          "PercentageOfDepreciationReversedInRetirementYear": 0,
          "RetirementPeriodControl": "rpcProRataTemporis",
          "RetirementProRataType": "rprtExactlyDailyBase",
          "RoundYearEndBookValue": "tYES",
          "SalvagePercentage": 0,
          "StraightLineCalculationMethod": "slcmAuquisitionValueDividedByTotalUsefulLife",
          "StraightLinePercentage": 0,
          "StraightLinePeriodControlDepreciationPeriods": "slpcdpStandard",
          "StraightLinePeriodControlFactor": 1,
          "SubsequentAcquisitionPeriodControl": "sapcProRataTemporis",
          "SubsequentAcquisitionProRataType": "saprtExactlyDailyBase",
          "ValidFrom": "1900-01-01",
          "ValidTo": "2099-12-31"
      }
      ```

  - ### PATCH DepreciationTypes(id)





      Update an instance of 'DepreciationTypes' with the given payload of type 'DepreciationType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DepreciationTypes('test')

      {
          "Description": "DepreciationTypes 123"
      }
      ```

  - ### DELETE DepreciationTypes(id)





      Delete an instance of 'DepreciationTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DepreciationTypes('test')
      ```

- ## DeterminationCriterias



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'DeterminationCriterias'.



  - ### GET DeterminationCriterias(id)






      Retrieve all or some selected properties from an instance of 'DeterminationCriterias' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeterminationCriterias(2)


      GET https://localhost:50000/b1s/v2/DeterminationCriterias(2)?$select=DmcId,DeterminationCriteria,IsActive
      ```

  - ### GET DeterminationCriterias






      Retrieve a collection of 'DeterminationCriterias' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DeterminationCriterias


      GET https://localhost:50000/b1s/v2/DeterminationCriterias?$select=DmcId,DeterminationCriteria,IsActive&$filter=DmcId ge 2 &$orderby=DmcId&$top=10&$skip=1
      ```

  - ### PATCH DeterminationCriterias(id)






      Update an instance of 'DeterminationCriterias' with the given payload of type 'DeterminationCriteria' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DeterminationCriterias(2)

      {
          "IsActive": "tYES"
      }
      ```

- ## Dimensions



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Dimensions'.


  - ### GET Dimensions(id)





      Retrieve all or some selected properties from an instance of 'Dimensions' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Dimensions(1)


      GET https://localhost:50000/b1s/v2/Dimensions(1)?$select=DimensionCode,DimensionName,IsActive
      ```

  - ### GET Dimensions





      Retrieve a collection of 'Dimensions' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Dimensions


      GET https://localhost:50000/b1s/v2/Dimensions?$select=DimensionCode,DimensionName,IsActive&$filter=DimensionCode ge 1 &$orderby=DimensionCode&$top=10&$skip=1
      ```

  - ### PATCH Dimensions(id)





      Update an instance of 'Dimensions' with the given payload of type 'Dimension' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Dimensions(1)

      {
          "DimensionCode": 1,
          "DimensionDescription": "Dimension test",
          "IsActive": "tYES"
      }
      ```

- ## DistributionRules



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DistributionRules'.


  - ### GET DistributionRules(id)





      Retrieve all or some selected properties from an instance of 'DistributionRules' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DistributionRules('DR1')


      GET https://localhost:50000/b1s/v2/DistributionRules('DR1')?$select=FactorCode,FactorDescription,TotalFactor
      ```

  - ### GET DistributionRules





      Retrieve a collection of 'DistributionRules' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DistributionRules


      GET https://localhost:50000/b1s/v2/DistributionRules?$select=FactorCode,FactorDescription,TotalFactor&$filter=startswith(FactorCode, 'DR1') &$orderby=FactorCode&$top=10&$skip=1
      ```

  - ### POST DistributionRules





      Create an instance of 'DistributionRules' with the given payload of type 'DistributionRule' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DistributionRules

      {
          "Active": "tYES",
          "Direct": "N",
          "DistributionRuleLines": [\
              {\
                  "CenterCode": "1",\
                  "EffectiveFrom": "2016-09-01",\
                  "EffectiveTo": "2016-12-01",\
                  "TotalInCenter": 40\
              },\
              {\
                  "CenterCode": "2",\
                  "EffectiveFrom": "2016-09-01",\
                  "EffectiveTo": "2016-12-01",\
                  "TotalInCenter": 60\
              }\
          ],
          "FactorCode": "DR1",
          "FactorDescription": "DistributionRules1",
          "InWhichDimension": 1,
          "TotalFactor": 100
      }

      POST https://localhost:50000/b1s/v2/DistributionRules

      {
          "Active": "tYES",
          "Direct": "N",
          "DistributionRuleLines": [\
              {\
                  "CenterCode": "1",\
                  "EffectiveFrom": "2016-09-01",\
                  "EffectiveTo": "2016-12-01",\
                  "TotalInCenter": 400\
              },\
              {\
                  "CenterCode": "2",\
                  "EffectiveFrom": "2016-09-01",\
                  "EffectiveTo": "2016-12-01",\
                  "TotalInCenter": 600\
              }\
          ],
          "FactorCode": "DR1",
          "FactorDescription": "DistributionRules1",
          "InWhichDimension": 1,
          "IsFixedAmount": "tYES",
          "TotalFactor": 0
      }
      ```

  - ### PATCH DistributionRules(id)





      Update an instance of 'DistributionRules' with the given payload of type 'DistributionRule' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DistributionRules('DR1')

      {
          "DistributionRuleLines": [\
              {\
                  "CenterCode": "1",\
                  "EffectiveFrom": "2016-09-01",\
                  "EffectiveTo": "2016-12-01",\
                  "TotalInCenter": 50\
              },\
              {\
                  "CenterCode": "2",\
                  "EffectiveFrom": "2016-09-01",\
                  "EffectiveTo": "2016-12-01",\
                  "TotalInCenter": 50\
              }\
          ],
          "FactorDescription": "TEST"
      }
      ```

  - ### DELETE DistributionRules(id)





      Delete an instance of 'DistributionRules' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DistributionRules('DR1')
      ```

- ## DNFCodeSetup



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DNFCodeSetup'.


  - ### GET DNFCodeSetup(id)





      Retrieve all or some selected properties from an instance of 'DNFCodeSetup' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DNFCodeSetup(123)


      GET https://localhost:50000/b1s/v2/DNFCodeSetup(123)?$select=AbsEntry,NCMCode,DNFCode
      ```

  - ### GET DNFCodeSetup





      Retrieve a collection of 'DNFCodeSetup' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DNFCodeSetup


      GET https://localhost:50000/b1s/v2/DNFCodeSetup?$select=AbsEntry,NCMCode,DNFCode&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST DNFCodeSetup





      Create an instance of 'DNFCodeSetup' with the given payload of type 'DNFCodeSetup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DNFCodeSetup

      {
          "AbsEntry": 1,
          "DNFCode": "1113",
          "Factor": 15,
          "NCMCode": 9774,
          "UoM": "11"
      }
      ```

  - ### PATCH DNFCodeSetup(id)





      Update an instance of 'DNFCodeSetup' with the given payload of type 'DNFCodeSetup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DNFCodeSetup(123)

      {
          "DNFCode": "11131",
          "Factor": 75,
          "UoM": "112"
      }
      ```

  - ### DELETE DNFCodeSetup(id)





      Delete an instance of 'DNFCodeSetup' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DNFCodeSetup(123)
      ```

- ## DownPayments



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DownPayments'. It represents a document for ensuring that a customer is committed and will follow through with a placed order.


  - ### GET DownPayments(id)





      Retrieve all or some selected properties from an instance of 'DownPayments' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DownPayments(123)


      GET https://localhost:50000/b1s/v2/DownPayments(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET DownPayments





      Retrieve a collection of 'DownPayments' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DownPayments


      GET https://localhost:50000/b1s/v2/DownPayments?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST DownPayments





      Create an instance of 'DownPayments' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DownPayments

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ],
          "DownPaymentType": "dptInvoice"
      }
      ```

  - ### PATCH DownPayments(id)





      Update an instance of 'DownPayments' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DownPayments(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE DownPayments(id)





      Delete an instance of 'DownPayments' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DownPayments(123)
      ```

  - ### POST DownPayments(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DownPayments(123)/Close
      ```

  - ### POST DownPayments(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DownPayments(123)/Cancel
      ```

  - ### POST DownPayments(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DownPayments(123)/Reopen
      ```

  - ### POST DownPayments(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DownPayments(123)/CreateCancellationDocument
      ```

- ## Drafts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Drafts'. It is the preliminary version of a document or report.


  - ### GET Drafts(id)





      Retrieve all or some selected properties from an instance of 'Drafts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Drafts(123)


      GET https://localhost:50000/b1s/v2/Drafts(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET Drafts





      Retrieve a collection of 'Drafts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Drafts


      GET https://localhost:50000/b1s/v2/Drafts?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST Drafts





      Create an instance of 'Drafts' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Drafts

      {
          "CardCode": "c001",
          "DocObjectCode": "23",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ]
      }
      ```

  - ### PATCH Drafts(id)





      Update an instance of 'Drafts' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Drafts(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE Drafts(id)





      Delete an instance of 'Drafts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Drafts(123)
      ```

  - ### POST Drafts(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Drafts(123)/Close
      ```

  - ### POST Drafts(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Drafts(123)/Cancel
      ```

  - ### POST Drafts(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Drafts(123)/Reopen
      ```

  - ### POST Drafts(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Drafts(123)/CreateCancellationDocument
      ```

- ## DunningLetters



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DunningLetters'. It represents a list of dunning levels that is used as a template when creating a new dunning term.


  - ### GET DunningLetters(id)





      Retrieve all or some selected properties from an instance of 'DunningLetters' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DunningLetters(123)


      GET https://localhost:50000/b1s/v2/DunningLetters(123)?$select=FeeCurrency,RowNumber,LetterFormat
      ```

  - ### GET DunningLetters





      Retrieve a collection of 'DunningLetters' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DunningLetters


      GET https://localhost:50000/b1s/v2/DunningLetters?$select=FeeCurrency,RowNumber,LetterFormat&$filter=RowNumber ge 123 &$orderby=RowNumber&$top=10&$skip=1
      ```

  - ### POST DunningLetters





      Create an instance of 'DunningLetters' with the given payload of type 'DunningLetter' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DunningLetters

      {
          "Effectiveafter": "10",
          "FeeCurrency": "RMB",
          "Feeperletter": "20",
          "LetterFormat": "DUN0",
          "MinimumBalance": "2000",
          "MinimumBalanceCurrency": "RMB",
          "RowNumber": "1"
      }
      ```

  - ### PATCH DunningLetters(id)





      Update an instance of 'DunningLetters' with the given payload of type 'DunningLetter' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DunningLetters(123)

      {
          "MinimumBalance": "220"
      }
      ```

  - ### DELETE DunningLetters(id)





      Delete an instance of 'DunningLetters' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DunningLetters(123)
      ```

- ## DunningTerms



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'DunningTerms'.



  - ### GET DunningTerms(id)






      Retrieve all or some selected properties from an instance of 'DunningTerms' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DunningTerms('DT01')


      GET https://localhost:50000/b1s/v2/DunningTerms('DT01')?$select=Code,Name,GroupingMethod
      ```

  - ### GET DunningTerms






      Retrieve a collection of 'DunningTerms' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DunningTerms


      GET https://localhost:50000/b1s/v2/DunningTerms?$select=Code,Name,GroupingMethod&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST DunningTerms






      Create an instance of 'DunningTerms' with the given payload of type 'DunningTerm' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DunningTerms

      {
          "Code": "DT01",
          "DaysInMonth": "10",
          "DaysInYear": "2016",
          "DunningTermLines": [\
              {\
                  "Effectiveafter": "30",\
                  "LetterFormat": "dltDunningLetter1",\
                  "LevelNum": "001"\
              }\
          ],
          "GroupingMethod": "gmPerBP",
          "Name": "DT01"
      }
      ```

  - ### PATCH DunningTerms(id)






      Update an instance of 'DunningTerms' with the given payload of type 'DunningTerm' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DunningTerms('DT01')

      {
          "DunningTermLines": [\
              {\
                  "LevelNum": "1",\
                  "MininumBalance": "1000",\
                  "MininumBalanceCurrency": "EUR"\
              }\
          ],
          "Name": "Dunning Term 01"
      }
      ```

  - ### DELETE DunningTerms(id)






      Delete an instance of 'DunningTerms' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DunningTerms('DT01')
      ```

- ## DynamicSystemStrings



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'DynamicSystemStrings' and enables modifying a field name and format in the interface to match the terms used in your company.


  - ### GET DynamicSystemStrings(id)





      Retrieve all or some selected properties from an instance of 'DynamicSystemStrings' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DynamicSystemStrings(FormID='139',ItemID='230',ColumnID='-1')


      GET https://localhost:50000/b1s/v2/DynamicSystemStrings(FormID='139',ItemID='230',ColumnID='-1')?$select=FormID,ItemID,ColumnID
      ```

  - ### GET DynamicSystemStrings





      Retrieve a collection of 'DynamicSystemStrings' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/DynamicSystemStrings


      GET https://localhost:50000/b1s/v2/DynamicSystemStrings?$select=FormID,ItemID,ColumnID&$filter=startswith(FormID, 'a') and startswith(ItemID, 'a') and startswith(ColumnID, 'a') &$orderby=FormID,ItemID,ColumnID&$top=10&$skip=1
      ```

  - ### POST DynamicSystemStrings





      Create an instance of 'DynamicSystemStrings' with the given payload of type 'DynamicSystemString' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/DynamicSystemStrings

      {
          "ColumnID": "-1",
          "FormID": "139",
          "ItemID": "230",
          "ItemString": "new owner"
      }
      ```

  - ### PATCH DynamicSystemStrings(id)





      Update an instance of 'DynamicSystemStrings' with the given payload of type 'DynamicSystemString' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/DynamicSystemStrings(FormID='139',ItemID='230',ColumnID='-1')

      {
          "ItemString": "Order Owner"
      }
      ```

  - ### DELETE DynamicSystemStrings(id)





      Delete an instance of 'DynamicSystemStrings' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/DynamicSystemStrings(FormID='139',ItemID='230',ColumnID='-1')
      ```

- ## ElectronicFileFormats



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ElectronicFileFormats'. It depends on EFM runtime.


  - ### GET ElectronicFileFormats(id)





      Retrieve all or some selected properties from an instance of 'ElectronicFileFormats' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ElectronicFileFormats(123)


      GET https://localhost:50000/b1s/v2/ElectronicFileFormats(123)?$select=FormatID,Name,Description
      ```

  - ### GET ElectronicFileFormats





      Retrieve a collection of 'ElectronicFileFormats' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ElectronicFileFormats


      GET https://localhost:50000/b1s/v2/ElectronicFileFormats?$select=FormatID,Name,Description&$filter=FormatID ge 123 &$orderby=FormatID&$top=10&$skip=1
      ```

  - ### POST ElectronicFileFormats





      Create an instance of 'ElectronicFileFormats' with the given payload of type 'ElectronicFileFormat' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ElectronicFileFormats

      {}
      ```

  - ### PATCH ElectronicFileFormats(id)





      Update an instance of 'ElectronicFileFormats' with the given payload of type 'ElectronicFileFormat' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ElectronicFileFormats(123)

      {}
      ```

  - ### DELETE ElectronicFileFormats(id)





      Delete an instance of 'ElectronicFileFormats' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ElectronicFileFormats(123)
      ```

- ## EmailGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmailGroups'.


  - ### GET EmailGroups(id)





      Retrieve all or some selected properties from an instance of 'EmailGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmailGroups('abc')


      GET https://localhost:50000/b1s/v2/EmailGroups('abc')?$select=EmailGroupCode,EmailGroupName
      ```

  - ### GET EmailGroups





      Retrieve a collection of 'EmailGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmailGroups


      GET https://localhost:50000/b1s/v2/EmailGroups?$select=EmailGroupCode,EmailGroupName&$filter=startswith(EmailGroupCode, 'a') &$orderby=EmailGroupCode&$top=10&$skip=1
      ```

  - ### POST EmailGroups





      Create an instance of 'EmailGroups' with the given payload of type 'EmailGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmailGroups

      {
          "EmailGroupCode": "kun",
          "EmailGroupName": "cnlin"
      }
      ```

  - ### PATCH EmailGroups(id)





      Update an instance of 'EmailGroups' with the given payload of type 'EmailGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmailGroups('abc')

      {
          "EmailGroupName": "cnlin0121"
      }
      ```

  - ### DELETE EmailGroups(id)





      Delete an instance of 'EmailGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmailGroups('abc')
      ```

- ## EmployeeIDType



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmployeeIDType'.


  - ### GET EmployeeIDType(id)





      Retrieve all or some selected properties from an instance of 'EmployeeIDType' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeIDType('test')


      GET https://localhost:50000/b1s/v2/EmployeeIDType('test')?$select=IDType
      ```

  - ### GET EmployeeIDType





      Retrieve a collection of 'EmployeeIDType' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeIDType


      GET https://localhost:50000/b1s/v2/EmployeeIDType?$select=IDType&$filter=startswith(IDType, 'a') &$orderby=IDType&$top=10&$skip=1
      ```

  - ### POST EmployeeIDType





      Create an instance of 'EmployeeIDType' with the given payload of type 'EmployeeIDType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeIDType

      {
          "IDType": "test"
      }
      ```

  - ### PATCH EmployeeIDType(id)





      Update an instance of 'EmployeeIDType' with the given payload of type 'EmployeeIDType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmployeeIDType('test')

      {
          "IDType": "123"
      }
      ```

  - ### DELETE EmployeeIDType(id)





      Delete an instance of 'EmployeeIDType' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmployeeIDType('test')
      ```

- ## EmployeePosition



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmployeePosition'.


  - ### GET EmployeePosition(id)





      Retrieve all or some selected properties from an instance of 'EmployeePosition' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeePosition(2)


      GET https://localhost:50000/b1s/v2/EmployeePosition(2)?$select=PositionID,Name,Description
      ```

  - ### GET EmployeePosition





      Retrieve a collection of 'EmployeePosition' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeePosition


      GET https://localhost:50000/b1s/v2/EmployeePosition?$select=PositionID,Name,Description&$filter=PositionID ge 2 &$orderby=PositionID&$top=10&$skip=1
      ```

  - ### POST EmployeePosition





      Create an instance of 'EmployeePosition' with the given payload of type 'EmployeePosition' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeePosition

      {
          "Description": "test1",
          "Name": "test"
      }
      ```

  - ### PATCH EmployeePosition(id)





      Update an instance of 'EmployeePosition' with the given payload of type 'EmployeePosition' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmployeePosition(2)

      {
          "Description": "123"
      }
      ```

  - ### DELETE EmployeePosition(id)





      Delete an instance of 'EmployeePosition' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmployeePosition(2)
      ```

- ## EmployeeRolesSetup



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmployeeRolesSetup'.


  - ### GET EmployeeRolesSetup(id)





      Retrieve all or some selected properties from an instance of 'EmployeeRolesSetup' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeRolesSetup(1)


      GET https://localhost:50000/b1s/v2/EmployeeRolesSetup(1)?$select=TypeID,Name,Description
      ```

  - ### GET EmployeeRolesSetup





      Retrieve a collection of 'EmployeeRolesSetup' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeRolesSetup


      GET https://localhost:50000/b1s/v2/EmployeeRolesSetup?$select=TypeID,Name,Description&$filter=TypeID ge 1 &$orderby=TypeID&$top=10&$skip=1
      ```

  - ### POST EmployeeRolesSetup





      Create an instance of 'EmployeeRolesSetup' with the given payload of type 'EmployeeRoleSetup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeRolesSetup

      {
          "Description": "test",
          "Name": "test"
      }
      ```

  - ### PATCH EmployeeRolesSetup(id)





      Update an instance of 'EmployeeRolesSetup' with the given payload of type 'EmployeeRoleSetup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmployeeRolesSetup(1)

      {
          "Name": "test123"
      }
      ```

  - ### DELETE EmployeeRolesSetup(id)





      Delete an instance of 'EmployeeRolesSetup' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmployeeRolesSetup(1)
      ```

- ## EmployeesInfo



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmployeesInfo'.


  - ### GET EmployeesInfo(id)





      Retrieve all or some selected properties from an instance of 'EmployeesInfo' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeesInfo(123)


      GET https://localhost:50000/b1s/v2/EmployeesInfo(123)?$select=EmployeeID,LastName,FirstName
      ```

  - ### GET EmployeesInfo





      Retrieve a collection of 'EmployeesInfo' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeesInfo


      GET https://localhost:50000/b1s/v2/EmployeesInfo?$select=EmployeeID,LastName,FirstName&$filter=EmployeeID ge 123 &$orderby=EmployeeID&$top=10&$skip=1
      ```

  - ### POST EmployeesInfo





      Create an instance of 'EmployeesInfo' with the given payload of type 'EmployeeInfo' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeesInfo

      {
          "Branch": "-2",
          "Department": "-2",
          "FirstName": "Harry",
          "JobTitle": "Tester",
          "LastName": "Hu",
          "Remarks": "Best Employee",
          "WorkCountryCode": "US"
      }
      ```

  - ### PATCH EmployeesInfo(id)





      Update an instance of 'EmployeesInfo' with the given payload of type 'EmployeeInfo' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmployeesInfo(123)

      {
          "Remarks": "new manager"
      }
      ```

  - ### DELETE EmployeesInfo(id)





      Delete an instance of 'EmployeesInfo' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmployeesInfo(123)
      ```

  - ### POST EmployeesInfo(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeesInfo(123)/Cancel
      ```

  - ### POST EmployeesInfo(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeesInfo(123)/Close
      ```

- ## EmployeeStatus



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmployeeStatus'.


  - ### GET EmployeeStatus(id)





      Retrieve all or some selected properties from an instance of 'EmployeeStatus' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeStatus(1)


      GET https://localhost:50000/b1s/v2/EmployeeStatus(1)?$select=StatusId,Name,Description
      ```

  - ### GET EmployeeStatus





      Retrieve a collection of 'EmployeeStatus' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeStatus


      GET https://localhost:50000/b1s/v2/EmployeeStatus?$select=StatusId,Name,Description&$filter=StatusId ge 1 &$orderby=StatusId&$top=10&$skip=1
      ```

  - ### POST EmployeeStatus





      Create an instance of 'EmployeeStatus' with the given payload of type 'EmployeeStatus' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeStatus

      {
          "Description": "post",
          "Name": "post"
      }
      ```

  - ### PATCH EmployeeStatus(id)





      Update an instance of 'EmployeeStatus' with the given payload of type 'EmployeeStatus' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmployeeStatus(1)

      {
          "Description": "closed"
      }
      ```

  - ### DELETE EmployeeStatus(id)





      Delete an instance of 'EmployeeStatus' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmployeeStatus(1)
      ```

- ## EmployeeTransfers



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmployeeTransfers'.


  - ### GET EmployeeTransfers(id)





      Retrieve all or some selected properties from an instance of 'EmployeeTransfers' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeTransfers(1)


      GET https://localhost:50000/b1s/v2/EmployeeTransfers(1)?$select=TransferID,TransStartDate,TransStartTime
      ```

  - ### GET EmployeeTransfers





      Retrieve a collection of 'EmployeeTransfers' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmployeeTransfers


      GET https://localhost:50000/b1s/v2/EmployeeTransfers?$select=TransferID,TransStartDate,TransStartTime&$filter=TransferID ge 1 &$orderby=TransferID&$top=10&$skip=1
      ```

  - ### POST EmployeeTransfers





      Create an instance of 'EmployeeTransfers' with the given payload of type 'EmployeeTransfer' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmployeeTransfers

      {
          "Comment": "test",
          "Status": "ets_Processing",
          "TransEndDate": "2017-01-01",
          "TransEndTime": "08:13:00",
          "TransStartDate": "2017-01-01",
          "TransStartTime": "08:13:00",
          "TransferID": "1"
      }
      ```

  - ### PATCH EmployeeTransfers(id)





      Update an instance of 'EmployeeTransfers' with the given payload of type 'EmployeeTransfer' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmployeeTransfers(1)

      {
          "Comment": "123"
      }
      ```

  - ### DELETE EmployeeTransfers(id)





      Delete an instance of 'EmployeeTransfers' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmployeeTransfers(1)
      ```

- ## EmploymentCategorys



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EmploymentCategorys'.


  - ### GET EmploymentCategorys(id)





      Retrieve all or some selected properties from an instance of 'EmploymentCategorys' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmploymentCategorys('abc')


      GET https://localhost:50000/b1s/v2/EmploymentCategorys('abc')?$select=Code,Description
      ```

  - ### GET EmploymentCategorys





      Retrieve a collection of 'EmploymentCategorys' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EmploymentCategorys


      GET https://localhost:50000/b1s/v2/EmploymentCategorys?$select=Code,Description&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST EmploymentCategorys





      Create an instance of 'EmploymentCategorys' with the given payload of type 'EmploymentCategory' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EmploymentCategorys

      {}
      ```

  - ### PATCH EmploymentCategorys(id)





      Update an instance of 'EmploymentCategorys' with the given payload of type 'EmploymentCategory' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EmploymentCategorys('abc')

      {}
      ```

  - ### DELETE EmploymentCategorys(id)





      Delete an instance of 'EmploymentCategorys' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EmploymentCategorys('abc')
      ```

- ## EnhancedDiscountGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'EnhancedDiscountGroups'.


  - ### GET EnhancedDiscountGroups(id)





      Retrieve all or some selected properties from an instance of 'EnhancedDiscountGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EnhancedDiscountGroups(123)


      GET https://localhost:50000/b1s/v2/EnhancedDiscountGroups(123)?$select=AbsEntry,Type,ObjectCode
      ```

  - ### GET EnhancedDiscountGroups





      Retrieve a collection of 'EnhancedDiscountGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/EnhancedDiscountGroups


      GET https://localhost:50000/b1s/v2/EnhancedDiscountGroups?$select=AbsEntry,Type,ObjectCode&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST EnhancedDiscountGroups





      Create an instance of 'EnhancedDiscountGroups' with the given payload of type 'EnhancedDiscountGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/EnhancedDiscountGroups

      {
          "Active": "tYES",
          "DiscountRelations": "dgrLowestDiscount",
          "ObjectCode": "101",
          "Type": "dgt_CustomerGroup"
      }
      ```

  - ### PATCH EnhancedDiscountGroups(id)





      Update an instance of 'EnhancedDiscountGroups' with the given payload of type 'EnhancedDiscountGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/EnhancedDiscountGroups(123)

      {
          "Active": "tNO"
      }
      ```

  - ### DELETE EnhancedDiscountGroups(id)





      Delete an instance of 'EnhancedDiscountGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/EnhancedDiscountGroups(123)
      ```

- ## ExceptionalEvents



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ExceptionalEvents'.


  - ### GET ExceptionalEvents(id)





      Retrieve all or some selected properties from an instance of 'ExceptionalEvents' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ExceptionalEvents('abc')


      GET https://localhost:50000/b1s/v2/ExceptionalEvents('abc')?$select=Code,Description
      ```

  - ### GET ExceptionalEvents





      Retrieve a collection of 'ExceptionalEvents' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ExceptionalEvents


      GET https://localhost:50000/b1s/v2/ExceptionalEvents?$select=Code,Description&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ExceptionalEvents





      Create an instance of 'ExceptionalEvents' with the given payload of type 'ExceptionalEvent' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExceptionalEvents

      {}
      ```

  - ### PATCH ExceptionalEvents(id)





      Update an instance of 'ExceptionalEvents' with the given payload of type 'ExceptionalEvent' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ExceptionalEvents('abc')

      {}
      ```

  - ### DELETE ExceptionalEvents(id)





      Delete an instance of 'ExceptionalEvents' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ExceptionalEvents('abc')
      ```

- ## ExtendedTranslations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ExtendedTranslations'.


  - ### GET ExtendedTranslations(id)





      Retrieve all or some selected properties from an instance of 'ExtendedTranslations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ExtendedTranslations(1)


      GET https://localhost:50000/b1s/v2/ExtendedTranslations(1)?$select=DocEntry,Category,ID
      ```

  - ### GET ExtendedTranslations





      Retrieve a collection of 'ExtendedTranslations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ExtendedTranslations


      GET https://localhost:50000/b1s/v2/ExtendedTranslations?$select=DocEntry,Category,ID&$filter=DocEntry ge 1 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST ExtendedTranslations





      Create an instance of 'ExtendedTranslations' with the given payload of type 'ExtendedTranslation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ExtendedTranslations

      {
          "Category": "asEFMItem",
          "ID": "test",
          "SecondaryID": "SecondaryID"
      }
      ```

  - ### PATCH ExtendedTranslations(id)





      Update an instance of 'ExtendedTranslations' with the given payload of type 'ExtendedTranslation' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ExtendedTranslations(1)

      {
          "ID": "123"
      }
      ```

  - ### DELETE ExtendedTranslations(id)





      Delete an instance of 'ExtendedTranslations' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ExtendedTranslations(1)
      ```

- ## FAAccountDeterminations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'FAAccountDeterminations'.


  - ### GET FAAccountDeterminations(id)





      Retrieve all or some selected properties from an instance of 'FAAccountDeterminations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FAAccountDeterminations('test')


      GET https://localhost:50000/b1s/v2/FAAccountDeterminations('test')?$select=Code,Description,AssetBalanceSheetAccount
      ```

  - ### GET FAAccountDeterminations





      Retrieve a collection of 'FAAccountDeterminations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FAAccountDeterminations


      GET https://localhost:50000/b1s/v2/FAAccountDeterminations?$select=Code,Description,AssetBalanceSheetAccount&$filter=startswith(Code, 'test') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST FAAccountDeterminations





      Create an instance of 'FAAccountDeterminations' with the given payload of type 'FAAccountDetermination' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FAAccountDeterminations

      {
          "AccumulatedOrdinaryDepr": "2180",
          "AccumulatedSpecialDepr": "2185",
          "AccumulatedUnplannedDepr": "2182",
          "AssetBalanceSheetAccount": "0027",
          "ClearingAccountAcquisition": "2307",
          "Code": "test",
          "Description": "Immaterielle Verm.",
          "LeavewithExpenseNBVGross": "2310",
          "LeavewithRevenueNBVGross": "2315",
          "OrdinaryDepreciation": "4822",
          "RetirementwithExpenseNet": "4850",
          "RetirementwithRevenueNet": "4850",
          "RevaluationReserveAccount": "4850",
          "RevaluationReserveClearing": "4850",
          "RevenueAccountforRetirement": "8837",
          "RevenueClearingAccount": "4850",
          "RevenuefromAssetSalesNet": "4850",
          "SpecialDepreciation": "4850",
          "UnplannedDepreciation": "4826"
      }
      ```

  - ### PATCH FAAccountDeterminations(id)





      Update an instance of 'FAAccountDeterminations' with the given payload of type 'FAAccountDetermination' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/FAAccountDeterminations('test')

      {
          "RevenueClearingAccount": "2310"
      }
      ```

  - ### DELETE FAAccountDeterminations(id)





      Delete an instance of 'FAAccountDeterminations' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/FAAccountDeterminations('test')
      ```

- ## FactoringIndicators



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'FactoringIndicators'. It defines keys that can be recorded in certain journal entries and used as selection criteria in various reports.


  - ### GET FactoringIndicators(id)





      Retrieve all or some selected properties from an instance of 'FactoringIndicators' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FactoringIndicators('abc')


      GET https://localhost:50000/b1s/v2/FactoringIndicators('abc')?$select=IndicatorCode,IndicatorName
      ```

  - ### GET FactoringIndicators





      Retrieve a collection of 'FactoringIndicators' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FactoringIndicators


      GET https://localhost:50000/b1s/v2/FactoringIndicators?$select=IndicatorCode,IndicatorName&$filter=startswith(IndicatorCode, 'a') &$orderby=IndicatorCode&$top=10&$skip=1
      ```

  - ### POST FactoringIndicators





      Create an instance of 'FactoringIndicators' with the given payload of type 'FactoringIndicator' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FactoringIndicators

      {
          "IndicatorCode": "abc",
          "IndicatorName": "new indicator"
      }
      ```

  - ### PATCH FactoringIndicators(id)





      Update an instance of 'FactoringIndicators' with the given payload of type 'FactoringIndicator' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/FactoringIndicators('abc')

      {
          "IndicatorName": "customer indicator"
      }
      ```

  - ### DELETE FactoringIndicators(id)





      Delete an instance of 'FactoringIndicators' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/FactoringIndicators('abc')
      ```

- ## FinancialYears



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'FinancialYears'.


  - ### GET FinancialYears(id)





      Retrieve all or some selected properties from an instance of 'FinancialYears' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FinancialYears(1)


      GET https://localhost:50000/b1s/v2/FinancialYears(1)?$select=AbsEntry,Code,Description
      ```

  - ### GET FinancialYears





      Retrieve a collection of 'FinancialYears' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FinancialYears


      GET https://localhost:50000/b1s/v2/FinancialYears?$select=AbsEntry,Code,Description&$filter=AbsEntry ge 1 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST FinancialYears





      Create an instance of 'FinancialYears' with the given payload of type 'FinancialYear' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FinancialYears

      {
          "AssessYear": "201718",
          "Code": "201617",
          "Description": "201617",
          "EndDate": "2017-08-31",
          "StartDate": "2016-09-01"
      }
      ```

  - ### PATCH FinancialYears(id)





      Update an instance of 'FinancialYears' with the given payload of type 'FinancialYear' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/FinancialYears(1)

      {
          "Description": "TEST"
      }
      ```

  - ### DELETE FinancialYears(id)





      Delete an instance of 'FinancialYears' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/FinancialYears(1)
      ```

- ## FiscalPrinter



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'FiscalPrinter'.


  - ### GET FiscalPrinter(id)





      Retrieve all or some selected properties from an instance of 'FiscalPrinter' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FiscalPrinter('1')


      GET https://localhost:50000/b1s/v2/FiscalPrinter('1')?$select=EquipmentNo,Model,ManufacturerSerialN
      ```

  - ### GET FiscalPrinter





      Retrieve a collection of 'FiscalPrinter' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FiscalPrinter


      GET https://localhost:50000/b1s/v2/FiscalPrinter?$select=EquipmentNo,Model,ManufacturerSerialN&$filter=startswith(EquipmentNo, '1') &$orderby=EquipmentNo&$top=10&$skip=1
      ```

  - ### POST FiscalPrinter





      Create an instance of 'FiscalPrinter' with the given payload of type 'FiscalPrinter' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FiscalPrinter

      {
          "EquipmentNo": "1",
          "FiscalDocumentModel": "FM",
          "ManufacturerSerialN": "ManufacturerSerialN",
          "Model": "Model",
          "RegisterNo": "0123456789"
      }
      ```

  - ### PATCH FiscalPrinter(id)





      Update an instance of 'FiscalPrinter' with the given payload of type 'FiscalPrinter' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/FiscalPrinter('1')

      {
          "EquipmentNo": "1",
          "FiscalDocumentModel": "FM",
          "ManufacturerSerialN": "ManufacturerSerialN",
          "Model": "Model",
          "RegisterNo": "0123456789"
      }
      ```

  - ### DELETE FiscalPrinter(id)





      Delete an instance of 'FiscalPrinter' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/FiscalPrinter('1')
      ```

- ## FormattedSearches



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'FormattedSearches'. It allows to assign a formatted search function to a specified field, so that SAP Business One users can enter values, originated by a pre-defined search process, to the field.


  - ### GET FormattedSearches(id)





      Retrieve all or some selected properties from an instance of 'FormattedSearches' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FormattedSearches(24488)


      GET https://localhost:50000/b1s/v2/FormattedSearches(24488)?$select=FormID,ItemID,ColumnID
      ```

  - ### GET FormattedSearches





      Retrieve a collection of 'FormattedSearches' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FormattedSearches


      GET https://localhost:50000/b1s/v2/FormattedSearches?$select=FormID,ItemID,ColumnID&$filter=Index ge 24488 &$orderby=Index&$top=10&$skip=1
      ```

  - ### POST FormattedSearches





      Create an instance of 'FormattedSearches' with the given payload of type 'FormattedSearche' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/FormattedSearches

      {
          "Action": "bofsaValidValues",
          "ByField": "tYES",
          "ColumnID": "-1",
          "FormID": "139",
          "Index": "24488",
          "ItemID": "16"
      }
      ```

  - ### PATCH FormattedSearches(id)





      Update an instance of 'FormattedSearches' with the given payload of type 'FormattedSearche' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/FormattedSearches(24488)

      {
          "ItemID": "29"
      }
      ```

  - ### DELETE FormattedSearches(id)





      Delete an instance of 'FormattedSearches' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/FormattedSearches(24488)
      ```

- ## FormPreferences



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'FormPreferences'.


  - ### GET FormPreferences(id)





      Retrieve all or some selected properties from an instance of 'FormPreferences' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FormPreferences(User=123,FormID='abc',ItemNumber='abc',Column='abc')


      GET https://localhost:50000/b1s/v2/FormPreferences(User=123,FormID='abc',ItemNumber='abc',Column='abc')?$select=User,FormID,ItemNumber
      ```

  - ### GET FormPreferences





      Retrieve a collection of 'FormPreferences' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/FormPreferences


      GET https://localhost:50000/b1s/v2/FormPreferences?$select=User,FormID,ItemNumber&$filter=User ge 123 and startswith(FormID, 'a') and startswith(ItemNumber, 'a') and startswith(Column, 'a') &$orderby=User,FormID,ItemNumber,Column&$top=10&$skip=1
      ```

  - ### PATCH FormPreferences(id)





      Update an instance of 'FormPreferences' with the given payload of type 'ColumnPreferences' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/FormPreferences(User=123,FormID='abc',ItemNumber='abc',Column='abc')

      {
          "VisibleInExpanded": "tNO"
      }
      ```

  - ### DELETE FormPreferences(id)





      Delete an instance of 'FormPreferences' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/FormPreferences(User=123,FormID='abc',ItemNumber='abc',Column='abc')
      ```

- ## Forms1099



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Forms1099'. It defines new Form 1099 types in addition to the existing types: 1099 Miscellaneous, 1099 Interest, and 1099 Dividends.


  - ### GET Forms1099(id)





      Retrieve all or some selected properties from an instance of 'Forms1099' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Forms1099(123)


      GET https://localhost:50000/b1s/v2/Forms1099(123)?$select=FormCode,Form1099,Boxes1099
      ```

  - ### GET Forms1099





      Retrieve a collection of 'Forms1099' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Forms1099


      GET https://localhost:50000/b1s/v2/Forms1099?$select=FormCode,Form1099,Boxes1099&$filter=FormCode ge 123 &$orderby=FormCode&$top=10&$skip=1
      ```

  - ### POST Forms1099





      Create an instance of 'Forms1099' with the given payload of type 'Forms1099' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Forms1099

      {
          "Boxes1099": [\
              {\
                  "Box1099": "01",\
                  "BoxDescription": "Foreign tax paid",\
                  "Minimum1099Amount": "11"\
              }\
          ],
          "Form1099": "1099 Tax"
      }
      ```

  - ### PATCH Forms1099(id)





      Update an instance of 'Forms1099' with the given payload of type 'Forms1099' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Forms1099(123)

      {
          "Boxes1099": [\
              {\
                  "Minimum1099Amount": "30"\
              }\
          ]
      }
      ```

  - ### DELETE Forms1099(id)





      Delete an instance of 'Forms1099' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Forms1099(123)
      ```

- ## GLAccountAdvancedRules



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'GLAccountAdvancedRules'.


  - ### GET GLAccountAdvancedRules(id)





      Retrieve all or some selected properties from an instance of 'GLAccountAdvancedRules' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/GLAccountAdvancedRules(8)


      GET https://localhost:50000/b1s/v2/GLAccountAdvancedRules(8)?$select=AbsoluteEntry,Period,BeginningofFinancialYear
      ```

  - ### GET GLAccountAdvancedRules





      Retrieve a collection of 'GLAccountAdvancedRules' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/GLAccountAdvancedRules


      GET https://localhost:50000/b1s/v2/GLAccountAdvancedRules?$select=AbsoluteEntry,Period,BeginningofFinancialYear&$filter=AbsoluteEntry ge 123 &$orderby=AbsoluteEntry&$top=10&$skip=1
      ```

  - ### POST GLAccountAdvancedRules





      Create an instance of 'GLAccountAdvancedRules' with the given payload of type 'GLAccountAdvancedRule' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GLAccountAdvancedRules

      {
          "AbsoluteEntry": 1,
          "BeginningofFinancialYear": "2016-01-01",
          "Code": "Test1",
          "Description": "Test Determination Rules1",
          "EUExpensesAccount": "2730",
          "EURevenuesAccount": "2725",
          "ExpenseClearingAct": "2739",
          "ExpensesAccount": "2720",
          "FinancialYear": 2016,
          "ForeignExpensAcc": "2735",
          "ForeignRevenueAcc": "2732",
          "FromDate": "2016-01-01",
          "IsActive": "tNO",
          "Period": "2016",
          "RevenuesAccount": "2715",
          "ToDate": "2016-12-31",
          "Warehouse": "01"
      }
      ```

  - ### PATCH GLAccountAdvancedRules(id)





      Update an instance of 'GLAccountAdvancedRules' with the given payload of type 'GLAccountAdvancedRule' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/GLAccountAdvancedRules(8)

      {
          "AbsoluteEntry": 1,
          "Description": "Test Determination Rules123",
          "IsActive": "tYES"
      }
      ```

  - ### DELETE GLAccountAdvancedRules(id)





      Delete an instance of 'GLAccountAdvancedRules' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/GLAccountAdvancedRules(8)
      ```

- ## GoodsReturnRequest



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'GoodsReturnRequest'. A return is the clearing document for a delivery.


  - ### GET GoodsReturnRequest(id)





      Retrieve all or some selected properties from an instance of 'GoodsReturnRequest' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/GoodsReturnRequest(123)


      GET https://localhost:50000/b1s/v2/GoodsReturnRequest(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET GoodsReturnRequest





      Retrieve a collection of 'GoodsReturnRequest' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/GoodsReturnRequest


      GET https://localhost:50000/b1s/v2/GoodsReturnRequest?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST GoodsReturnRequest





      Create an instance of 'GoodsReturnRequest' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequest

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH GoodsReturnRequest(id)





      Update an instance of 'GoodsReturnRequest' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/GoodsReturnRequest(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE GoodsReturnRequest(id)





      Delete an instance of 'GoodsReturnRequest' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/GoodsReturnRequest(123)
      ```

  - ### POST GoodsReturnRequest(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequest(123)/Close
      ```

  - ### POST GoodsReturnRequest(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequest(123)/Cancel
      ```

  - ### POST GoodsReturnRequest(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequest(123)/Reopen
      ```

  - ### POST GoodsReturnRequest(id)/SaveDraftToDocument





      Invoke the method 'SaveDraftToDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequest(123)/SaveDraftToDocument
      ```

  - ### POST GoodsReturnRequest(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GoodsReturnRequest(123)/CreateCancellationDocument
      ```

- ## GovPayCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'GovPayCodes'.


  - ### GET GovPayCodes(id)





      Retrieve all or some selected properties from an instance of 'GovPayCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/GovPayCodes(123)


      GET https://localhost:50000/b1s/v2/GovPayCodes(123)?$select=AbsId,Code,Descr
      ```

  - ### GET GovPayCodes





      Retrieve a collection of 'GovPayCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/GovPayCodes


      GET https://localhost:50000/b1s/v2/GovPayCodes?$select=AbsId,Code,Descr&$filter=AbsId ge 123 &$orderby=AbsId&$top=10&$skip=1
      ```

  - ### POST GovPayCodes





      Create an instance of 'GovPayCodes' with the given payload of type 'GovPayCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/GovPayCodes

      {
          "AbsId": 1,
          "Code": "c1",
          "Descr": "c1",
          "GovPayCodeAuthorities": [],
          "Prdcity": "gpcpMonth",
          "StateTax": "tNO"
      }
      ```

  - ### PATCH GovPayCodes(id)





      Update an instance of 'GovPayCodes' with the given payload of type 'GovPayCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/GovPayCodes(123)

      {
          "Descr": "c1211"
      }
      ```

  - ### DELETE GovPayCodes(id)





      Delete an instance of 'GovPayCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/GovPayCodes(123)
      ```

- ## Holidays



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Holidays'.


  - ### GET Holidays(id)





      Retrieve all or some selected properties from an instance of 'Holidays' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Holidays('holiday1')


      GET https://localhost:50000/b1s/v2/Holidays('holiday1')?$select=HolidayCode,WeekendFrom,WeekendTO
      ```

  - ### GET Holidays





      Retrieve a collection of 'Holidays' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Holidays


      GET https://localhost:50000/b1s/v2/Holidays?$select=HolidayCode,WeekendFrom,WeekendTO&$filter=startswith(HolidayCode, 'h') &$orderby=HolidayCode&$top=10&$skip=1
      ```

  - ### POST Holidays





      Create an instance of 'Holidays' with the given payload of type 'Holiday' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Holidays

      {
          "HolidayCode": "holiday1",
          "HolidayDates": [\
              {\
                  "EndDate": "2020-01-02",\
                  "Remarks": "test",\
                  "StartDate": "2020-01-01"\
              }\
          ],
          "IgnoreWeekend": "N",
          "IsCurrentYear": "tYES",
          "WeekNoRule": "fromFirstFourDayWeek",
          "WeekendFrom": "Monday",
          "WeekendTO": "Tuesday"
      }
      ```

  - ### PATCH Holidays(id)





      Update an instance of 'Holidays' with the given payload of type 'Holiday' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Holidays('holiday1')

      {
          "HolidayDates": [\
              {\
                  "EndDate": "2020-01-02",\
                  "HolidayCode": "holiday1",\
                  "Remarks": "newRemarks",\
                  "StartDate": "2020-01-01"\
              }\
          ]
      }
      ```

  - ### DELETE Holidays(id)





      Delete an instance of 'Holidays' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Holidays('holiday1')
      ```

- ## HouseBankAccounts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'HouseBankAccounts'.


  - ### GET HouseBankAccounts(id)





      Retrieve all or some selected properties from an instance of 'HouseBankAccounts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/HouseBankAccounts(123)


      GET https://localhost:50000/b1s/v2/HouseBankAccounts(123)?$select=BankCode,AccNo,Branch
      ```

  - ### GET HouseBankAccounts





      Retrieve a collection of 'HouseBankAccounts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/HouseBankAccounts


      GET https://localhost:50000/b1s/v2/HouseBankAccounts?$select=BankCode,AccNo,Branch&$filter=AbsoluteEntry ge 123 &$orderby=AbsoluteEntry&$top=10&$skip=1
      ```

  - ### POST HouseBankAccounts





      Create an instance of 'HouseBankAccounts' with the given payload of type 'HouseBankAccount' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/HouseBankAccounts

      {
          "AccNo": "11123456",
          "BankCode": "HSBC",
          "BankKey": "6",
          "Branch": "123",
          "Country": "US",
          "GLAccount": "_SYS00000000001",
          "GLInterimAccount": "_SYS00000000052",
          "ZipCode": "201200"
      }
      ```

  - ### PATCH HouseBankAccounts(id)





      Update an instance of 'HouseBankAccounts' with the given payload of type 'HouseBankAccount' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/HouseBankAccounts(123)

      {
          "ZipCode": "200-10"
      }
      ```

  - ### DELETE HouseBankAccounts(id)





      Delete an instance of 'HouseBankAccounts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/HouseBankAccounts(123)
      ```

- ## IncomingPayments



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'IncomingPayments'. It represents incoming payments from customers or, for returned goods, from vendors. Available payment methods are cash, credit cards, checks, bank transfers, and in some localizations, bills of exchange.


  - ### GET IncomingPayments(id)





      Retrieve all or some selected properties from an instance of 'IncomingPayments' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IncomingPayments(123)


      GET https://localhost:50000/b1s/v2/IncomingPayments(123)?$select=DocNum,DocType,HandWritten
      ```

  - ### GET IncomingPayments





      Retrieve a collection of 'IncomingPayments' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IncomingPayments


      GET https://localhost:50000/b1s/v2/IncomingPayments?$select=DocNum,DocType,HandWritten&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST IncomingPayments





      Create an instance of 'IncomingPayments' with the given payload of type 'Payment' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IncomingPayments

      {
          "CardCode": "c001",
          "CashAccount": "_SYS00000000002",
          "CashFlowAssignments": [\
              {\
                  "AmountLC": "110",\
                  "PaymentMeans": "pmtCash"\
              }\
          ],
          "CashSum": "110"
      }
      ```

  - ### PATCH IncomingPayments(id)





      Update an instance of 'IncomingPayments' with the given payload of type 'Payment' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/IncomingPayments(123)

      {
          "Remarks": "new comments - modified by Service Layer"
      }
      ```

  - ### POST IncomingPayments(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IncomingPayments(123)/Cancel
      ```

  - ### POST IncomingPayments(id)/GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IncomingPayments(123)/GetApprovalTemplates
      ```

  - ### POST IncomingPayments(id)/CancelbyCurrentSystemDate





      Invoke the method 'CancelbyCurrentSystemDate' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IncomingPayments(123)/CancelbyCurrentSystemDate
      ```

  - ### POST IncomingPayments(id)/RequestApproveCancellation





      Invoke the method 'RequestApproveCancellation' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IncomingPayments(123)/RequestApproveCancellation
      ```

- ## IndiaHsn



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'IndiaHsn'.


  - ### GET IndiaHsn(id)





      Retrieve all or some selected properties from an instance of 'IndiaHsn' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IndiaHsn(123)


      GET https://localhost:50000/b1s/v2/IndiaHsn(123)?$select=AbsEntry
      ```

  - ### GET IndiaHsn





      Retrieve a collection of 'IndiaHsn' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IndiaHsn


      GET https://localhost:50000/b1s/v2/IndiaHsn?$select=AbsEntry&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST IndiaHsn





      Create an instance of 'IndiaHsn' with the given payload of type 'IndiaHsn' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IndiaHsn

      {
          "AbsEntry": 1,
          "Chapter": "07",
          "Description": "Test for HSN",
          "Heading": "01",
          "SubHeading": "0102"
      }
      ```

  - ### PATCH IndiaHsn(id)





      Update an instance of 'IndiaHsn' with the given payload of type 'IndiaHsn' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/IndiaHsn(123)

      {
          "Chapter": "08",
          "Description": "Update HSN",
          "Heading": "01",
          "SubHeading": "0102"
      }
      ```

  - ### DELETE IndiaHsn(id)





      Delete an instance of 'IndiaHsn' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/IndiaHsn(123)
      ```

- ## Industries



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Industries'. It represents the industries list from which an industry can be associated with a sales opportunity.


  - ### GET Industries(id)





      Retrieve all or some selected properties from an instance of 'Industries' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Industries(123)


      GET https://localhost:50000/b1s/v2/Industries(123)?$select=IndustryDescription,IndustryName,IndustryCode
      ```

  - ### GET Industries





      Retrieve a collection of 'Industries' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Industries


      GET https://localhost:50000/b1s/v2/Industries?$select=IndustryDescription,IndustryName,IndustryCode&$filter=IndustryCode ge 123 &$orderby=IndustryCode&$top=10&$skip=1
      ```

  - ### POST Industries





      Create an instance of 'Industries' with the given payload of type 'Industry' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Industries

      {
          "IndustryDescription": "chemical industry",
          "IndustryName": "chemical"
      }
      ```

  - ### PATCH Industries(id)





      Update an instance of 'Industries' with the given payload of type 'Industry' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Industries(123)

      {
          "IndustryDescription": "oil"
      }
      ```

  - ### DELETE Industries(id)





      Delete an instance of 'Industries' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Industries(123)
      ```

- ## IntegrationPackagesConfigure



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'IntegrationPackagesConfigure'.


  - ### GET IntegrationPackagesConfigure(id)





      Retrieve all or some selected properties from an instance of 'IntegrationPackagesConfigure' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IntegrationPackagesConfigure(123)


      GET https://localhost:50000/b1s/v2/IntegrationPackagesConfigure(123)?$select=AbsEntry,Code,Name
      ```

  - ### GET IntegrationPackagesConfigure





      Retrieve a collection of 'IntegrationPackagesConfigure' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IntegrationPackagesConfigure


      GET https://localhost:50000/b1s/v2/IntegrationPackagesConfigure?$select=AbsEntry,Code,Name&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST IntegrationPackagesConfigure





      Create an instance of 'IntegrationPackagesConfigure' with the given payload of type 'IntegrationPackageConfigure' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IntegrationPackagesConfigure

      {}
      ```

  - ### PATCH IntegrationPackagesConfigure(id)





      Update an instance of 'IntegrationPackagesConfigure' with the given payload of type 'IntegrationPackageConfigure' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/IntegrationPackagesConfigure(123)

      {
          "IsEnable": "tYES"
      }
      ```

  - ### DELETE IntegrationPackagesConfigure(id)





      Delete an instance of 'IntegrationPackagesConfigure' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/IntegrationPackagesConfigure(123)
      ```

- ## InternalReconciliations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InternalReconciliations'.


  - ### GET InternalReconciliations(id)





      Retrieve all or some selected properties from an instance of 'InternalReconciliations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InternalReconciliations(123)


      GET https://localhost:50000/b1s/v2/InternalReconciliations(123)?$select=ReconNum,ReconDate,CardOrAccount
      ```

  - ### POST InternalReconciliations





      Create an instance of 'InternalReconciliations' with the given payload of type 'InternalReconciliation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InternalReconciliations

      {
          "CardOrAccount": "coaCard",
          "InternalReconciliationOpenTransRows": [\
              {\
                  "CashDiscount": null,\
                  "CreditOrDebit": "codDebit",\
                  "ReconcileAmount": 10,\
                  "Selected": "tYES",\
                  "ShortName": "v01",\
                  "SrcObjAbs": 5,\
                  "SrcObjTyp": "46",\
                  "TransId": 41,\
                  "TransRowId": 1\
              },\
              {\
                  "CashDiscount": null,\
                  "CreditOrDebit": "codCredit",\
                  "ReconcileAmount": 10,\
                  "Selected": "tYES",\
                  "ShortName": "v01",\
                  "SrcObjAbs": 11,\
                  "SrcObjTyp": "18",\
                  "TransId": 43,\
                  "TransRowId": 0\
              }\
          ],
          "ReconDate": "2017-11-15"
      }
      ```

- ## IntrastatConfiguration



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'IntrastatConfiguration'.


  - ### GET IntrastatConfiguration(id)





      Retrieve all or some selected properties from an instance of 'IntrastatConfiguration' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IntrastatConfiguration(123)


      GET https://localhost:50000/b1s/v2/IntrastatConfiguration(123)?$select=AbsEntry,ConfType,Code
      ```

  - ### GET IntrastatConfiguration





      Retrieve a collection of 'IntrastatConfiguration' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/IntrastatConfiguration


      GET https://localhost:50000/b1s/v2/IntrastatConfiguration?$select=AbsEntry,ConfType,Code&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST IntrastatConfiguration





      Create an instance of 'IntrastatConfiguration' with the given payload of type 'IntrastatConfiguration' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/IntrastatConfiguration

      {
          "AbsEntry": 1,
          "Code": "c/k11",
          "ConfID": "M:c/k:::",
          "ConfType": "enAdditionalMeasureUnit",
          "Country": null,
          "DateFrom": null,
          "DateTo": null,
          "Descr": "test Quantidade de quilates (1 quilate metr. = 2 ?10-4 kg)",
          "Export": "tYES",
          "Import": "tYES",
          "PrcstVal": 0,
          "StatCode": "",
          "SuppUnit": null,
          "TriangDeal": null
      }
      ```

  - ### PATCH IntrastatConfiguration(id)





      Update an instance of 'IntrastatConfiguration' with the given payload of type 'IntrastatConfiguration' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/IntrastatConfiguration(123)

      {}
      ```

  - ### DELETE IntrastatConfiguration(id)





      Delete an instance of 'IntrastatConfiguration' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/IntrastatConfiguration(123)
      ```

- ## InventoryCountings



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InventoryCountings'.


  - ### GET InventoryCountings(id)





      Retrieve all or some selected properties from an instance of 'InventoryCountings' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryCountings(123)


      GET https://localhost:50000/b1s/v2/InventoryCountings(123)?$select=DocumentEntry,DocumentNumber,Series
      ```

  - ### GET InventoryCountings





      Retrieve a collection of 'InventoryCountings' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryCountings


      GET https://localhost:50000/b1s/v2/InventoryCountings?$select=DocumentEntry,DocumentNumber,Series&$filter=DocumentEntry ge 123 &$orderby=DocumentEntry&$top=10&$skip=1
      ```

  - ### POST InventoryCountings





      Create an instance of 'InventoryCountings' with the given payload of type 'InventoryCounting' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryCountings

      {
          "InventoryCountingLines": [\
              {\
                  "ItemCode": "I003",\
                  "WarehouseCode": "01"\
              }\
          ]
      }
      ```

  - ### PATCH InventoryCountings(id)





      Update an instance of 'InventoryCountings' with the given payload of type 'InventoryCounting' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/InventoryCountings(123)

      {
          "Remarks": "updated by ServiceLayer"
      }
      ```

  - ### DELETE InventoryCountings(id)





      Delete an instance of 'InventoryCountings' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/InventoryCountings(123)
      ```

  - ### POST InventoryCountings(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryCountings(123)/Close
      ```

- ## InventoryCycles



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InventoryCycles'. It allows to set up cycles of inventory counts and order intervals.


  - ### GET InventoryCycles(id)





      Retrieve all or some selected properties from an instance of 'InventoryCycles' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryCycles(123)


      GET https://localhost:50000/b1s/v2/InventoryCycles(123)?$select=CycleCode,CycleName,Frequency
      ```

  - ### GET InventoryCycles





      Retrieve a collection of 'InventoryCycles' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryCycles


      GET https://localhost:50000/b1s/v2/InventoryCycles?$select=CycleCode,CycleName,Frequency&$filter=CycleCode ge 123 &$orderby=CycleCode&$top=10&$skip=1
      ```

  - ### POST InventoryCycles





      Create an instance of 'InventoryCycles' with the given payload of type 'InventoryCycles' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryCycles

      {
          "CycleName": "DailyCycle",
          "Frequency": "bof_Daily"
      }
      ```

  - ### PATCH InventoryCycles(id)





      Update an instance of 'InventoryCycles' with the given payload of type 'InventoryCycles' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/InventoryCycles(123)

      {
          "Frequency": "bof_OneTime"
      }
      ```

  - ### DELETE InventoryCycles(id)





      Delete an instance of 'InventoryCycles' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/InventoryCycles(123)
      ```

- ## InventoryGenEntries



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InventoryGenEntries'. It represents inventory gains in quantities not resulting from doing business with vendors, for example, receipt from production.


  - ### GET InventoryGenEntries(id)





      Retrieve all or some selected properties from an instance of 'InventoryGenEntries' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryGenEntries(123)


      GET https://localhost:50000/b1s/v2/InventoryGenEntries(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET InventoryGenEntries





      Retrieve a collection of 'InventoryGenEntries' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryGenEntries


      GET https://localhost:50000/b1s/v2/InventoryGenEntries?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST InventoryGenEntries





      Create an instance of 'InventoryGenEntries' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenEntries

      {
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "UnitPrice": "1"\
              }\
          ]
      }

      POST https://localhost:50000/b1s/v2/InventoryGenEntries

      {
          "DocDate": "20170604",
          "DocDueDate": "20170604",
          "DocumentLines": [\
              {\
                  "BaseEntry": "12861",\
                  "BaseType": "202",\
                  "CostingCode": "1020",\
                  "DocumentLinesBinAllocations": [\
                      {\
                          "AllowNegativeQuantity": "Y",\
                          "BinAbsEntry": "2",\
                          "Quantity": 1\
                      }\
                  ],\
                  "Quantity": 1,\
                  "WarehouseCode": "MD01"\
              },\
              {\
                  "BaseEntry": "12861",\
                  "BaseType": "202",\
                  "CostingCode": "1177",\
                  "DocumentLinesBinAllocations": [\
                      {\
                          "AllowNegativeQuantity": "Y",\
                          "BinAbsEntry": "3",\
                          "Quantity": 1\
                      }\
                  ],\
                  "Quantity": 1,\
                  "WarehouseCode": "MD01"\
              },\
              {\
                  "BaseEntry": "12861",\
                  "BaseType": "202",\
                  "CostingCode": "1301",\
                  "DocumentLinesBinAllocations": [\
                      {\
                          "AllowNegativeQuantity": "Y",\
                          "BinAbsEntry": "4",\
                          "Quantity": 1\
                      }\
                  ],\
                  "Quantity": 1,\
                  "WarehouseCode": "MD01"\
              }\
          ]
      }
      ```

  - ### PATCH InventoryGenEntries(id)





      Update an instance of 'InventoryGenEntries' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/InventoryGenEntries(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST InventoryGenEntries(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenEntries(123)/Close
      ```

  - ### POST InventoryGenEntries(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenEntries(123)/Cancel
      ```

  - ### POST InventoryGenEntries(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenEntries(123)/Reopen
      ```

  - ### POST InventoryGenEntries(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenEntries(123)/CreateCancellationDocument
      ```

- ## InventoryGenExits



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InventoryGenExits'. It represents inventory losses in quantities not resulting from doing business with customers, for example, issue for production.


  - ### GET InventoryGenExits(id)





      Retrieve all or some selected properties from an instance of 'InventoryGenExits' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryGenExits(123)


      GET https://localhost:50000/b1s/v2/InventoryGenExits(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET InventoryGenExits





      Retrieve a collection of 'InventoryGenExits' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryGenExits


      GET https://localhost:50000/b1s/v2/InventoryGenExits?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST InventoryGenExits





      Create an instance of 'InventoryGenExits' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenExits

      {
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100"\
              }\
          ]
      }

      POST https://localhost:50000/b1s/v2/InventoryGenExits

      {
          "DocDate": "20170604",
          "DocDueDate": "20170604",
          "DocumentLines": [\
              {\
                  "BaseEntry": "12861",\
                  "BaseLine": 0,\
                  "CostingCode": "1020",\
                  "DocumentLinesBinAllocations": [\
                      {\
                          "AllowNegativeQuantity": "Y",\
                          "BinAbsEntry": "2",\
                          "Quantity": 1\
                      }\
                  ],\
                  "Quantity": 1,\
                  "WarehouseCode": "MD01"\
              },\
              {\
                  "BaseEntry": "12861",\
                  "BaseLine": 0,\
                  "CostingCode": "1177",\
                  "DocumentLinesBinAllocations": [\
                      {\
                          "AllowNegativeQuantity": "Y",\
                          "BinAbsEntry": "3",\
                          "Quantity": 1\
                      }\
                  ],\
                  "Quantity": 1,\
                  "WarehouseCode": "MD01"\
              },\
              {\
                  "BaseEntry": "12861",\
                  "BaseLine": 0,\
                  "CostingCode": "1301",\
                  "DocumentLinesBinAllocations": [\
                      {\
                          "AllowNegativeQuantity": "Y",\
                          "BinAbsEntry": "4",\
                          "Quantity": 1\
                      }\
                  ],\
                  "Quantity": 1,\
                  "WarehouseCode": "MD01"\
              }\
          ]
      }

      POST https://localhost:50000/b1s/v2/InventoryGenExits

      {
          "Comments": "Test",
          "DocDate": "2017-07-10",
          "DocumentLines": [\
              {\
                  "ItemCode": "ITEM01",\
                  "Quantity": 1,\
                  "UnitPrice": 10,\
                  "WarehouseCode": "01"\
              }\
          ],
          "Document_ApprovalRequests": [\
              {\
                  "ApprovalTemplatesID": 1,\
                  "Remarks": "Please approve"\
              }\
          ]
      }
      ```

  - ### PATCH InventoryGenExits(id)





      Update an instance of 'InventoryGenExits' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/InventoryGenExits(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST InventoryGenExits(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenExits(123)/Close
      ```

  - ### POST InventoryGenExits(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenExits(123)/Cancel
      ```

  - ### POST InventoryGenExits(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenExits(123)/Reopen
      ```

  - ### POST InventoryGenExits(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryGenExits(123)/CreateCancellationDocument
      ```

- ## InventoryOpeningBalances



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InventoryOpeningBalances'.


  - ### GET InventoryOpeningBalances(id)





      Retrieve all or some selected properties from an instance of 'InventoryOpeningBalances' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryOpeningBalances(123)


      GET https://localhost:50000/b1s/v2/InventoryOpeningBalances(123)?$select=DocumentEntry,PostingDate,DocumentDate
      ```

  - ### GET InventoryOpeningBalances





      Retrieve a collection of 'InventoryOpeningBalances' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryOpeningBalances


      GET https://localhost:50000/b1s/v2/InventoryOpeningBalances?$select=DocumentEntry,PostingDate,DocumentDate&$filter=DocumentEntry ge 123 &$orderby=DocumentEntry&$top=10&$skip=1
      ```

  - ### POST InventoryOpeningBalances





      Create an instance of 'InventoryOpeningBalances' with the given payload of type 'InventoryOpeningBalance' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryOpeningBalances

      {
          "BranchID": null,
          "DocObjectCodeEx": "310000001",
          "DocumentDate": "2016-01-01",
          "DocumentEntry": 4,
          "DocumentNumber": 1,
          "FinancialPeriod": 1,
          "InventoryOpeningBalanceLines": [\
              {\
                  "ActualPrice": 1,\
                  "AllowBinNegativeQuantity": "tNO",\
                  "BarCode": null,\
                  "BinEntry": null,\
                  "CostingCode": "",\
                  "CostingCode2": "",\
                  "CostingCode3": "",\
                  "CostingCode4": "",\
                  "CostingCode5": "",\
                  "Currency": "R$",\
                  "DocumentEntry": 4,\
                  "InWarehouseQuantity": 0,\
                  "InventoryOpeningBalanceBatchNumbers": [],\
                  "InventoryOpeningBalanceSerialNumbers": [],\
                  "ItemCode": "I02",\
                  "ItemDescription": null,\
                  "LineNumber": 1,\
                  "Manufacturer": -1,\
                  "OpenInventoryAccount": "1.01.01.01.01",\
                  "OpeningBalance": 1,\
                  "PostedValueLC": 1,\
                  "PostedValueSC": 1,\
                  "PreferredVendor": null,\
                  "Price": 1,\
                  "ProjectCode": null,\
                  "Remarks": "",\
                  "SupplierCatalogNo": null,\
                  "Total": 1,\
                  "VisualOrder": 1,\
                  "WarehouseCode": "01"\
              }\
          ],
          "JournalRemark": "Inventory Opening Balances",
          "PeriodIndicator": "Padr\u00c3\u00a3o",
          "PostingDate": "2016-01-01",
          "PriceList": -1,
          "PriceSource": "iobpsItemCost",
          "Reference2": null,
          "Remarks": null,
          "Series": 43
      }
      ```

  - ### PATCH InventoryOpeningBalances(id)





      Update an instance of 'InventoryOpeningBalances' with the given payload of type 'InventoryOpeningBalance' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/InventoryOpeningBalances(123)

      {
          "Remarks": "test"
      }
      ```

- ## InventoryPostings



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InventoryPostings'.


  - ### GET InventoryPostings(id)





      Retrieve all or some selected properties from an instance of 'InventoryPostings' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryPostings(123)


      GET https://localhost:50000/b1s/v2/InventoryPostings(123)?$select=DocumentEntry,DocumentNumber,Series
      ```

  - ### GET InventoryPostings





      Retrieve a collection of 'InventoryPostings' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryPostings


      GET https://localhost:50000/b1s/v2/InventoryPostings?$select=DocumentEntry,DocumentNumber,Series&$filter=DocumentEntry ge 123 &$orderby=DocumentEntry&$top=10&$skip=1
      ```

  - ### POST InventoryPostings





      Create an instance of 'InventoryPostings' with the given payload of type 'InventoryPosting' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryPostings

      {}
      ```

  - ### PATCH InventoryPostings(id)





      Update an instance of 'InventoryPostings' with the given payload of type 'InventoryPosting' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/InventoryPostings(123)

      {}
      ```

  - ### DELETE InventoryPostings(id)





      Delete an instance of 'InventoryPostings' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/InventoryPostings(123)
      ```

- ## InventoryTransferRequests



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'InventoryTransferRequests'. It represents a request to transfer inventory from one warehouse to another. After the requested quantity is received by the receiving warehouse, you can close the inventory transfer request and create an inventory transfer document.


  - ### GET InventoryTransferRequests(id)





      Retrieve all or some selected properties from an instance of 'InventoryTransferRequests' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryTransferRequests(123)


      GET https://localhost:50000/b1s/v2/InventoryTransferRequests(123)?$select=DocEntry,Series,Printed
      ```

  - ### GET InventoryTransferRequests





      Retrieve a collection of 'InventoryTransferRequests' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/InventoryTransferRequests


      GET https://localhost:50000/b1s/v2/InventoryTransferRequests?$select=DocEntry,Series,Printed&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST InventoryTransferRequests





      Create an instance of 'InventoryTransferRequests' with the given payload of type 'StockTransfer' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryTransferRequests

      {
          "StockTransferLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "UnitPrice": "100",\
                  "WarehouseCode": "w001"\
              }\
          ]
      }
      ```

  - ### PATCH InventoryTransferRequests(id)





      Update an instance of 'InventoryTransferRequests' with the given payload of type 'StockTransfer' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/InventoryTransferRequests(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST InventoryTransferRequests(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryTransferRequests(123)/Cancel
      ```

  - ### POST InventoryTransferRequests(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryTransferRequests(123)/Close
      ```

  - ### POST InventoryTransferRequests(id)/SaveDraftToDocument





      Invoke the method 'SaveDraftToDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/InventoryTransferRequests(123)/SaveDraftToDocument
      ```

- ## Invoices



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Invoices'.


  - ### GET Invoices(id)





      Retrieve all or some selected properties from an instance of 'Invoices' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Invoices(123)


      GET https://localhost:50000/b1s/v2/Invoices(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET Invoices





      Retrieve a collection of 'Invoices' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Invoices


      GET https://localhost:50000/b1s/v2/Invoices?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST Invoices





      Create an instance of 'Invoices' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Invoices

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ]
      }
      ```

  - ### PATCH Invoices(id)





      Update an instance of 'Invoices' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Invoices(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST Invoices(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Invoices(123)/Close
      ```

  - ### POST Invoices(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Invoices(123)/Cancel
      ```

  - ### POST Invoices(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Invoices(123)/Reopen
      ```

  - ### POST Invoices(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Invoices(123)/CreateCancellationDocument
      ```

- ## ItemGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ItemGroups'. It represents the definition of item groups in the Inventory module.


  - ### GET ItemGroups(id)





      Retrieve all or some selected properties from an instance of 'ItemGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ItemGroups(123)


      GET https://localhost:50000/b1s/v2/ItemGroups(123)?$select=PriceDifferencesAccount,StockInflationAdjustAccount,MinimumOrderQuantity
      ```

  - ### GET ItemGroups





      Retrieve a collection of 'ItemGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ItemGroups


      GET https://localhost:50000/b1s/v2/ItemGroups?$select=PriceDifferencesAccount,StockInflationAdjustAccount,MinimumOrderQuantity&$filter=Number ge 123 &$orderby=Number&$top=10&$skip=1
      ```

  - ### POST ItemGroups





      Create an instance of 'ItemGroups' with the given payload of type 'ItemGroups' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ItemGroups

      {
          "GroupName": "ig001"
      }
      ```

  - ### PATCH ItemGroups(id)





      Update an instance of 'ItemGroups' with the given payload of type 'ItemGroups' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ItemGroups(123)

      {
          "Alert": "tYES"
      }
      ```

  - ### DELETE ItemGroups(id)





      Delete an instance of 'ItemGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ItemGroups(123)
      ```

- ## ItemImages



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ItemImages'. It is a stream entity and relies on the entity 'Item'.


  - ### GET ItemImages(id)





      Retrieve all or some selected properties from an instance of 'ItemImages' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ItemImages('i001')


      GET https://localhost:50000/b1s/v2/ItemImages('i001')/$value
      ```

  - ### PATCH ItemImages(id)





      Update an instance of 'ItemImages' with an image of multipart/form-data format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ItemImages('i001')
      ```

  - ### DELETE ItemImages(id)





      Delete an instance of 'ItemImages' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ItemImages('i001')
      ```

- ## ItemProperties



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ItemProperties'.


  - ### GET ItemProperties(id)





      Retrieve all or some selected properties from an instance of 'ItemProperties' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ItemProperties(9124)


      GET https://localhost:50000/b1s/v2/ItemProperties(9124)?$select=Number,PropertyName
      ```

  - ### GET ItemProperties





      Retrieve a collection of 'ItemProperties' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ItemProperties


      GET https://localhost:50000/b1s/v2/ItemProperties?$select=Number,PropertyName&$filter=Number ge 9124 &$orderby=Number&$top=10&$skip=1
      ```

  - ### POST ItemProperties





      Create an instance of 'ItemProperties' with the given payload of type 'ItemProperty' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ItemProperties

      {
          "Number": "9124",
          "PropertyName": "Item Property 9124"
      }
      ```

  - ### PATCH ItemProperties(id)





      Update an instance of 'ItemProperties' with the given payload of type 'ItemProperty' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ItemProperties(9124)

      {
          "PropertyName": "new Item Property 9124"
      }
      ```

  - ### DELETE ItemProperties(id)





      Delete an instance of 'ItemProperties' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ItemProperties(9124)
      ```

- ## Items



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Items'.


  - ### GET Items(id)





      Retrieve all or some selected properties from an instance of 'Items' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Items('i001')


      GET https://localhost:50000/b1s/v2/Items('i001')?$select=ItemCode,ItemName,ForeignName
      ```

  - ### GET Items





      Retrieve a collection of 'Items' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Items


      GET https://localhost:50000/b1s/v2/Items?$select=ItemCode,ItemName,ForeignName&$filter=startswith(ItemCode, 'a') &$orderby=ItemCode&$top=10&$skip=1
      ```

  - ### POST Items





      Create an instance of 'Items' with the given payload of type 'Item' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Items

      {
          "ItemCode": "i001",
          "ItemName": "Item1",
          "ItemType": "itItems"
      }
      ```

  - ### PATCH Items(id)





      Update an instance of 'Items' with the given payload of type 'Item' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Items('i001')

      {
          "ItemName": "Updated Item Name"
      }
      ```

  - ### DELETE Items(id)





      Delete an instance of 'Items' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Items('i001')
      ```

  - ### POST Items(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Items('i001')/Cancel
      ```

- ## JournalEntries



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'JournalEntries'. It represents journal transactions.


  - ### GET JournalEntries(id)





      Retrieve all or some selected properties from an instance of 'JournalEntries' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/JournalEntries(123)


      GET https://localhost:50000/b1s/v2/JournalEntries(123)?$select=ReferenceDate,Memo,Reference
      ```

  - ### GET JournalEntries





      Retrieve a collection of 'JournalEntries' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/JournalEntries


      GET https://localhost:50000/b1s/v2/JournalEntries?$select=ReferenceDate,Memo,Reference&$filter=JdtNum ge 123 &$orderby=JdtNum&$top=10&$skip=1
      ```

  - ### POST JournalEntries





      Create an instance of 'JournalEntries' with the given payload of type 'JournalEntry' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/JournalEntries

      {
          "JournalEntryLines": [\
              {\
                  "AccountCode": "_SYS00000000019",\
                  "Credit": 100,\
                  "Debit": 0\
              },\
              {\
                  "AccountCode": "_SYS00000000164",\
                  "Credit": 0,\
                  "Debit": 100\
              }\
          ]
      }
      ```

  - ### PATCH JournalEntries(id)





      Update an instance of 'JournalEntries' with the given payload of type 'JournalEntry' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/JournalEntries(123)

      {
          "Memo": "new memo - modified by Service Layer"
      }
      ```

  - ### POST JournalEntries(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/JournalEntries(123)/Cancel
      ```

- ## JournalEntryDocumentTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'JournalEntryDocumentTypes'.


  - ### GET JournalEntryDocumentTypes(id)





      Retrieve all or some selected properties from an instance of 'JournalEntryDocumentTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/JournalEntryDocumentTypes('type1')


      GET https://localhost:50000/b1s/v2/JournalEntryDocumentTypes('type1')?$select=JournalEntryType,DocTypeDescription,ShortName
      ```

  - ### GET JournalEntryDocumentTypes





      Retrieve a collection of 'JournalEntryDocumentTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/JournalEntryDocumentTypes


      GET https://localhost:50000/b1s/v2/JournalEntryDocumentTypes?$select=JournalEntryType,DocTypeDescription,ShortName&$filter=startswith(JournalEntryType, 'a') &$orderby=JournalEntryType&$top=10&$skip=1
      ```

  - ### POST JournalEntryDocumentTypes





      Create an instance of 'JournalEntryDocumentTypes' with the given payload of type 'JournalEntryDocumentType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/JournalEntryDocumentTypes

      {
          "DocTypeDescription": "my desc",
          "JournalEntryType": "type1",
          "ShortName": "my first type"
      }
      ```

  - ### PATCH JournalEntryDocumentTypes(id)





      Update an instance of 'JournalEntryDocumentTypes' with the given payload of type 'JournalEntryDocumentType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/JournalEntryDocumentTypes('type1')

      {
          "DocTypeDescription": "my desc - updated by Service Layer"
      }
      ```

  - ### DELETE JournalEntryDocumentTypes(id)





      Delete an instance of 'JournalEntryDocumentTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/JournalEntryDocumentTypes('type1')
      ```

- ## KnowledgeBaseSolutions



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'KnowledgeBaseSolutions'. It represents the knowledge base solutions in the Service module.


  - ### GET KnowledgeBaseSolutions(id)





      Retrieve all or some selected properties from an instance of 'KnowledgeBaseSolutions' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/KnowledgeBaseSolutions(123)


      GET https://localhost:50000/b1s/v2/KnowledgeBaseSolutions(123)?$select=ItemCode,Status,Owner
      ```

  - ### GET KnowledgeBaseSolutions





      Retrieve a collection of 'KnowledgeBaseSolutions' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/KnowledgeBaseSolutions


      GET https://localhost:50000/b1s/v2/KnowledgeBaseSolutions?$select=ItemCode,Status,Owner&$filter=SolutionCode ge 123 &$orderby=SolutionCode&$top=10&$skip=1
      ```

  - ### POST KnowledgeBaseSolutions





      Create an instance of 'KnowledgeBaseSolutions' with the given payload of type 'KnowledgeBaseSolution' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/KnowledgeBaseSolutions

      {
          "Description": "Application Crashed on Linux system",
          "ItemCode": "item01",
          "Solution": "Crash issue",
          "Symptom": "Application Crashed"
      }
      ```

  - ### PATCH KnowledgeBaseSolutions(id)





      Update an instance of 'KnowledgeBaseSolutions' with the given payload of type 'KnowledgeBaseSolution' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/KnowledgeBaseSolutions(123)

      {
          "Solution": "Application issue"
      }
      ```

  - ### DELETE KnowledgeBaseSolutions(id)





      Delete an instance of 'KnowledgeBaseSolutions' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/KnowledgeBaseSolutions(123)
      ```

- ## KPIs



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'KPIs'.


  - ### GET KPIs(id)





      Retrieve all or some selected properties from an instance of 'KPIs' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/KPIs('abc')


      GET https://localhost:50000/b1s/v2/KPIs('abc')?$select=KPICode,KPIName,KPIType
      ```

  - ### GET KPIs





      Retrieve a collection of 'KPIs' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/KPIs


      GET https://localhost:50000/b1s/v2/KPIs?$select=KPICode,KPIName,KPIType&$filter=startswith(KPICode, 'a') &$orderby=KPICode&$top=10&$skip=1
      ```

  - ### POST KPIs





      Create an instance of 'KPIs' with the given payload of type 'KPI' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/KPIs

      {
          "KPICode": "CFC001",
          "KPIName": "Cash Flow Config001",
          "KPIType": "asSingle",
          "KPI_ItemLines": [\
              {\
                  "KPICode": "CFC001",\
                  "KPILineNumber": 1,\
                  "KPIName": "No. of Days",\
                  "KPIValue1": 5,\
                  "KPIValue10": 0,\
                  "KPIValue11": 0,\
                  "KPIValue12": 0,\
                  "KPIValue13": 0,\
                  "KPIValue14": 0,\
                  "KPIValue15": 0,\
                  "KPIValue16": 0,\
                  "KPIValue17": 0,\
                  "KPIValue18": 0,\
                  "KPIValue19": 0,\
                  "KPIValue2": 0,\
                  "KPIValue20": 0,\
                  "KPIValue21": 0,\
                  "KPIValue22": 0,\
                  "KPIValue23": 0,\
                  "KPIValue24": 0,\
                  "KPIValue25": 0,\
                  "KPIValue26": 0,\
                  "KPIValue27": 0,\
                  "KPIValue28": 0,\
                  "KPIValue29": 0,\
                  "KPIValue3": 0,\
                  "KPIValue30": 0,\
                  "KPIValue4": 0,\
                  "KPIValue5": 0,\
                  "KPIValue6": 0,\
                  "KPIValue7": 0,\
                  "KPIValue8": 0,\
                  "KPIValue9": 0\
              }\
          ],
          "NumberOfColumns": 1
      }
      ```

  - ### PATCH KPIs(id)





      Update an instance of 'KPIs' with the given payload of type 'KPI' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/KPIs('abc')

      {
          "KPIName": "Cash Flow Config0012"
      }
      ```

  - ### DELETE KPIs(id)





      Delete an instance of 'KPIs' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/KPIs('abc')
      ```

- ## LandedCosts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'LandedCosts'.


  - ### GET LandedCosts(id)





      Retrieve all or some selected properties from an instance of 'LandedCosts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LandedCosts(123)


      GET https://localhost:50000/b1s/v2/LandedCosts(123)?$select=DocEntry,LandedCostNumber,PostingDate
      ```

  - ### GET LandedCosts





      Retrieve a collection of 'LandedCosts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LandedCosts


      GET https://localhost:50000/b1s/v2/LandedCosts?$select=DocEntry,LandedCostNumber,PostingDate&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST LandedCosts





      Create an instance of 'LandedCosts' with the given payload of type 'LandedCost' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LandedCosts

      {}
      ```

  - ### PATCH LandedCosts(id)





      Update an instance of 'LandedCosts' with the given payload of type 'LandedCost' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/LandedCosts(123)

      {
          "JournalRemarks": "update from sl"
      }
      ```

  - ### DELETE LandedCosts(id)





      Delete an instance of 'LandedCosts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/LandedCosts(123)
      ```

  - ### POST LandedCosts(id)/CloseLandedCost





      Invoke the method 'CloseLandedCost' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LandedCosts(123)/CloseLandedCost
      ```

  - ### POST LandedCosts(id)/CancelLandedCost





      Invoke the method 'CancelLandedCost' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LandedCosts(123)/CancelLandedCost
      ```

- ## LandedCostsCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'LandedCostsCodes'. It defines various types of landed costs (for example, insurance, customs) and their default distribution rules. When you record landed costs for deliveries, landed costs are allocated to the goods according to the distribution rule of each type.


  - ### GET LandedCostsCodes(id)





      Retrieve all or some selected properties from an instance of 'LandedCostsCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LandedCostsCodes('01')


      GET https://localhost:50000/b1s/v2/LandedCostsCodes('01')?$select=Code,Name,AllocationBy
      ```

  - ### GET LandedCostsCodes





      Retrieve a collection of 'LandedCostsCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LandedCostsCodes


      GET https://localhost:50000/b1s/v2/LandedCostsCodes?$select=Code,Name,AllocationBy&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST LandedCostsCodes





      Create an instance of 'LandedCostsCodes' with the given payload of type 'LandedCostsCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LandedCostsCodes

      {
          "AllocationBy": "ab_Quantity",
          "Code": "01",
          "Name": "Insurance"
      }
      ```

  - ### PATCH LandedCostsCodes(id)





      Update an instance of 'LandedCostsCodes' with the given payload of type 'LandedCostsCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/LandedCostsCodes('01')

      {
          "Name": "Shipping"
      }
      ```

  - ### DELETE LandedCostsCodes(id)





      Delete an instance of 'LandedCostsCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/LandedCostsCodes('01')
      ```

- ## LegalData



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'LegalData'.


  - ### GET LegalData(id)





      Retrieve all or some selected properties from an instance of 'LegalData' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LegalData(123)


      GET https://localhost:50000/b1s/v2/LegalData(123)?$select=DocEntry,SourceObjectType,SourceObjectEntry
      ```

  - ### GET LegalData





      Retrieve a collection of 'LegalData' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LegalData


      GET https://localhost:50000/b1s/v2/LegalData?$select=DocEntry,SourceObjectType,SourceObjectEntry&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST LegalData





      Create an instance of 'LegalData' with the given payload of type 'LegalData' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LegalData

      {
          "DateOfPrinting": null,
          "DocEntry": 1,
          "DocumentNumber": "1",
          "FiscalNumber": "1",
          "FiscalSeries": "1",
          "FiscalUserID": "1",
          "LegalDataDetailCollection": [\
              {\
                  "Amount": 10,\
                  "DocEntry": 1,\
                  "LineSequence": 1,\
                  "LineType": "ldlt_DocumentTotal",\
                  "TaxCode": "1",\
                  "TaxRate": "1"\
              }\
          ],
          "PrinterBrand": "1",
          "PrinterDllVersion": "1",
          "PrinterFirmwareVersion": "1",
          "PrinterModel": "1",
          "PrinterType": "1",
          "SourceObjectEntry": 5,
          "SourceObjectType": "bodt_Invoice",
          "TimeOfPrinting": null
      }
      ```

  - ### PATCH LegalData(id)





      Update an instance of 'LegalData' with the given payload of type 'LegalData' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/LegalData(123)

      {
          "PrinterType": "12"
      }
      ```

- ## LengthMeasures



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'LengthMeasures'. It defines the length and width measure units that are used for item records.


  - ### GET LengthMeasures(id)





      Retrieve all or some selected properties from an instance of 'LengthMeasures' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LengthMeasures(123)


      GET https://localhost:50000/b1s/v2/LengthMeasures(123)?$select=UnitCode,UnitDisplay,UnitName
      ```

  - ### GET LengthMeasures





      Retrieve a collection of 'LengthMeasures' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LengthMeasures


      GET https://localhost:50000/b1s/v2/LengthMeasures?$select=UnitCode,UnitDisplay,UnitName&$filter=UnitCode ge 123 &$orderby=UnitCode&$top=10&$skip=1
      ```

  - ### POST LengthMeasures





      Create an instance of 'LengthMeasures' with the given payload of type 'LengthMeasure' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LengthMeasures

      {
          "UnitCodeforQuantityDisplay": "kmm",
          "UnitDisplay": "KM",
          "UnitLengthinmm": "120",
          "UnitName": "kilometer"
      }
      ```

  - ### PATCH LengthMeasures(id)





      Update an instance of 'LengthMeasures' with the given payload of type 'LengthMeasure' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/LengthMeasures(123)

      {
          "UnitLengthinmm": "240"
      }
      ```

  - ### DELETE LengthMeasures(id)





      Delete an instance of 'LengthMeasures' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/LengthMeasures(123)
      ```

- ## LocalEra



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'LocalEra'.


  - ### GET LocalEra(id)





      Retrieve all or some selected properties from an instance of 'LocalEra' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LocalEra('D')


      GET https://localhost:50000/b1s/v2/LocalEra('D')?$select=EraName,StartDate,Code
      ```

  - ### GET LocalEra





      Retrieve a collection of 'LocalEra' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/LocalEra


      GET https://localhost:50000/b1s/v2/LocalEra?$select=EraName,StartDate,Code&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST LocalEra





      Create an instance of 'LocalEra' with the given payload of type 'LocalEra' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/LocalEra

      {
          "Code": "D",
          "EraName": "Showa",
          "StartDate": "1923-12-25"
      }
      ```

  - ### PATCH LocalEra(id)





      Update an instance of 'LocalEra' with the given payload of type 'LocalEra' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/LocalEra('D')

      {
          "EraName": "Maruzen"
      }
      ```

  - ### DELETE LocalEra(id)





      Delete an instance of 'LocalEra' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/LocalEra('D')
      ```

- ## Manufacturers



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Manufacturers'. It defines manufacturers used in the Item master data.


  - ### GET Manufacturers(id)





      Retrieve all or some selected properties from an instance of 'Manufacturers' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Manufacturers(123)


      GET https://localhost:50000/b1s/v2/Manufacturers(123)?$select=Code,ManufacturerName
      ```

  - ### GET Manufacturers





      Retrieve a collection of 'Manufacturers' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Manufacturers


      GET https://localhost:50000/b1s/v2/Manufacturers?$select=Code,ManufacturerName&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Manufacturers





      Create an instance of 'Manufacturers' with the given payload of type 'Manufacturer' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Manufacturers

      {
          "ManufacturerName": "Prosoft"
      }
      ```

  - ### PATCH Manufacturers(id)





      Update an instance of 'Manufacturers' with the given payload of type 'Manufacturer' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Manufacturers(123)

      {
          "ManufacturerName": "Rainbow"
      }
      ```

  - ### DELETE Manufacturers(id)





      Delete an instance of 'Manufacturers' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Manufacturers(123)
      ```

- ## MaterialGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'MaterialGroups'.


  - ### GET MaterialGroups(id)





      Retrieve all or some selected properties from an instance of 'MaterialGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MaterialGroups(123)


      GET https://localhost:50000/b1s/v2/MaterialGroups(123)?$select=AbsEntry,MaterialGroupCode,Description
      ```

  - ### GET MaterialGroups





      Retrieve a collection of 'MaterialGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MaterialGroups


      GET https://localhost:50000/b1s/v2/MaterialGroups?$select=AbsEntry,MaterialGroupCode,Description&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST MaterialGroups





      Create an instance of 'MaterialGroups' with the given payload of type 'MaterialGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MaterialGroups

      {
          "AbsEntry": 1,
          "Description": "",
          "MaterialGroupCode": "1"
      }
      ```

  - ### PATCH MaterialGroups(id)





      Update an instance of 'MaterialGroups' with the given payload of type 'MaterialGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/MaterialGroups(123)

      {
          "Description": "test"
      }
      ```

  - ### DELETE MaterialGroups(id)





      Delete an instance of 'MaterialGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/MaterialGroups(123)
      ```

- ## MaterialRevaluation



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'MaterialRevaluation'. It allows to update the items' price (average price or standard price only), revaluate the stock, and create journal entries accordingly.


  - ### GET MaterialRevaluation(id)





      Retrieve all or some selected properties from an instance of 'MaterialRevaluation' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MaterialRevaluation(123)


      GET https://localhost:50000/b1s/v2/MaterialRevaluation(123)?$select=DocNum,DocDate,Reference1
      ```

  - ### GET MaterialRevaluation





      Retrieve a collection of 'MaterialRevaluation' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MaterialRevaluation


      GET https://localhost:50000/b1s/v2/MaterialRevaluation?$select=DocNum,DocDate,Reference1&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST MaterialRevaluation





      Create an instance of 'MaterialRevaluation' with the given payload of type 'MaterialRevaluation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MaterialRevaluation

      {
          "Comments": "Create new revaluation for item",
          "DataSource": "I",
          "MaterialRevaluationLines": [\
              {\
                  "ItemCode": "item01",\
                  "Price": "18805"\
              }\
          ],
          "RevalType": "P"
      }
      ```

  - ### PATCH MaterialRevaluation(id)





      Update an instance of 'MaterialRevaluation' with the given payload of type 'MaterialRevaluation' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/MaterialRevaluation(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE MaterialRevaluation(id)





      Delete an instance of 'MaterialRevaluation' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/MaterialRevaluation(123)
      ```

  - ### POST MaterialRevaluation(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MaterialRevaluation(123)/Cancel
      ```

  - ### POST MaterialRevaluation(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MaterialRevaluation(123)/Close
      ```

- ## Messages



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'Messages'. You can also specify the OData query options to query the messages, which is a combination of Inbox messages, Outbox messages and to-send messages.



  - ### GET Messages(id)





      Retrieve all or some selected properties from an instance of 'Messages' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Messages(4)


      GET https://localhost:50000/b1s/v2/Messages(4)?$select=Code,User,Priority
      ```

  - ### GET Messages





      Retrieve a collection of 'Messages' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Messages


      GET https://localhost:50000/b1s/v2/Messages?$select=Code,User,Priority&$filter=Code ge 1 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Messages





      Create an instance of 'Messages' with the given payload of type 'Message' in JSON format, which is functionally equivalent to the old method 'MessagesService\_SendMessage'.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Messages

      {
          "MessageDataColumns": [\
              {\
                  "ColumnName": "Document",\
                  "Link": "tYES",\
                  "MessageDataLines": [\
                      {\
                          "Object": "17",\
                          "ObjectKey": "2",\
                          "Value": "1"\
                      }\
                  ]\
              }\
          ],
          "RecipientCollection": [\
              {\
                  "SendInternal": "tYES",\
                  "UserCode": "andy"\
              }\
          ],
          "Subject": "service layer subject 01",
          "Text": "test by service layer"
      }
      ```

  - ### POST Messages(id)/GetMessage





      Invoke the method 'GetMessage' on this EntitySet with the specified id. It is functionally equivalent to 'GET Messages(id)'



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Messages(1)/GetMessage
      ```

- ## MobileAddOnSetting



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'MobileAddOnSetting'.


  - ### GET MobileAddOnSetting(id)





      Retrieve all or some selected properties from an instance of 'MobileAddOnSetting' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MobileAddOnSetting('abc')


      GET https://localhost:50000/b1s/v2/MobileAddOnSetting('abc')?$select=Code,Description,Url
      ```

  - ### GET MobileAddOnSetting





      Retrieve a collection of 'MobileAddOnSetting' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MobileAddOnSetting


      GET https://localhost:50000/b1s/v2/MobileAddOnSetting?$select=Code,Description,Url&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST MobileAddOnSetting





      Create an instance of 'MobileAddOnSetting' with the given payload of type 'MobileAddOnSetting' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MobileAddOnSetting

      {}
      ```

  - ### PATCH MobileAddOnSetting(id)





      Update an instance of 'MobileAddOnSetting' with the given payload of type 'MobileAddOnSetting' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/MobileAddOnSetting('abc')

      {}
      ```

  - ### DELETE MobileAddOnSetting(id)





      Delete an instance of 'MobileAddOnSetting' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/MobileAddOnSetting('abc')
      ```

- ## MultiLanguageTranslations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'MultiLanguageTranslations'. It allows translating alphanumeric data of specified fields in master data objects (such as BusinessPartners and Items) to foreign languages and then printing documents in the translated languages.


  - ### GET MultiLanguageTranslations(id)





      Retrieve all or some selected properties from an instance of 'MultiLanguageTranslations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MultiLanguageTranslations(123)


      GET https://localhost:50000/b1s/v2/MultiLanguageTranslations(123)?$select=Numerator,TableName,FieldAlias
      ```

  - ### GET MultiLanguageTranslations





      Retrieve a collection of 'MultiLanguageTranslations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/MultiLanguageTranslations


      GET https://localhost:50000/b1s/v2/MultiLanguageTranslations?$select=Numerator,TableName,FieldAlias&$filter=Numerator ge 123 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST MultiLanguageTranslations





      Create an instance of 'MultiLanguageTranslations' with the given payload of type 'MultiLanguageTranslation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/MultiLanguageTranslations

      {
          "FieldAlias": "Free_Text",
          "PrimaryKeyofobject": "v001",
          "TableName": "OCRD",
          "TranslationsInUserLanguages": [\
              {\
                  "LanguageCodeOfUserLanguage": "8",\
                  "Translationscontent": "Remarks"\
              }\
          ]
      }
      ```

  - ### PATCH MultiLanguageTranslations(id)





      Update an instance of 'MultiLanguageTranslations' with the given payload of type 'MultiLanguageTranslation' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/MultiLanguageTranslations(123)

      {
          "TranslationsInUserLanguages": [\
              {\
                  "Translationscontent": "Description"\
              }\
          ]
      }
      ```

  - ### DELETE MultiLanguageTranslations(id)





      Delete an instance of 'MultiLanguageTranslations' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/MultiLanguageTranslations(123)
      ```

- ## NatureOfAssessees



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'NatureOfAssessees'.


  - ### GET NatureOfAssessees(id)





      Retrieve all or some selected properties from an instance of 'NatureOfAssessees' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NatureOfAssessees(123)


      GET https://localhost:50000/b1s/v2/NatureOfAssessees(123)?$select=AbsEntry,Code,Description
      ```

  - ### GET NatureOfAssessees





      Retrieve a collection of 'NatureOfAssessees' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NatureOfAssessees


      GET https://localhost:50000/b1s/v2/NatureOfAssessees?$select=AbsEntry,Code,Description&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST NatureOfAssessees





      Create an instance of 'NatureOfAssessees' with the given payload of type 'NatureOfAssessee' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NatureOfAssessees

      {
          "AbsEntry": 4,
          "AssesseeType": "atOthers",
          "Code": "2HUF",
          "Description": "11HUF"
      }
      ```

  - ### PATCH NatureOfAssessees(id)





      Update an instance of 'NatureOfAssessees' with the given payload of type 'NatureOfAssessee' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/NatureOfAssessees(123)

      {
          "Description": "11HUF"
      }
      ```

  - ### DELETE NatureOfAssessees(id)





      Delete an instance of 'NatureOfAssessees' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/NatureOfAssessees(123)
      ```

- ## NCMCodesSetup



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'NCMCodesSetup'.


  - ### GET NCMCodesSetup(id)





      Retrieve all or some selected properties from an instance of 'NCMCodesSetup' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NCMCodesSetup(123)


      GET https://localhost:50000/b1s/v2/NCMCodesSetup(123)?$select=AbsEntry,NCMCode,Description
      ```

  - ### GET NCMCodesSetup





      Retrieve a collection of 'NCMCodesSetup' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NCMCodesSetup


      GET https://localhost:50000/b1s/v2/NCMCodesSetup?$select=AbsEntry,NCMCode,Description&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST NCMCodesSetup





      Create an instance of 'NCMCodesSetup' with the given payload of type 'NCMCodeSetup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NCMCodesSetup

      {
          "AbsEntry": 2,
          "Description": "Outros",
          "NCMCode": "0905.59.901"
      }
      ```

  - ### PATCH NCMCodesSetup(id)





      Update an instance of 'NCMCodesSetup' with the given payload of type 'NCMCodeSetup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/NCMCodesSetup(123)

      {
          "Description": "111Outros"
      }
      ```

  - ### DELETE NCMCodesSetup(id)





      Delete an instance of 'NCMCodesSetup' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/NCMCodesSetup(123)
      ```

- ## NFModels



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'NFModels'.


  - ### GET NFModels(id)





      Retrieve all or some selected properties from an instance of 'NFModels' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NFModels('abc')


      GET https://localhost:50000/b1s/v2/NFModels('abc')?$select=AbsEntry,NFMName,NFMDescription
      ```

  - ### GET NFModels





      Retrieve a collection of 'NFModels' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NFModels


      GET https://localhost:50000/b1s/v2/NFModels?$select=AbsEntry,NFMName,NFMDescription&$filter=startswith(AbsEntry, 'a') &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST NFModels





      Create an instance of 'NFModels' with the given payload of type 'NFModel' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NFModels

      {
          "AbsEntry": "55",
          "NFMCode": "201",
          "NFMDescription": "test",
          "NFMName": "testModelo 21"
      }
      ```

  - ### PATCH NFModels(id)





      Update an instance of 'NFModels' with the given payload of type 'NFModel' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/NFModels('abc')

      {
          "NFMDescription": "02 Nota Fiscal de Venda a Consumidor"
      }
      ```

  - ### DELETE NFModels(id)





      Delete an instance of 'NFModels' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/NFModels('abc')
      ```

- ## NFTaxCategories



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'NFTaxCategories'.


  - ### GET NFTaxCategories(id)





      Retrieve all or some selected properties from an instance of 'NFTaxCategories' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NFTaxCategories(123)


      GET https://localhost:50000/b1s/v2/NFTaxCategories(123)?$select=AbsId,Code,Locked
      ```

  - ### GET NFTaxCategories





      Retrieve a collection of 'NFTaxCategories' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NFTaxCategories


      GET https://localhost:50000/b1s/v2/NFTaxCategories?$select=AbsId,Code,Locked&$filter=AbsId ge 123 &$orderby=AbsId&$top=10&$skip=1
      ```

  - ### POST NFTaxCategories





      Create an instance of 'NFTaxCategories' with the given payload of type 'NFTaxCategory' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NFTaxCategories

      {
          "AbsId": 1,
          "Code": "PIS1",
          "GPCId": -1,
          "Locked": "tNO"
      }
      ```

  - ### PATCH NFTaxCategories(id)





      Update an instance of 'NFTaxCategories' with the given payload of type 'NFTaxCategory' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/NFTaxCategories(123)

      {}
      ```

  - ### DELETE NFTaxCategories(id)





      Delete an instance of 'NFTaxCategories' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/NFTaxCategories(123)
      ```

- ## NotaFiscalCFOP



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'NotaFiscalCFOP'.


  - ### GET NotaFiscalCFOP(id)





      Retrieve all or some selected properties from an instance of 'NotaFiscalCFOP' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NotaFiscalCFOP(123)


      GET https://localhost:50000/b1s/v2/NotaFiscalCFOP(123)?$select=ID,Description,Code
      ```

  - ### GET NotaFiscalCFOP





      Retrieve a collection of 'NotaFiscalCFOP' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NotaFiscalCFOP


      GET https://localhost:50000/b1s/v2/NotaFiscalCFOP?$select=ID,Description,Code&$filter=ID ge 123 &$orderby=ID&$top=10&$skip=1
      ```

  - ### POST NotaFiscalCFOP





      Create an instance of 'NotaFiscalCFOP' with the given payload of type 'NotaFiscalCFOP' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NotaFiscalCFOP

      {
          "Application": "app0401",
          "Code": "00401",
          "Description": "cfop0401"
      }
      ```

  - ### PATCH NotaFiscalCFOP(id)





      Update an instance of 'NotaFiscalCFOP' with the given payload of type 'NotaFiscalCFOP' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/NotaFiscalCFOP(123)

      {
          "Description": "cfop20200401"
      }
      ```

  - ### DELETE NotaFiscalCFOP(id)





      Delete an instance of 'NotaFiscalCFOP' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/NotaFiscalCFOP(123)
      ```

- ## NotaFiscalCST



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'NotaFiscalCST'.


  - ### GET NotaFiscalCST(id)





      Retrieve all or some selected properties from an instance of 'NotaFiscalCST' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NotaFiscalCST(123)


      GET https://localhost:50000/b1s/v2/NotaFiscalCST(123)?$select=ID,Code,Situation
      ```

  - ### GET NotaFiscalCST





      Retrieve a collection of 'NotaFiscalCST' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NotaFiscalCST


      GET https://localhost:50000/b1s/v2/NotaFiscalCST?$select=ID,Code,Situation&$filter=ID ge 123 &$orderby=ID&$top=10&$skip=1
      ```

  - ### POST NotaFiscalCST





      Create an instance of 'NotaFiscalCST' with the given payload of type 'NotaFiscalCST' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NotaFiscalCST

      {
          "CSTCodeOutgoing": "111",
          "Code": "0409",
          "DescriptionOutgoing": "desoutgoing",
          "Situation": "situ",
          "TaxCategory": 1
      }
      ```

  - ### PATCH NotaFiscalCST(id)





      Update an instance of 'NotaFiscalCST' with the given payload of type 'NotaFiscalCST' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/NotaFiscalCST(123)

      {
          "DescriptionOutgoing": "desout"
      }
      ```

  - ### DELETE NotaFiscalCST(id)





      Delete an instance of 'NotaFiscalCST' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/NotaFiscalCST(123)
      ```

- ## NotaFiscalUsage



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'NotaFiscalUsage'.


  - ### GET NotaFiscalUsage(id)





      Retrieve all or some selected properties from an instance of 'NotaFiscalUsage' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NotaFiscalUsage(123)


      GET https://localhost:50000/b1s/v2/NotaFiscalUsage(123)?$select=ID,Usage,IncomingInStateCFOPCode
      ```

  - ### GET NotaFiscalUsage





      Retrieve a collection of 'NotaFiscalUsage' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/NotaFiscalUsage


      GET https://localhost:50000/b1s/v2/NotaFiscalUsage?$select=ID,Usage,IncomingInStateCFOPCode&$filter=ID ge 123 &$orderby=ID&$top=10&$skip=1
      ```

  - ### POST NotaFiscalUsage





      Create an instance of 'NotaFiscalUsage' with the given payload of type 'NotaFiscalUsage' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/NotaFiscalUsage

      {
          "Description": "desc",
          "IncomingImportCFOPCode": "0402",
          "IncomingInStateCFOPCode": "0330",
          "IncomingOutStateCFOPCode": "0330",
          "OutgoingExportCFOPCode": "60000",
          "OutgoingInStateCFOPCode": "60000",
          "OutgoingOutStateCFOPCode": "60000",
          "Usage": "usage1"
      }
      ```

  - ### PATCH NotaFiscalUsage(id)





      Update an instance of 'NotaFiscalUsage' with the given payload of type 'NotaFiscalUsage' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/NotaFiscalUsage(123)

      {
          "Description": "desc01"
      }
      ```

  - ### DELETE NotaFiscalUsage(id)





      Delete an instance of 'NotaFiscalUsage' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/NotaFiscalUsage(123)
      ```

- ## OccurrenceCodes



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'OccurrenceCodes'.



  - ### GET OccurrenceCodes(id)






      Retrieve all or some selected properties from an instance of 'OccurrenceCodes' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/OccurrenceCodes(123)


      GET https://localhost:50000/b1s/v2/OccurrenceCodes(123)?$select=AbsEntry,Code,Description
      ```

  - ### GET OccurrenceCodes






      Retrieve a collection of 'OccurrenceCodes' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/OccurrenceCodes


      GET https://localhost:50000/b1s/v2/OccurrenceCodes?$select=AbsEntry,Code,Description&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST OccurrenceCodes






      Create an instance of 'OccurrenceCodes' with the given payload of type 'OccurenceCode' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/OccurrenceCodes

      {
          "Code": "01",
          "Description": "001",
          "RequestedBoeStatus": "boes_Created"
      }
      ```

  - ### PATCH OccurrenceCodes(id)






      Update an instance of 'OccurrenceCodes' with the given payload of type 'OccurenceCode' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/OccurrenceCodes(123)

      {
          "Description": "updating",
          "RequestedBoeStatus": "boes_Deposited"
      }
      ```

  - ### DELETE OccurrenceCodes(id)






      Delete an instance of 'OccurrenceCodes' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/OccurrenceCodes(123)
      ```

- ## Orders



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Orders'. It represents a commitment from a customer or lead to buy a product or service.


  - ### GET Orders(id)





      Retrieve all or some selected properties from an instance of 'Orders' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Orders(123)


      GET https://localhost:50000/b1s/v2/Orders(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET Orders





      Retrieve a collection of 'Orders' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Orders


      GET https://localhost:50000/b1s/v2/Orders?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST Orders





      Create an instance of 'Orders' with the given payload of type 'Document' in JSON format.
      Under normal conditions, a new order would be created on posting Orders. However, when activating approval procedures,
      a draft would be created due to the special business logic and service would return the error code -2028.
      For this case, a header(Prefer: return-no-content) should be appended to avoid this error.
      Accordingly, service would return http staus 204, with empty response body.
      For more details, please see Working with SAP Business One Service Layer.pdf.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Orders

      {
          "CardCode": "c001",
          "DocDueDate": "2014-04-04",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ]
      }
      ```

  - ### PATCH Orders(id)





      Update an instance of 'Orders' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Orders(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST Orders(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Orders(123)/Close
      ```

  - ### POST Orders(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Orders(123)/Cancel
      ```

  - ### POST Orders(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Orders(123)/Reopen
      ```

  - ### POST Orders(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Orders(123)/CreateCancellationDocument
      ```

- ## PackagesTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PackagesTypes'. It represents various packaging types for deliveries.


  - ### GET PackagesTypes(id)





      Retrieve all or some selected properties from an instance of 'PackagesTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PackagesTypes(123)


      GET https://localhost:50000/b1s/v2/PackagesTypes(123)?$select=Type,Code,Length1
      ```

  - ### GET PackagesTypes





      Retrieve a collection of 'PackagesTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PackagesTypes


      GET https://localhost:50000/b1s/v2/PackagesTypes?$select=Type,Code,Length1&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST PackagesTypes





      Create an instance of 'PackagesTypes' with the given payload of type 'PackagesType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PackagesTypes

      {
          "Height1": "60",
          "Height1Unit": "4",
          "Length1": "10",
          "Length1Unit": "4",
          "Type": "carton",
          "VolumeUnit": "2",
          "Weight1": "200",
          "Weight1Unit": "3",
          "Width1": "30",
          "Width1Unit": "4"
      }
      ```

  - ### PATCH PackagesTypes(id)





      Update an instance of 'PackagesTypes' with the given payload of type 'PackagesType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PackagesTypes(123)

      {
          "Length1": "20"
      }
      ```

  - ### DELETE PackagesTypes(id)





      Delete an instance of 'PackagesTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PackagesTypes(123)
      ```

- ## PartnersSetups



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'PartnersSetups'.



  - ### GET PartnersSetups(id)






      Retrieve all or some selected properties from an instance of 'PartnersSetups' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PartnersSetups(1)


      GET https://localhost:50000/b1s/v2/PartnersSetups(1)?$select=PartnerID,Name,DefaultRelationship
      ```

  - ### GET PartnersSetups






      Retrieve a collection of 'PartnersSetups' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PartnersSetups


      GET https://localhost:50000/b1s/v2/PartnersSetups?$select=PartnerID,Name,DefaultRelationship&$filter=PartnerID ge 1 &$orderby=PartnerID&$top=10&$skip=1
      ```

  - ### POST PartnersSetups






      Create an instance of 'PartnersSetups' with the given payload of type 'PartnersSetup' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PartnersSetups

      {
          "DefaultRelationship": "01",
          "Name": "Partner 01",
          "RelatedBP": "C01"
      }
      ```

  - ### PATCH PartnersSetups(id)






      Update an instance of 'PartnersSetups' with the given payload of type 'PartnersSetup' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PartnersSetups(1)

      {
          "Details": "Updated related BP",
          "RelatedBP": "V01"
      }
      ```

  - ### DELETE PartnersSetups(id)






      Delete an instance of 'PartnersSetups' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PartnersSetups(1)
      ```

- ## PaymentBlocks



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'PaymentBlocks'.



  - ### GET PaymentBlocks(id)






      Retrieve all or some selected properties from an instance of 'PaymentBlocks' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentBlocks(5)


      GET https://localhost:50000/b1s/v2/PaymentBlocks(5)?$select=AbsEntry,PaymentBlockCode
      ```

  - ### GET PaymentBlocks






      Retrieve a collection of 'PaymentBlocks' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentBlocks


      GET https://localhost:50000/b1s/v2/PaymentBlocks?$select=AbsEntry,PaymentBlockCode&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST PaymentBlocks






      Create an instance of 'PaymentBlocks' with the given payload of type 'PaymentBlock' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentBlocks

      {
          "PaymentBlockCode": "aaaaaa"
      }
      ```

  - ### PATCH PaymentBlocks(id)






      Update an instance of 'PaymentBlocks' with the given payload of type 'PaymentBlock' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PaymentBlocks(5)

      {
          "PaymentBlockCode": "bbbbbbb"
      }
      ```

  - ### DELETE PaymentBlocks(id)






      Delete an instance of 'PaymentBlocks' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PaymentBlocks(5)
      ```

- ## PaymentDrafts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PaymentDrafts'.


  - ### GET PaymentDrafts(id)





      Retrieve all or some selected properties from an instance of 'PaymentDrafts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentDrafts(123)


      GET https://localhost:50000/b1s/v2/PaymentDrafts(123)?$select=DocNum,DocType,HandWritten
      ```

  - ### GET PaymentDrafts





      Retrieve a collection of 'PaymentDrafts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentDrafts


      GET https://localhost:50000/b1s/v2/PaymentDrafts?$select=DocNum,DocType,HandWritten&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PaymentDrafts





      Create an instance of 'PaymentDrafts' with the given payload of type 'Payment' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentDrafts

      {}
      ```

  - ### PATCH PaymentDrafts(id)





      Update an instance of 'PaymentDrafts' with the given payload of type 'Payment' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PaymentDrafts(123)

      {}
      ```

  - ### DELETE PaymentDrafts(id)





      Delete an instance of 'PaymentDrafts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PaymentDrafts(123)
      ```

  - ### POST PaymentDrafts(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentDrafts(123)/Cancel
      ```

  - ### POST PaymentDrafts(id)/SaveDraftToDocument





      Invoke the method 'SaveDraftToDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentDrafts(123)/SaveDraftToDocument
      ```

  - ### POST PaymentDrafts(id)/GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentDrafts(123)/GetApprovalTemplates
      ```

  - ### POST PaymentDrafts(id)/CancelbyCurrentSystemDate





      Invoke the method 'CancelbyCurrentSystemDate' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentDrafts(123)/CancelbyCurrentSystemDate
      ```

- ## PaymentReasonCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PaymentReasonCodes'.


  - ### GET PaymentReasonCodes(id)





      Retrieve all or some selected properties from an instance of 'PaymentReasonCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentReasonCodes('abc')


      GET https://localhost:50000/b1s/v2/PaymentReasonCodes('abc')?$select=Code
      ```

  - ### GET PaymentReasonCodes





      Retrieve a collection of 'PaymentReasonCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentReasonCodes


      GET https://localhost:50000/b1s/v2/PaymentReasonCodes?$select=Code&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST PaymentReasonCodes





      Create an instance of 'PaymentReasonCodes' with the given payload of type 'PaymentReasonCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentReasonCodes

      {}
      ```

  - ### PATCH PaymentReasonCodes(id)





      Update an instance of 'PaymentReasonCodes' with the given payload of type 'PaymentReasonCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PaymentReasonCodes('abc')

      {}
      ```

  - ### DELETE PaymentReasonCodes(id)





      Delete an instance of 'PaymentReasonCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PaymentReasonCodes('abc')
      ```

- ## PaymentRunExport



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PaymentRunExport'. It allows you to export data of automatic payments for both incoming payments and outgoing payments to vendors.


  - ### GET PaymentRunExport(id)





      Retrieve all or some selected properties from an instance of 'PaymentRunExport' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentRunExport(123)


      GET https://localhost:50000/b1s/v2/PaymentRunExport(123)?$select=AbsoluteEntry,RunDate,VendorNum
      ```

  - ### GET PaymentRunExport





      Retrieve a collection of 'PaymentRunExport' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentRunExport


      GET https://localhost:50000/b1s/v2/PaymentRunExport?$select=AbsoluteEntry,RunDate,VendorNum&$filter=AbsoluteEntry ge 123 &$orderby=AbsoluteEntry&$top=10&$skip=1
      ```

- ## PaymentTermsTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PaymentTermsTypes'. It represents the types of payment terms in the Banking module. The payment terms define typical agreements that apply to transactions with customers and vendors.


  - ### GET PaymentTermsTypes(id)





      Retrieve all or some selected properties from an instance of 'PaymentTermsTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentTermsTypes(123)


      GET https://localhost:50000/b1s/v2/PaymentTermsTypes(123)?$select=GroupNumber,PaymentTermsGroupName,StartFrom
      ```

  - ### GET PaymentTermsTypes





      Retrieve a collection of 'PaymentTermsTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PaymentTermsTypes


      GET https://localhost:50000/b1s/v2/PaymentTermsTypes?$select=GroupNumber,PaymentTermsGroupName,StartFrom&$filter=GroupNumber ge 123 &$orderby=GroupNumber&$top=10&$skip=1
      ```

  - ### POST PaymentTermsTypes





      Create an instance of 'PaymentTermsTypes' with the given payload of type 'PaymentTermsType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PaymentTermsTypes

      {
          "CreditLimit": "44",
          "GeneralDiscount": "33",
          "LoadLimit": "55",
          "PaymentTermsGroupName": "10DTerm"
      }
      ```

  - ### PATCH PaymentTermsTypes(id)





      Update an instance of 'PaymentTermsTypes' with the given payload of type 'PaymentTermsType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PaymentTermsTypes(123)

      {
          "GeneralDiscount": "10"
      }
      ```

  - ### DELETE PaymentTermsTypes(id)





      Delete an instance of 'PaymentTermsTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PaymentTermsTypes(123)
      ```

- ## PickLists



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PickLists'. It supports the picking process of items from the warehouse. The picking process applies only to items that are already approved in sales orders.


  - ### GET PickLists(id)





      Retrieve all or some selected properties from an instance of 'PickLists' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PickLists(3)


      GET https://localhost:50000/b1s/v2/PickLists(3)?$select=Absoluteentry,Name,OwnerCode
      ```

  - ### GET PickLists





      Retrieve a collection of 'PickLists' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PickLists


      GET https://localhost:50000/b1s/v2/PickLists?$select=Absoluteentry,Name,OwnerCode&$filter=Absoluteentry ge 2 &$orderby=Absoluteentry&$top=10&$skip=1
      ```

  - ### POST PickLists





      Create an instance of 'PickLists' with the given payload of type 'PickList' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PickLists

      {
          "ObjectType": "156",
          "PickDate": "2016-08-25",
          "PickListsLines": [\
              {\
                  "BaseObjectType": 17,\
                  "OrderEntry": 9,\
                  "OrderRowID": 0,\
                  "ReleasedQuantity": 1\
              }\
          ]
      }
      ```

  - ### PATCH PickLists(id)





      Update an instance of 'PickLists' with the given payload of type 'PickList' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PickLists(3)

      {
          "Remarks": "Updated Remarks"
      }
      ```

  - ### PUTPickLists(id)





      PickList is a very special object. The exposed properties are not enough for Service Layer to finish a patch operation with 'PickListsLines'. In this way, use 'put' instead.



      #### Example





      ```
      PUT https://localhost:50000/b1s/v2/PickLists(19)

      {
          "Absoluteentry": 19,
          "Name": "Jayson Butler",
          "ObjectType": "156",
          "OwnerCode": 1,
          "OwnerName": null,
          "PickDate": "2017-09-09",
          "PickListsLines": [\
              {\
                  "AbsoluteEntry": 19,\
                  "BaseObjectType": 17,\
                  "BatchNumbers": [],\
                  "DocumentLinesBinAllocations": [\
                      {\
                          "AllowNegativeQuantity": "tNO",\
                          "BaseLineNumber": 0,\
                          "BinAbsEntry": 2,\
                          "Quantity": 2,\
                          "SerialAndBatchNumbersBaseLine": -1\
                      }\
                  ],\
                  "LineNumber": 0,\
                  "OrderEntry": 378,\
                  "OrderRowID": 0,\
                  "PickStatus": "ps_Picked",\
                  "PickedQuantity": 2,\
                  "PreviouslyReleasedQuantity": 4,\
                  "ReleasedQuantity": 2,\
                  "SerialNumbers": []\
              }\
          ],
          "Remarks": "",
          "Status": "ps_Picked",
          "UseBaseUnits": "tNO"
      }
      ```

  - ### POST PickLists(id)/GetReleasedAllocation





      Invoke the method 'GetReleasedAllocation' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PickLists(3)/GetReleasedAllocation
      ```

- ## POSDailySummary



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'POSDailySummary'.



  - ### GET POSDailySummary(id)






      Retrieve all or some selected properties from an instance of 'POSDailySummary' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/POSDailySummary(123)


      GET https://localhost:50000/b1s/v2/POSDailySummary(123)?$select=AbsEntry,Date,EquipmentNo
      ```

  - ### GET POSDailySummary






      Retrieve a collection of 'POSDailySummary' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/POSDailySummary


      GET https://localhost:50000/b1s/v2/POSDailySummary?$select=AbsEntry,Date,EquipmentNo&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST POSDailySummary






      Create an instance of 'POSDailySummary' with the given payload of type 'POSDailySummary' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/POSDailySummary

      {
          "CounterPosition": "11",
          "Date": "2016-08-30",
          "EquipmentNo": "123",
          "OperationCounter": "13",
          "ResetCounterPosition": "12"
      }
      ```

  - ### PATCH POSDailySummary(id)






      Update an instance of 'POSDailySummary' with the given payload of type 'POSDailySummary' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/POSDailySummary(123)

      {
          "Date": "2016-08-31",
          "POSTotalizerCollection": [\
              {\
                  "Code": "001",\
                  "Description": "",\
                  "Number": "2"\
              }\
          ]
      }
      ```

  - ### DELETE POSDailySummary(id)






      Delete an instance of 'POSDailySummary' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/POSDailySummary(123)
      ```

- ## PredefinedTexts



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'PredefinedTexts'.



  - ### GET PredefinedTexts(id)






      Retrieve all or some selected properties from an instance of 'PredefinedTexts' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PredefinedTexts(1)


      GET https://localhost:50000/b1s/v2/PredefinedTexts(1)?$select=Numerator,TextCode,Text
      ```

  - ### GET PredefinedTexts






      Retrieve a collection of 'PredefinedTexts' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PredefinedTexts


      GET https://localhost:50000/b1s/v2/PredefinedTexts?$select=Numerator,TextCode,Text&$filter=Numerator ge 1 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST PredefinedTexts






      Create an instance of 'PredefinedTexts' with the given payload of type 'PredefinedText' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PredefinedTexts

      {
          "Text": "V5's text",
          "TextCode": "V5"
      }
      ```

  - ### PATCH PredefinedTexts(id)






      Update an instance of 'PredefinedTexts' with the given payload of type 'PredefinedText' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PredefinedTexts(1)

      {
          "Text": "updating V5's text",
          "TextCode": "V5"
      }
      ```

  - ### DELETE PredefinedTexts(id)






      Delete an instance of 'PredefinedTexts' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PredefinedTexts(1)
      ```

- ## PriceLists



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PriceLists'. It represents the management of price lists in the Inventory module. An item can have several prices, with each based on a different price list, for example, purchase price list, sales price list, distributor price list, and so on.


  - ### GET PriceLists(id)





      Retrieve all or some selected properties from an instance of 'PriceLists' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PriceLists(123)


      GET https://localhost:50000/b1s/v2/PriceLists(123)?$select=RoundingMethod,GroupNum,BasePriceList
      ```

  - ### GET PriceLists





      Retrieve a collection of 'PriceLists' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PriceLists


      GET https://localhost:50000/b1s/v2/PriceLists?$select=RoundingMethod,GroupNum,BasePriceList&$filter=PriceListNo ge 123 &$orderby=PriceListNo&$top=10&$skip=1
      ```

  - ### POST PriceLists





      Create an instance of 'PriceLists' with the given payload of type 'PriceList' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PriceLists

      {
          "PriceListName": "Price List 30"
      }
      ```

  - ### PATCH PriceLists(id)





      Update an instance of 'PriceLists' with the given payload of type 'PriceList' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PriceLists(123)

      {
          "PriceListName": "Price List 40"
      }
      ```

  - ### DELETE PriceLists(id)





      Delete an instance of 'PriceLists' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PriceLists(123)
      ```

- ## ProductionOrders



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ProductionOrders'.


  - ### GET ProductionOrders(id)





      Retrieve all or some selected properties from an instance of 'ProductionOrders' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProductionOrders(123)


      GET https://localhost:50000/b1s/v2/ProductionOrders(123)?$select=AbsoluteEntry,DocumentNumber,Series
      ```

  - ### GET ProductionOrders





      Retrieve a collection of 'ProductionOrders' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProductionOrders


      GET https://localhost:50000/b1s/v2/ProductionOrders?$select=AbsoluteEntry,DocumentNumber,Series&$filter=AbsoluteEntry ge 123 &$orderby=AbsoluteEntry&$top=10&$skip=1
      ```

  - ### POST ProductionOrders





      Create an instance of 'ProductionOrders' with the given payload of type 'ProductionOrder' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProductionOrders

      {
          "DueDate": "2014-04-05",
          "ItemNo": "bom1",
          "PlannedQuantity": 100
      }

      POST https://localhost:50000/b1s/v2/ProductionOrders

      {
          "DueDate": "20170604",
          "ItemNo": "10000978",
          "PlannedQuantity": 3,
          "PostingDate": "20170604",
          "Warehouse": "MD01"
      }
      ```

  - ### PATCH ProductionOrders(id)





      Update an instance of 'ProductionOrders' with the given payload of type 'ProductionOrder' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ProductionOrders(123)

      {
          "ProductionOrderStatus": "R",
          "Remarks": "Updated Remarks"
      }
      ```

  - ### POST ProductionOrders(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProductionOrders(123)/Cancel
      ```

- ## ProductTrees



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ProductTrees'. It represents a completed product comprising parts and raw materials, which is described by means of a bill of materials.


  - ### GET ProductTrees(id)





      Retrieve all or some selected properties from an instance of 'ProductTrees' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProductTrees('pt001')


      GET https://localhost:50000/b1s/v2/ProductTrees('pt001')?$select=TreeCode,TreeType,Quantity
      ```

  - ### GET ProductTrees





      Retrieve a collection of 'ProductTrees' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProductTrees


      GET https://localhost:50000/b1s/v2/ProductTrees?$select=TreeCode,TreeType,Quantity&$filter=startswith(TreeCode, 'a') &$orderby=TreeCode&$top=10&$skip=1
      ```

  - ### POST ProductTrees





      Create an instance of 'ProductTrees' with the given payload of type 'ProductTree' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProductTrees

      {
          "ProductTreeLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": 5\
              }\
          ],
          "TreeCode": "pt001",
          "TreeType": "iProductionTree"
      }
      ```

  - ### PATCH ProductTrees(id)





      Update an instance of 'ProductTrees' with the given payload of type 'ProductTree' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ProductTrees('pt001')

      {
          "Quantity": 20
      }
      ```

  - ### DELETE ProductTrees(id)





      Delete an instance of 'ProductTrees' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ProductTrees('pt001')
      ```

- ## ProfitCenters



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ProfitCenters'.


  - ### GET ProfitCenters(id)





      Retrieve all or some selected properties from an instance of 'ProfitCenters' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProfitCenters('NY_B')


      GET https://localhost:50000/b1s/v2/ProfitCenters('NY_B')?$select=CenterCode,CenterName,GroupCode
      ```

  - ### GET ProfitCenters





      Retrieve a collection of 'ProfitCenters' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProfitCenters


      GET https://localhost:50000/b1s/v2/ProfitCenters?$select=CenterCode,CenterName,GroupCode&$filter=startswith(CenterCode, 'a') &$orderby=CenterCode&$top=10&$skip=1
      ```

  - ### POST ProfitCenters





      Create an instance of 'ProfitCenters' with the given payload of type 'ProfitCenter' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProfitCenters

      {
          "CenterCode": "NY_B",
          "CenterName": "New York Branch",
          "EffectiveFrom": "2014-01-01",
          "EffectiveTo": "2014-12-31"
      }
      ```

  - ### PATCH ProfitCenters(id)





      Update an instance of 'ProfitCenters' with the given payload of type 'ProfitCenter' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ProfitCenters('NY_B')

      {
          "CenterName": "General Center"
      }
      ```

  - ### DELETE ProfitCenters(id)





      Delete an instance of 'ProfitCenters' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ProfitCenters('NY_B')
      ```

- ## ProjectManagements



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ProjectManagements'.


  - ### GET ProjectManagements(id)





      Retrieve all or some selected properties from an instance of 'ProjectManagements' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProjectManagements(123)


      GET https://localhost:50000/b1s/v2/ProjectManagements(123)?$select=AbsEntry,Owner,ProjectName
      ```

  - ### GET ProjectManagements





      Retrieve a collection of 'ProjectManagements' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProjectManagements


      GET https://localhost:50000/b1s/v2/ProjectManagements?$select=AbsEntry,Owner,ProjectName&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST ProjectManagements





      Create an instance of 'ProjectManagements' with the given payload of type 'PM\_ProjectDocumentData' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagements

      {
          "AllowSubprojects": "tYES",
          "AttachmentEntry": 1,
          "BusinessPartner": "Customer_01",
          "BusinessPartnerName": "BP Name_01",
          "ClosingDate": "2016-12-31",
          "ContactPerson": 2,
          "DueDate": "2016-11-30",
          "FinancialProject": "FinProj_01",
          "Industry": 3,
          "Owner": 1,
          "ProjectName": "ProjectByDI_01",
          "ProjectStatus": "pst_Started",
          "ProjectType": "pt_External",
          "Reason": "Test comment",
          "RiskLevel": "rlt_High",
          "SalesEmployee": 5,
          "StartDate": "2016-02-01",
          "Territory": 1
      }
      ```

  - ### PATCH ProjectManagements(id)





      Update an instance of 'ProjectManagements' with the given payload of type 'PM\_ProjectDocumentData' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ProjectManagements(123)

      {
          "Reason": "Test comment update"
      }
      ```

  - ### DELETE ProjectManagements(id)





      Delete an instance of 'ProjectManagements' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ProjectManagements(123)
      ```

  - ### POST ProjectManagements(id)/CancelProject





      Invoke the method 'CancelProject' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagements(123)/CancelProject
      ```

- ## ProjectManagementTimeSheet



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'ProjectManagementTimeSheet'.



  - ### GET ProjectManagementTimeSheet(id)






      Retrieve all or some selected properties from an instance of 'ProjectManagementTimeSheet' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProjectManagementTimeSheet(2)


      GET https://localhost:50000/b1s/v2/ProjectManagementTimeSheet(2)?$select=AbsEntry,DocNumber,TimeSheetType
      ```

  - ### GET ProjectManagementTimeSheet






      Retrieve a collection of 'ProjectManagementTimeSheet' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ProjectManagementTimeSheet


      GET https://localhost:50000/b1s/v2/ProjectManagementTimeSheet?$select=AbsEntry,DocNumber,TimeSheetType&$filter=AbsEntry ge 2 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST ProjectManagementTimeSheet






      Create an instance of 'ProjectManagementTimeSheet' with the given payload of type 'PM\_TimeSheetData' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ProjectManagementTimeSheet

      {
          "DateFrom": "2016-08-31",
          "DateTo": "2016-08-31",
          "PM_TimeSheetLineDataCollection": [\
              {\
                  "ActivityType": "1",\
                  "Date": "2016-08-31",\
                  "EndTime": "18:00",\
                  "StartTime": "09:00"\
              }\
          ],
          "UserID": "2"
      }
      ```

  - ### PATCH ProjectManagementTimeSheet(id)






      Update an instance of 'ProjectManagementTimeSheet' with the given payload of type 'PM\_TimeSheetData' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ProjectManagementTimeSheet(2)

      {
          "DateFrom": "2016-08-31",
          "DateTo": "2016-09-01",
          "PM_TimeSheetLineDataCollection": [\
              {\
                  "ActivityType": "1",\
                  "Date": "2016-09-01",\
                  "LineID": 1\
              }\
          ]
      }
      ```

  - ### DELETE ProjectManagementTimeSheet(id)






      Delete an instance of 'ProjectManagementTimeSheet' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ProjectManagementTimeSheet(2)
      ```

- ## Projects



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Projects'.


  - ### GET Projects(id)





      Retrieve all or some selected properties from an instance of 'Projects' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Projects('PRJ01')


      GET https://localhost:50000/b1s/v2/Projects('PRJ01')?$select=Code,Name,ValidFrom
      ```

  - ### GET Projects





      Retrieve a collection of 'Projects' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Projects


      GET https://localhost:50000/b1s/v2/Projects?$select=Code,Name,ValidFrom&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Projects





      Create an instance of 'Projects' with the given payload of type 'Project' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Projects

      {
          "Code": "PRJ01",
          "Name": "Government Construction",
          "ValidFrom": "2014-07-01",
          "ValidTo": "2014-07-31"
      }
      ```

  - ### PATCH Projects(id)





      Update an instance of 'Projects' with the given payload of type 'Project' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Projects('PRJ01')

      {
          "Name": "Med Constructions"
      }
      ```

  - ### DELETE Projects(id)





      Delete an instance of 'Projects' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Projects('PRJ01')
      ```

- ## PurchaseCreditNotes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseCreditNotes'. It represents the clearing document for the A/P invoice. Therefore, if the vendor has delivered goods, and you have already created an A/P invoice, you can reverse the transaction either partially or completely by creating a purchase credit note.


  - ### GET PurchaseCreditNotes(id)





      Retrieve all or some selected properties from an instance of 'PurchaseCreditNotes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)


      GET https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseCreditNotes





      Retrieve a collection of 'PurchaseCreditNotes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseCreditNotes


      GET https://localhost:50000/b1s/v2/PurchaseCreditNotes?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseCreditNotes





      Create an instance of 'PurchaseCreditNotes' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotes

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ]
      }
      ```

  - ### PATCH PurchaseCreditNotes(id)





      Update an instance of 'PurchaseCreditNotes' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE PurchaseCreditNotes(id)





      Delete an instance of 'PurchaseCreditNotes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)
      ```

  - ### POST PurchaseCreditNotes(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)/Close
      ```

  - ### POST PurchaseCreditNotes(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)/Cancel
      ```

  - ### POST PurchaseCreditNotes(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)/Reopen
      ```

  - ### POST PurchaseCreditNotes(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseCreditNotes(123)/CreateCancellationDocument
      ```

- ## PurchaseDeliveryNotes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseDeliveryNotes'. It represents a legally binding document indicating that a shipment of goods or a delivery of services has occurred.


  - ### GET PurchaseDeliveryNotes(id)





      Retrieve all or some selected properties from an instance of 'PurchaseDeliveryNotes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)


      GET https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseDeliveryNotes





      Retrieve a collection of 'PurchaseDeliveryNotes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseDeliveryNotes


      GET https://localhost:50000/b1s/v2/PurchaseDeliveryNotes?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseDeliveryNotes





      Create an instance of 'PurchaseDeliveryNotes' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotes

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "c001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH PurchaseDeliveryNotes(id)





      Update an instance of 'PurchaseDeliveryNotes' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE PurchaseDeliveryNotes(id)





      Delete an instance of 'PurchaseDeliveryNotes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)
      ```

  - ### POST PurchaseDeliveryNotes(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)/Close
      ```

  - ### POST PurchaseDeliveryNotes(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)/Cancel
      ```

  - ### POST PurchaseDeliveryNotes(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)/Reopen
      ```

  - ### POST PurchaseDeliveryNotes(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDeliveryNotes(123)/CreateCancellationDocument
      ```

- ## PurchaseDownPayments



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseDownPayments'. It represents a document to ensure that a customer is committed and will follow through with a placed order.


  - ### GET PurchaseDownPayments(id)





      Retrieve all or some selected properties from an instance of 'PurchaseDownPayments' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseDownPayments(123)


      GET https://localhost:50000/b1s/v2/PurchaseDownPayments(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseDownPayments





      Retrieve a collection of 'PurchaseDownPayments' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseDownPayments


      GET https://localhost:50000/b1s/v2/PurchaseDownPayments?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseDownPayments





      Create an instance of 'PurchaseDownPayments' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDownPayments

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ],
          "DownPaymentType": "dptInvoice"
      }
      ```

  - ### PATCH PurchaseDownPayments(id)





      Update an instance of 'PurchaseDownPayments' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseDownPayments(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE PurchaseDownPayments(id)





      Delete an instance of 'PurchaseDownPayments' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PurchaseDownPayments(123)
      ```

  - ### POST PurchaseDownPayments(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDownPayments(123)/Close
      ```

  - ### POST PurchaseDownPayments(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDownPayments(123)/Cancel
      ```

  - ### POST PurchaseDownPayments(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDownPayments(123)/Reopen
      ```

  - ### POST PurchaseDownPayments(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseDownPayments(123)/CreateCancellationDocument
      ```

- ## PurchaseInvoices



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseInvoices'. It represents a request for payment. It also records the cost in a profit and loss statement.


  - ### GET PurchaseInvoices(id)





      Retrieve all or some selected properties from an instance of 'PurchaseInvoices' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseInvoices(123)


      GET https://localhost:50000/b1s/v2/PurchaseInvoices(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseInvoices





      Retrieve a collection of 'PurchaseInvoices' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseInvoices


      GET https://localhost:50000/b1s/v2/PurchaseInvoices?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseInvoices





      Create an instance of 'PurchaseInvoices' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoices

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH PurchaseInvoices(id)





      Update an instance of 'PurchaseInvoices' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseInvoices(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST PurchaseInvoices(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoices(123)/Close
      ```

  - ### POST PurchaseInvoices(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoices(123)/Cancel
      ```

  - ### POST PurchaseInvoices(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoices(123)/Reopen
      ```

  - ### POST PurchaseInvoices(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseInvoices(123)/CreateCancellationDocument
      ```

- ## PurchaseOrders



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseOrders'. It is a document used to request items or services from a vendor at an agreed upon price.


  - ### GET PurchaseOrders(id)





      Retrieve all or some selected properties from an instance of 'PurchaseOrders' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseOrders(123)


      GET https://localhost:50000/b1s/v2/PurchaseOrders(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseOrders





      Retrieve a collection of 'PurchaseOrders' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseOrders


      GET https://localhost:50000/b1s/v2/PurchaseOrders?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseOrders





      Create an instance of 'PurchaseOrders' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseOrders

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH PurchaseOrders(id)





      Update an instance of 'PurchaseOrders' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseOrders(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST PurchaseOrders(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseOrders(123)/Close
      ```

  - ### POST PurchaseOrders(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseOrders(123)/Cancel
      ```

  - ### POST PurchaseOrders(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseOrders(123)/Reopen
      ```

  - ### POST PurchaseOrders(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseOrders(123)/CreateCancellationDocument
      ```

- ## PurchaseQuotations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseQuotations'. It represents an invitation to a number of vendors to find the best offer for goods or services that you require.


  - ### GET PurchaseQuotations(id)





      Retrieve all or some selected properties from an instance of 'PurchaseQuotations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseQuotations(123)


      GET https://localhost:50000/b1s/v2/PurchaseQuotations(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseQuotations





      Retrieve a collection of 'PurchaseQuotations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseQuotations


      GET https://localhost:50000/b1s/v2/PurchaseQuotations?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseQuotations





      Create an instance of 'PurchaseQuotations' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseQuotations

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ],
          "RequriedDate": "2014-04-04"
      }
      ```

  - ### PATCH PurchaseQuotations(id)





      Update an instance of 'PurchaseQuotations' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseQuotations(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST PurchaseQuotations(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseQuotations(123)/Close
      ```

  - ### POST PurchaseQuotations(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseQuotations(123)/Cancel
      ```

  - ### POST PurchaseQuotations(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseQuotations(123)/Reopen
      ```

  - ### POST PurchaseQuotations(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseQuotations(123)/CreateCancellationDocument
      ```

- ## PurchaseRequests



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseRequests'. It allows users and employees in an organization to initiate a purchasing process by submitting their needs for certain goods or services.


  - ### GET PurchaseRequests(id)





      Retrieve all or some selected properties from an instance of 'PurchaseRequests' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseRequests(123)


      GET https://localhost:50000/b1s/v2/PurchaseRequests(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseRequests





      Retrieve a collection of 'PurchaseRequests' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseRequests


      GET https://localhost:50000/b1s/v2/PurchaseRequests?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseRequests





      Create an instance of 'PurchaseRequests' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseRequests

      {
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "LineVendor": "v001",\
                  "Quantity": "11"\
              }\
          ],
          "RequriedDate": "2014-03-18"
      }
      ```

  - ### PATCH PurchaseRequests(id)





      Update an instance of 'PurchaseRequests' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseRequests(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE PurchaseRequests(id)





      Delete an instance of 'PurchaseRequests' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/PurchaseRequests(123)
      ```

  - ### POST PurchaseRequests(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseRequests(123)/Close
      ```

  - ### POST PurchaseRequests(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseRequests(123)/Cancel
      ```

  - ### POST PurchaseRequests(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseRequests(123)/Reopen
      ```

  - ### POST PurchaseRequests(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseRequests(123)/CreateCancellationDocument
      ```

- ## PurchaseReturns



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseReturns'. It is used to return delivered goods to vendors or to reverse completely or partially a purchasing transaction for an item.


  - ### GET PurchaseReturns(id)





      Retrieve all or some selected properties from an instance of 'PurchaseReturns' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseReturns(123)


      GET https://localhost:50000/b1s/v2/PurchaseReturns(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseReturns





      Retrieve a collection of 'PurchaseReturns' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseReturns


      GET https://localhost:50000/b1s/v2/PurchaseReturns?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseReturns





      Create an instance of 'PurchaseReturns' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturns

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ]
      }
      ```

  - ### PATCH PurchaseReturns(id)





      Update an instance of 'PurchaseReturns' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseReturns(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST PurchaseReturns(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturns(123)/Close
      ```

  - ### POST PurchaseReturns(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturns(123)/Cancel
      ```

  - ### POST PurchaseReturns(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturns(123)/Reopen
      ```

  - ### POST PurchaseReturns(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseReturns(123)/CreateCancellationDocument
      ```

- ## PurchaseTaxInvoices



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'PurchaseTaxInvoices'. It represents the data of a purchase Tax Invoice document.


  - ### GET PurchaseTaxInvoices(id)





      Retrieve all or some selected properties from an instance of 'PurchaseTaxInvoices' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseTaxInvoices(123)


      GET https://localhost:50000/b1s/v2/PurchaseTaxInvoices(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET PurchaseTaxInvoices





      Retrieve a collection of 'PurchaseTaxInvoices' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/PurchaseTaxInvoices


      GET https://localhost:50000/b1s/v2/PurchaseTaxInvoices?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST PurchaseTaxInvoices





      Create an instance of 'PurchaseTaxInvoices' with the given payload of type 'PurchaseTaxInvoice' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/PurchaseTaxInvoices

      {
          "CardCode": "v001",
          "Comments": "create purchase tax invoice",
          "DocType": "botit_Invoice",
          "PurchaseTaxInvoiceLines": [\
              {\
                  "RefEntry1": "11"\
              }\
          ],
          "PurchaseTaxInvoiceOperationCodes": [\
              {\
                  "OpCode": "2"\
              }\
          ]
      }
      ```

  - ### PATCH PurchaseTaxInvoices(id)





      Update an instance of 'PurchaseTaxInvoices' with the given payload of type 'PurchaseTaxInvoice' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/PurchaseTaxInvoices(123)

      {
          "Comments": "Update purchase tax invoice"
      }
      ```

- ## QueryAuthGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'QueryAuthGroups'.


  - ### GET QueryAuthGroups(id)





      Retrieve all or some selected properties from an instance of 'QueryAuthGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/QueryAuthGroups(-15)


      GET https://localhost:50000/b1s/v2/QueryAuthGroups(-15)?$select=AuthGroupCode,AuthGroupDes,AuthGroupId
      ```

  - ### GET QueryAuthGroups





      Retrieve a collection of 'QueryAuthGroups' with all or some selected properties by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/QueryAuthGroups


      GET https://localhost:50000/b1s/v2/QueryAuthGroups?$select=AuthGroupCode,AuthGroupDes,AuthGroupId &$filter=AuthGroupId eq -15
      ```

  - ### POST QueryAuthGroups





      Create an instance of 'QueryAuthGroups' with the given payload of type 'QueryAuthGroup' in JSON format.GroupCode and GroupDes should be unique,mandatory.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/QueryAuthGroups

      {
          "AuthGroupCode": "Group21",
          "AuthGroupDes": "Group21description"
      }
      ```

  - ### PATCH QueryAuthGroups(id)





      Update an instance of 'QueryAuthGroups' with the given payload of type 'QueryAuthGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/QueryAuthGroups(1)

      {
          "AuthGroupDes": "Group21descriptionupdate"
      }
      ```

  - ### PATCH QueryAuthGroups(id)





      assign QueryAuthorizationGroups to query category.In http header, set B1S-ReplaceCollectionsOnPatch as false.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/QueryAuthGroups(1)

      {
          "CategoryGroupCollection": [\
              {\
                  "CategoryId": -2\
              },\
              {\
                  "CategoryId": -1\
              }\
          ]
      }
      ```

  - ### PATCH QueryAuthGroups(id)





      unassign QueryAuthorizationGroups to query category such as Category with CategoryId=-1.In http header, set B1S-ReplaceCollectionsOnPatch as true.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/QueryAuthGroups(1)

      {
          "CategoryGroupCollection": [\
              {\
                  "CategoryId": -2\
              }\
          ]
      }
      ```

  - ### DELETE QueryAuthGroups(id)





      Delete an instance of 'QueryAuthGroups' with the specified id.It is allowed only when no query category is assigned to the query group.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/QueryAuthGroups(1)
      ```

- ## QueryCategories



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'QueryCategories'. It represents the predefined query categories.


  - ### GET QueryCategories(id)





      Retrieve all or some selected properties from an instance of 'QueryCategories' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/QueryCategories(123)


      GET https://localhost:50000/b1s/v2/QueryCategories(123)?$select=Code,Name,Permissions
      ```

  - ### GET QueryCategories





      Retrieve a collection of 'QueryCategories' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/QueryCategories


      GET https://localhost:50000/b1s/v2/QueryCategories?$select=Code,Name,Permissions&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST QueryCategories





      Create an instance of 'QueryCategories' with the given payload of type 'QueryCategory' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/QueryCategories

      {
          "Name": "Query_Category_12"
      }
      ```

  - ### PATCH QueryCategories(id)





      Update an instance of 'QueryCategories' with the given payload of type 'QueryCategory' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/QueryCategories(123)

      {
          "Name": "Query_Category_01",
          "Permissions": "NNNYNNNNNNNNNNN"
      }
      ```

  - ### DELETE QueryCategories(id)





      Delete an instance of 'QueryCategories' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/QueryCategories(123)
      ```

- ## Queue



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Queue'. It represents the queues list in the Service module from which you can assign a queue member to a service call.


  - ### GET Queue(id)





      Retrieve all or some selected properties from an instance of 'Queue' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Queue('PCs')


      GET https://localhost:50000/b1s/v2/Queue('PCs')?$select=QueueID,Description,Inactive
      ```

  - ### GET Queue





      Retrieve a collection of 'Queue' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Queue


      GET https://localhost:50000/b1s/v2/Queue?$select=QueueID,Description,Inactive&$filter=startswith(QueueID, 'a') &$orderby=QueueID&$top=10&$skip=1
      ```

  - ### POST Queue





      Create an instance of 'Queue' with the given payload of type 'Queue' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Queue

      {
          "Description": "PC Issues",
          "QueueID": "PCs",
          "QueueManager": "1"
      }
      ```

  - ### PATCH Queue(id)





      Update an instance of 'Queue' with the given payload of type 'Queue' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Queue('PCs')

      {
          "Description": "Printer Issues"
      }
      ```

  - ### DELETE Queue(id)





      Delete an instance of 'Queue' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Queue('PCs')
      ```

- ## Quotations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Quotations'. It is an offer or proposal that you send either to a customer or to a lead.


  - ### GET Quotations(id)





      Retrieve all or some selected properties from an instance of 'Quotations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Quotations(123)


      GET https://localhost:50000/b1s/v2/Quotations(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET Quotations





      Retrieve a collection of 'Quotations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Quotations


      GET https://localhost:50000/b1s/v2/Quotations?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST Quotations





      Create an instance of 'Quotations' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Quotations

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "30"\
              }\
          ]
      }
      ```

  - ### PATCH Quotations(id)





      Update an instance of 'Quotations' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Quotations(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST Quotations(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Quotations(123)/Close
      ```

  - ### POST Quotations(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Quotations(123)/Cancel
      ```

  - ### POST Quotations(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Quotations(123)/Reopen
      ```

  - ### POST Quotations(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Quotations(123)/CreateCancellationDocument
      ```

- ## Relationships



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Relationships'. It represents the relationships list from which a relationship definition can be associated with a partner in a sales opportunity.


  - ### GET Relationships(id)





      Retrieve all or some selected properties from an instance of 'Relationships' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Relationships(123)


      GET https://localhost:50000/b1s/v2/Relationships(123)?$select=RelationshipDescription,RelationshipCode
      ```

  - ### GET Relationships





      Retrieve a collection of 'Relationships' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Relationships


      GET https://localhost:50000/b1s/v2/Relationships?$select=RelationshipDescription,RelationshipCode&$filter=RelationshipCode ge 123 &$orderby=RelationshipCode&$top=10&$skip=1
      ```

  - ### POST Relationships





      Create an instance of 'Relationships' with the given payload of type 'Relationship' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Relationships

      {
          "RelationshipDescription": "Best Parnter"
      }
      ```

  - ### PATCH Relationships(id)





      Update an instance of 'Relationships' with the given payload of type 'Relationship' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Relationships(123)

      {
          "RelationshipDescription": "One time"
      }
      ```

  - ### DELETE Relationships(id)





      Delete an instance of 'Relationships' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Relationships(123)
      ```

- ## ReportFilter



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'ReportFilter'.



  - ### GET ReportFilter(id)






      Retrieve all or some selected properties from an instance of 'ReportFilter' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ReportFilter(1)


      GET https://localhost:50000/b1s/v2/ReportFilter(1)?$select=Code,Name,ReportLayout
      ```

  - ### GET ReportFilter






      Retrieve a collection of 'ReportFilter' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ReportFilter


      GET https://localhost:50000/b1s/v2/ReportFilter?$select=Code,Name,ReportLayout&$filter=Code ge 1 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ReportFilter






      Create an instance of 'ReportFilter' with the given payload of type 'TaxReportFilter' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportFilter

      {
          "FilterType": "trft_TaxReport",
          "Name": "Myfilter",
          "ReportLayout": "trfrlt_RegisterBookLayout"
      }
      ```

  - ### PATCH ReportFilter(id)






      Update an instance of 'ReportFilter' with the given payload of type 'TaxReportFilter' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ReportFilter(1)

      {
          "FromDate": "2016-08-01",
          "ToDate": "2016-08-31"
      }
      ```

  - ### DELETE ReportFilter(id)






      Delete an instance of 'ReportFilter' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ReportFilter(1)
      ```

- ## ReportTypes



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'ReportTypes'.



  - ### GET ReportTypes(id)






      Retrieve all or some selected properties from an instance of 'ReportTypes' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ReportTypes('A001')


      GET https://localhost:50000/b1s/v2/ReportTypes('A001')?$select=TypeCode,TypeName,DefaultReportLayout
      ```

  - ### GET ReportTypes






      Retrieve a collection of 'ReportTypes' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ReportTypes


      GET https://localhost:50000/b1s/v2/ReportTypes?$select=TypeCode,TypeName,DefaultReportLayout&$filter=startswith(TypeCode, 'a') &$orderby=TypeCode&$top=10&$skip=1
      ```

  - ### POST ReportTypes






      Create an instance of 'ReportTypes' with the given payload of type 'ReportType' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReportTypes

      {
          "TypeName": "report type 01"
      }
      ```

  - ### PATCH ReportTypes(id)






      Update an instance of 'ReportTypes' with the given payload of type 'ReportType' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ReportTypes('A001')

      {
          "TypeName": "update report type 01"
      }
      ```

  - ### DELETE ReportTypes(id)






      Delete an instance of 'ReportTypes' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ReportTypes('A001')
      ```

- ## ResourceCapacities



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ResourceCapacities'.


  - ### GET ResourceCapacities(id)





      Retrieve all or some selected properties from an instance of 'ResourceCapacities' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ResourceCapacities(123)


      GET https://localhost:50000/b1s/v2/ResourceCapacities(123)?$select=Id,Code,Warehouse
      ```

  - ### GET ResourceCapacities





      Retrieve a collection of 'ResourceCapacities' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ResourceCapacities


      GET https://localhost:50000/b1s/v2/ResourceCapacities?$select=Id,Code,Warehouse&$filter=Id ge 123 &$orderby=Id&$top=10&$skip=1
      ```

  - ### POST ResourceCapacities





      Create an instance of 'ResourceCapacities' with the given payload of type 'ResourceCapacity' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ResourceCapacities

      {
          "Action": "rcaUnknown",
          "BaseEntry": null,
          "BaseLineNum": null,
          "BaseType": "rcbtNone",
          "Capacity": 50,
          "Code": "R01",
          "Date": "2016-10-02",
          "Id": 3,
          "Memo": null,
          "MemoSource": "rcmsUnknown",
          "OwningEntry": null,
          "OwningLineNum": null,
          "OwningType": "rcotNone",
          "RevertedEntry": null,
          "RevertedLineNum": null,
          "RevertedType": "rcrtNone",
          "SourceEntry": null,
          "SourceLineNum": null,
          "SourceType": "rcstNone",
          "Type": "rctInternal",
          "Warehouse": "01"
      }
      ```

  - ### PATCH ResourceCapacities(id)





      Update an instance of 'ResourceCapacities' with the given payload of type 'ResourceCapacity' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ResourceCapacities(123)

      {
          "Capacity": 15
      }
      ```

  - ### DELETE ResourceCapacities(id)





      Delete an instance of 'ResourceCapacities' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ResourceCapacities(123)
      ```

- ## ResourceGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ResourceGroups'.


  - ### GET ResourceGroups(id)





      Retrieve all or some selected properties from an instance of 'ResourceGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ResourceGroups(123)


      GET https://localhost:50000/b1s/v2/ResourceGroups(123)?$select=Code,Name,Type
      ```

  - ### GET ResourceGroups





      Retrieve a collection of 'ResourceGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ResourceGroups


      GET https://localhost:50000/b1s/v2/ResourceGroups?$select=Code,Name,Type&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ResourceGroups





      Create an instance of 'ResourceGroups' with the given payload of type 'ResourceGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ResourceGroups

      {
          "Code": 2,
          "Cost1": 0,
          "Cost10": 0,
          "Cost2": 0,
          "Cost3": 0,
          "Cost4": 0,
          "Cost5": 0,
          "Cost6": 0,
          "Cost7": 0,
          "Cost8": 0,
          "Cost9": 0,
          "CostName1": "Ressource Standardkosten 1",
          "CostName10": "Ressource Standardkosten 10",
          "CostName2": "Ressource Standardkosten 2",
          "CostName3": "Ressource Standardkosten 3",
          "CostName4": "Ressource Standardkosten 4",
          "CostName5": "Ressource Standardkosten 5",
          "CostName6": "Ressource Standardkosten 6",
          "CostName7": "Ressource Standardkosten 7",
          "CostName8": "Ressource Standardkosten 8",
          "CostName9": "Ressource Standardkosten 9",
          "Name": "tRessourcen",
          "NumOfUnitsText": null,
          "Type": "rtMachine"
      }
      ```

  - ### PATCH ResourceGroups(id)





      Update an instance of 'ResourceGroups' with the given payload of type 'ResourceGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ResourceGroups(123)

      {
          "Name": "tRessourcen"
      }
      ```

  - ### DELETE ResourceGroups(id)





      Delete an instance of 'ResourceGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ResourceGroups(123)
      ```

- ## ResourceProperties



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ResourceProperties'.


  - ### GET ResourceProperties(id)





      Retrieve all or some selected properties from an instance of 'ResourceProperties' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ResourceProperties(123)


      GET https://localhost:50000/b1s/v2/ResourceProperties(123)?$select=Code,Name
      ```

  - ### GET ResourceProperties





      Retrieve a collection of 'ResourceProperties' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ResourceProperties


      GET https://localhost:50000/b1s/v2/ResourceProperties?$select=Code,Name&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### PATCH ResourceProperties(id)





      Update an instance of 'ResourceProperties' with the given payload of type 'ResourceProperty' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ResourceProperties(123)

      {}
      ```

- ## Resources



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Resources'.


  - ### GET Resources(id)





      Retrieve all or some selected properties from an instance of 'Resources' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Resources('abc')


      GET https://localhost:50000/b1s/v2/Resources('abc')?$select=Code,VisCode,Series
      ```

  - ### GET Resources





      Retrieve a collection of 'Resources' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Resources


      GET https://localhost:50000/b1s/v2/Resources?$select=Code,VisCode,Series&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST Resources





      Create an instance of 'Resources' with the given payload of type 'Resource' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Resources

      {
          "Active": "tYES",
          "ActiveFrom": null,
          "ActiveRemarks": null,
          "ActiveTo": null,
          "Allocation": "raOnStartDate",
          "AttachmentEntry": null,
          "Code": "R02",
          "CodeBar": null,
          "Cost1": 0,
          "Cost10": 0,
          "Cost2": 0,
          "Cost3": 0,
          "Cost4": 0,
          "Cost5": 0,
          "Cost6": 0,
          "Cost7": 0,
          "Cost8": 0,
          "Cost9": 0,
          "DefaultWarehouse": null,
          "ForeignName": null,
          "Group": 1,
          "Inactive": "tNO",
          "InactiveFrom": null,
          "InactiveRemarks": null,
          "InactiveTo": null,
          "IssueMethod": "rimBackflush",
          "LinkedItem": null,
          "Name": null,
          "Number": null,
          "Picture": null,
          "Property1": "tNO",
          "Property10": "tNO",
          "Property11": "tNO",
          "Property12": "tNO",
          "Property13": "tNO",
          "Property14": "tNO",
          "Property15": "tNO",
          "Property16": "tNO",
          "Property17": "tNO",
          "Property18": "tNO",
          "Property19": "tNO",
          "Property2": "tNO",
          "Property20": "tNO",
          "Property21": "tNO",
          "Property22": "tNO",
          "Property23": "tNO",
          "Property24": "tNO",
          "Property25": "tNO",
          "Property26": "tNO",
          "Property27": "tNO",
          "Property28": "tNO",
          "Property29": "tNO",
          "Property3": "tNO",
          "Property30": "tNO",
          "Property31": "tNO",
          "Property32": "tNO",
          "Property33": "tNO",
          "Property34": "tNO",
          "Property35": "tNO",
          "Property36": "tNO",
          "Property37": "tNO",
          "Property38": "tNO",
          "Property39": "tNO",
          "Property4": "tNO",
          "Property40": "tNO",
          "Property41": "tNO",
          "Property42": "tNO",
          "Property43": "tNO",
          "Property44": "tNO",
          "Property45": "tNO",
          "Property46": "tNO",
          "Property47": "tNO",
          "Property48": "tNO",
          "Property49": "tNO",
          "Property5": "tNO",
          "Property50": "tNO",
          "Property51": "tNO",
          "Property52": "tNO",
          "Property53": "tNO",
          "Property54": "tNO",
          "Property55": "tNO",
          "Property56": "tNO",
          "Property57": "tNO",
          "Property58": "tNO",
          "Property59": "tNO",
          "Property6": "tNO",
          "Property60": "tNO",
          "Property61": "tNO",
          "Property62": "tNO",
          "Property63": "tNO",
          "Property64": "tNO",
          "Property7": "tNO",
          "Property8": "tNO",
          "Property9": "tNO",
          "Remarks": null,
          "ResourceDailyCapacities": [\
              {\
                  "Code": "R02",\
                  "Factor1": null,\
                  "Factor2": null,\
                  "Factor3": null,\
                  "Factor4": null,\
                  "Remarks": "",\
                  "Total": null,\
                  "Weekday": "rdcwFirst"\
              },\
              {\
                  "Code": "R02",\
                  "Factor1": null,\
                  "Factor2": null,\
                  "Factor3": null,\
                  "Factor4": null,\
                  "Remarks": "",\
                  "Total": null,\
                  "Weekday": "rdcwSecond"\
              },\
              {\
                  "Code": "R02",\
                  "Factor1": null,\
                  "Factor2": null,\
                  "Factor3": null,\
                  "Factor4": null,\
                  "Remarks": "",\
                  "Total": null,\
                  "Weekday": "rdcwThird"\
              },\
              {\
                  "Code": "R02",\
                  "Factor1": null,\
                  "Factor2": null,\
                  "Factor3": null,\
                  "Factor4": null,\
                  "Remarks": "",\
                  "Total": null,\
                  "Weekday": "rdcwFourth"\
              },\
              {\
                  "Code": "R02",\
                  "Factor1": null,\
                  "Factor2": null,\
                  "Factor3": null,\
                  "Factor4": null,\
                  "Remarks": "",\
                  "Total": null,\
                  "Weekday": "rdcwFifth"\
              },\
              {\
                  "Code": "R02",\
                  "Factor1": null,\
                  "Factor2": null,\
                  "Factor3": null,\
                  "Factor4": null,\
                  "Remarks": "",\
                  "Total": null,\
                  "Weekday": "rdcwSixth"\
              },\
              {\
                  "Code": "R02",\
                  "Factor1": null,\
                  "Factor2": null,\
                  "Factor3": null,\
                  "Factor4": null,\
                  "Remarks": "",\
                  "Total": null,\
                  "Weekday": "rdcwSeventh"\
              }\
          ],
          "ResourceEmployees": [],
          "ResourceFixedAssets": [],
          "ResourceWarehouses": [\
              {\
                  "Code": "R02",\
                  "Locked": "tNO",\
                  "Warehouse": "01"\
              }\
          ],
          "Series": 37,
          "TimePerUnits": null,
          "Type": "rtMachine",
          "UnitOfMeasure": null,
          "UnitsPerTime": 1,
          "VisCode": "R02"
      }
      ```

  - ### PATCH Resources(id)





      Update an instance of 'Resources' with the given payload of type 'Resource' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Resources('abc')

      {
          "Name": "test"
      }
      ```

  - ### DELETE Resources(id)





      Delete an instance of 'Resources' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Resources('abc')
      ```

  - ### POST Resources(id)/CreateLinkedItem





      Invoke the method 'CreateLinkedItem' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Resources('abc')/CreateLinkedItem
      ```

- ## RetornoCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'RetornoCodes'.


  - ### GET RetornoCodes(id)





      Retrieve all or some selected properties from an instance of 'RetornoCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/RetornoCodes(123)


      GET https://localhost:50000/b1s/v2/RetornoCodes(123)?$select=AbsEntry,OccurenceCode,MovementCode
      ```

  - ### GET RetornoCodes





      Retrieve a collection of 'RetornoCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/RetornoCodes


      GET https://localhost:50000/b1s/v2/RetornoCodes?$select=AbsEntry,OccurenceCode,MovementCode&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST RetornoCodes





      Create an instance of 'RetornoCodes' with the given payload of type 'RetornoCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RetornoCodes

      {
          "AbsEntry": 3,
          "BankCode": "000",
          "BoeStatus": "boes_Created",
          "Color": 4254476,
          "Description": "test",
          "FileFormat": "5",
          "MovementCode": 211,
          "OccurenceCode": 211
      }
      ```

  - ### PATCH RetornoCodes(id)





      Update an instance of 'RetornoCodes' with the given payload of type 'RetornoCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/RetornoCodes(123)

      {
          "BankCode": "1000"
      }
      ```

  - ### DELETE RetornoCodes(id)





      Delete an instance of 'RetornoCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/RetornoCodes(123)
      ```

- ## ReturnRequest



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ReturnRequest'. A return is the clearing document for a delivery.


  - ### GET ReturnRequest(id)





      Retrieve all or some selected properties from an instance of 'ReturnRequest' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ReturnRequest(123)


      GET https://localhost:50000/b1s/v2/ReturnRequest(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET ReturnRequest





      Retrieve a collection of 'ReturnRequest' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ReturnRequest


      GET https://localhost:50000/b1s/v2/ReturnRequest?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST ReturnRequest





      Create an instance of 'ReturnRequest' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequest

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH ReturnRequest(id)





      Update an instance of 'ReturnRequest' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ReturnRequest(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE ReturnRequest(id)





      Delete an instance of 'ReturnRequest' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ReturnRequest(123)
      ```

  - ### POST ReturnRequest(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequest(123)/Close
      ```

  - ### POST ReturnRequest(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequest(123)/Cancel
      ```

  - ### POST ReturnRequest(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequest(123)/Reopen
      ```

  - ### POST ReturnRequest(id)/SaveDraftToDocument





      Invoke the method 'SaveDraftToDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequest(123)/SaveDraftToDocument
      ```

  - ### POST ReturnRequest(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ReturnRequest(123)/CreateCancellationDocument
      ```

- ## Returns



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Returns'. A return is the clearing document for a delivery.


  - ### GET Returns(id)





      Retrieve all or some selected properties from an instance of 'Returns' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Returns(123)


      GET https://localhost:50000/b1s/v2/Returns(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET Returns





      Retrieve a collection of 'Returns' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Returns


      GET https://localhost:50000/b1s/v2/Returns?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST Returns





      Create an instance of 'Returns' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Returns

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH Returns(id)





      Update an instance of 'Returns' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Returns(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE Returns(id)





      Delete an instance of 'Returns' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Returns(123)
      ```

  - ### POST Returns(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Returns(123)/Close
      ```

  - ### POST Returns(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Returns(123)/Cancel
      ```

  - ### POST Returns(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Returns(123)/Reopen
      ```

  - ### POST Returns(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Returns(123)/CreateCancellationDocument
      ```

- ## RouteStages



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'RouteStages'.


  - ### GET RouteStages(id)





      Retrieve all or some selected properties from an instance of 'RouteStages' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/RouteStages(123)


      GET https://localhost:50000/b1s/v2/RouteStages(123)?$select=InternalNumber,Code,Description
      ```

  - ### GET RouteStages





      Retrieve a collection of 'RouteStages' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/RouteStages


      GET https://localhost:50000/b1s/v2/RouteStages?$select=InternalNumber,Code,Description&$filter=InternalNumber ge 123 &$orderby=InternalNumber&$top=10&$skip=1
      ```

  - ### POST RouteStages





      Create an instance of 'RouteStages' with the given payload of type 'RouteStage' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/RouteStages

      {}
      ```

  - ### PATCH RouteStages(id)





      Update an instance of 'RouteStages' with the given payload of type 'RouteStage' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/RouteStages(123)

      {}
      ```

  - ### DELETE RouteStages(id)





      Delete an instance of 'RouteStages' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/RouteStages(123)
      ```

- ## SalesForecast



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesForecast'. It represents the sales forecast for a specified period.


  - ### GET SalesForecast(id)





      Retrieve all or some selected properties from an instance of 'SalesForecast' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesForecast(123)


      GET https://localhost:50000/b1s/v2/SalesForecast(123)?$select=ForecastStartDate,ForecastEndDate,ForecastCode
      ```

  - ### GET SalesForecast





      Retrieve a collection of 'SalesForecast' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesForecast


      GET https://localhost:50000/b1s/v2/SalesForecast?$select=ForecastStartDate,ForecastEndDate,ForecastCode&$filter=Numerator ge 123 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST SalesForecast





      Create an instance of 'SalesForecast' with the given payload of type 'SalesForecast' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesForecast

      {
          "ForecastCode": "D01",
          "ForecastName": "For Daily forecast",
          "SalesForecastLines": [\
              {\
                  "ForecastedDay": "2014-11-29",\
                  "ItemNo": "item01",\
                  "Quantity": "100"\
              }\
          ],
          "View": "fvtDaily"
      }
      ```

  - ### PATCH SalesForecast(id)





      Update an instance of 'SalesForecast' with the given payload of type 'SalesForecast' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesForecast(123)

      {
          "ForecastName": "Daily forecast for item01"
      }
      ```

  - ### DELETE SalesForecast(id)





      Delete an instance of 'SalesForecast' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesForecast(123)
      ```

- ## SalesOpportunities



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesOpportunities'. It represents the data of sales opportunities in SAP Business One. Sales opportunities include potential sale volumes that may arise from business with customers and interested parties.


  - ### GET SalesOpportunities(id)





      Retrieve all or some selected properties from an instance of 'SalesOpportunities' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunities(123)


      GET https://localhost:50000/b1s/v2/SalesOpportunities(123)?$select=SequentialNo,CardCode,SalesPerson
      ```

  - ### GET SalesOpportunities





      Retrieve a collection of 'SalesOpportunities' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunities


      GET https://localhost:50000/b1s/v2/SalesOpportunities?$select=SequentialNo,CardCode,SalesPerson&$filter=SequentialNo ge 123 &$orderby=SequentialNo&$top=10&$skip=1
      ```

  - ### POST SalesOpportunities





      Create an instance of 'SalesOpportunities' with the given payload of type 'SalesOpportunities' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunities

      {
          "InventoryCountingLines": [\
              {\
                  "ItemCode": "I003",\
                  "WarehouseCode": "01"\
              }\
          ]
      }
      ```

  - ### PATCH SalesOpportunities(id)





      Update an instance of 'SalesOpportunities' with the given payload of type 'SalesOpportunities' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesOpportunities(123)

      {
          "OpportunityName": "Updated Name"
      }
      ```

  - ### DELETE SalesOpportunities(id)





      Delete an instance of 'SalesOpportunities' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesOpportunities(123)
      ```

  - ### POST SalesOpportunities(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunities(123)/Close
      ```

- ## SalesOpportunityCompetitorsSetup



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesOpportunityCompetitorsSetup'.


  - ### GET SalesOpportunityCompetitorsSetup(id)





      Retrieve all or some selected properties from an instance of 'SalesOpportunityCompetitorsSetup' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetup(123)


      GET https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetup(123)?$select=SequenceNo,Name,ThreatLevel
      ```

  - ### GET SalesOpportunityCompetitorsSetup





      Retrieve a collection of 'SalesOpportunityCompetitorsSetup' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetup


      GET https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetup?$select=SequenceNo,Name,ThreatLevel&$filter=SequenceNo ge 123 &$orderby=SequenceNo&$top=10&$skip=1
      ```

  - ### POST SalesOpportunityCompetitorsSetup





      Create an instance of 'SalesOpportunityCompetitorsSetup' with the given payload of type 'SalesOpportunityCompetitorSetup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetup

      {
          "Details": "1111",
          "Name": "Win012",
          "SequenceNo": 2,
          "ThreatLevel": "tlLow"
      }
      ```

  - ### PATCH SalesOpportunityCompetitorsSetup(id)





      Update an instance of 'SalesOpportunityCompetitorsSetup' with the given payload of type 'SalesOpportunityCompetitorSetup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetup(123)

      {
          "Details": "2222"
      }
      ```

  - ### DELETE SalesOpportunityCompetitorsSetup(id)





      Delete an instance of 'SalesOpportunityCompetitorsSetup' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesOpportunityCompetitorsSetup(123)
      ```

- ## SalesOpportunityInterestsSetup



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesOpportunityInterestsSetup'.


  - ### GET SalesOpportunityInterestsSetup(id)





      Retrieve all or some selected properties from an instance of 'SalesOpportunityInterestsSetup' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetup(123)


      GET https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetup(123)?$select=SequenceNo,Description,Sort
      ```

  - ### GET SalesOpportunityInterestsSetup





      Retrieve a collection of 'SalesOpportunityInterestsSetup' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetup


      GET https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetup?$select=SequenceNo,Description,Sort&$filter=SequenceNo ge 123 &$orderby=SequenceNo&$top=10&$skip=1
      ```

  - ### POST SalesOpportunityInterestsSetup





      Create an instance of 'SalesOpportunityInterestsSetup' with the given payload of type 'SalesOpportunityInterestSetup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetup

      {
          "Description": "good",
          "SequenceNo": 2,
          "Sort": 100
      }
      ```

  - ### PATCH SalesOpportunityInterestsSetup(id)





      Update an instance of 'SalesOpportunityInterestsSetup' with the given payload of type 'SalesOpportunityInterestSetup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetup(123)

      {
          "Description": "good"
      }
      ```

  - ### DELETE SalesOpportunityInterestsSetup(id)





      Delete an instance of 'SalesOpportunityInterestsSetup' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesOpportunityInterestsSetup(123)
      ```

- ## SalesOpportunityReasonsSetup



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesOpportunityReasonsSetup'.


  - ### GET SalesOpportunityReasonsSetup(id)





      Retrieve all or some selected properties from an instance of 'SalesOpportunityReasonsSetup' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetup(123)


      GET https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetup(123)?$select=SequenceNo,Description,Sort
      ```

  - ### GET SalesOpportunityReasonsSetup





      Retrieve a collection of 'SalesOpportunityReasonsSetup' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetup


      GET https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetup?$select=SequenceNo,Description,Sort&$filter=SequenceNo ge 123 &$orderby=SequenceNo&$top=10&$skip=1
      ```

  - ### POST SalesOpportunityReasonsSetup





      Create an instance of 'SalesOpportunityReasonsSetup' with the given payload of type 'SalesOpportunityReasonSetup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetup

      {
          "Description": "2112",
          "SequenceNo": 2,
          "Sort": 100
      }
      ```

  - ### PATCH SalesOpportunityReasonsSetup(id)





      Update an instance of 'SalesOpportunityReasonsSetup' with the given payload of type 'SalesOpportunityReasonSetup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetup(123)

      {
          "Sort": 10
      }
      ```

  - ### DELETE SalesOpportunityReasonsSetup(id)





      Delete an instance of 'SalesOpportunityReasonsSetup' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesOpportunityReasonsSetup(123)
      ```

- ## SalesOpportunitySourcesSetup



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesOpportunitySourcesSetup'.


  - ### GET SalesOpportunitySourcesSetup(id)





      Retrieve all or some selected properties from an instance of 'SalesOpportunitySourcesSetup' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetup(123)


      GET https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetup(123)?$select=SequenceNo,Description,Sort
      ```

  - ### GET SalesOpportunitySourcesSetup





      Retrieve a collection of 'SalesOpportunitySourcesSetup' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetup


      GET https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetup?$select=SequenceNo,Description,Sort&$filter=SequenceNo ge 123 &$orderby=SequenceNo&$top=10&$skip=1
      ```

  - ### POST SalesOpportunitySourcesSetup





      Create an instance of 'SalesOpportunitySourcesSetup' with the given payload of type 'SalesOpportunitySourceSetup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetup

      {
          "Description": "2111",
          "SequenceNo": 2,
          "Sort": 11
      }
      ```

  - ### PATCH SalesOpportunitySourcesSetup(id)





      Update an instance of 'SalesOpportunitySourcesSetup' with the given payload of type 'SalesOpportunitySourceSetup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetup(123)

      {
          "Sort": 21
      }
      ```

  - ### DELETE SalesOpportunitySourcesSetup(id)





      Delete an instance of 'SalesOpportunitySourcesSetup' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesOpportunitySourcesSetup(123)
      ```

- ## SalesPersons



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesPersons'. It defines sales employees and their commission rates.


  - ### GET SalesPersons(id)





      Retrieve all or some selected properties from an instance of 'SalesPersons' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesPersons(123)


      GET https://localhost:50000/b1s/v2/SalesPersons(123)?$select=SalesEmployeeCode,SalesEmployeeName,Remarks
      ```

  - ### GET SalesPersons





      Retrieve a collection of 'SalesPersons' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesPersons


      GET https://localhost:50000/b1s/v2/SalesPersons?$select=SalesEmployeeCode,SalesEmployeeName,Remarks&$filter=SalesEmployeeCode ge 123 &$orderby=SalesEmployeeCode&$top=10&$skip=1
      ```

  - ### POST SalesPersons





      Create an instance of 'SalesPersons' with the given payload of type 'SalesPerson' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesPersons

      {
          "Active": "tYES",
          "Remarks": "best sales person",
          "SalesEmployeeName": "Lily"
      }
      ```

  - ### PATCH SalesPersons(id)





      Update an instance of 'SalesPersons' with the given payload of type 'SalesPerson' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesPersons(123)

      {
          "Remarks": "new star"
      }
      ```

  - ### DELETE SalesPersons(id)





      Delete an instance of 'SalesPersons' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesPersons(123)
      ```

- ## SalesStages



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesStages'. It defines sales stages and the probability of closing a deal indicated by each stage. For example, you enter stage 1 by identifying a customer as a lead (prospective customer); if you define the closing percentage of this stage as 5%, it means that you estimate 5 out of 100 leads can be converted to customers who will place orders with you.


  - ### GET SalesStages(id)





      Retrieve all or some selected properties from an instance of 'SalesStages' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesStages(123)


      GET https://localhost:50000/b1s/v2/SalesStages(123)?$select=SequenceNo,Name,Stageno
      ```

  - ### GET SalesStages





      Retrieve a collection of 'SalesStages' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesStages


      GET https://localhost:50000/b1s/v2/SalesStages?$select=SequenceNo,Name,Stageno&$filter=SequenceNo ge 123 &$orderby=SequenceNo&$top=10&$skip=1
      ```

  - ### POST SalesStages





      Create an instance of 'SalesStages' with the given payload of type 'SalesStage' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesStages

      {
          "ClosingPercentage": "10",
          "Name": "Lead",
          "Stageno": "1"
      }
      ```

  - ### PATCH SalesStages(id)





      Update an instance of 'SalesStages' with the given payload of type 'SalesStage' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesStages(123)

      {
          "Name": "1st Meeting"
      }
      ```

- ## SalesTaxAuthorities



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesTaxAuthorities'. It represents the sales tax jurisdictions data for the US and Canada localizations, or sales tax types for the Latin America localization.


  - ### GET SalesTaxAuthorities(id)





      Retrieve all or some selected properties from an instance of 'SalesTaxAuthorities' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxAuthorities(Code='WYN',Type=-3)


      GET https://localhost:50000/b1s/v2/SalesTaxAuthorities(Code='WYN',Type=-3)?$select=UseTaxAccount,UserSignature,Type
      ```

  - ### GET SalesTaxAuthorities





      Retrieve a collection of 'SalesTaxAuthorities' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxAuthorities


      GET https://localhost:50000/b1s/v2/SalesTaxAuthorities?$select=UseTaxAccount,UserSignature,Type&$filter=startswith(Code, 'a') and Type ge 123 &$orderby=Code,Type&$top=10&$skip=1
      ```

  - ### POST SalesTaxAuthorities





      Create an instance of 'SalesTaxAuthorities' with the given payload of type 'SalesTaxAuthority' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesTaxAuthorities

      {
          "AOrPTaxAccount": "_SYS00000000168",
          "AOrRTaxAccount": "_SYS00000000061",
          "Code": "WYN",
          "Name": "Wyoming new",
          "TaxDefinitions": [\
              {\
                  "Effectivefrom": "2000-01-01",\
                  "Rate": "10"\
              }\
          ],
          "Type": "-3",
          "UseTaxAccount": "_SYS00000000066"
      }
      ```

  - ### PATCH SalesTaxAuthorities(id)





      Update an instance of 'SalesTaxAuthorities' with the given payload of type 'SalesTaxAuthority' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesTaxAuthorities(Code='WYN',Type=-3)

      {
          "Name": "new Wyoming",
          "TaxDefinitions": [\
              {\
                  "Effectivefrom": "2002-01-01",\
                  "Rate": "25"\
              }\
          ]
      }
      ```

  - ### DELETE SalesTaxAuthorities(id)





      Delete an instance of 'SalesTaxAuthorities' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesTaxAuthorities(Code='WYN',Type=-3)
      ```

- ## SalesTaxAuthoritiesTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesTaxAuthoritiesTypes'. It represents the types of sales tax authorities. It specifies whether the sales tax authority includes VAT.


  - ### GET SalesTaxAuthoritiesTypes(id)





      Retrieve all or some selected properties from an instance of 'SalesTaxAuthoritiesTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxAuthoritiesTypes(123)


      GET https://localhost:50000/b1s/v2/SalesTaxAuthoritiesTypes(123)?$select=UserSignature,Name,VAT
      ```

  - ### GET SalesTaxAuthoritiesTypes





      Retrieve a collection of 'SalesTaxAuthoritiesTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxAuthoritiesTypes


      GET https://localhost:50000/b1s/v2/SalesTaxAuthoritiesTypes?$select=UserSignature,Name,VAT&$filter=Numerator ge 123 &$orderby=Numerator&$top=10&$skip=1
      ```

  - ### POST SalesTaxAuthoritiesTypes





      Create an instance of 'SalesTaxAuthoritiesTypes' with the given payload of type 'SalesTaxAuthoritiesType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesTaxAuthoritiesTypes

      {
          "Name": "Town"
      }
      ```

  - ### PATCH SalesTaxAuthoritiesTypes(id)





      Update an instance of 'SalesTaxAuthoritiesTypes' with the given payload of type 'SalesTaxAuthoritiesType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesTaxAuthoritiesTypes(123)

      {
          "Name": "Street"
      }
      ```

  - ### DELETE SalesTaxAuthoritiesTypes(id)





      Delete an instance of 'SalesTaxAuthoritiesTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesTaxAuthoritiesTypes(123)
      ```

- ## SalesTaxCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesTaxCodes'. It represents the inclusive sales tax codes. Each sales tax code consists of one or more sales taxes.


  - ### GET SalesTaxCodes(id)





      Retrieve all or some selected properties from an instance of 'SalesTaxCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxCodes('T1')


      GET https://localhost:50000/b1s/v2/SalesTaxCodes('T1')?$select=ValidForAR,ValidForAP,UserSignature
      ```

  - ### GET SalesTaxCodes





      Retrieve a collection of 'SalesTaxCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxCodes


      GET https://localhost:50000/b1s/v2/SalesTaxCodes?$select=ValidForAR,ValidForAP,UserSignature&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST SalesTaxCodes





      Create an instance of 'SalesTaxCodes' with the given payload of type 'SalesTaxCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesTaxCodes

      {
          "Code": "T1",
          "Name": "T1",
          "SalesTaxCodes_Lines": [\
              {\
                  "STACode": "AL",\
                  "STAType": "-3"\
              }\
          ]
      }
      ```

  - ### PATCH SalesTaxCodes(id)





      Update an instance of 'SalesTaxCodes' with the given payload of type 'SalesTaxCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesTaxCodes('T1')

      {
          "Name": "UpdatedTaxName"
      }
      ```

  - ### DELETE SalesTaxCodes(id)





      Delete an instance of 'SalesTaxCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesTaxCodes('T1')
      ```

- ## SalesTaxInvoices



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SalesTaxInvoices'. It represents the data of a sales Tax Invoice document.


  - ### GET SalesTaxInvoices(id)





      Retrieve all or some selected properties from an instance of 'SalesTaxInvoices' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxInvoices(123)


      GET https://localhost:50000/b1s/v2/SalesTaxInvoices(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET SalesTaxInvoices





      Retrieve a collection of 'SalesTaxInvoices' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SalesTaxInvoices


      GET https://localhost:50000/b1s/v2/SalesTaxInvoices?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST SalesTaxInvoices





      Create an instance of 'SalesTaxInvoices' with the given payload of type 'SalesTaxInvoice' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SalesTaxInvoices

      {
          "CardCode": "c001",
          "Comments": "create purchase tax invoice",
          "DocType": "botit_Invoice",
          "SalesTaxInvoiceLines": [\
              {\
                  "RefEntry1": "16"\
              }\
          ],
          "SalesTaxInvoiceOperationCodes": [\
              {\
                  "OpCode": "2"\
              }\
          ]
      }
      ```

  - ### PATCH SalesTaxInvoices(id)





      Update an instance of 'SalesTaxInvoices' with the given payload of type 'SalesTaxInvoice' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SalesTaxInvoices(123)

      {
          "Comments": "Update sales tax invoice"
      }
      ```

  - ### DELETE SalesTaxInvoices(id)





      Delete an instance of 'SalesTaxInvoices' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SalesTaxInvoices(123)
      ```

- ## Sections



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'Sections'.



  - ### GET Sections(id)






      Retrieve all or some selected properties from an instance of 'Sections' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Sections(1)


      GET https://localhost:50000/b1s/v2/Sections(1)?$select=AbsEntry,Code,Description
      ```

  - ### GET Sections






      Retrieve a collection of 'Sections' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Sections


      GET https://localhost:50000/b1s/v2/Sections?$select=AbsEntry,Code,Description&$filter=AbsEntry ge 1 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST Sections






      Create an instance of 'Sections' with the given payload of type 'Section' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Sections

      {
          "Code": "01",
          "Description": "section 01",
          "ECode": "e01"
      }
      ```

  - ### PATCH Sections(id)






      Update an instance of 'Sections' with the given payload of type 'Section' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Sections(1)

      {
          "Code": "001",
          "Description": "updated section 01 code"
      }
      ```

  - ### DELETE Sections(id)






      Delete an instance of 'Sections' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Sections(1)
      ```

- ## SelfCreditMemos



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SelfCreditMemos'. It represents a request for payment. It also records the cost in a profit and loss statement.


  - ### GET SelfCreditMemos(id)





      Retrieve all or some selected properties from an instance of 'SelfCreditMemos' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SelfCreditMemos(123)


      GET https://localhost:50000/b1s/v2/SelfCreditMemos(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET SelfCreditMemos





      Retrieve a collection of 'SelfCreditMemos' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SelfCreditMemos


      GET https://localhost:50000/b1s/v2/SelfCreditMemos?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST SelfCreditMemos





      Create an instance of 'SelfCreditMemos' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemos

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH SelfCreditMemos(id)





      Update an instance of 'SelfCreditMemos' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SelfCreditMemos(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST SelfCreditMemos(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemos(123)/Close
      ```

  - ### POST SelfCreditMemos(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemos(123)/Cancel
      ```

  - ### POST SelfCreditMemos(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemos(123)/Reopen
      ```

  - ### POST SelfCreditMemos(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfCreditMemos(123)/CreateCancellationDocument
      ```

- ## SelfInvoices



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SelfInvoices'. It represents a request for payment. It also records the cost in a profit and loss statement.


  - ### GET SelfInvoices(id)





      Retrieve all or some selected properties from an instance of 'SelfInvoices' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SelfInvoices(123)


      GET https://localhost:50000/b1s/v2/SelfInvoices(123)?$select=DocEntry,DocNum,DocType
      ```

  - ### GET SelfInvoices





      Retrieve a collection of 'SelfInvoices' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SelfInvoices


      GET https://localhost:50000/b1s/v2/SelfInvoices?$select=DocEntry,DocNum,DocType&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST SelfInvoices





      Create an instance of 'SelfInvoices' with the given payload of type 'Document' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoices

      {
          "CardCode": "c001",
          "DocumentLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "TaxCode": "T1",\
                  "UnitPrice": "50"\
              }\
          ]
      }
      ```

  - ### PATCH SelfInvoices(id)





      Update an instance of 'SelfInvoices' with the given payload of type 'Document' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SelfInvoices(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST SelfInvoices(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoices(123)/Close
      ```

  - ### POST SelfInvoices(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoices(123)/Cancel
      ```

  - ### POST SelfInvoices(id)/Reopen





      Invoke the method 'Reopen' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoices(123)/Reopen
      ```

  - ### POST SelfInvoices(id)/CreateCancellationDocument





      Invoke the method 'CreateCancellationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SelfInvoices(123)/CreateCancellationDocument
      ```

- ## SerialNumberDetails



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SerialNumberDetails'.


  - ### GET SerialNumberDetails(id)





      Retrieve all or some selected properties from an instance of 'SerialNumberDetails' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SerialNumberDetails(123)


      GET https://localhost:50000/b1s/v2/SerialNumberDetails(123)?$select=DocEntry,ItemCode,ItemDescription
      ```

  - ### GET SerialNumberDetails





      Retrieve a collection of 'SerialNumberDetails' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SerialNumberDetails


      GET https://localhost:50000/b1s/v2/SerialNumberDetails?$select=DocEntry,ItemCode,ItemDescription&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### PATCH SerialNumberDetails(id)





      Update an instance of 'SerialNumberDetails' with the given payload of type 'SerialNumberDetail' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SerialNumberDetails(123)

      {}
      ```

- ## ServiceCallOrigins



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceCallOrigins'.


  - ### GET ServiceCallOrigins(id)





      Retrieve all or some selected properties from an instance of 'ServiceCallOrigins' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallOrigins(1)


      GET https://localhost:50000/b1s/v2/ServiceCallOrigins(1)?$select=OriginID,Name,Description
      ```

  - ### GET ServiceCallOrigins





      Retrieve a collection of 'ServiceCallOrigins' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallOrigins


      GET https://localhost:50000/b1s/v2/ServiceCallOrigins?$select=OriginID,Name,Description&$filter=OriginID ge 1 &$orderby=OriginID&$top=10&$skip=1
      ```

  - ### POST ServiceCallOrigins





      Create an instance of 'ServiceCallOrigins' with the given payload of type 'ServiceCallOrigin' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallOrigins

      {
          "Description": "E-test",
          "Name": "E-test"
      }
      ```

  - ### PATCH ServiceCallOrigins(id)





      Update an instance of 'ServiceCallOrigins' with the given payload of type 'ServiceCallOrigin' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceCallOrigins(1)

      {
          "Description": "E-123"
      }
      ```

  - ### DELETE ServiceCallOrigins(id)





      Delete an instance of 'ServiceCallOrigins' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceCallOrigins(1)
      ```

- ## ServiceCallProblemSubTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceCallProblemSubTypes'.


  - ### GET ServiceCallProblemSubTypes(id)





      Retrieve all or some selected properties from an instance of 'ServiceCallProblemSubTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallProblemSubTypes(1)


      GET https://localhost:50000/b1s/v2/ServiceCallProblemSubTypes(1)?$select=ProblemSubTypeID,Name,Description
      ```

  - ### GET ServiceCallProblemSubTypes





      Retrieve a collection of 'ServiceCallProblemSubTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallProblemSubTypes


      GET https://localhost:50000/b1s/v2/ServiceCallProblemSubTypes?$select=ProblemSubTypeID,Name,Description&$filter=ProblemSubTypeID ge 1 &$orderby=ProblemSubTypeID&$top=10&$skip=1
      ```

  - ### POST ServiceCallProblemSubTypes





      Create an instance of 'ServiceCallProblemSubTypes' with the given payload of type 'ServiceCallProblemSubType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallProblemSubTypes

      {
          "Description": "test",
          "Name": "test"
      }
      ```

  - ### PATCH ServiceCallProblemSubTypes(id)





      Update an instance of 'ServiceCallProblemSubTypes' with the given payload of type 'ServiceCallProblemSubType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceCallProblemSubTypes(1)

      {
          "Description": "123"
      }
      ```

  - ### DELETE ServiceCallProblemSubTypes(id)





      Delete an instance of 'ServiceCallProblemSubTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceCallProblemSubTypes(1)
      ```

- ## ServiceCallProblemTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceCallProblemTypes'.


  - ### GET ServiceCallProblemTypes(id)





      Retrieve all or some selected properties from an instance of 'ServiceCallProblemTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallProblemTypes(1)


      GET https://localhost:50000/b1s/v2/ServiceCallProblemTypes(1)?$select=ProblemTypeID,Name,Description
      ```

  - ### GET ServiceCallProblemTypes





      Retrieve a collection of 'ServiceCallProblemTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallProblemTypes


      GET https://localhost:50000/b1s/v2/ServiceCallProblemTypes?$select=ProblemTypeID,Name,Description&$filter=ProblemTypeID ge 1 &$orderby=ProblemTypeID&$top=10&$skip=1
      ```

  - ### POST ServiceCallProblemTypes





      Create an instance of 'ServiceCallProblemTypes' with the given payload of type 'ServiceCallProblemType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallProblemTypes

      {
          "Description": "test",
          "Name": "test"
      }
      ```

  - ### PATCH ServiceCallProblemTypes(id)





      Update an instance of 'ServiceCallProblemTypes' with the given payload of type 'ServiceCallProblemType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceCallProblemTypes(1)

      {
          "Description": "123"
      }
      ```

  - ### DELETE ServiceCallProblemTypes(id)





      Delete an instance of 'ServiceCallProblemTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceCallProblemTypes(1)
      ```

- ## ServiceCalls



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceCalls'. It represents the service calls in the Service module. Service calls are used to manage service and support activities that you provide to your customers.


  - ### GET ServiceCalls(id)





      Retrieve all or some selected properties from an instance of 'ServiceCalls' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCalls(123)


      GET https://localhost:50000/b1s/v2/ServiceCalls(123)?$select=ServiceCallID,Subject,CustomerCode
      ```

  - ### GET ServiceCalls





      Retrieve a collection of 'ServiceCalls' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCalls


      GET https://localhost:50000/b1s/v2/ServiceCalls?$select=ServiceCallID,Subject,CustomerCode&$filter=ServiceCallID ge 123 &$orderby=ServiceCallID&$top=10&$skip=1
      ```

  - ### POST ServiceCalls





      Create an instance of 'ServiceCalls' with the given payload of type 'ServiceCall' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCalls

      {
          "CustomerCode": "c001",
          "Subject": "Subject"
      }
      ```

  - ### PATCH ServiceCalls(id)





      Update an instance of 'ServiceCalls' with the given payload of type 'ServiceCall' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceCalls(123)

      {
          "Subject": "new subject - modified by Service Layer"
      }
      ```

  - ### DELETE ServiceCalls(id)





      Delete an instance of 'ServiceCalls' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceCalls(123)
      ```

  - ### POST ServiceCalls(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCalls(123)/Close
      ```

- ## ServiceCallSolutionStatus



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceCallSolutionStatus'.


  - ### GET ServiceCallSolutionStatus(id)





      Retrieve all or some selected properties from an instance of 'ServiceCallSolutionStatus' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallSolutionStatus(1)


      GET https://localhost:50000/b1s/v2/ServiceCallSolutionStatus(1)?$select=StatusId,Name,Description
      ```

  - ### GET ServiceCallSolutionStatus





      Retrieve a collection of 'ServiceCallSolutionStatus' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallSolutionStatus


      GET https://localhost:50000/b1s/v2/ServiceCallSolutionStatus?$select=StatusId,Name,Description&$filter=StatusId ge 1 &$orderby=StatusId&$top=10&$skip=1
      ```

  - ### POST ServiceCallSolutionStatus





      Create an instance of 'ServiceCallSolutionStatus' with the given payload of type 'ServiceCallSolutionStatus' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallSolutionStatus

      {
          "Description": "Publish test",
          "Name": "test"
      }
      ```

  - ### PATCH ServiceCallSolutionStatus(id)





      Update an instance of 'ServiceCallSolutionStatus' with the given payload of type 'ServiceCallSolutionStatus' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceCallSolutionStatus(1)

      {
          "Description": "Publish 123"
      }
      ```

  - ### DELETE ServiceCallSolutionStatus(id)





      Delete an instance of 'ServiceCallSolutionStatus' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceCallSolutionStatus(1)
      ```

- ## ServiceCallStatus



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceCallStatus'.


  - ### GET ServiceCallStatus(id)





      Retrieve all or some selected properties from an instance of 'ServiceCallStatus' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallStatus(1)


      GET https://localhost:50000/b1s/v2/ServiceCallStatus(1)?$select=StatusId,Name,Description
      ```

  - ### GET ServiceCallStatus





      Retrieve a collection of 'ServiceCallStatus' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallStatus


      GET https://localhost:50000/b1s/v2/ServiceCallStatus?$select=StatusId,Name,Description&$filter=StatusId ge 1 &$orderby=StatusId&$top=10&$skip=1
      ```

  - ### POST ServiceCallStatus





      Create an instance of 'ServiceCallStatus' with the given payload of type 'ServiceCallStatus' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallStatus

      {
          "Description": "test",
          "Name": "test"
      }
      ```

  - ### PATCH ServiceCallStatus(id)





      Update an instance of 'ServiceCallStatus' with the given payload of type 'ServiceCallStatus' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceCallStatus(1)

      {
          "Description": "123"
      }
      ```

  - ### DELETE ServiceCallStatus(id)





      Delete an instance of 'ServiceCallStatus' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceCallStatus(1)
      ```

- ## ServiceCallTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceCallTypes'.


  - ### GET ServiceCallTypes(id)





      Retrieve all or some selected properties from an instance of 'ServiceCallTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallTypes(1)


      GET https://localhost:50000/b1s/v2/ServiceCallTypes(1)?$select=CallTypeID,Name,Description
      ```

  - ### GET ServiceCallTypes





      Retrieve a collection of 'ServiceCallTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceCallTypes


      GET https://localhost:50000/b1s/v2/ServiceCallTypes?$select=CallTypeID,Name,Description&$filter=CallTypeID ge 1 &$orderby=CallTypeID&$top=10&$skip=1
      ```

  - ### POST ServiceCallTypes





      Create an instance of 'ServiceCallTypes' with the given payload of type 'ServiceCallType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceCallTypes

      {
          "Description": "test",
          "Name": "test"
      }
      ```

  - ### PATCH ServiceCallTypes(id)





      Update an instance of 'ServiceCallTypes' with the given payload of type 'ServiceCallType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceCallTypes(1)

      {
          "Description": "test123"
      }
      ```

  - ### DELETE ServiceCallTypes(id)





      Delete an instance of 'ServiceCallTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceCallTypes(1)
      ```

- ## ServiceContracts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceContracts'. It represents the service contracts table in the Service module of the SAP Business One application. This object enables you to do the following: Add a service contract; retrieve a service contract by its key; update a service contract; remove a service contract.


  - ### GET ServiceContracts(id)





      Retrieve all or some selected properties from an instance of 'ServiceContracts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceContracts(123)


      GET https://localhost:50000/b1s/v2/ServiceContracts(123)?$select=ContractID,CustomerCode,CustomerName
      ```

  - ### GET ServiceContracts





      Retrieve a collection of 'ServiceContracts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceContracts


      GET https://localhost:50000/b1s/v2/ServiceContracts?$select=ContractID,CustomerCode,CustomerName&$filter=ContractID ge 123 &$orderby=ContractID&$top=10&$skip=1
      ```

  - ### POST ServiceContracts





      Create an instance of 'ServiceContracts' with the given payload of type 'ServiceContract' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceContracts

      {
          "CustomerCode": "C60000",
          "EndDate": "2014-12-09",
          "Remarks": "Add service Contract",
          "ServiceContract_Lines": [\
              {\
                  "InternalSerialNum": "A6-000005",\
                  "ItemCode": "S10000",\
                  "ManufacturerSerialNum": "S1-000166"\
              }\
          ]
      }
      ```

  - ### PATCH ServiceContracts(id)





      Update an instance of 'ServiceContracts' with the given payload of type 'ServiceContract' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceContracts(123)

      {
          "Remarks": "Silver Warranty Contract"
      }
      ```

  - ### DELETE ServiceContracts(id)





      Delete an instance of 'ServiceContracts' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceContracts(123)
      ```

  - ### POST ServiceContracts(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceContracts(123)/Cancel
      ```

  - ### POST ServiceContracts(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceContracts(123)/Close
      ```

- ## ServiceGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ServiceGroups'.


  - ### GET ServiceGroups(id)





      Retrieve all or some selected properties from an instance of 'ServiceGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceGroups(2)


      GET https://localhost:50000/b1s/v2/ServiceGroups(2)?$select=AbsEntry,ServiceGroupCode,Description
      ```

  - ### GET ServiceGroups





      Retrieve a collection of 'ServiceGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ServiceGroups


      GET https://localhost:50000/b1s/v2/ServiceGroups?$select=AbsEntry,ServiceGroupCode,Description&$filter=AbsEntry ge 2 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST ServiceGroups





      Create an instance of 'ServiceGroups' with the given payload of type 'ServiceGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ServiceGroups

      {
          "Description": "001",
          "ServiceGroupCode": "99"
      }
      ```

  - ### PATCH ServiceGroups(id)





      Update an instance of 'ServiceGroups' with the given payload of type 'ServiceGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ServiceGroups(2)

      {
          "Description": "test"
      }
      ```

  - ### DELETE ServiceGroups(id)





      Delete an instance of 'ServiceGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ServiceGroups(2)
      ```

- ## ShippingTypes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ShippingTypes'. It defines transportation methods (for example, air cargo and courier) of goods.


  - ### GET ShippingTypes(id)





      Retrieve all or some selected properties from an instance of 'ShippingTypes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ShippingTypes(123)


      GET https://localhost:50000/b1s/v2/ShippingTypes(123)?$select=Code,Name,Website
      ```

  - ### GET ShippingTypes





      Retrieve a collection of 'ShippingTypes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ShippingTypes


      GET https://localhost:50000/b1s/v2/ShippingTypes?$select=Code,Name,Website&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST ShippingTypes





      Create an instance of 'ShippingTypes' with the given payload of type 'ShippingType' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ShippingTypes

      {
          "Name": "UPS Ground",
          "Website": "http://www.ups.com/"
      }
      ```

  - ### PATCH ShippingTypes(id)





      Update an instance of 'ShippingTypes' with the given payload of type 'ShippingType' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ShippingTypes(123)

      {
          "Website": "http://www.ups.com/cn"
      }
      ```

  - ### DELETE ShippingTypes(id)





      Delete an instance of 'ShippingTypes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ShippingTypes(123)
      ```

- ## ShortLinkMappings



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ShortLinkMappings'.


  - ### GET ShortLinkMappings(guid)





      Retrieve all or some selected properties from an instance of 'ShortLinkMappings' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ShortLinkMappings('guid123')


      GET https://localhost:50000/b1s/v2/ShortLinkMappings('guid123')?$select=Guid,Origin
      ```

  - ### GET ShortLinkMappings





      Retrieve a collection of 'ShortLinkMappings' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ShortLinkMappings


      GET https://localhost:50000/b1s/v2/ShortLinkMappings?$select=Guid,Origin&$filter=Guid ne 'guid123' &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST ShortLinkMappings





      Create an instance of 'ShortLinkMappings' with the given payload of type 'ShortLinkMappings' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ShortLinkMappings

      {
          "CreateDate": "2010-01-01",
          "CreateTime": "132233",
          "Guid": "guid123",
          "Origin": "origin123",
          "OwnerCode": "manager",
          "SrcLink": "srcLink123"
      }
      ```

  - ### PATCH ShortLinkMappings(guid)





      Update an instance of 'ShortLinkMappings' with the given payload of type 'ShortLinkMappings' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ShortLinkMappings('guid123')

      {
          "SrcLink": "srcLink123"
      }
      ```

  - ### DELETE ShortLinkMappings(guid)





      Delete an instance of 'ShortLinkMappings' with the specified guid.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ShortLinkMappings('guid123')
      ```

- ## SpecialPrices



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'SpecialPrices'. It represents a discount for a specific item in a specific price list. The discount can apply to a specific business partner or for all business partners. For a specific business partner, the item and business partner must be unique; for all business partners, the item and price list must be unique.


  - ### GET SpecialPrices(id)





      Retrieve all or some selected properties from an instance of 'SpecialPrices' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SpecialPrices(CardCode='c001',ItemCode='i001')


      GET https://localhost:50000/b1s/v2/SpecialPrices(CardCode='c001',ItemCode='i001')?$select=ItemCode,CardCode,Price
      ```

  - ### GET SpecialPrices





      Retrieve a collection of 'SpecialPrices' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/SpecialPrices


      GET https://localhost:50000/b1s/v2/SpecialPrices?$select=ItemCode,CardCode,Price&$filter=startswith(CardCode, 'a') and startswith(ItemCode, 'a') &$orderby=CardCode,ItemCode&$top=10&$skip=1
      ```

  - ### POST SpecialPrices





      Create an instance of 'SpecialPrices' with the given payload of type 'SpecialPrice' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/SpecialPrices

      {
          "CardCode": "c001",
          "DiscountPercent": 10,
          "ItemCode": "i001"
      }
      ```

  - ### PATCH SpecialPrices(id)





      Update an instance of 'SpecialPrices' with the given payload of type 'SpecialPrice' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/SpecialPrices(CardCode='c001',ItemCode='i001')

      {
          "DiscountPercent": 20
      }
      ```

  - ### DELETE SpecialPrices(id)





      Delete an instance of 'SpecialPrices' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/SpecialPrices(CardCode='c001',ItemCode='i001')
      ```

- ## States



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'States'.


  - ### GET States(id)





      Retrieve all or some selected properties from an instance of 'States' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/States(Country='abc',Code='abc')


      GET https://localhost:50000/b1s/v2/States(Country='abc',Code='abc')?$select=Code,Country,Name
      ```

  - ### GET States





      Retrieve a collection of 'States' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/States


      GET https://localhost:50000/b1s/v2/States?$select=Code,Country,Name&$filter=startswith(Country, 'a') and startswith(Code, 'a') &$orderby=Country,Code&$top=10&$skip=1
      ```

  - ### POST States





      Create an instance of 'States' with the given payload of type 'State' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/States

      {
          "Code": "AK1",
          "Country": "US",
          "Name": "Alaska1"
      }
      ```

  - ### PATCH States(id)





      Update an instance of 'States' with the given payload of type 'State' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/States(Country='abc',Code='abc')

      {
          "Name": "Alaska"
      }
      ```

  - ### DELETE States(id)





      Delete an instance of 'States' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/States(Country='abc',Code='abc')
      ```

- ## StockTakings



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'StockTakings'.


  - ### GET StockTakings(id)





      Retrieve all or some selected properties from an instance of 'StockTakings' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/StockTakings(ItemCode='abc',WarehouseCode='abc')


      GET https://localhost:50000/b1s/v2/StockTakings(ItemCode='abc',WarehouseCode='abc')?$select=ItemCode,WarehouseCode,Counted
      ```

  - ### GET StockTakings





      Retrieve a collection of 'StockTakings' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/StockTakings


      GET https://localhost:50000/b1s/v2/StockTakings?$select=ItemCode,WarehouseCode,Counted&$filter=startswith(ItemCode, 'a') and startswith(WarehouseCode, 'a') &$orderby=ItemCode,WarehouseCode&$top=10&$skip=1
      ```

  - ### POST StockTakings





      Create an instance of 'StockTakings' with the given payload of type 'StockTaking' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTakings

      {
          "Counted": 0,
          "ItemCode": "item001",
          "WarehouseCode": "01"
      }
      ```

  - ### PATCH StockTakings(id)





      Update an instance of 'StockTakings' with the given payload of type 'StockTaking' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/StockTakings(ItemCode='abc',WarehouseCode='abc')

      {}
      ```

  - ### DELETE StockTakings(id)





      Delete an instance of 'StockTakings' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/StockTakings(ItemCode='abc',WarehouseCode='abc')
      ```

- ## StockTransferDrafts



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'StockTransferDrafts'.


  - ### GET StockTransferDrafts(id)





      Retrieve all or some selected properties from an instance of 'StockTransferDrafts' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/StockTransferDrafts(123)


      GET https://localhost:50000/b1s/v2/StockTransferDrafts(123)?$select=DocEntry,Series,Printed
      ```

  - ### GET StockTransferDrafts





      Retrieve a collection of 'StockTransferDrafts' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/StockTransferDrafts


      GET https://localhost:50000/b1s/v2/StockTransferDrafts?$select=DocEntry,Series,Printed&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST StockTransferDrafts





      Create an instance of 'StockTransferDrafts' with the given payload of type 'StockTransfer' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferDrafts

      {
          "StockTransferLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "UnitPrice": "30",\
                  "WarehouseCode": "w001"\
              }\
          ]
      }

      POST https://localhost:50000/b1s/v2/StockTransferDrafts

      {
          "Comments": "Test123",
          "DocObjectCode": "67",
          "StockTransferLines": [\
              {\
                  "ItemCode": "A00001",\
                  "Quantity": 10,\
                  "StockTransferLinesBinAllocations": [\
                      {\
                          "BaseLineNumber": 0,\
                          "BinAbsEntry": 1,\
                          "BinActionType": "batFromWarehouse",\
                          "Quantity": 10\
                      },\
                      {\
                          "BaseLineNumber": 0,\
                          "BinAbsEntry": 76,\
                          "BinActionType": "batToWarehouse",\
                          "Quantity": 7\
                      },\
                      {\
                          "BaseLineNumber": 0,\
                          "BinAbsEntry": 75,\
                          "BinActionType": "batToWarehouse",\
                          "Quantity": 3\
                      }\
                  ]\
              }\
          ]
      }
      ```

  - ### PATCH StockTransferDrafts(id)





      Update an instance of 'StockTransferDrafts' with the given payload of type 'StockTransfer' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/StockTransferDrafts(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### POST StockTransferDrafts(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferDrafts(123)/Cancel
      ```

  - ### POST StockTransferDrafts(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferDrafts(123)/Close
      ```

  - ### POST StockTransferDrafts(id)/SaveDraftToDocument





      Invoke the method 'SaveDraftToDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransferDrafts(123)/SaveDraftToDocument
      ```

- ## StockTransfers



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'StockTransfers'. It represents transfer records of items from one warehouse to another.


  - ### GET StockTransfers(id)





      Retrieve all or some selected properties from an instance of 'StockTransfers' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/StockTransfers(123)


      GET https://localhost:50000/b1s/v2/StockTransfers(123)?$select=DocEntry,Series,Printed
      ```

  - ### GET StockTransfers





      Retrieve a collection of 'StockTransfers' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/StockTransfers


      GET https://localhost:50000/b1s/v2/StockTransfers?$select=DocEntry,Series,Printed&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST StockTransfers





      Create an instance of 'StockTransfers' with the given payload of type 'StockTransfer' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransfers

      {
          "StockTransferLines": [\
              {\
                  "ItemCode": "i001",\
                  "Quantity": "100",\
                  "UnitPrice": "30",\
                  "WarehouseCode": "w001"\
              }\
          ]
      }
      ```

  - ### PATCH StockTransfers(id)





      Update an instance of 'StockTransfers' with the given payload of type 'StockTransfer' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/StockTransfers(123)

      {
          "Comments": "new comments - modified by Service Layer"
      }
      ```

  - ### DELETE StockTransfers(id)





      Delete an instance of 'StockTransfers' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/StockTransfers(123)
      ```

  - ### POST StockTransfers(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransfers(123)/Cancel
      ```

  - ### POST StockTransfers(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/StockTransfers(123)/Close
      ```

- ## TargetGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'TargetGroups'.


  - ### GET TargetGroups(id)





      Retrieve all or some selected properties from an instance of 'TargetGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TargetGroups('abc')


      GET https://localhost:50000/b1s/v2/TargetGroups('abc')?$select=TargetGroupCode,TargetGroupName,TargetGroupType
      ```

  - ### GET TargetGroups





      Retrieve a collection of 'TargetGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TargetGroups


      GET https://localhost:50000/b1s/v2/TargetGroups?$select=TargetGroupCode,TargetGroupName,TargetGroupType&$filter=startswith(TargetGroupCode, 'a') &$orderby=TargetGroupCode&$top=10&$skip=1
      ```

  - ### POST TargetGroups





      Create an instance of 'TargetGroups' with the given payload of type 'TargetGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TargetGroups

      {
          "TargetGroupCode": "1",
          "TargetGroupName": "1",
          "TargetGroupType": "tgtCustomer",
          "TargetGroupsDetails": []
      }
      ```

  - ### PATCH TargetGroups(id)





      Update an instance of 'TargetGroups' with the given payload of type 'TargetGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TargetGroups('abc')

      {
          "TargetGroupName": "21"
      }
      ```

  - ### DELETE TargetGroups(id)





      Delete an instance of 'TargetGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/TargetGroups('abc')
      ```

- ## TaxCodeDeterminations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'TaxCodeDeterminations'.


  - ### GET TaxCodeDeterminations(id)





      Retrieve all or some selected properties from an instance of 'TaxCodeDeterminations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxCodeDeterminations(1)


      GET https://localhost:50000/b1s/v2/TaxCodeDeterminations(1)?$select=DocEntry,LineNumber,DocumentType
      ```

  - ### GET TaxCodeDeterminations





      Retrieve a collection of 'TaxCodeDeterminations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxCodeDeterminations


      GET https://localhost:50000/b1s/v2/TaxCodeDeterminations?$select=DocEntry,LineNumber,DocumentType&$filter=DocEntry ge 1 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST TaxCodeDeterminations





      Create an instance of 'TaxCodeDeterminations' with the given payload of type 'TaxCodeDetermination' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxCodeDeterminations

      {
          "BusinessArea": "baSales",
          "Condition1": "tcdcShipToCity",
          "Description": "test11",
          "DocumentType": "tcddtItem",
          "FreightHeaderTax": "A1",
          "FreightRowTax": "A10",
          "NumberValue1": 0,
          "TaxCode": "A10"
      }
      ```

  - ### PATCH TaxCodeDeterminations(id)





      Update an instance of 'TaxCodeDeterminations' with the given payload of type 'TaxCodeDetermination' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TaxCodeDeterminations(1)

      {
          "Description": "123"
      }
      ```

  - ### DELETE TaxCodeDeterminations(id)





      Delete an instance of 'TaxCodeDeterminations' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/TaxCodeDeterminations(1)
      ```

- ## TaxCodeDeterminationsTCD



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'TaxCodeDeterminationsTCD'.


  - ### GET TaxCodeDeterminationsTCD(id)





      Retrieve all or some selected properties from an instance of 'TaxCodeDeterminationsTCD' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxCodeDeterminationsTCD(4)


      GET https://localhost:50000/b1s/v2/TaxCodeDeterminationsTCD(4)?$select=AbsId,TcdType,DftArCode
      ```

  - ### GET TaxCodeDeterminationsTCD





      Retrieve a collection of 'TaxCodeDeterminationsTCD' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxCodeDeterminationsTCD


      GET https://localhost:50000/b1s/v2/TaxCodeDeterminationsTCD?$select=AbsId,TcdType,DftArCode&$filter=AbsId ge 4 &$orderby=AbsId&$top=10&$skip=1
      ```

  - ### PATCH TaxCodeDeterminationsTCD(id)





      Update an instance of 'TaxCodeDeterminationsTCD' with the given payload of type 'TaxCodeDeterminationTCD' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TaxCodeDeterminationsTCD(4)

      {
          "DftApCode": null,
          "DftArCode": null,
          "TaxCodeDeterminationTCDByUsages": [],
          "TaxCodeDeterminationTCDDefaultWTs": [],
          "TaxCodeDeterminationTCDKeyFields": [\
              {\
                  "AbsId": 2,\
                  "Descr": "",\
                  "KeyFld_1": 1,\
                  "KeyFld_2": 0,\
                  "KeyFld_3": 0,\
                  "KeyFld_4": 0,\
                  "Priority": 1,\
                  "TaxCodeDeterminationTCDKeyFieldValues": [],\
                  "UDFAlias_1": null,\
                  "UDFAlias_2": null,\
                  "UDFAlias_3": null,\
                  "UDFAlias_4": null,\
                  "UDFTable_1": null,\
                  "UDFTable_2": null,\
                  "UDFTable_3": null,\
                  "UDFTable_4": null\
              }\
          ],
          "TcdType": "tcdtWithholdingTax"
      }
      ```

- ## TaxInvoiceReport



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'TaxInvoiceReport'.


  - ### GET TaxInvoiceReport(id)





      Retrieve all or some selected properties from an instance of 'TaxInvoiceReport' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxInvoiceReport('0160000001')


      GET https://localhost:50000/b1s/v2/TaxInvoiceReport('0160000001')?$select=NTSApproval,ETaxWebSite,ETaxNo
      ```

  - ### GET TaxInvoiceReport





      Retrieve a collection of 'TaxInvoiceReport' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxInvoiceReport


      GET https://localhost:50000/b1s/v2/TaxInvoiceReport?$select=NTSApproval,ETaxWebSite,ETaxNo&$filter=startswith(TaxInvoiceReportNumber, '0160000001') &$orderby=TaxInvoiceReportNumber&$top=10&$skip=1
      ```

  - ### PATCH TaxInvoiceReport(id)





      Update an instance of 'TaxInvoiceReport' with the given payload of type 'TaxInvoiceReport' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TaxInvoiceReport('0160000001')

      {
          "Remarks": "test"
      }
      ```

  - ### POST TaxInvoiceReport(id)/CancelTaxInvoiceReport





      Invoke the method 'CancelTaxInvoiceReport' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxInvoiceReport('0160000001')/CancelTaxInvoiceReport
      ```

- ## TaxWebSites



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'TaxWebSites'.


  - ### GET TaxWebSites(id)





      Retrieve all or some selected properties from an instance of 'TaxWebSites' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxWebSites(1)


      GET https://localhost:50000/b1s/v2/TaxWebSites(1)?$select=AbsEntry,WebSiteName,WebSiteURL
      ```

  - ### GET TaxWebSites





      Retrieve a collection of 'TaxWebSites' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TaxWebSites


      GET https://localhost:50000/b1s/v2/TaxWebSites?$select=AbsEntry,WebSiteName,WebSiteURL&$filter=AbsEntry ge 1 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST TaxWebSites





      Create an instance of 'TaxWebSites' with the given payload of type 'TaxWebSite' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxWebSites

      {
          "Description": "test",
          "WebSiteName": "test",
          "WebSiteURL": "test"
      }
      ```

  - ### PATCH TaxWebSites(id)





      Update an instance of 'TaxWebSites' with the given payload of type 'TaxWebSite' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TaxWebSites(1)

      {
          "WebSiteName": "test123"
      }
      ```

  - ### DELETE TaxWebSites(id)





      Delete an instance of 'TaxWebSites' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/TaxWebSites(1)
      ```

  - ### POST TaxWebSites(id)/SetAsDefault





      Invoke the method 'SetAsDefault' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TaxWebSites(1)/SetAsDefault
      ```

- ## Teams



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Teams'. It represents the list of teams from which team memberships of an employee can be selected. An employee can be a Member or a Leader of more than one team.


  - ### GET Teams(id)





      Retrieve all or some selected properties from an instance of 'Teams' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Teams(123)


      GET https://localhost:50000/b1s/v2/Teams(123)?$select=TeamID,TeamName,Description
      ```

  - ### GET Teams





      Retrieve a collection of 'Teams' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Teams


      GET https://localhost:50000/b1s/v2/Teams?$select=TeamID,TeamName,Description&$filter=TeamID ge 123 &$orderby=TeamID&$top=10&$skip=1
      ```

  - ### POST Teams





      Create an instance of 'Teams' with the given payload of type 'Team' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Teams

      {
          "Description": "Testing Team",
          "TeamMembers": [\
              {\
                  "EmployeeID": "20",\
                  "RoleInTeam": "borit_Leader"\
              }\
          ],
          "TeamName": "ACE"
      }
      ```

  - ### PATCH Teams(id)





      Update an instance of 'Teams' with the given payload of type 'Team' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Teams(123)

      {
          "Description": "Code Refactor",
          "TeamMembers": [\
              {\
                  "RoleInTeam": "borit_Leader"\
              }\
          ],
          "TeamName": "Refactor"
      }
      ```

- ## TerminationReason



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'TerminationReason'.



  - ### GET TerminationReason(id)






      Retrieve all or some selected properties from an instance of 'TerminationReason' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TerminationReason(1)


      GET https://localhost:50000/b1s/v2/TerminationReason(1)?$select=ReasonID,Name,Description
      ```

  - ### GET TerminationReason






      Retrieve a collection of 'TerminationReason' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TerminationReason


      GET https://localhost:50000/b1s/v2/TerminationReason?$select=ReasonID,Name,Description&$filter=ReasonID ge 1 &$orderby=ReasonID&$top=10&$skip=1
      ```

  - ### POST TerminationReason






      Create an instance of 'TerminationReason' with the given payload of type 'TerminationReason' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TerminationReason

      {
          "Name": "reason 01"
      }
      ```

  - ### PATCH TerminationReason(id)






      Update an instance of 'TerminationReason' with the given payload of type 'TerminationReason' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TerminationReason(1)

      {
          "Description": "Add description"
      }
      ```

  - ### DELETE TerminationReason(id)






      Delete an instance of 'TerminationReason' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/TerminationReason(1)
      ```

- ## Territories



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Territories'. It represents the territory segmentation.


  - ### GET Territories(id)





      Retrieve all or some selected properties from an instance of 'Territories' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Territories(123)


      GET https://localhost:50000/b1s/v2/Territories(123)?$select=TerritoryID,Description,LocationIndex
      ```

  - ### GET Territories





      Retrieve a collection of 'Territories' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Territories


      GET https://localhost:50000/b1s/v2/Territories?$select=TerritoryID,Description,LocationIndex&$filter=TerritoryID ge 123 &$orderby=TerritoryID&$top=10&$skip=1
      ```

  - ### POST Territories





      Create an instance of 'Territories' with the given payload of type 'Territory' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Territories

      {
          "Description": "NorthChina",
          "Parent": "-1"
      }
      ```

  - ### PATCH Territories(id)





      Update an instance of 'Territories' with the given payload of type 'Territory' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Territories(123)

      {
          "Description": "EastChina"
      }
      ```

  - ### DELETE Territories(id)





      Delete an instance of 'Territories' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Territories(123)
      ```

- ## TrackingNotes



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'TrackingNotes'.



  - ### GET TrackingNotes(id)






      Retrieve all or some selected properties from an instance of 'TrackingNotes' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TrackingNotes(2)


      GET https://localhost:50000/b1s/v2/TrackingNotes(2)?$select=TrackingNoteNumber,CCDNumber,Date
      ```

  - ### GET TrackingNotes






      Retrieve a collection of 'TrackingNotes' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TrackingNotes


      GET https://localhost:50000/b1s/v2/TrackingNotes?$select=TrackingNoteNumber,CCDNumber,Date&$filter=TrackingNoteNumber ge 2 &$orderby=TrackingNoteNumber&$top=10&$skip=1
      ```

  - ### POST TrackingNotes






      Create an instance of 'TrackingNotes' with the given payload of type 'TrackingNote' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TrackingNotes

      {
          "CCDNumber": "18/2018/18",
          "CountryOfOrigin": "XX",
          "Date": "2016-08-31",
          "TrackingNoteItemCollection": [\
              {\
                  "ItemCCDNumber": 1,\
                  "ItemCode": "I01",\
                  "Quantity": "100"\
              }\
          ]
      }
      ```

  - ### PATCH TrackingNotes(id)






      Update an instance of 'TrackingNotes' with the given payload of type 'TrackingNote' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TrackingNotes(2)

      {
          "CountryOfOrigin": "AU",
          "TrackingNoteBrokerCollection": [\
              {\
                  "AgreementNumber": "2",\
                  "BPCode": "C01"\
              }\
          ]
      }
      ```

  - ### DELETE TrackingNotes(id)






      Delete an instance of 'TrackingNotes' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/TrackingNotes(2)
      ```

- ## TransactionCodes



  - Show/Hide

  - List Operations

  - Expand Operations



This entity enables you to manipulate 'TransactionCodes'.



  - ### GET TransactionCodes(id)






      Retrieve all or some selected properties from an instance of 'TransactionCodes' with the given id.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TransactionCodes('01')


      GET https://localhost:50000/b1s/v2/TransactionCodes('01')?$select=Code,Description
      ```

  - ### GET TransactionCodes






      Retrieve a collection of 'TransactionCodes' with all or some selected properties in the given order by specifying the given filter condition.




      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TransactionCodes


      GET https://localhost:50000/b1s/v2/TransactionCodes?$select=Code,Description&$filter=startswith(Code, '') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST TransactionCodes






      Create an instance of 'TransactionCodes' with the given payload of type 'TransactionCode' in JSON format.




      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TransactionCodes

      {
          "Code": "01"
      }
      ```

  - ### PATCH TransactionCodes(id)






      Update an instance of 'TransactionCodes' with the given payload of type 'TransactionCode' in JSON format and with the specified id.




      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TransactionCodes('01')

      {
          "Description": "description of 01"
      }
      ```

  - ### DELETE TransactionCodes(id)






      Delete an instance of 'TransactionCodes' with the specified id.




      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/TransactionCodes('01')
      ```

- ## TransportationDocument



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'TransportationDocument'.


  - ### GET TransportationDocument(id)





      Retrieve all or some selected properties from an instance of 'TransportationDocument' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TransportationDocument(123)


      GET https://localhost:50000/b1s/v2/TransportationDocument(123)?$select=TranspDocNumber,NextNumber,PostDate
      ```

  - ### GET TransportationDocument





      Retrieve a collection of 'TransportationDocument' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TransportationDocument


      GET https://localhost:50000/b1s/v2/TransportationDocument?$select=TranspDocNumber,NextNumber,PostDate&$filter=TranspDocNumber ge 123 &$orderby=TranspDocNumber&$top=10&$skip=1
      ```

  - ### POST TransportationDocument





      Create an instance of 'TransportationDocument' with the given payload of type 'TransportationDocumentData' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TransportationDocument

      {
          "AttachmentEntry": null,
          "Canceled": "tNO",
          "CarrierCode": "V01",
          "ElDocExportFormat": null,
          "ElDocGenType": "edgt_NotRelevant",
          "ExpirationDate": null,
          "IssueGate": 0,
          "PostDate": "2018-01-30",
          "TrailerID": null,
          "TransportationDocumentLineDataCollection": [\
              {\
                  "DocLineNumber": 0,\
                  "DocNumber": 4,\
                  "DocOrderNum": null,\
                  "DocType": "dc_Delivery",\
                  "ItemCode": "I01",\
                  "TransportedQuantity": 1.0\
              }\
          ],
          "TransportationNumber": null,
          "VehicleID": null,
          "WarehouseCode": "01"
      }
      ```

  - ### PATCH TransportationDocument(id)





      Update an instance of 'TransportationDocument' with the given payload of type 'TransportationDocumentData' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TransportationDocument(123)

      {
          "VehicleID": "1234"
      }
      ```

  - ### POST TransportationDocument(id)/CancelTransportationDocument





      Invoke the method 'CancelTransportationDocument' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TransportationDocument(123)/CancelTransportationDocument
      ```

- ## TSRExceptionalEvents



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'TSRExceptionalEvents'.


  - ### GET TSRExceptionalEvents(id)





      Retrieve all or some selected properties from an instance of 'TSRExceptionalEvents' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TSRExceptionalEvents('abc')


      GET https://localhost:50000/b1s/v2/TSRExceptionalEvents('abc')?$select=Code,Description
      ```

  - ### GET TSRExceptionalEvents





      Retrieve a collection of 'TSRExceptionalEvents' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/TSRExceptionalEvents


      GET https://localhost:50000/b1s/v2/TSRExceptionalEvents?$select=Code,Description&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST TSRExceptionalEvents





      Create an instance of 'TSRExceptionalEvents' with the given payload of type 'TSRExceptionalEvent' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/TSRExceptionalEvents

      {}
      ```

  - ### PATCH TSRExceptionalEvents(id)





      Update an instance of 'TSRExceptionalEvents' with the given payload of type 'TSRExceptionalEvent' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/TSRExceptionalEvents('abc')

      {}
      ```

- ## UnitOfMeasurementGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UnitOfMeasurementGroups'.


  - ### GET UnitOfMeasurementGroups(id)





      Retrieve all or some selected properties from an instance of 'UnitOfMeasurementGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UnitOfMeasurementGroups(123)


      GET https://localhost:50000/b1s/v2/UnitOfMeasurementGroups(123)?$select=AbsEntry,Code,Name
      ```

  - ### GET UnitOfMeasurementGroups





      Retrieve a collection of 'UnitOfMeasurementGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UnitOfMeasurementGroups


      GET https://localhost:50000/b1s/v2/UnitOfMeasurementGroups?$select=AbsEntry,Code,Name&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST UnitOfMeasurementGroups





      Create an instance of 'UnitOfMeasurementGroups' with the given payload of type 'UnitOfMeasurementGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UnitOfMeasurementGroups

      {
          "AbsEntry": 2,
          "BaseUoM": 1,
          "Code": "F1",
          "Name": "F1",
          "UoMGroupDefinitionCollection": [\
              {\
                  "AlternateQuantity": 1,\
                  "AlternateUoM": 1,\
                  "BaseQuantity": 1,\
                  "UdfFactor": -1,\
                  "WeightFactor": 0\
              }\
          ]
      }
      ```

  - ### PATCH UnitOfMeasurementGroups(id)





      Update an instance of 'UnitOfMeasurementGroups' with the given payload of type 'UnitOfMeasurementGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UnitOfMeasurementGroups(123)

      {
          "Name": "F1"
      }
      ```

  - ### DELETE UnitOfMeasurementGroups(id)





      Delete an instance of 'UnitOfMeasurementGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UnitOfMeasurementGroups(123)
      ```

- ## UnitOfMeasurements



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UnitOfMeasurements'.


  - ### GET UnitOfMeasurements(id)





      Retrieve all or some selected properties from an instance of 'UnitOfMeasurements' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UnitOfMeasurements(123)


      GET https://localhost:50000/b1s/v2/UnitOfMeasurements(123)?$select=AbsEntry,Code,Name
      ```

  - ### GET UnitOfMeasurements





      Retrieve a collection of 'UnitOfMeasurements' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UnitOfMeasurements


      GET https://localhost:50000/b1s/v2/UnitOfMeasurements?$select=AbsEntry,Code,Name&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST UnitOfMeasurements





      Create an instance of 'UnitOfMeasurements' with the given payload of type 'UnitOfMeasurement' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UnitOfMeasurements

      {
          "AbsEntry": 2,
          "Code": "Carton",
          "Height1": 300,
          "Height1Unit": 50,
          "Height2": 0,
          "Height2Unit": null,
          "InternationalSymbol": null,
          "Length1": 100,
          "Length1Unit": 50,
          "Length2": 0,
          "Length2Unit": null,
          "Name": "Carton",
          "Volume": 6000000,
          "VolumeUnit": 5,
          "Weight1": 0,
          "Weight1Unit": null,
          "Weight2": 0,
          "Weight2Unit": null,
          "Width1": 200,
          "Width1Unit": 50,
          "Width2": 0,
          "Width2Unit": null
      }
      ```

  - ### PATCH UnitOfMeasurements(id)





      Update an instance of 'UnitOfMeasurements' with the given payload of type 'UnitOfMeasurement' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UnitOfMeasurements(123)

      {
          "AbsEntry": 2,
          "Code": "Carton001",
          "Length1": 100,
          "Name": "Carton001"
      }
      ```

  - ### DELETE UnitOfMeasurements(id)





      Delete an instance of 'UnitOfMeasurements' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UnitOfMeasurements(123)
      ```

- ## UserDefaultGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserDefaultGroups'. It defines default values (such as, default documents, default address in printed documents, windows color, and so on).


  - ### GET UserDefaultGroups(id)





      Retrieve all or some selected properties from an instance of 'UserDefaultGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserDefaultGroups('UD01')


      GET https://localhost:50000/b1s/v2/UserDefaultGroups('UD01')?$select=Code,Name,Warehouse
      ```

  - ### GET UserDefaultGroups





      Retrieve a collection of 'UserDefaultGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserDefaultGroups


      GET https://localhost:50000/b1s/v2/UserDefaultGroups?$select=Code,Name,Warehouse&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST UserDefaultGroups





      Create an instance of 'UserDefaultGroups' with the given payload of type 'UserDefaultGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserDefaultGroups

      {
          "Address": "No. 1001 Chenhui road Shanghai",
          "Code": "UD01",
          "Name": "User Default",
          "PrintReceipt": "boprcAlways",
          "UseTax": "tYES"
      }
      ```

  - ### PATCH UserDefaultGroups(id)





      Update an instance of 'UserDefaultGroups' with the given payload of type 'UserDefaultGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UserDefaultGroups('UD01')

      {
          "Name": "Default User"
      }
      ```

  - ### DELETE UserDefaultGroups(id)





      Delete an instance of 'UserDefaultGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserDefaultGroups('UD01')
      ```

- ## UserFieldsMD



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserFieldsMD' and manage user-defined fields in user and system tables.


  - ### GET UserFieldsMD(id)





      Retrieve all or some selected properties from an instance of 'UserFieldsMD' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserFieldsMD(TableName='@UDT01',FieldID=0)


      GET https://localhost:50000/b1s/v2/UserFieldsMD(TableName='@UDT01',FieldID=0)?$select=Name,Type,Size
      ```

  - ### GET UserFieldsMD





      Retrieve a collection of 'UserFieldsMD' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserFieldsMD


      GET https://localhost:50000/b1s/v2/UserFieldsMD?$select=Name,Type,Size&$filter=startswith(TableName, 'a') and FieldID ge 0 &$orderby=TableName,FieldID&$top=10&$skip=1
      ```

  - ### POST UserFieldsMD





      Create an instance of 'UserFieldsMD' with the given payload of type 'UserFieldMD' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserFieldsMD

      {
          "Description": "UDF01",
          "Name": "UDF01",
          "SubType": "st_Address",
          "TableName": "@UDT01",
          "Type": "db_Alpha"
      }
      ```

  - ### PATCH UserFieldsMD(id)





      Update an instance of 'UserFieldsMD' with the given payload of type 'UserFieldMD' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UserFieldsMD(TableName='@UDT01',FieldID=0)

      {
          "Description": "new UDF01",
          "FieldID": 0,
          "TableName": "@UDT01"
      }
      ```

  - ### DELETE UserFieldsMD(id)





      Delete an instance of 'UserFieldsMD' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserFieldsMD(TableName='@UDT01',FieldID=0)
      ```

- ## UserKeysMD



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserKeysMD' and manage secondary keys to user tables.


  - ### GET UserKeysMD(id)





      Retrieve all or some selected properties from an instance of 'UserKeysMD' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserKeysMD(TableName='OHEM',KeyIndex=0)


      GET https://localhost:50000/b1s/v2/UserKeysMD(TableName='OHEM',KeyIndex=0)?$select=TableName,KeyIndex,KeyName
      ```

  - ### GET UserKeysMD





      Retrieve a collection of 'UserKeysMD' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserKeysMD


      GET https://localhost:50000/b1s/v2/UserKeysMD?$select=TableName,KeyIndex,KeyName&$filter=startswith(TableName, 'a') and KeyIndex ge 0 &$orderby=TableName,KeyIndex&$top=10&$skip=1
      ```

  - ### POST UserKeysMD





      Create an instance of 'UserKeysMD' with the given payload of type 'UserKeysMD' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserKeysMD

      {
          "KeyName": "uk01",
          "TableName": "OHEM",
          "Unique": "tNO",
          "UserKeysMD_Elements": [\
              {\
                  "ColumnAlias": "UDF01"\
              }\
          ]
      }
      ```

  - ### DELETE UserKeysMD(id)





      Delete an instance of 'UserKeysMD' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserKeysMD(TableName='OHEM',KeyIndex=0)
      ```

- ## UserLanguages



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserLanguages'. It defines user languages for multi-language support.


  - ### GET UserLanguages(id)





      Retrieve all or some selected properties from an instance of 'UserLanguages' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserLanguages(123)


      GET https://localhost:50000/b1s/v2/UserLanguages(123)?$select=Code,LanguageShortName,LanguageFullName
      ```

  - ### GET UserLanguages





      Retrieve a collection of 'UserLanguages' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserLanguages


      GET https://localhost:50000/b1s/v2/UserLanguages?$select=Code,LanguageShortName,LanguageFullName&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST UserLanguages





      Create an instance of 'UserLanguages' with the given payload of type 'UserLanguage' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserLanguages

      {
          "LanguageFullName": "Chinese",
          "LanguageShortName": "TWC",
          "RelatedSystemLanguage": "35"
      }
      ```

  - ### PATCH UserLanguages(id)





      Update an instance of 'UserLanguages' with the given payload of type 'UserLanguage' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UserLanguages(123)

      {
          "LanguageFullName": "Traditional Chinese"
      }
      ```

  - ### DELETE UserLanguages(id)





      Delete an instance of 'UserLanguages' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserLanguages(123)
      ```

- ## UserObjectsMD



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserObjectsMD'. It represents the registration data settings, such as table name and supported services, of a user-defined object.


  - ### GET UserObjectsMD(id)





      Retrieve all or some selected properties from an instance of 'UserObjectsMD' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserObjectsMD('UDO5353')


      GET https://localhost:50000/b1s/v2/UserObjectsMD('UDO5353')?$select=TableName,Code,LogTableName
      ```

  - ### GET UserObjectsMD





      Retrieve a collection of 'UserObjectsMD' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserObjectsMD


      GET https://localhost:50000/b1s/v2/UserObjectsMD?$select=TableName,Code,LogTableName&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST UserObjectsMD





      Create an instance of 'UserObjectsMD' with the given payload of type 'UserObjectsMD' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserObjectsMD

      {
          "Code": "UDO5353",
          "Name": "UDOTest",
          "TableName": "UDT01",
          "UserObjectMD_ChildTables": [\
              {\
                  "ObjectName": "UDO Child",\
                  "SonNumber": "1",\
                  "TableName": "UDT02"\
              }\
          ]
      }
      ```

  - ### PATCH UserObjectsMD(id)





      Update an instance of 'UserObjectsMD' with the given payload of type 'UserObjectsMD' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UserObjectsMD('UDO5353')

      {
          "Name": "NewUDOTest"
      }
      ```

  - ### DELETE UserObjectsMD(id)





      Delete an instance of 'UserObjectsMD' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserObjectsMD('UDO5353')
      ```

- ## UserPermissionTree



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserPermissionTree'. It represents the User Authorization form. This object enables managing user authorization for various forms.


  - ### GET UserPermissionTree(id)





      Retrieve all or some selected properties from an instance of 'UserPermissionTree' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserPermissionTree('P01')


      GET https://localhost:50000/b1s/v2/UserPermissionTree('P01')?$select=UserSignature,DisplayOrder,PermissionID
      ```

  - ### GET UserPermissionTree





      Retrieve a collection of 'UserPermissionTree' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserPermissionTree


      GET https://localhost:50000/b1s/v2/UserPermissionTree?$select=UserSignature,DisplayOrder,PermissionID&$filter=startswith(PermissionID, 'a') &$orderby=PermissionID&$top=10&$skip=1
      ```

  - ### POST UserPermissionTree





      Create an instance of 'UserPermissionTree' with the given payload of type 'UserPermissionTree' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserPermissionTree

      {
          "Name": "newPer",
          "PermissionID": "P01"
      }
      ```

  - ### PATCH UserPermissionTree(id)





      Update an instance of 'UserPermissionTree' with the given payload of type 'UserPermissionTree' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UserPermissionTree('P01')

      {
          "Name": "newFormPer"
      }
      ```

  - ### DELETE UserPermissionTree(id)





      Delete an instance of 'UserPermissionTree' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserPermissionTree('P01')
      ```

- ## UserQueries



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserQueries'.


  - ### GET UserQueries(id)





      Retrieve all or some selected properties from an instance of 'UserQueries' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserQueries(InternalKey=123,QueryCategory=-1)


      GET https://localhost:50000/b1s/v2/UserQueries(InternalKey=123,QueryCategory=-1)?$select=InternalKey,QueryCategory,QueryDescription
      ```

  - ### GET UserQueries





      Retrieve a collection of 'UserQueries' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserQueries


      GET https://localhost:50000/b1s/v2/UserQueries?$select=InternalKey,QueryCategory,QueryDescription&$filter=InternalKey ge 123 and QueryCategory ge 123 &$orderby=InternalKey,QueryCategory&$top=10&$skip=1
      ```

  - ### POST UserQueries





      Create an instance of 'UserQueries' with the given payload of type 'UserQuery' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserQueries

      {
          "Query": "SELECT T0. CardCode FROM OCRD T0",
          "QueryCategory": "-1",
          "QueryDescription": "QueryOCRD"
      }
      ```

  - ### PATCH UserQueries(id)





      Update an instance of 'UserQueries' with the given payload of type 'UserQuery' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UserQueries(InternalKey=123,QueryCategory=-1)

      {
          "QueryDescription": "Select OCRD"
      }
      ```

  - ### DELETE UserQueries(id)





      Delete an instance of 'UserQueries' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserQueries(InternalKey=123,QueryCategory=-1)
      ```

- ## Users



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Users'. It represents the users table of the SAP Business One application. The users table includes the users list, login details, and authorizations.


  - ### GET Users(id)





      Retrieve all or some selected properties from an instance of 'Users' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Users(123)


      GET https://localhost:50000/b1s/v2/Users(123)?$select=InternalKey,UserPassword,UserCode
      ```

  - ### GET Users





      Retrieve a collection of 'Users' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Users


      GET https://localhost:50000/b1s/v2/Users?$select=InternalKey,UserPassword,UserCode&$filter=InternalKey ge 123 &$orderby=InternalKey&$top=10&$skip=1
      ```

  - ### POST Users





      Create an instance of 'Users' with the given payload of type 'User' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Users

      {
          "UserCode": "u001",
          "UserName": "User1",
          "UserPassword": "default"
      }
      ```

  - ### PATCH Users(id)





      Update an instance of 'Users' with the given payload of type 'User' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Users(123)

      {
          "UserName": "Updated User Name"
      }
      ```

  - ### DELETE Users(id)





      Delete an instance of 'Users' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Users(123)
      ```

  - ### POST Users(id)/Close





      Invoke the method 'Close' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Users(123)/Close
      ```

- ## UserTablesMD



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'UserTablesMD'.


  - ### GET UserTablesMD(id)





      Retrieve all or some selected properties from an instance of 'UserTablesMD' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserTablesMD('UDT01')


      GET https://localhost:50000/b1s/v2/UserTablesMD('UDT01')?$select=TableName,TableDescription,TableType
      ```

  - ### GET UserTablesMD





      Retrieve a collection of 'UserTablesMD' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/UserTablesMD


      GET https://localhost:50000/b1s/v2/UserTablesMD?$select=TableName,TableDescription,TableType&$filter=startswith(TableName, 'a') &$orderby=TableName&$top=10&$skip=1
      ```

  - ### POST UserTablesMD





      Create an instance of 'UserTablesMD' with the given payload of type 'UserTablesMD' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/UserTablesMD

      {
          "TableDescription": "NewUDT",
          "TableName": "UDT01",
          "TableType": "bott_NoObject"
      }
      ```

  - ### PATCH UserTablesMD(id)





      Update an instance of 'UserTablesMD' with the given payload of type 'UserTablesMD' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/UserTablesMD('UDT01')

      {
          "TableDescription": "UpdateUDT01"
      }
      ```

  - ### DELETE UserTablesMD(id)





      Delete an instance of 'UserTablesMD' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/UserTablesMD('UDT01')
      ```

- ## ValueMapping



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ValueMapping'.


  - ### GET ValueMapping(id)





      Retrieve all or some selected properties from an instance of 'ValueMapping' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ValueMapping(123)


      GET https://localhost:50000/b1s/v2/ValueMapping(123)?$select=AbsEntry,ObjectId,ObjectAbsEntry
      ```

  - ### GET ValueMapping





      Retrieve a collection of 'ValueMapping' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ValueMapping


      GET https://localhost:50000/b1s/v2/ValueMapping?$select=AbsEntry,ObjectId,ObjectAbsEntry&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST ValueMapping





      Create an instance of 'ValueMapping' with the given payload of type 'VM\_B1ValuesData' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ValueMapping

      {
          "ObjectAbsEntry": "USD",
          "ObjectId": 37,
          "VM_ThirdPartyValuesCollection": [\
              {\
                  "ThirdPartySystemId": 1,\
                  "ThirdPartyValue": "USD"\
              }\
          ]
      }
      ```

  - ### PATCH ValueMapping(id)





      Update an instance of 'ValueMapping' with the given payload of type 'VM\_B1ValuesData' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ValueMapping(123)

      {
          "ObjectAbsEntry": "NOK",
          "ObjectId": 37,
          "VM_ThirdPartyValuesCollection": [\
              {\
                  "ThirdPartySystemId": 1,\
                  "ThirdPartyValue": "AFN"\
              }\
          ]
      }
      ```

  - ### DELETE ValueMapping(id)





      Delete an instance of 'ValueMapping' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/ValueMapping(123)
      ```

- ## ValueMappingCommunication



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'ValueMappingCommunication'.


  - ### GET ValueMappingCommunication(id)





      Retrieve all or some selected properties from an instance of 'ValueMappingCommunication' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ValueMappingCommunication(123)


      GET https://localhost:50000/b1s/v2/ValueMappingCommunication(123)?$select=AbsEntry,ThirdPartySystemId,ObjectId
      ```

  - ### GET ValueMappingCommunication





      Retrieve a collection of 'ValueMappingCommunication' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/ValueMappingCommunication


      GET https://localhost:50000/b1s/v2/ValueMappingCommunication?$select=AbsEntry,ThirdPartySystemId,ObjectId&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST ValueMappingCommunication





      Create an instance of 'ValueMappingCommunication' with the given payload of type 'ValueMappingCommunicationData' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/ValueMappingCommunication

      {
          "CommunicationType": "MD",
          "ObjectId": 37,
          "ThirdPartySystemId": 1
      }
      ```

  - ### PATCH ValueMappingCommunication(id)





      Update an instance of 'ValueMappingCommunication' with the given payload of type 'ValueMappingCommunicationData' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/ValueMappingCommunication(123)

      {
          "CommunicationType": "vmct_MasterData",
          "EndTime": 165050,
          "ObjectId": 37,
          "StartDate": "2017-12-19",
          "StartTime": 160244,
          "ThirdPartySystemId": 1
      }
      ```

- ## VatGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'VatGroups'. It defines tax groups that can be assigned to business partners and items in sales and purchase documents.


  - ### GET VatGroups(id)





      Retrieve all or some selected properties from an instance of 'VatGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/VatGroups('c52')


      GET https://localhost:50000/b1s/v2/VatGroups('c52')?$select=Code,Name,Category
      ```

  - ### GET VatGroups





      Retrieve a collection of 'VatGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/VatGroups


      GET https://localhost:50000/b1s/v2/VatGroups?$select=Code,Name,Category&$filter=startswith(Code, 'a') &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST VatGroups





      Create an instance of 'VatGroups' with the given payload of type 'VatGroup' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/VatGroups

      {
          "Code": "c52",
          "Name": "VAT 20",
          "TaxAccount": "260000",
          "VatGroups_Lines": [\
              {\
                  "Effectivefrom": "20070101",\
                  "Rate": "20"\
              }\
          ]
      }
      ```

  - ### PATCH VatGroups(id)





      Update an instance of 'VatGroups' with the given payload of type 'VatGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/VatGroups('c52')

      {
          "Name": "VAT rate 20"
      }
      ```

  - ### DELETE VatGroups(id)





      Delete an instance of 'VatGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/VatGroups('c52')
      ```

- ## VendorPayments



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'VendorPayments'. It represents incoming payments to vendors or, for returned goods, to customers. Available payment methods are cash, credit cards, checks, bank transfers, and in some localizations, bills of exchange.


  - ### GET VendorPayments(id)





      Retrieve all or some selected properties from an instance of 'VendorPayments' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/VendorPayments(123)


      GET https://localhost:50000/b1s/v2/VendorPayments(123)?$select=DocNum,DocType,HandWritten
      ```

  - ### GET VendorPayments





      Retrieve a collection of 'VendorPayments' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/VendorPayments


      GET https://localhost:50000/b1s/v2/VendorPayments?$select=DocNum,DocType,HandWritten&$filter=DocEntry ge 123 &$orderby=DocEntry&$top=10&$skip=1
      ```

  - ### POST VendorPayments





      Create an instance of 'VendorPayments' with the given payload of type 'Payment' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/VendorPayments

      {
          "CardCode": "v001",
          "CashFlowAssignments": [\
              {\
                  "AmountLC": "101",\
                  "PaymentMeans": "pmtBankTransfer"\
              }\
          ],
          "TransferAccount": "_SYS00000000004",
          "TransferDate": "2014-03-27",
          "TransferSum": "101"
      }
      ```

  - ### PATCH VendorPayments(id)





      Update an instance of 'VendorPayments' with the given payload of type 'Payment' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/VendorPayments(123)

      {
          "Remarks": "new comments - modified by Service Layer"
      }
      ```

  - ### POST VendorPayments(id)/Cancel





      Invoke the method 'Cancel' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/VendorPayments(123)/Cancel
      ```

  - ### POST VendorPayments(id)/GetApprovalTemplates





      Invoke the method 'GetApprovalTemplates' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/VendorPayments(123)/GetApprovalTemplates
      ```

  - ### POST VendorPayments(id)/CancelbyCurrentSystemDate





      Invoke the method 'CancelbyCurrentSystemDate' on this EntitySet with the specified id.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/VendorPayments(123)/CancelbyCurrentSystemDate
      ```

- ## WarehouseLocations



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WarehouseLocations'. It defines the geographical locations of the warehouses.


  - ### GET WarehouseLocations(id)





      Retrieve all or some selected properties from an instance of 'WarehouseLocations' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WarehouseLocations(123)


      GET https://localhost:50000/b1s/v2/WarehouseLocations(123)?$select=Code,Name,LSTVATNumber
      ```

  - ### GET WarehouseLocations





      Retrieve a collection of 'WarehouseLocations' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WarehouseLocations


      GET https://localhost:50000/b1s/v2/WarehouseLocations?$select=Code,Name,LSTVATNumber&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST WarehouseLocations





      Create an instance of 'WarehouseLocations' with the given payload of type 'WarehouseLocation' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WarehouseLocations

      {
          "City": "SH",
          "Country": "China",
          "ExemptionNumber": "123456789",
          "Name": "ShangHai"
      }
      ```

  - ### PATCH WarehouseLocations(id)





      Update an instance of 'WarehouseLocations' with the given payload of type 'WarehouseLocation' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WarehouseLocations(123)

      {
          "Name": "SH Pudong"
      }
      ```

  - ### DELETE WarehouseLocations(id)





      Delete an instance of 'WarehouseLocations' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WarehouseLocations(123)
      ```

- ## Warehouses



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'Warehouses'. It represents the information of warehouses in the Inventory module.


  - ### GET Warehouses(id)





      Retrieve all or some selected properties from an instance of 'Warehouses' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Warehouses('w001')


      GET https://localhost:50000/b1s/v2/Warehouses('w001')?$select=Street,StockInflationOffsetAccount,ZipCode
      ```

  - ### GET Warehouses





      Retrieve a collection of 'Warehouses' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/Warehouses


      GET https://localhost:50000/b1s/v2/Warehouses?$select=Street,StockInflationOffsetAccount,ZipCode&$filter=startswith(WarehouseCode, 'a') &$orderby=WarehouseCode&$top=10&$skip=1
      ```

  - ### POST Warehouses





      Create an instance of 'Warehouses' with the given payload of type 'Warehouse' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/Warehouses

      {
          "WarehouseCode": "w001",
          "WarehouseName": "w001"
      }
      ```

  - ### PATCH Warehouses(id)





      Update an instance of 'Warehouses' with the given payload of type 'Warehouse' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/Warehouses('w001')

      {
          "WarehouseName": "UpdatedWHName"
      }
      ```

  - ### DELETE Warehouses(id)





      Delete an instance of 'Warehouses' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/Warehouses('w001')
      ```

- ## WarehouseSublevelCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WarehouseSublevelCodes'.


  - ### GET WarehouseSublevelCodes(id)





      Retrieve all or some selected properties from an instance of 'WarehouseSublevelCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WarehouseSublevelCodes(123)


      GET https://localhost:50000/b1s/v2/WarehouseSublevelCodes(123)?$select=WarehouseSublevel,Code,Description
      ```

  - ### GET WarehouseSublevelCodes





      Retrieve a collection of 'WarehouseSublevelCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WarehouseSublevelCodes


      GET https://localhost:50000/b1s/v2/WarehouseSublevelCodes?$select=WarehouseSublevel,Code,Description&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST WarehouseSublevelCodes





      Create an instance of 'WarehouseSublevelCodes' with the given payload of type 'WarehouseSublevelCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WarehouseSublevelCodes

      {
          "AbsEntry": 4,
          "Code": "PIN",
          "Description": null,
          "WarehouseSublevel": 1
      }
      ```

  - ### PATCH WarehouseSublevelCodes(id)





      Update an instance of 'WarehouseSublevelCodes' with the given payload of type 'WarehouseSublevelCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WarehouseSublevelCodes(123)

      {
          "Description": "test"
      }
      ```

  - ### DELETE WarehouseSublevelCodes(id)





      Delete an instance of 'WarehouseSublevelCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WarehouseSublevelCodes(123)
      ```

- ## WebClientBookmarkTiles



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientBookmarkTiles'.


  - ### GET WebClientBookmarkTiles(id)





      Retrieve all or some selected properties from an instance of 'WebClientBookmarkTiles' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientBookmarkTiles('abc')


      GET https://localhost:50000/b1s/v2/WebClientBookmarkTiles('abc')?$select=Guid,Title,SubTitle
      ```

  - ### GET WebClientBookmarkTiles





      Retrieve a collection of 'WebClientBookmarkTiles' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientBookmarkTiles


      GET https://localhost:50000/b1s/v2/WebClientBookmarkTiles?$select=Guid,Title,SubTitle&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientBookmarkTiles





      Create an instance of 'WebClientBookmarkTiles' with the given payload of type 'WebClientBookmarkTile' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientBookmarkTiles

      {
          "Guid": "Tile_1"
      }
      ```

  - ### PATCH WebClientBookmarkTiles(id)





      Update an instance of 'WebClientBookmarkTiles' with the given payload of type 'WebClientBookmarkTile' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientBookmarkTiles('abc')

      {}
      ```

  - ### DELETE WebClientBookmarkTiles(id)





      Delete an instance of 'WebClientBookmarkTiles' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientBookmarkTiles('abc')
      ```

- ## WebClientDashboards



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientDashboards'.


  - ### GET WebClientDashboards(id)





      Retrieve all or some selected properties from an instance of 'WebClientDashboards' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientDashboards('abc')


      GET https://localhost:50000/b1s/v2/WebClientDashboards('abc')?$select=Guid,UserId,Content
      ```

  - ### GET WebClientDashboards





      Retrieve a collection of 'WebClientDashboards' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientDashboards


      GET https://localhost:50000/b1s/v2/WebClientDashboards?$select=Guid,UserId,Content&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientDashboards





      Create an instance of 'WebClientDashboards' with the given payload of type 'WebClientDashboard' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientDashboards

      {
          "Guid": "DB_1"
      }
      ```

  - ### PATCH WebClientDashboards(id)





      Update an instance of 'WebClientDashboards' with the given payload of type 'WebClientDashboard' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientDashboards('abc')

      {}
      ```

  - ### DELETE WebClientDashboards(id)





      Delete an instance of 'WebClientDashboards' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientDashboards('abc')
      ```

- ## WebClientFormSettings



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientFormSettings'.


  - ### GET WebClientFormSettings(id)





      Retrieve all or some selected properties from an instance of 'WebClientFormSettings' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientFormSettings('abc')


      GET https://localhost:50000/b1s/v2/WebClientFormSettings('abc')?$select=Guid,FormId,UserId
      ```

  - ### GET WebClientFormSettings





      Retrieve a collection of 'WebClientFormSettings' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientFormSettings


      GET https://localhost:50000/b1s/v2/WebClientFormSettings?$select=Guid,FormId,UserId&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientFormSettings





      Create an instance of 'WebClientFormSettings' with the given payload of type 'WebClientFormSetting' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientFormSettings

      {
          "Guid": "FS_1"
      }
      ```

  - ### PATCH WebClientFormSettings(id)





      Update an instance of 'WebClientFormSettings' with the given payload of type 'WebClientFormSetting' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientFormSettings('abc')

      {}
      ```

  - ### DELETE WebClientFormSettings(id)





      Delete an instance of 'WebClientFormSettings' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientFormSettings('abc')
      ```

- ## WebClientLaunchpads



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientLaunchpads'.


  - ### GET WebClientLaunchpads(id)





      Retrieve all or some selected properties from an instance of 'WebClientLaunchpads' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientLaunchpads('abc')


      GET https://localhost:50000/b1s/v2/WebClientLaunchpads('abc')?$select=Guid,UserId,ThemeId
      ```

  - ### GET WebClientLaunchpads





      Retrieve a collection of 'WebClientLaunchpads' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientLaunchpads


      GET https://localhost:50000/b1s/v2/WebClientLaunchpads?$select=Guid,UserId,ThemeId&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientLaunchpads





      Create an instance of 'WebClientLaunchpads' with the given payload of type 'WebClientLaunchpad' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientLaunchpads

      {
          "Guid": "LP_1"
      }
      ```

  - ### PATCH WebClientLaunchpads(id)





      Update an instance of 'WebClientLaunchpads' with the given payload of type 'WebClientLaunchpad' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientLaunchpads('abc')

      {}
      ```

  - ### DELETE WebClientLaunchpads(id)





      Delete an instance of 'WebClientLaunchpads' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientLaunchpads('abc')
      ```

- ## WebClientListviewFilters



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientListviewFilters'.


  - ### GET WebClientListviewFilters(id)





      Retrieve all or some selected properties from an instance of 'WebClientListviewFilters' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientListviewFilters('abc')


      GET https://localhost:50000/b1s/v2/WebClientListviewFilters('abc')?$select=Guid,UserId,TableName
      ```

  - ### GET WebClientListviewFilters





      Retrieve a collection of 'WebClientListviewFilters' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientListviewFilters


      GET https://localhost:50000/b1s/v2/WebClientListviewFilters?$select=Guid,UserId,TableName&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientListviewFilters





      Create an instance of 'WebClientListviewFilters' with the given payload of type 'WebClientListviewFilter' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientListviewFilters

      {
          "Guid": "Filter_1"
      }
      ```

  - ### PATCH WebClientListviewFilters(id)





      Update an instance of 'WebClientListviewFilters' with the given payload of type 'WebClientListviewFilter' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientListviewFilters('abc')

      {}
      ```

  - ### DELETE WebClientListviewFilters(id)





      Delete an instance of 'WebClientListviewFilters' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientListviewFilters('abc')
      ```

- ## WebClientNotifications



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientNotifications'.


  - ### GET WebClientNotifications(id)





      Retrieve all or some selected properties from an instance of 'WebClientNotifications' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientNotifications('abc')


      GET https://localhost:50000/b1s/v2/WebClientNotifications('abc')?$select=Guid,ObjectKey,ActivityDate
      ```

  - ### GET WebClientNotifications





      Retrieve a collection of 'WebClientNotifications' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientNotifications


      GET https://localhost:50000/b1s/v2/WebClientNotifications?$select=Guid,ObjectKey,ActivityDate&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientNotifications





      Create an instance of 'WebClientNotifications' with the given payload of type 'WebClientNotification' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientNotifications

      {
          "Guid": "N_1"
      }
      ```

  - ### PATCH WebClientNotifications(id)





      Update an instance of 'WebClientNotifications' with the given payload of type 'WebClientNotification' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientNotifications('abc')

      {}
      ```

  - ### DELETE WebClientNotifications(id)





      Delete an instance of 'WebClientNotifications' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientNotifications('abc')
      ```

- ## WebClientPreferences



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientPreferences'.


  - ### GET WebClientPreferences(id)





      Retrieve all or some selected properties from an instance of 'WebClientPreferences' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientPreferences('abc')


      GET https://localhost:50000/b1s/v2/WebClientPreferences('abc')?$select=Guid,UserId,TableName
      ```

  - ### GET WebClientPreferences





      Retrieve a collection of 'WebClientPreferences' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientPreferences


      GET https://localhost:50000/b1s/v2/WebClientPreferences?$select=Guid,UserId,TableName&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientPreferences





      Create an instance of 'WebClientPreferences' with the given payload of type 'WebClientPreference' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientPreferences

      {
          "Guid": "Pf_1"
      }
      ```

  - ### PATCH WebClientPreferences(id)





      Update an instance of 'WebClientPreferences' with the given payload of type 'WebClientPreference' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientPreferences('abc')

      {}
      ```

  - ### DELETE WebClientPreferences(id)





      Delete an instance of 'WebClientPreferences' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientPreferences('abc')
      ```

- ## WebClientRecentActivities



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientRecentActivities'.


  - ### GET WebClientRecentActivities(id)





      Retrieve all or some selected properties from an instance of 'WebClientRecentActivities' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientRecentActivities('abc')


      GET https://localhost:50000/b1s/v2/WebClientRecentActivities('abc')?$select=Guid,AppId,AppType
      ```

  - ### GET WebClientRecentActivities





      Retrieve a collection of 'WebClientRecentActivities' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientRecentActivities


      GET https://localhost:50000/b1s/v2/WebClientRecentActivities?$select=Guid,AppId,AppType&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientRecentActivities





      Create an instance of 'WebClientRecentActivities' with the given payload of type 'WebClientRecentActivity' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientRecentActivities

      {
          "Guid": "Act_1"
      }
      ```

  - ### PATCH WebClientRecentActivities(id)





      Update an instance of 'WebClientRecentActivities' with the given payload of type 'WebClientRecentActivity' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientRecentActivities('abc')

      {}
      ```

  - ### DELETE WebClientRecentActivities(id)





      Delete an instance of 'WebClientRecentActivities' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientRecentActivities('abc')
      ```

- ## WebClientVariantGroups



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientVariantGroups'.


  - ### GET WebClientVariantGroups(id)





      Retrieve all or some selected properties from an instance of 'WebClientVariantGroups' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientVariantGroups('abc')


      GET https://localhost:50000/b1s/v2/WebClientVariantGroups('abc')?$select=Guid,UserId,ViewType
      ```

  - ### GET WebClientVariantGroups





      Retrieve a collection of 'WebClientVariantGroups' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientVariantGroups


      GET https://localhost:50000/b1s/v2/WebClientVariantGroups?$select=Guid,UserId,ViewType&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientVariantGroups





      Create an instance of 'WebClientVariantGroups' with the given payload of type 'WebClientVariantGroup' in JSON format. "Guid", "UserId", "ViewType", and "ObjectName" are four mandertory properties.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientVariantGroups

      {
          "Guid": "VG1",
          "ObjectName": "objName1",
          "UserId": 1,
          "ViewType": "2"
      }
      ```

  - ### PATCH WebClientVariantGroups(id)





      Update an instance of 'WebClientVariantGroups' with the given payload of type 'WebClientVariantGroup' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientVariantGroups('abc')

      {}
      ```

  - ### DELETE WebClientVariantGroups(id)





      Delete an instance of 'WebClientVariantGroups' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientVariantGroups('abc')
      ```

- ## WebClientVariants



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WebClientVariants'.


  - ### GET WebClientVariants(id)





      Retrieve all or some selected properties from an instance of 'WebClientVariants' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientVariants('abc')


      GET https://localhost:50000/b1s/v2/WebClientVariants('abc')?$select=Guid,Order,UserId
      ```

  - ### GET WebClientVariants





      Retrieve a collection of 'WebClientVariants' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WebClientVariants


      GET https://localhost:50000/b1s/v2/WebClientVariants?$select=Guid,Order,UserId&$filter=startswith(Guid, 'a') &$orderby=Guid&$top=10&$skip=1
      ```

  - ### POST WebClientVariants





      Create an instance of 'WebClientVariants' with the given payload of type 'WebClientVariant' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WebClientVariants

      {
          "Guid": "testVariant_1"
      }
      ```

  - ### PATCH WebClientVariants(id)





      Update an instance of 'WebClientVariants' with the given payload of type 'WebClientVariant' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WebClientVariants('abc')

      {}
      ```

  - ### DELETE WebClientVariants(id)





      Delete an instance of 'WebClientVariants' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WebClientVariants('abc')
      ```

- ## WeightMeasures



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WeightMeasures'. It defines the weight measure units that are used for item records.


  - ### GET WeightMeasures(id)





      Retrieve all or some selected properties from an instance of 'WeightMeasures' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WeightMeasures(123)


      GET https://localhost:50000/b1s/v2/WeightMeasures(123)?$select=UnitCode,UnitDisplay,UnitName
      ```

  - ### GET WeightMeasures





      Retrieve a collection of 'WeightMeasures' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WeightMeasures


      GET https://localhost:50000/b1s/v2/WeightMeasures?$select=UnitCode,UnitDisplay,UnitName&$filter=UnitCode ge 123 &$orderby=UnitCode&$top=10&$skip=1
      ```

  - ### POST WeightMeasures





      Create an instance of 'WeightMeasures' with the given payload of type 'WeightMeasure' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WeightMeasures

      {
          "UnitDisplay": "T",
          "UnitName": "ton"
      }
      ```

  - ### PATCH WeightMeasures(id)





      Update an instance of 'WeightMeasures' with the given payload of type 'WeightMeasure' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WeightMeasures(123)

      {
          "UnitName": "tonne"
      }
      ```

  - ### DELETE WeightMeasures(id)





      Delete an instance of 'WeightMeasures' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WeightMeasures(123)
      ```

- ## WithholdingTaxCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WithholdingTaxCodes'. It defines withholding tax codes that can be applied to business partners, payments, and documents.


  - ### GET  WithholdingTaxCodes(id)





      Retrieve all or some selected properties from an instance of 'WithholdingTaxCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WithholdingTaxCodes('W01')


      GET https://localhost:50000/b1s/v2/WithholdingTaxCodes('W01')?$select=WTCode,WTName,Category
      ```

  - ### GET  WithholdingTaxCodes





      Retrieve a collection of 'WithholdingTaxCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WithholdingTaxCodes


      GET https://localhost:50000/b1s/v2/WithholdingTaxCodes?$select=WTCode,WTName,Category&$filter=startswith(WTCode, 'a') &$orderby=WTCode&$top=10&$skip=1
      ```

  - ### POST  WithholdingTaxCodes





      Create an instance of 'WithholdingTaxCodes' with the given payload of type 'WithholdingTaxCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WithholdingTaxCodes

      {
          "Account": "100000000000000",
          "WTCode": "W01",
          "WTName": "WT tax",
          "WithholdingTaxCodes_Lines": [\
              {\
                  "Effectivefrom": "2014-11-10"\
              }\
          ]
      }
      ```

  - ### PATCH  WithholdingTaxCodes(id)





      Update an instance of 'WithholdingTaxCodes' with the given payload of type 'WithholdingTaxCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WithholdingTaxCodes('W01')

      {
          "WTName": "withholding Tax code"
      }
      ```

  - ### DELETE  WithholdingTaxCodes(id)





      Delete an instance of 'WithholdingTaxCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WithholdingTaxCodes('W01')
      ```

- ## WitholdingTaxDefinition



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WitholdingTaxDefinition'. It functionally overlaps \`WithholdingTaxCodes\`.


  - ### GET  WitholdingTaxDefinition(id)





      Retrieve all or some selected properties from an instance of 'WitholdingTaxDefinition' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WitholdingTaxDefinition(123)


      GET https://localhost:50000/b1s/v2/WitholdingTaxDefinition(123)?$select=AbsEntry,WTaxCode,WTaxName
      ```

  - ### GET  WitholdingTaxDefinition





      Retrieve a collection of 'WitholdingTaxDefinition' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WitholdingTaxDefinition


      GET https://localhost:50000/b1s/v2/WitholdingTaxDefinition?$select=AbsEntry,WTaxCode,WTaxName&$filter=AbsEntry ge 123 &$orderby=AbsEntry&$top=10&$skip=1
      ```

  - ### POST  WitholdingTaxDefinition





      Create an instance of 'WitholdingTaxDefinition' with the given payload of type 'WTDCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WitholdingTaxDefinition

      {}
      ```

  - ### PATCH  WitholdingTaxDefinition(id)





      Update an instance of 'WitholdingTaxDefinition' with the given payload of type 'WTDCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WitholdingTaxDefinition(123)

      {
          "WTaxName": "newName"
      }
      ```

  - ### DELETE  WitholdingTaxDefinition(id)





      Delete an instance of 'WitholdingTaxDefinition' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WitholdingTaxDefinition(123)
      ```

- ## WizardPaymentMethods



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WizardPaymentMethods'. It defines various payment methods for various payment means (such as check, bank transfer, and in some localizations, bills of exchange) which can be used in payment wizard runs.


  - ### GET  WizardPaymentMethods(id)
 




      Retrieve all or some selected properties from an instance of 'WizardPaymentMethods' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WizardPaymentMethods('outpay')


      GET https://localhost:50000/b1s/v2/WizardPaymentMethods('outpay')?$select=PaymentMethodCode,Description,Type
      ```

  - ### GET  WizardPaymentMethods





      Retrieve a collection of 'WizardPaymentMethods' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WizardPaymentMethods


      GET https://localhost:50000/b1s/v2/WizardPaymentMethods?$select=PaymentMethodCode,Description,Type&$filter=startswith(PaymentMethodCode, 'a') &$orderby=PaymentMethodCode&$top=10&$skip=1
      ```

  - ### POST  WizardPaymentMethods





      Create an instance of 'WizardPaymentMethods' with the given payload of type 'WizardPaymentMethod' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WizardPaymentMethods

      {
          "BankCountry": "US",
          "DefaultAccount": "11123456",
          "DefaultBank": "USBank",
          "Description": "outpayment bank method",
          "PaymentMeans": "bopmCheck",
          "PaymentMethodCode": "outpay",
          "Type": "boptOutgoing"
      }
      ```

  - ### PATCH  WizardPaymentMethods(id)





      Update an instance of 'WizardPaymentMethods' with the given payload of type 'WizardPaymentMethod' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WizardPaymentMethods('outpay')

      {
          "Description": "outgoing payment method"
      }
      ```

  - ### DELETE  WizardPaymentMethods(id)





      Delete an instance of 'WizardPaymentMethods' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WizardPaymentMethods('outpay')
      ```

- ## WTaxTypeCodes



  - Show/Hide

  - List Operations

  - Expand Operations


This entity enables you to manipulate 'WTaxTypeCodes'.


  - ### GET  WTaxTypeCodes(id)





      Retrieve all or some selected properties from an instance of 'WTaxTypeCodes' with the given id.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WTaxTypeCodes(123)


      GET https://localhost:50000/b1s/v2/WTaxTypeCodes(123)?$select=Code,Description
      ```

  - ### GET  WTaxTypeCodes





      Retrieve a collection of 'WTaxTypeCodes' with all or some selected properties in the given order by specifying the given filter condition.



      #### Example





      ```
      GET https://localhost:50000/b1s/v2/WTaxTypeCodes


      GET https://localhost:50000/b1s/v2/WTaxTypeCodes?$select=Code,Description&$filter=Code ge 123 &$orderby=Code&$top=10&$skip=1
      ```

  - ### POST  WTaxTypeCodes





      Create an instance of 'WTaxTypeCodes' with the given payload of type 'WTaxTypeCode' in JSON format.



      #### Example





      ```
      POST https://localhost:50000/b1s/v2/WTaxTypeCodes

      {}
      ```

  - ### PATCH  WTaxTypeCodes(id)





      Update an instance of 'WTaxTypeCodes' with the given payload of type 'WTaxTypeCode' in JSON format and with the specified id.



      #### Example





      ```
      PATCH https://localhost:50000/b1s/v2/WTaxTypeCodes(123)

      {}
      ```

  - ### DELETE  WTaxTypeCodes(id)





      Delete an instance of 'WTaxTypeCodes' with the specified id.



      #### Example





      ```
      DELETE https://localhost:50000/b1s/v2/WTaxTypeCodes(123)
      ```