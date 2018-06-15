*** Settings ***
Library           BuiltIn
Library           String
Library           ExcelLibrary
Library           Collections
Library           Selenium2Library
Resource          Atomic.txt
Library           DateTime
Resource          ../FACT/FACTv5_Components.txt

*** Keywords ***
Verify that user task is Active
    [Arguments]    ${Task_Name}    ${Action_Link}
    ${Responsibility}    Catenate    SEPARATOR=    ${Workflow_Resposibility_Prefix}    ${Expected_User}    ${Workflow_Resposibility_Suffix}
    ${Expected_Element}    Catenate    SEPARATOR=    ${Task_Name}    ${Workflow_Suffix_Ancestor_TR1}    ${Action_Link}    ${Workflow_Suffix_Active_Status}
    ...    ${Responsibility}
    Wait For Workflow Processing
    ${Actual_Task_Name}    Get Text    ${Task_Name}
    Page Should Contain Element    ${Expected_Element}    "${Actual_Task_Name}" did not trigger

Verify the user task is Completed
    [Arguments]    ${Task_Name}
    ${Expected_Element}    Catenate    SEPARATOR=    ${Task_Name}    ${Workflow_Task_Status_Completed}
    Wait for Workflow Processing
    ${Actual_Task_Name}    Get Text    ${Task_Name}
    Element Should be Visible    ${Expected_Element}    "${Actual_Task_Name}" is not completed

Verify the Suffix Name of the User task
    [Arguments]    ${Suffix_Name}
    Element Should be Visible    ${Suffix_Name}

Verify the System Initiated Task
    [Arguments]    ${Task_Name}
    Wait for Workflow Processing
    ${Element_Expected}    Catenate    SEPARATOR=    ${Task_Name}    ${Workflow_Task_Status_Completed}    ${Workflow_Task_Responsibility_System_Initiated}
    ${Actual_Task_Name}    Get Text    ${Task_Name}
    Page Should Contain Element    ${Element_Expected}    100s    "${Actual_Task_Name}" task did not trigger/failed

Verify the System Task
    [Arguments]    ${Task_Name}
    Wait for Workflow Processing
    ${Element_Expected}    Catenate    SEPARATOR=    ${Task_Name}    ${Workflow_Task_Status_Completed}    ${Workflow_Task_Responsibility_System}
    ${Actual_Task_Name}    Get Text    ${Task_Name}
    Element Should be Visible    ${Element_Expected}    "${Actual_Task_Name}" task did not trigger

Verify current transaction status is Credit Analysis
    Wait Until Page Contains    ${Workflow_Status_CreditAnalysis}    300s    Current Transaction status is not Credit Analysis
    Capture Page Screenshot

Verify current transaction status is Closing
    Wait Until Page Contains    ${Workflow_Status_Closing}    300s    Current Transaction status is not Closing
    Capture Page Screenshot

Verify current transaction status is Booking
    Wait Until Page Contains    ${Workflow_Status_Booking}    300s    Current Transaction status is not Booking
    Capture Page Screenshot

Verify the system task Create Credit Analysis Record
    Verify the System Task    ${Task_CreateCARecord_Text}
    Capture Page Screenshot

Verify the system task Set the customer status to Active
    Verify the System Task    ${Task_SetCustomerStatusActive_Text}
    Capture Page Screenshot

Verify the system task Copy Reporting Requirements
    Verify the System Task    ${Task_CopyReportingRequirements_Text}
    Capture Page Screenshot

Verify the system task Copy Credit Policy Exceptions from Last Approved Deal
    Verify the System Task    ${Task_CopyCreditPolicyExceptions_Text}
    Capture Page Screenshot

Verify the credit analysis system task Application preprocessing is triggered
    Verify the system task Create Credit Analysis Record
    Verify the system task Set the customer status to Active
    Verify the system task Copy Reporting Requirements
    Verify the system task Copy Credit Policy Exceptions from Last Approved Deal

Verify the user task Review and Assign to Credit Writer - NDCH
    Verify that user task is Active    ${Workflow_Task_Review and Assign to Credit Writer - NDCH_Prefix}    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Verify the Suffix Name of the User task    ${Workflow_Task_Review and Assign to Credit Writer - NDCH_Suffix}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Verify the user task is Completed    ${Workflow_Task_Review and Assign to Credit Writer - NDCH_Prefix}

Verify the system task Copy Team
    Verify the System Task    ${Task_CopyTeam_Text}

Verify the task Order and Upload PPSA Search is not triggered
    Verify the workflow task is not triggered    ${Workflow_Order_and_Upload_PPSA_Search_Grp_Header}    ${Workflow_Order_and_Upload_PPSA_Search_Prefix}

Process Application Workflow
    Complete Task - Confirm Receipt of the Complete Package
    Complete Task - Review Relationship/Connections/CRG,Products,Security,Exposure
    Complete Task - Complete Credit Analysis activities

Verify and complete the User Confirmation task Confirm Receipt of the Complete Package
    Verify that user task is Active    ${Workflow_Confirm_Receipt_Complete_Package_Link}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Workflow_Confirm_Receipt_Complete_Package_Suffix}    30s
    Verify the Suffix Name of the User task    ${Workflow_Confirm_Receipt_Complete_Package_Suffix}
    Click Element    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Verify the user task is Completed    ${Workflow_Confirm_Receipt_Complete_Package_Suffix}

Complete task - Review and Assign to Credit Writer NBC
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Task_ReviewAssignCWriterNBC_Text}    120s    Review and Assign to Credit Writer NBC task not displayed.
    Wait Until Page Contains Element    ${Task_Confirmandproceed_Link}    10s    Confirm and proceed link failed to display.
    Click Link    ${Task_Confirmandproceed_Link}
    Wait for Workflow Processing

Complete Task - Confirm Receipt of the Complete Package
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Confirm_Receipt_Complete_Package_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Confirm and Proceed Link for Confirm Receipt of the Complete Package task did not appear
    Click Element    ${Element_Expected}

Complete Task - Generate Exposure
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Generate_Exposure_Prefix}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Generate_Exposure_Navigation_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Generate Exposure Task did not appear
    Click Element    ${Element_Expected}
    Input Exposure Details    ${Company_Name}
    Wait Until Page Contains Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}    100s
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}

Complete Task - Review Relationship/Connections/CRG,Products,Security
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Review_Relationship_Connections_Guided_CRG_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Confirm and Proceed Link for Review Relationship/Connections/CRG,Products,Security,Exposure task did not appear
    Click Element    ${Element_Expected}

Complete Task - Review Relationship/Connections/CRG,Products,Security,Exposure
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Review_Relationship_Connections_SelfGuided_CRG_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Confirm and Proceed Link for Review Relationship/Connections/CRG,Products,Security,Exposure task did not appear
    Navigate to Exposure tab
    Input Exposure Details    ${Company_Name}
    Wait Until Page Contains Element    ${Element_Expected}    100s
    Click Element    ${Element_Expected}

Complete Spread Financials in MRA task
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Spread_Financials_In_MRA_Prefix}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Expected_Element}    50s    Spread Financials in MRA task not displayed.
    Click Element    ${Expected_Element}

Complete Task - Complete Credit Analysis activities
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Complete_Credit_Analysis_activities_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Confirm and Proceed Link for Complete Credit Analysis activities task did not appear
    Click Element    ${Element_Expected}

Complete Task - Complete Credit Analysis activities Please Spread financials in MRA
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Complete_Credit_Analysis_activities_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Confirm and Proceed Link for Complete Credit Analysis activities task did not appear
    Click Element    ${Element_Expected}
    ${CA_CL_Element}    Catenate    SEPARATOR=    ${Workflow_Clear_credit_analysis_checklist_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Clear_credit_analysis_checklist_Action_link}
    Wait Until Page Contains Element    ${CA_CL_Element}    120s    Checklist task not triggered

Complete Task - Complete Reporting Requirements tab
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Complete_Reporting_Requirements_Prefix}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Complete_Reporting_Requirements_Navigation_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Complete Reporting Requirement task did not trigger
    Click Element    ${Element_Expected}
    Wait Until Page Contains Element    ${Button_Edit}
    Click Back Button
    Wait Until Page Contains Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}

Complete Task - Review and Update Policy Exceptions
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Review_Update_Policy_Expceptions_Prefix}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Review_Update_Policy_Expceptions_Navigation_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Update Policy Exception task did not trigger
    Click Element    ${Element_Expected}
    Wait Until Page Contains Element    ${Button_Edit}
    Click Back Button
    Wait Until Page Contains Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Wait Until Page Contains Element    ${CA_CL_Element}    120s    Checklist task not triggered

Complete - Clear Checklists task
    [Arguments]    ${Checklist_Task_Locator}    ${Funder_Login_Reqd}
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Checklist_Task_Locator}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Clear_credit_analysis_checklist_Action_link}
    ${CA_CL_Expected}    Catenate    SEPARATOR=    ${Workflow_Clear_credit_analysis_checklist_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Clear_credit_analysis_checklist_Action_link}
    ${DDFR_Expected}    Catenate    SEPARATOR=    ${Workflow_Due_Diligence_Application_checklist_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Clear_credit_analysis_checklist_Action_link}
    ${DDFT_Expected}    Catenate    SEPARATOR=    ${Workflow_Due_Diligence_Transaction_checklist_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Clear_credit_analysis_checklist_Action_link}
    ${Book_Expected}    Catenate    SEPARATOR=    ${Workflow_Booking_checklist_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Clear_credit_analysis_checklist_Action_link}
    Wait For Workflow Processing
    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Element_Expected}    Clear Credit Analysis checklist task did not trigger
    ${CA_CL_Status}    Run Keyword and Return Status    Element Should be Visible    ${CA_CL_Expected}
    ${DDFR_CL_Status}    Run Keyword and Return Status    Element Should be Visible    ${DDFR_Expected}
    ${DDFT_CL_Status}    Run Keyword and Return Status    Element Should be Visible    ${DDFT_Expected}
    ${Book_CL_Status}    Run Keyword and Return Status    Element Should be Visible    ${Book_Expected}
    Run Keyword If    ("${Bln_Status}"=="True") and ("${Funder_Login_Reqd}"=="Yes")    Close Browser and Login as Funder
    Run Keyword If    ${Bln_Status}    Navigate to Checklist tab
    Run Keyword If    ${Bln_Status}    Clear/Override All Generated Checklists
    Run Keyword If    ("${Bln_Status}"=="True") and ("${Funder_Login_Reqd}"=="Yes") and ("${CA_CL_Status}"=="True")    Close Browser and Login as Credit Writer
    Run Keyword If    ("${Bln_Status}"=="True") and ("${Funder_Login_Reqd}"=="Yes") and ("${DDFR_CL_Status}"=="True" or "${DDFT_CL_Status}"=="True")    Close Browser and Login as Analyst
    Run Keyword If    ("${Bln_Status}"=="True") and ("${Funder_Login_Reqd}"=="Yes") and ("${Book_CL_Status}"=="True")    Close Browser and Login as Booking PSO
    Run Keyword If    ${Bln_Status}    Navigate to Workflow tab
    Run Keyword If    ${Bln_Status}    Check the active checkbox if unchecked
    ${Link_Status}    Run Keyword and Return Status    Element Should be Visible    ${Workflow_Clear_credit_analysis_checklist_Action_link}
    Run Keyword If    ${Link_Status}    Click Element    ${Workflow_Clear_credit_analysis_checklist_Action_link}

Complete Task - Clear Credit Analysis Checklist task
    Complete - Clear Checklists task    ${Workflow_Clear_credit_analysis_checklist_Link}    Yes

Process Workflow from Spread Financials MRA to Clear Credit Analysis Checklist
    Navigate to Workflow tab
    Complete Spread Financials in MRA task
    Complete Task - Complete Credit Analysis activities Please Spread financials in MRA
    Complete Task - Complete Reporting Requirements tab
    Complete Task - Review and Update Policy Exceptions
    Ensure the task Clear credit analysis checklist is Active

Verify Active Task - Complete Credit Analysis activities
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Complete_Credit_Analysis_activities_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Active_Status}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Complete Credit Analysis activities task is active
    Click Element    ${Element_Expected}
    Capture Page Screenshot

Verify Completed Task - Complete Credit Analysis activities
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Complete_Credit_Analysis_activities_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Completed_Status}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Complete Credit Analysis activities task is completed
    Click Element    ${Element_Expected}
    Capture Page Screenshot

Ensure the task Clear credit analysis checklist is Active
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Clear_credit_analysis_checklist_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Clear_credit_analysis_checklist_Action_Link}    ${Workflow_Suffix_Active_Status}
    Wait Until Page Contains Element    ${Expected_Element}    125s    "Clear Credit Analysis task" did not trigger

Verify the task Is Fulfill All Terms and Conditions is Active
    Wait Until Page Contains    ${Task_IsFulfillAllTermsConditions_Text}    300s    Is Fulfill All Terms and Conditions task failed to display.
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Task_Task Outstanding_Text}    ${Workflow_Task_Status_Active}
    Wait Until Page Contains Element    ${Element_Expected}    120s    Task Outstanding task did not trigger/failed

Verify the task Is Fulfill All Terms and Conditions is not triggered
    Wait Until Page Contains    ${Task_IsFulfillAllTermsConditions_Text}    300s    Is Fulfill All Terms and Conditions task failed to display.
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Task_Task Outstanding_Text}    ${Workflow_Task_Status_Active}
    Page Should Not Contain Element    ${Element_Expected}    120s    Task Outstanding task is triggered.

Verify and Complete the task Conditions are Outstanding is Active with action All conditions cleared for the application
    Verify that user task is Active    ${Task_ConditionsAreOutstanding_Text}    ${Workflow_Action_AllConditionsClearedApplication_Link}
    Verify the Suffix Name of the User task    ${Workflow_Task_ConditionsOutstanding_Suffix}
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Workflow_Action_AllConditionsClearedApplication_Link}    10s    All conditions cleared for the application action link failed to display.
    Click Element    ${Workflow_Action_AllConditionsClearedApplication_Link}
    Wait for Workflow Processing
    Verify the user task is Completed    ${Task_ConditionsAreOutstanding_Text}

Verify and Complete the task Present documents to customer for execution
    Verify that user task is Active    ${Task_PresentDocCustomerExecution_Text}    ${Workflow_Action_ObtainCustomerSignatures_Link}
    Verify the Suffix Name of the User task    ${Workflow_Task_PresentDocCustomerExecution_Suffix}
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Workflow_Action_ObtainCustomerSignatures_Link}    10s    1.Obtain Customer Signatures 2. Complete Funds tab with fee collection, funding and disbursement details 3.Liaise with Cash Management Specialist as required (i.e. WIRES, EFT) action link failed to display.
    Click Element    ${Workflow_Action_ObtainCustomerSignatures_Link}
    Click Back Button
    Wait Until Page Contains Element    ${Task_ConfirmProceed_Link}    10s    Confirm and proceed link failed to display.
    Click Element    ${Task_ConfirmProceed_Link}
    Wait for Workflow Processing
    Verify the user task is Completed    ${Task_PresentDocCustomerExecution_Text}

Verify and Complete the task Conditions are Outstanding is Active with action All conditions cleared for this transaction(product)
    Verify that user task is Active    ${Task_ConditionsAreOutstanding_Text}    ${Workflow_Action_AllConditionsClearedTransaction_Link}
    Verify the Suffix Name of the User task    ${Workflow_Task_ConditionsOutstanding_Suffix}
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Workflow_Action_AllConditionsClearedTransaction_Link}    10s    All conditions cleared for this transaction action link failed to display.
    Click Element    ${Workflow_Action_AllConditionsClearedTransaction_Link}
    Wait for Workflow Processing
    Verify the user task is Completed    ${Task_ConditionsAreOutstanding_Text}

Verify and complete the User Confirmation task Review Relationships Connections CRG Products Security
    Verify that user task is Active    ${Workflow_Review_Relationship_Connections_Guided_CRG_Link}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Workflow_Review_Relationship_Connections_CRG_Suffix}    30s
    Verify the Suffix Name of the User task    ${Workflow_Review_Relationship_Connections_CRG_Suffix}
    Click Element    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Verify the user task is Completed    ${Workflow_Review_Relationship_Connections_CRG_Suffix}

Verify and Process User Navigation task Generate Exposure
    Verify that user task is Active    ${Workflow_Generate_Exposure_Prefix}    ${Workflow_Generate_Exposure_Navigation_Link}
    Click Element    ${Workflow_Generate_Exposure_Navigation_Link}
    Wait Until Page Contains Element    ${Button_Calculate_Exposure}

Complete User Navigation task Generate Exposure
    Verify that user task is Active    ${Workflow_Generate_Exposure_Prefix}    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Verify the user task is Completed    ${Workflow_Generate_Exposure_Prefix}

Verify and complete the User Confirmation task Spread Financials in MRA
    Verify that user task is Active    ${Workflow_Spread_Financials_In_MRA_Prefix}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Verify the user task is Completed    ${Workflow_Spread_Financials_In_MRA_Suffix}

Verify and complete the User Confirmation task Complete Credit Analysis activities
    Verify that user task is Active    ${Workflow_Complete_Credit_Analysis_activities_Link}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Verify the user task is Completed    ${Workflow_Complete_Credit_Analysis_activities_Suffix}

Verify and Process User Navigation task Complete Reporting requirement tab
    Verify that user task is Active    ${Workflow_Complete_Reporting_Requirements_Prefix}    ${Workflow_Complete_Reporting_Requirements_Navigation_Link}
    Click Element    ${Workflow_Complete_Reporting_Requirements_Navigation_Link}
    Wait Until Page Contains Element    ${Portlet_Reporting_Requirements}

Complete User Navigation task Complete Reporting requirement tab
    Verify that user task is Active    ${Workflow_Complete_Reporting_Requirements_Prefix}    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}

Verify and Process User Navigation task Complete Review and Update Policy Exceptions
    Verify that user task is Active    ${Workflow_Review_Update_Policy_Expceptions_Prefix}    ${Workflow_Review_Update_Policy_Expceptions_Navigation_Link}
    Click Element    ${Workflow_Review_Update_Policy_Expceptions_Navigation_Link}
    Wait Until Page Contains Element    ${Portlet_Credit_Policy_Borrower}

Complete User Navigation task Review and Update Policy Exceptions
    Verify that user task is Active    ${Workflow_Review_Update_Policy_Expceptions_Prefix}    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Verify the user task is Completed    ${Workflow_Review_Update_Policy_Expceptions_Prefix}

Verify task Clear credit analysis checklist
    Verify that user task is Active    ${Workflow_Clear_credit_analysis_checklist_Link}    ${Workflow_Clear_credit_analysis_checklist_Action_Link}

Verify the workflow task is not triggered
    [Arguments]    ${Task_Header}    ${Task_Name}
    ${Expected_Element}    Catenate    SEPARATOR=    ${Task_Name}    ${Workflow_Suffix_Active_Completed_Status}
    Wait for Workflow Processing
    ${Bln_Status}    Run Keyword and Return Status    Page Should Contain Element    ${Task_Name}
    Run Keyword If    ${Bln_Status}    Get Task Name    ${Task_Name}
    ...    ELSE    Get Task Header    ${Task_Header}
    ${Actual_Task_Name}    Set Variable    ${Actual_Name}
    Page should not contain Element    ${Expected_Element}    "${Actual_Task_Name}" is not triggered

Verify the system task Update Application Priority
    Verify the System Task    ${Workflow_Task_Update Application_Priority_Link}

Verify the system task Pull Bureau Link
    Verify the System Task    ${Workflow_Task_Pull_Bureau_Link}

Verify the task Confirm Action on Previous Application is not triggered
    Verify the workflow task is not triggered    ${Workflow_Confirm_Action_on_Previous_Application_Grp_Header}    ${Workflow_Task_Confirm_Action_on_Previous_Application}

Verify the system task Copy Docs List
    Verify the System Task    ${Workflow_Task_Copy_Docs_List}

Verify and Complete Task - Order and Upload PPSA
    Get User from Teams Tab    ${Teams_Asset_Search_RespPrimMem}
    Navigate to workflow tab
    Wait for Workflow Processing
    Verify that user task is Active    ${Workflow_Order_and_Upload_PPSA_Search_Prefix}    ${Workflow_Order and upload PPSA search_ActionLink}
    Click Element    ${Workflow_Order and upload PPSA search_ActionLink}
    wait until page contains element    ${Merge selected documents_Button}    20s    Not navigated to Docs Tab
    Navigate to workflow tab
    Wait for Workflow Processing
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Wait for Workflow Processing
    Uncheck the active checkbox if checked
    Wait for Workflow Processing
    Verify the user task is Completed    ${Workflow_Order_and_Upload_PPSA_Search_Prefix}

Verify and Complete Confirm Key Data Fields Workflow Task
    Verify that user task is Active    ${Workflow_Task_Confirm Key Data Fields_Text}    ${Workflow_Task_Confirm Key Data Fields_Action_Link}
    Click Element    ${Workflow_Task_Confirm Key Data Fields_Action_Link}
    Click Back Button
    Wait Until Page Contains Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}    50s
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Wait for Workflow Processing
    Verify the user task is completed    ${Workflow_Task_Confirm Key Data Fields_Text}

Verify and action Prepare Letter of Agreement As Required -WF
    Verify that user task is Active    ${PrepareLetterofAgreementAsRequired_Element}    ${Prepared_link}
    Click Element    ${Prepared_link}
    Verify the user task is completed    ${PrepareLetterofAgreementAsRequired_Element}

Verify and action Present Letter of Agreement to Customer Workflow Task
    Verify that user task is Active    ${PresentLetterofAgreementtoCustomer_Element}    ${Presented_link}
    Click Element    ${Presented_link}
    Verify the user task is Completed    ${PresentLetterofAgreementtoCustomer_Element}

Verify and action the workflow task_Indicate customer response to terms
    Verify that user task is Active    ${Indicate customer response to terms_Element}    ${Action_Link_Yes}
    Click Element    ${Action_Link_Yes}
    Verify the user task is Completed    ${Indicate customer response to terms_Element}

Verify the system task_Set Acceptance Date
    Verify the system task    ${Set Acceptance Date_Element}

Verify the system task Acceptance Snapshot
    Verify the system task    ${Acceptance Snapshot_Element}

Verify current transaction status is Booked
    Wait Until Page Contains    ${Workflow_Status_Booked}    300s    Current Transaction status is not Booked.
    Capture Page Screenshot

Verify current transaction status is not Booked
    Page should not contain    ${Workflow_Status_Booked}    Current Transaction status is Booked.
    Capture Page Screenshot

Verify the current status of workflow
    [Arguments]    ${Workflow_Status}
    Element Should Contain    ${Workflow_Current_Trx_Status}    ${Workflow_Status}

Verify FR Due Diligence Stage in the Workflow
    Page Should Contain Element    ${FR_Due_Diligence_Stage}

Get Completion Date Time of the task
    [Arguments]    ${Task_Name}
    ${Expected_Element}    Catenate    SEPARATOR=    ${Task_Name}    ${Workflow_Task_Status_Completed}    ${Workflow_Date_Time}
    ${Date_Time}    Get Text    ${Expected_Element}
    ${Date_Time}    Strip String    ${Date_Time}
    [Return]    ${Date_Time}

Verify and complete the User Confirmation task Authorize Booking with Drawdown
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_Authorize_Book_With_Drawdown_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_Authorize_Book_With_Drawdown_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_Authorize_Book_With_DrawdownSuffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_Authorize_Book_With_Drawdown_Suffix}

Verify and complete the User Confirmation task Urgent Action Required
    Verify that user task is Active    ${Workflow_Urgent_Action_Required_Prefix}    ${Workflow_Suffix_Actioned_Link}
    Wait Until Page Contains Element    ${Workflow_Urgent_Action_Required_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_Urgent_Action_Required_Suffix}
    Click Element    ${Workflow_Suffix_Actioned_Link}
    Verify the user task is Completed    ${Workflow_Urgent_Action_Required_Suffix}

Verify System Task Pre-Negotiation Snapshot
    Verify the system task    ${Workflow_System_Task_Pre_Negotiation Snapshot}

Verify and action on the user task_Indicate customer response to terms_No
    Verify that user task is Active    ${Indicate customer response to terms_Element}    ${Action_Link_Yes}
    Click Element    ${Workflow_No_Action_Link}
    Verify the user task is Completed    ${Indicate customer response to terms_Element}

Verify and action on the user task_Prepare Letter of Agrement as required_NotRequired
    Verify that user task is Active    ${PrepareLetterofAgreementAsRequired_Element}    ${Prepared_link}
    Click Element    ${Not Required_link}
    Verify the user task is completed    ${PrepareLetterofAgreementAsRequired_Element}

Complete Task - Fulfill All Terms and Conditions
    [Arguments]    ${Action}
    [Documentation]    *Purpose:* In Due Diligence stage, for the "Fulfill All Terms and Conditions" task, clicks on either 'Fulfilled' or 'No Conditions Exist' based on the argument.
    ...
    ...    *Argument(s):* String that can contain either of the two following values. (1) Fulfilled \ \ (2) No conditions exist
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    ...
    ...    *Example(s):*
    ...    Complete Task - Fulfill All Terms and Conditions | Fulfilled
    ...    Complete Task - Fulfill All Terms and Conditions | No Conditions Exist
    Wait Until Page Contains Element    ${Workflow_Fulfil_All_Terms_Task_Link}    120s    Fulfill All Terms and Conditions task did not appear
    Run Keyword if    $Action=='Fulfilled'    Click Element    ${Workflow_Fulfilled_Action_Link}
    Run Keyword if    $Action=='No conditions exist'    Click Element    ${Workflow_No_Conditions_Exist_Action_Link}

Verify the system task Set Original Approval Date is Completed
    Wait Until Page Contains Element    ${Workflow_Set_Original_Approval_Date_Credit_Processed_Task_Link}    120s
    Verify the System Task    ${Workflow_Set_Original_Approval_Date_Credit_Processed_Task_Link}
    Click Element    ${Workflow_Set_Original_Approval_Date_Credit_Processed_Task_Link}
    Capture Page Screenshot

Verify the user task Complete PAPC is Active
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Complete_PAPC_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Task_Completed_Link}    ${Workflow_Suffix_Active_Status}
    Wait Until Page Contains Element    ${Expected_Element}
    Click Element    ${Workflow_Complete_PAPC_Task_Link}
    Capture Page Screenshot

Verify the user task Is Approval from Pricing Desk Required is Active
    Wait Until Page Contains Element    ${Workflow_Is_Approval_from_Pricing_Desk_Required_Task_Link}    120s    Is Approval Required task should be visible
    Verify that user task is active    ${Workflow_Is_Approval_from_Pricing_Desk_Required_Task_Link}    ${Action_Link_Yes}
    Click Element    ${Workflow_Is_Approval_from_Pricing_Desk_Required_Task_Link}
    Capture Page Screenshot

Complete Task - Is Approval from Pricing Desk Required
    [Arguments]    ${Action}
    [Documentation]    *Purpose:* In Credit Decisioning stage, for the "Is Approval from Pricing Desk Required?" task, clicks on either 'Yes' or 'No' based on the argument
    ...
    ...    *Argument(s):* String that can contain either of the two following values. (1) Yes\ \ (2) No
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    ...
    ...    *Example(s):*
    ...    Complete Task - Is Approval from Pricing Desk Required | Yes
    ...    Complete Task - Is Approval from Pricing Desk Required | No
    Wait Until Page Contains Element    ${Workflow_Is_Approval_from_Pricing_Desk_Required_Task_Link}    120s    Wait until Is Approval from Pricing Desk Required? task appears
    Run Keyword if    $Action=='Yes'    Click Element    ${Action_Link_Yes}
    Run Keyword if    $Action=='No'    Click Element    ${Workflow_No_Action_Link}

Complete Task - Is Approval from Pricing Desk Required - Yes
    [Documentation]    *Purpose:* In Credit Decisioning stage, for the "Is Approval from Pricing Desk Required?" task, clicks on 'Yes'
    ...
    ...    *Argument(s):* Nil
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    Complete Task - Is Approval from Pricing Desk Required    Yes

Complete Task - Is Approval from Pricing Desk Required - No
    [Documentation]    *Purpose:* In Credit Decisioning stage, for the "Is Approval from Pricing Desk Required?" task, clicks on 'No'
    ...
    ...    *Argument(s):* Nil
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    Complete Task - Is Approval from Pricing Desk Required    No

Verify the current status of workflow is Due Diligence
    [Documentation]    *Purpose:* Verifies the current workflow status is Due Diligence
    ...
    ...    *Argument(s):* Nil
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    Verify the current status of workflow    Due Diligence

Complete Task - Fulfill All Terms and Conditions - Fulfilled
    [Documentation]    *Purpose:* In Due Diligence stage, for the "Fulfill All Terms and Conditions" task, clicks on 'Fulfilled'
    ...
    ...    *Argument(s):* Nil
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    Complete Task - Fulfill All Terms and Conditions    Fulfilled

Complete Task - Fulfill All Terms and Conditions - No conditions exist
    [Documentation]    *Purpose:* In Due Diligence stage, for the "Fulfill All Terms and Conditions" task, clicks on 'No conditions exist'
    ...
    ...    *Argument(s):* Nil
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    Complete Task - Fulfill All Terms and Conditions    No conditions exist

Complete Task - Set up/ amend covenant and/or Margin workbook
    [Documentation]    *Purpose:* In Due Diligence stage, for the "Set up/ amend covenant and/or Margin workbook" task, clicks on 'Completed'
    ...
    ...    *Argument(s):* Nil
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Task_Setup_Amend_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Task_Completed_Link}
    Wait Until Page Contains Element    ${Expected_Element}    120s    Set up/ amend covenant and/or Margin workbook did not appear
    Click Element    ${Expected_Element}

Verify the current status of workflow is Request Approved
    [Documentation]    *Purpose:* Verifies the current workflow status is Request Approved
    ...
    ...    *Argument(s):* Nil
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    Verify the current status of workflow    Request Approved

Verify and Complete workflow task - Complete PAPC
    Verify the user task Complete PAPC is Active
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Complete_PAPC_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Task_Completed_Link}
    Click Element    ${Expected_Element}

Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    #Search Request No
    Search Request No
    #Navigate to Workflow Tab
    sleep    3
    Wait Until Element Is Visible    //*[@id="tab_Workflow::0"]
    Click Element    //*[@id="tab_Workflow::0"]
    Uncheck the active checkbox if checked

Verify the System Task - Initiate Loans
    Wait Until Page Contains Element    ${Workflow_Initiate_Loans_Task_Link}    120s    Initiate Loans Task link should be visible
    Verify the System Task    ${Workflow_Initiate_Loans_Task_Link}
    Click Element    ${Workflow_Initiate_Loans_Task_Link}
    Capture Page Screenshot

Verify the System Task - Initiate Loans for Takedown
    Wait Until Page Contains Element    ${Workflow_Initiate_Loans_for_Takedown_Task_Link}    120s    Initiate Loans for Takedown Task link should be visible
    Verify the System Task    ${Workflow_Initiate_Loans_for_Takedown_Task_Link}
    Click Element    ${Workflow_Initiate_Loans_for_Takedown_Task_Link}
    Capture Page Screenshot

Verify the System Initiated Task - Due Diligence Generate Loan
    Wait Until Page Contains Element    ${Workflow_Due_Diligence_Generate_Loan_Task_Link}    120s    In Due Diligence, Generate Loans for Takedown Task link should be visible
    Verify the System Initiated Task    ${Workflow_Due_Diligence_Generate_Loan_Task_Link}
    Click Element    ${Workflow_Initiate_Loans_for_Takedown_Task_Link}
    Capture Page Screenshot

Verify that Monitor for PAPC task is not triggered
    Page Should Not Contain Element    ${Workflow_Monitor_for_PAPC_Task_link}    60s    Monitor PAPC Task should not be triggered

Verify the user task Clear Due Diligence Application Checklist is Active
    Verify that user task is Active    ${Workflow_Due_Diligence_Application_checklist_Link}    ${Workflow_Clear_credit_analysis_checklist_Action_Link}

Complete Task - Are there changes that need to be processed by SAMU Admin/PCPO
    [Arguments]    ${Action}    # String - Can be Yes or No
    Wait Until Page Contains Element    ${Workflow_Are_there_changes_SAMU_PCPO_Link}    120s    'Are there changes that need to be processed by SAMU Admin/PCPO?' should be visible
    ${SAMU_Admin_PCPO_Yes_Link}    Catenate    SEPARATOR=    ${Workflow_Are_there_changes_SAMU_PCPO_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Action_Link_Yes}
    ${SAMU_Admin_PCPO_No_Link}    Catenate    SEPARATOR=    ${Workflow_Are_there_changes_SAMU_PCPO_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_No_Action_Link}
    Run Keyword If    $Action=='Yes'    Click Element    ${SAMU_Admin_PCPO_Yes_Link}
    Run Keyword If    $Action=='No'    Click Element    ${SAMU_Admin_PCPO_No_Link}

Complete Task - Are there changes that need to be processed by SAMU Admin/PCPO - Yes
    Complete Task - Are there changes that need to be processed by SAMU Admin/PCPO    Yes

Complete Task - Are there changes that need to be processed by SAMU Admin/PCPO - No
    Complete Task - Are there changes that need to be processed by SAMU Admin/PCPO    No

Complete Decline Processing WF till Notify FACT
    ${Franchise_Status}    Run Keyword and Return Status    Element Should be Visible    ${Workflow_Assign_App_Industry_Franchise_Grp_Queue}
    Run Keyword If    ${Franchise_Status}    Complete Decline Processing WF with Franchise till Notify FACT
    ...    ELSE    Complete Decline Processing WF without Franchise till Notify FACT

Complete Decline Processing WF without Franchise till Notify FACT
    Complete task "Is secondary review required?"
    Verify the task "Notify FACT" is completed

Complete Decline Processing WF with Franchise till Notify FACT
    Close Browser and Login as Industry/Franchise
    Navigate to Workflow tab
    #Complete task "Assign application to Industry/Franchise group queue"
    #Complete task "Review the application"
    #Complete task "Agree with decline or suggest Structure change?"
    Verify the task "Notify FACT" is completed

Complete task "Is secondary review required?"
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Secondary_Review_Required_Task}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Secondary_Review_Required_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Secondary_Review_Not_Required_Link}
    Wait for Workflow Processing

Complete task "Assign application to Industry/Franchise group queue"
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Assign_App_Industry_Franchise_Grp_Queue}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Suffix_Confirm_and_proceed1_Link}

Complete task "Review the application"
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Review_Application_Task}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Review_Declined_Application_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Review_Declined_Application_Link}
    Wait Until Element is Visible    ${Button_Back}
    Click Button    ${Button_Back}
    Wait Until Element is Visible    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}

Complete task "Agree with decline or suggest Structure change?"
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Agree_Suggest_Changes_Task}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Agree_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Agree_Link}

Verify the task "Notify FACT" is completed
    Verify the system task    ${Workflow_Notify_FACT_task}

Get Notify FACT Completion Date
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Notify_FACT_task}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_DateTime}
    Wait Until Page Contains Element    ${Element_Expected}    100s
    ${Notify_Date}    Get Text    ${Element_Expected}
    ${Notify_Date}    Strip String    ${Notify_Date}    both    PSDTE AM
    ${Actual_Date}    Remove String Using Regexp    ${Notify_Date}    \\d\\d:\\d\\d
    ${Actual_Date}    Strip String    ${Actual_Date}
    #${Notify_Date}    Convert Date    ${Notify_Date}    mm/dd/yyyy    False
    #${Actual_Date}    Convert to String    ${Notify_Date}
    Set Test Variable    ${Actual_Date}

Withdraw an FR
    Navigate to Decision tab
    Click Add New Decision Button in Decision tab
    ${Withdraw_Decision}    Get Decision Type    5
    Select a Decision from Decision Type    ${Withdraw_Decision}
    Click Save Button
    Navigate to Workflow tab
    ${Bln_Status}    Run Keyword and Return Status    Element Should Not Be Visible    ${Workflow_Withdraw_Confrimation}
    Run Keyword If    ${Bln_Status}    Click Refresh Button in Workflow tab
    Complete thet task "Withdrawal Confirmation"    ${Workflow_Withdraw_Yes_Link}
    Wait Until Page Does Not Contain Element    ${Workflow_Withdraw_Yes_Link}    200s
    Wait for Workflow Processing
    Verify the current status of the workflow is "Withdrawn"

Complete thet task "Withdrawal Confirmation"
    [Arguments]    ${Action}
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Withdraw_Confrimation}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Withdraw_Yes_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Action}

Verify the current status of the workflow is "Withdrawn"
    Verify the current status of workflow    Withdrawn

Verify the user task Fulfill All Terms and Conditions
    [Documentation]    *Purpose:* In Due Diligence stage, verifies the "Fulfill All Terms and Conditions" task
    ...
    ...    *Return(s):* Nil
    ...
    ...    *Entry-Condition:* UI should be in workflow tab.
    ...
    ...    *Exit-Condition:* UI remains in workflow tab.
    ...
    ...    *Example(s):*
    ...    Complete Task - Fulfill All Terms and Conditions | Fulfilled
    ...    Complete Task - Fulfill All Terms and Conditions | No Conditions Exist
    ${Responsibility}    Catenate    SEPARATOR=    ${Workflow_Resposibility_Prefix}    ${Expected_User}    ${Workflow_Resposibility_Suffix}
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Fulfil_All_Terms_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Fulfilled_Action_Link}    ${Workflow_Suffix_Active_Status}
    ...    ${Responsibility}
    Wait Until Page Contains Element    ${Expected_Element}    120s    Fulfill All Terms and Conditions task did not appear with Fulfilled action link and Analyst as Responsible user
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Fulfil_All_Terms_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_No_Conditions_Exist_Action_Link}    ${Workflow_Suffix_Active_Status}
    ...    ${Responsibility}
    Wait Until Page Contains Element    ${Expected_Element}    120s    Fulfill All Terms and Conditions task did not appear with No conditions action link and Analyst as Responsible user

Verify the user task Are there changes that would need additional updates is Active
    [Documentation]    *Purpose \ \ \ \ \ \ \ \ \ \ \ :* Verifies "Are there changes that would need additional updates" task
    ...    *Return(s) \ \ \ \ \ \ \ \ \ :* Nil
    ...    *Entry-Condition :* ${Expected_User} should hold the Full name of responsible user for the particular task
    ...    *Exit-Condition \ \ \ :* UI remains in workflow tab.
    ${Responsibility}    Catenate    SEPARATOR=    ${Workflow_Resposibility_Prefix}    ${Expected_User}    ${Workflow_Resposibility_Suffix}
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Task_changes_additional_updates_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Action_Link_Yes}    ${Workflow_Suffix_Active_Status}
    ...    ${Responsibility}
    Wait Until Page Contains Element    ${Expected_Element}    120s    'Are there changes that would need additional updates' did not appear with 'Yes' link and Credit Writer as Responsible user
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Task_changes_additional_updates_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_No_Action_Link}    ${Workflow_Suffix_Active_Status}
    ...    ${Responsibility}
    Wait Until Page Contains Element    ${Expected_Element}    120s    'Are there changes that would need additional updates' did not appear with 'No' link and Credit Writer as Responsible user
    Click Element    ${Expected_Element}
    Capture Page Screenshot with Name    Are there changes that would need additional updates is Active

Complete task - Are there changes that would need additional updates
    [Arguments]    ${ActionToBeTaken}
    [Documentation]    *Purpose \ \ \ \ \ \ \ \ \ \ \ \ :* Completes the task - "Are there changes that would need additional updates" task based on argument
    ...    *Entry-Condition :* \ UI remains in workflow tab.
    ...    *Arguments \ \ \ \ \ \ \ \ :* ${ActionToBeTaken} - String - Can be Yes or No
    ...    *Exit-Condition \ \ \ :* UI remains in workflow tab.
    ...    *Return(s) \ \ \ \ \ \ \ \ \ \ :* Nil
    ${Are_there_changes_Yes_Link}    Catenate    SEPARATOR=    ${Workflow_Task_changes_additional_updates_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Action_Link_Yes}
    Wait Until Page Contains Element    ${Are_there_changes_Yes_Link}    120s    'Are there changes that would need additional updates' did not appear with 'Yes' link and Credit Writer as Responsible user
    ${Are_there_changes_No_Link}    Catenate    SEPARATOR=    ${Workflow_Task_changes_additional_updates_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_No_Action_Link}
    Wait Until Page Contains Element    ${Are_there_changes_No_Link}    120s    'Are there changes that would need additional updates' did not appear with 'No' link and Credit Writer as Responsible user
    Capture Page Screenshot with Name    To Do - Are there changes that would need additional updates
    Run Keyword If    $ActionToBeTaken=='Yes'    Click Element    ${Are_there_changes_Yes_Link}
    Run Keyword If    $ActionToBeTaken=='No'    Click Element    ${Are_there_changes_No_Link}

Verify the user task Are there changes that would need additional updates is Completed
    [Documentation]    *Purpose \ \ \ \ \ \ \ \ \ \ \ :* Verifies "Are there changes that would need additional updates" task
    ...    *Return(s) \ \ \ \ \ \ \ \ \ :* Nil
    ...    *Entry-Condition :* ${Expected_User} should hold the Full name of responsible user for the particular task
    ...    *Exit-Condition \ \ \ :* UI remains in workflow tab.
    ${Expected_Element}    Catenate    SEPARATOR=    ${Workflow_Task_changes_additional_updates_Link}    ${Workflow_Task_Status_Completed}
    Wait Until Page Contains Element    ${Expected_Element}    120s    'Are there changes that would need additional updates' task is not in Completed Status
    Click Element    ${Expected_Element}
    Capture Page Screenshot with Name    Are there changes that would need additional updates is Completed

Complete task - Are there changes that would need additional updates - Yes
    [Documentation]    *Purpose \ \ \ \ \ \ \ \ \ \ \ \ :* Completes the task - "Are there changes that would need additional updates" task by clicking 'Yes'
    ...    *Entry-Condition :* \ UI remains in workflow tab.
    ...    *Arguments \ \ \ \ \ \ \ \ :* Nil
    ...    *Exit-Condition \ \ \ :* UI remains in workflow tab.
    ...    *Return(s) \ \ \ \ \ \ \ \ \ \ :* Nil
    Complete task - Are there changes that would need additional updates    Yes

Complete task - Are there changes that would need additional updates - No
    [Documentation]    *Purpose \ \ \ \ \ \ \ \ \ \ \ \ :* Completes the task - "Are there changes that would need additional updates" task by clicking 'No'
    ...    *Entry-Condition :* \ UI remains in workflow tab.
    ...    *Arguments \ \ \ \ \ \ \ \ :* Nil
    ...    *Exit-Condition \ \ \ :* UI remains in workflow tab.
    ...    *Return(s) \ \ \ \ \ \ \ \ \ \ :* Nil
    Complete task - Are there changes that would need additional updates    No

Invoke Material Change
    Click Edit Button
    Select Material Change Checkbox
    Click Save Button
    Navigate to Workflow tab
    Check the active checkbox if unchecked
    Complete "Material Change Confirmation" task - Yes
    Complete "Update Request with required Changes" task

Complete "Material Change Confirmation" task
    [Arguments]    ${Action}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Material_Change_Confirmation_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Material_Change_Yes_Continue_CA_WF_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Run Keyword If    "${Action}"=="Yes"    Click Element    ${Workflow_Material_Change_Yes_Continue_CA_WF_Link}
    Run Keyword If    "${Action}"=="No"    Click Element    ${Workflow_Material_Change_No_Continue_Continue_Process_Curr_WF_Link}
    Wait for Workflow Processing

Complete "Material Change Confirmation" task - Yes
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Material_Change_Confirmation_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Material_Change_Yes_Continue_CA_WF_Link}
    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Element_Expected}
    Run Keyword If    "${Bln_Status}"=="False"    Click Element    ${Workflow_Refresh_Button}
    Run Keyword If    "${Bln_Status}"=="False"    Wait for Workflow Processing
    Complete "Material Change Confirmation" task    Yes

Complete "Material Change Confirmation" task - No
    Complete "Material Change Confirmation" task    No

Complete "Update Request with required Changes" task
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Material_Change_Update_Request_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Complete_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Complete_Link}
    Wait for Workflow Processing

Complete Task - Complete Credit Analysis activities with FACT Archive
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Complete_Credit_Analysis_activities_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Confirm and Proceed Link for Complete Credit Analysis activities task did not appear
    Navigate to Analysis Tab
    Request Risk Rating New
    Fill FACTv5
    Navigate to Workflow tab
    Click Element    ${Element_Expected}

Process Credit Analysis WF after Material Change
    ${Guided_Expected_Task}=    Catenate    SEPARATOR=    ${Workflow_Review_Relationship_Connections_Guided_CRG_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    ${SelfGuided_Expected_Task}=    Catenate    SEPARATOR=    ${Workflow_Review_Relationship_Connections_SelfGuided_CRG_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Element is Visible    ${Workflow_Review_Relationship_Connections_Generic_Link}    100s
    ${Gudied_WF_Status}    Run Keyword and Return Status    Element Should Be Visible    ${Guided_Expected_Task}
    ${SelfGuided_WF_Status}    Run Keyword and Return Status    Element Should Be Visible    ${SelfGuided_Expected_Task}
    Run Keyword If    ${Gudied_WF_Status}    Process Credit Analysis Guided - WF
    Run Keyword If    ${SelfGuided_WF_Status}    Process Credit Analysis Self Guided - WF

Complete "Pull Final Risk Rating and Financial Data from FACT" task
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Pull_Final_RR_FD_FACT_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Pull_Final_RR_FD_FACT_Action_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Pull_Final_RR_FD_FACT_Action_Link}
    Wait Until Page Contains Element    ${Analysis_View_Analysis_Button}    30s    Create FL Finance Request should appear
    Archive FACT
    Click Back Button
    Wait Until Element is Visible    ${Workflow_Suffix_Confirm_and_Proceed2_Link}    40s
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Wait for Workflow Processing

Verify the system task Generate File Review Checklist
    Verify the System Task    ${Task_GenerateFileReviewChecklist_Text}
    Capture Page Screenshot

Verify the System Task is not triggered
    [Arguments]    ${Task_Header}    ${Task_Name}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Task_Name}    ${Workflow_Task_Status_Completed}    ${Workflow_Task_Responsibility_System}
    Wait for Workflow Processing
    ${Bln_Status}    Run Keyword and Return Status    Page Should Contain Element    ${Task_Name}
    Run Keyword If    ${Bln_Status}    Get Task Name    ${Task_Name}
    ...    ELSE    Get Task Header    ${Task_Header}
    ${Actual_Task_Name}    Set Variable    ${Actual_Name}
    Page should not contain Element    ${Element_Expected}    "${Actual_Task_Name}" is triggered

Complete Task - Setup / Fund Transaction
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_SetupFundTransaction_Prefix}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_SetupFundTransaction_Navigation_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Setup / Fund Transaction task did not trigger
    Click Element    ${Element_Expected}
    Click Back Button
    Wait Until Page Contains Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}

Verify and complete the User Confirmation task Authorize Booking without Drawdown
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_Authorize_Book_Without_Drawdown_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_Authorize_Book_Without_Drawdown_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_Authorize_Book_Without_Drawdown_Suffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_Authorize_Book_Without_Drawdown_Suffix}

Verify and complete the task Are there security registrations required
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_Are Security_Registrations required_Prefix}    ${Action_Link}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_Are Security_Registrations required_Prefix}

Verify and complete the task Register Security
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_Register_Security_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_Register_Security_Prefix}
    Verify the Suffix Name of the User task    ${Workflow_Register_Security_Suffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_Register_Security_Suffix}

Verify and complete the task Change Pricing as required
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_ChangePricingRequired_Prefix}    ${Action_Link}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_ChangePricingRequired_Prefix}

Verify the system task Update No. Of Draws Remaining is not triggered
    Wait Until Page Contains Element    ${Task_Clear_FileReview_Checklist_Text}    300s    Clear File Review Checklist task failed to display.
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_UpdateNoOfDrawsRemaining_Prefix}    ${Workflow_Task_Status_Completed}
    Page Should Not Contain Element    ${Element_Expected}    120s    Update No. Of Draws Remaining task is triggered.

Verify the system task Update Total Amount Drawn Down is not triggered
    Wait Until Page Contains Element    ${Task_Clear_FileReview_Checklist_Text}    300s    Clear File Review Checklist task failed to display.
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_UpdateTotalAmountDrawnDown_Prefix}    ${Workflow_Task_Status_Completed}
    Page Should Not Contain Element    ${Element_Expected}    120s    Update Total Amount Drawn Down task is triggered.

Verify the system task InterimApp Subtype is Annual Review Extension
    Verify the System Task    ${Workflow_Systemtask_InterimApp Subtype is Annual Review Extension}

Verify current status of the workflow is Complete
    Verify the current status of workflow    Complete

Verify the task Documentation Process Selection is Active
    Wait Until Page Contains    ${Task_DocumentPreparation_Text}    300s    Document Preparation task failed to display.
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Task_Documentation Process Selection_Text}    ${Workflow_Task_Status_Active}
    Wait Until Page Contains Element    ${Element_Expected}    120s    Documentation Process Selection task did not trigger/failed

Verify the task Outside Solicitor is Active
    Wait Until Page Contains    ${Task_InternalOutsideSolicitor_Text}    300s    Internal Doc Prep or Outside Solicitor task failed to display.
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Task_Outside Solicitor_Text}    ${Workflow_Task_Status_Active}
    Wait Until Page Contains Element    ${Element_Expected}    120s    Outside Solicitor task did not trigger/failed

Verify and complete the task Prepare Security Package
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_PrepareSecurityPackage_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_PrepareSecurityPackage_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_PrepareSecurityPackage_Suffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_PrepareSecurityPackage_Prefix}

Verify and complete the task Complete Non - Security Docs
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_CompleteNonSecurityDocs_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_CompleteNonSecurityDocs_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_CompleteNonSecurityDocs_Suffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_CompleteNonSecurityDocs_Prefix}

Verify and complete the task Complete Non - Security Docs - SAMU
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_CompleteNonSecurityDocs_SAMU_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_CompleteNonSecurityDocs_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_CompleteNonSecurityDocs_Suffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_CompleteNonSecurityDocs_SAMU_Prefix}

Verify the task Internal Doc Prep is Active
    Wait Until Page Contains    ${Task_InternalOutsideSolicitor_Text}    300s    Internal Doc Prep or Outside Solicitor task failed to display.
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Task_InternalDocPrep_Text}    ${Workflow_Task_Status_Active}
    Wait Until Page Contains Element    ${Element_Expected}    120s    Internal Doc Prep task did not trigger/failed

Verify and complete the task Prepare Forms
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_PrepareForms_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_PrepareForms_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_PrepareForms_Suffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_PrepareForms_Prefix}

Verify and complete the task Complete Doc Prep
    [Arguments]    ${Action_Link}
    Verify that user task is Active    ${Workflow_CompleteDocPrep_Prefix}    ${Action_Link}
    Wait Until Page Contains Element    ${Workflow_CompleteDocPrep_Suffix}
    Verify the Suffix Name of the User task    ${Workflow_CompleteDocPrep_Suffix}
    Click Element    ${Action_Link}
    Verify the user task is Completed    ${Workflow_CompleteDocPrep_Prefix}

Complete Task - Significant Information Required
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_SignificantInformationRequired_Prefix}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_SignificantInformationRequired_Navigation_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Significant Information Required task did not trigger
    Click Element    ${Element_Expected}
    Click Back Button
    Wait Until Page Contains Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}

Get Copy CRG Details task Completion Date
    Uncheck the active checkbox if checked
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Copy_CRG_Details_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_DateTime}
    ${Task_Completion_Date}    Get Text    ${Element_Expected}
    ${Task_Completion_Date}    Strip String    ${Task_Completion_Date}    both    PST AM
    ${Completion_Date}    Remove String Using Regexp    ${Task_Completion_Date}    \\d\\d:\\d\\d
    ${Completion_Date}    Strip String    ${Completion_Date}
    #${Notify_Date}    Convert Date    ${Notify_Date}    mm/dd/yyyy    False
    #${Actual_Date}    Convert to String    ${Notify_Date}
    Set Test Variable    ${Completion_Date}
    [Return]    ${Completion_Date}

Complete Attest Information task
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_AttestInformation_FirstLink}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Accurate_and_Complete_Action_Link}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Attest Information task is not triggered
    Click Element    ${Element_Expected}

Complete "Review Approval Plus Message" task
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Review_Approval_Plus_Messages_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Review_Approval_Plus_Messages_ActionLink}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Review_Approval_Plus_Messages_ActionLink}
    Wait Until Page Contains Element    ${Analysis_View_Analysis_Button}    30s    View Analysis should appear
    Archive FACT
    Click Back Button
    Wait Until Element is Visible    ${Workflow_Suffix_Confirm_and_Proceed2_Link}    40s
    Click Element    ${Workflow_Suffix_Confirm_and_Proceed2_Link}
    Wait for Workflow Processing

Process Credit Decision Workflow
    [Arguments]    ${Approval_Type}    # If Line Approval is required input LINE else input CREDIT
    Complete the task "Determine up to maximum of 5 Line reviewers"
    Close Browser and Login as Line Reviewer
    Navigate to Workflow tab
    Complete the task "Review the Application - Did you make any changes?"    No
    Run Keyword If    "${Approval_Type}"=="LINE"    Complete the task "Recommend Decision (Approve / Decline)"    Approve
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Complete the task "Recommend Decision (Approve / Decline)"    Recommend
    Complete the task "Are you the final reviewer?"    Yes
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Close Browser and Login as Credit Reviewer
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Navigate to Workflow tab
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Complete the task "Assign to Credit Reviewer for Credit Decision"
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Complete the task "Review the Application - Did you make any changes?"    No
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Complete the task "Create Approve / Decline Decision"    Approve
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Complete the task "Are you the credit reviewer?"    Yes
    Wait For Workflow Processing
    ${Notify_FACT_Error}    Catenate    SEPARATOR=    ${Workflow_Notify_FACT_task}    ${Workflow_Task_Status_Active}
    ${Notify_Error_Status}    Run Keyword and Return Status    Element Should be Visible    ${Notify_FACT_Error}
    Run Keyword If    ${Notify_Error_Status}    Handle Notify FACT Error
    Wait For Workflow Processing
    Run Keyword If    "${Approval_Type}"=="CREDIT"    Close Browser and Login as Credit Writer
    ${Pricing_Desk_Task}    Catenate    SEPARATOR=    ${Workflow_Is_Approval_Pricing_Desk_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Are_you_the_final_reviewer_Action_Link_Yes}
    ${PricingDesk_Task_Status}    Run Keyword and Return Status    Element Should be Visible    ${Pricing_Desk_Task}
    Run Keyword If    ${PricingDesk_Task_Status}    Complete the task "Is Approval from Pricing Desk Required?"    No

Complete the task "Determine up to maximum of 5 Line reviewers"
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Determine_Max_5_LR_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Determine_Max_5_LR_Task_ActionLink}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Determine_Max_5_LR_Task_ActionLink}
    Wait Until Page Contains Element    ${Teams_CAM_RespPrimMem}    100s
    ${LR_Status}    Run Keyword and Return Status    Element Should be Visible    ${Decision_LR_Non_Edit}
    Run Keyword Unless    ${LR_Status}    Add Line Reviewer(s) to the teams tab    1
    Click Back Button
    Wait Until Element is Visible    ${Task_ConfirmProceed_Link}
    Click Element    ${Task_ConfirmProceed_Link}

Complete the task "Review the Application - Did you make any changes?"
    [Arguments]    ${Yes/No}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Review_the_Application+Make_Changes_Task_FirstLink}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Review_the_App_Changes_Yes_Action_Link}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Run Keyword If    "${Yes/No}"=="Yes"    Click Element    ${Workflow_Review_the_App_Changes_Yes_Action_Link}
    Run Keyword If    "${Yes/No}"=="No"    Click Element    ${Workflow_Review_the_App_Changes_No_Action_Link}

Complete the task "Recommend Decision (Approve / Decline)"
    [Arguments]    ${Approve/Decline}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Recommend_Decision_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Recommend_Decision_Task_ActionLink}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Recommend_Decision_Task_ActionLink}
    Wait Until Element is Visible    ${Button_Add_New_Decision}
    Add Line Decision    ${Approve/Decline}
    Click Save Button
    Click Back Button
    Wait Until Element is Visible    ${Task_ConfirmProceed_Link}
    Click Element    ${Task_ConfirmProceed_Link}

Complete the task "Are you the final reviewer?"
    [Arguments]    ${Yes/No}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Are_you_the_final_reviewer_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Are_you_the_final_reviewer_Action_Link_Yes}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Run Keyword If    "${Yes/No}"=="Yes"    Click Element    ${Workflow_Are_you_the_final_reviewer_Action_Link_Yes}
    Run Keyword If    "${Yes/No}"=="No"    Click Element    ${Workflow_Are_you_the_final_reviewer_Action_Link_No}

Complete the task "Assign to Credit Reviewer for Credit Decision"
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Assign_Credit_reviewer_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Assign_Credit_reviewer_ActionLink}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Assign_Credit_reviewer_ActionLink}
    Wait Until Page Contains Element    ${Teams_CAM_RespPrimMem}    100s
    ${CR_Status}    Run Keyword and Return Status    Element Should be Visible    ${Decision_CR_Non_Edit}
    Run Keyword Unless    ${CR_Status}    Add Credit Reviewer to the teams tab    1
    Click Back Button
    Wait Until Element is Visible    ${Task_ConfirmProceed_Link}    200s
    Click Element    ${Task_ConfirmProceed_Link}

Complete the task "Create Approve / Decline Decision"
    [Arguments]    ${Approve/Decline}    # For Approval input "Approve" or "Approve Exception" and for Approval Withheld input "Decline"
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Create_Approve_Decline_Decision_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Create_Approve_Decline_Decision_ActionLink}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Click Element    ${Workflow_Create_Approve_Decline_Decision_ActionLink}
    Wait Until Element is Visible    ${Button_Add_New_Decision}    100s
    Add Credit Reviewer Decision    ${Approve/Decline}
    Click Back Button
    Wait Until Element is Visible    ${Task_ConfirmProceed_Link}    200s
    Click Element    ${Task_ConfirmProceed_Link}

Complete the task "Are you the credit reviewer?"
    [Arguments]    ${Yes/No}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Are_you_the_final_credit_reviewer_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Are_you_the_final_reviewer_Action_Link_Yes}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Run Keyword If    "${Yes/No}"=="Yes"    Click Element    ${Workflow_Are_you_the_final_reviewer_Action_Link_Yes}
    Run Keyword If    "${Yes/No}"=="No"    Click Element    ${Workflow_Are_you_the_final_reviewer_Action_Link_No}

Complete the task "Is Approval from Pricing Desk Required?"
    [Arguments]    ${Yes/No}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Workflow_Is_Approval_Pricing_Desk_Task_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Are_you_the_final_reviewer_Action_Link_Yes}
    Wait Until Element is Visible    ${Element_Expected}    200s
    Run Keyword If    "${Yes/No}"=="Yes"    Click Element    ${Workflow_Are_you_the_final_reviewer_Action_Link_Yes}
    Run Keyword If    "${Yes/No}"=="No"    Click Element    ${Workflow_Are_you_the_final_reviewer_Action_Link_No}

Handle Notify FACT Error
    Close Browser and Login as CAM
    Search Request No
    Navigate to Analysis tab
    Request Risk Rating New
    Fill FACTv5
    Close Browser and Login as Admin
    Search Request No
    Navigate to Workflow tab
    Click Element    ${Workflow_Notify_FACT_Error_Reset}

Complete the task "Update Recommend Fee"
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Update_Recommend_Fee}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Click Workflow Refresh Button
    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Element_Expected}    "Update Recommend Fee" task is not triggered
    Run Keyword If    ${Bln_Status}    Update Recommend Fee for both FR and FT level
    Navigate to Workflow tab
    Wait Until Element is Visible    ${Element_Expected}    20s
    Click Element    ${Element_Expected}

Process Credit Analysis Guided - WF
    Complete Task - Review Relationship/Connections/CRG,Products,Security
    Complete Task - Generate Exposure
    Complete Spread Financials in MRA task
    Complete Task - Complete Credit Analysis activities
    Complete Task - Complete Reporting Requirements tab
    Complete Task - Review and Update Policy Exceptions
    Complete Task - Clear Credit Analysis Checklist task
    Complete Attest Information task
    Complete "Pull Final Risk Rating and Financial Data from FACT" task
    Complete the task "Update Recommend Fee"
    Complete "Review Approval Plus Message" task

Process Credit Analysis Self Guided - WF
    Complete Task - Review Relationship/Connections/CRG,Products,Security,Exposure
    Complete Task - Complete Credit Analysis activities Please Spread financials in MRA
    Complete Task - Clear Credit Analysis Checklist task
    Complete Attest Information task
    Complete "Pull Final Risk Rating and Financial Data from FACT" task
    Complete the task "Update Recommend Fee"
    Complete "Review Approval Plus Message" task

Process Credit Analysis WF
    Complete Task - Confirm Receipt of the Complete Package
    ${Guided_Expected_Task}=    Catenate    SEPARATOR=    ${Workflow_Review_Relationship_Connections_Guided_CRG_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    ${SelfGuided_Expected_Task}=    Catenate    SEPARATOR=    ${Workflow_Review_Relationship_Connections_SelfGuided_CRG_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Confirm_and_proceed1_Link}
    Wait Until Element is Visible    ${Workflow_Review_Relationship_Connections_Generic_Link}    100s
    ${Gudied_WF_Status}    Run Keyword and Return Status    Element Should Be Visible    ${Guided_Expected_Task}
    ${SelfGuided_WF_Status}    Run Keyword and Return Status    Element Should Be Visible    ${SelfGuided_Expected_Task}
    Run Keyword If    ${Gudied_WF_Status}    Process Credit Analysis Guided - WF
    Run Keyword If    ${SelfGuided_WF_Status}    Process Credit Analysis Self Guided - WF

Complete Task - Clear Due Diligence FR Checklist task
    Complete - Clear Checklists task    ${Workflow_Due_Diligence_Application_checklist_Link}    Yes

Complete Task - Clear Due Diligence FR Checklist task - SAMU
    Complete - Clear Checklists task    ${Workflow_Due_Diligence_Application_checklist_Link}    No

Verify and action "Are there changes that need to be processed by SAMU Admin/PCPO?" - Yes
    Verify that user task is Active    ${Workflow_Are_there_changes_SAMU_PCPO_Link}    ${Action_Link_Yes}
    Wait Until Keyword Succeeds    2x    5s    Click Element    ${Action_Link_Yes}
    Verify the user task is Completed    ${Workflow_Are_there_changes_SAMU_PCPO_Link}

Verify and action "Are there changes that need to be processed by SAMU Admin/PCPO?" - No
    Verify that user task is Active    ${Workflow_Are_there_changes_SAMU_PCPO_Link}    ${Action_Link_Yes}
    Click Element    ${Workflow_No_Action_Link}
    Verify the user task is Completed    ${Workflow_Are_there_changes_SAMU_PCPO_Link}

Verify and complete "Create Optimizer Activity" task
    Verify that user task is Active    ${Workflow_Create_Optimizer_Link}    ${Workflow_Created_Action_Link}
    Verify the Suffix Name of the User task    ${Workflow_Create_Optimizer_Suffix_Link}
    Click Element    ${Workflow_Created_Action_Link}
    Verify the user task is Completed    ${Workflow_Create_Optimizer_Link}

Verify the system task "Are there only modified products in the application?"
    Verify the system task    ${Workflow_Are_there_only_modified_products_Link}

Verify the system task "Update Request Status to request Approved"
    Verify the system task    ${Workflow_Update_Request_Status_Link}

Verify the system task "Initiate Loans"
    Verify the System Task    ${Workflow_Initiate_Loans_Task_Link}

Verify the system task "Complete Transaction Processing"
    Verify the System Task    ${Workflow_Complete_Transaction_Processing_Link}

Verify the system task "Generate Loan Presentation" in Due Diligence FR
    Verify the System Initiated Task    ${Workflow_Due_Diligence_Generate_Loan_Task_Link}

Verify current status of the workflow is Request Approved
    Verify the current status of workflow    Request Approved

Verify and Action "Fulfill All Terms and Conditions" task
    [Arguments]    ${Fulfilled/ No Conditions}
    Verify that user task is Active    ${Workflow_Fulfil_All_Terms_Task_Link}    ${Workflow_Fulfilled_Action_Link}
    Wait Until Keyword Succeeds    2x    5s    Click Element    ${Action_Link_Yes}
    Click Element    ${Fulfilled/ No Conditions}
    Verify the user task is Completed    ${Workflow_Fulfil_All_Terms_Task_Link}

Verify the user task Set up/ amend covenant and/or Margin workbook is Active
    Verify that user task is Active    ${Workflow_Task_Setup_Amend_Link}    ${Workflow_Task_Completed_Link}

Verify and action the user task Set up/ amend covenant and/or Margin workbook is Active
    Verify that user task is Active    ${Workflow_Task_Setup_Amend_Link}    ${Workflow_Task_Completed_Link}
    Click Element    ${Workflow_Task_Completed_Link}
    Verify the user task is Completed    ${Workflow_Task_Setup_Amend_Link}
