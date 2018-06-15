*** Settings ***
Library           String
Library           Selenium2Library
Library           BuiltIn
Library           Collections
Library           ExcelLibrary
Resource          ExcelDataSetup.txt
Resource          Atomic.txt
Library           DateTime

*** Keywords ***
Verify Application Milestone - Credit Analysis Start
    Page Should Contain Element    ${Status_Milestone_Credit_Analysis_Start_Text}
    Capture Page Screenshot

Verify Application Milestone - Begin Credit Analysis Activities Task
    Page Should Contain Element    ${Status_Milestone_Begin_Credit_Analysis_Activities_Task_Text}
    Capture Page Screenshot

Verify Duplicate Account Number error message
    Wait Until Page Contains    ${Trx_Loan Request_Text}    15s    Loan Details screen not displayed.
    Click Edit Button
    Wait Until Page Contains Element    ${Trx_AccountNumber_TextBox}    15s    Account Number field not displayed.
    Clear Element Text    ${Trx_AccountNumber_TextBox}
    Input Text    ${Trx_AccountNumber_TextBox}    ${Trx_Duplicate_AccountNumber}
    Press Key    ${Trx_AccountNumber_TextBox}    \\09
    Sleep    2s
    Click Button    ${Button_Save}
    Wait Until Page Contains    ${Trx_DuplicateAccountNoError_Text}    15s    Duplicate Account Number error message not displayed.
    Capture Page Screenshot

Verify valid and non duplicate Account Number
    Clear Element Text    ${Trx_AccountNumber_TextBox}
    Press Key    ${Trx_AccountNumber_TextBox}    \\09
    Input Text    ${Trx_AccountNumber_TextBox}    ${Trx_Valid_AccountNumber}
    Press Key    ${Trx_AccountNumber_TextBox}    \\09
    Sleep    2s
    Click Save Button
    Capture Page Screenshot

Verify numeric format and all zero Account Number error message
    Wait Until Page Contains    ${Trx_Loan Request_Text}    15s    Loan Details screen not displayed.
    Click Edit Button
    Sleep    3s
    Wait Until Page Contains Element    ${Trx_AccountNumber_TextBox}    15s    Account Number field not displayed.
    Clear Element Text    ${Trx_AccountNumber_TextBox}
    Input Text    ${Trx_AccountNumber_TextBox}    ${Trx_InvalidNo_AccountNumber}
    Press Key    ${Trx_AccountNumber_TextBox}    \\09
    Sleep    5s
    Click Button    ${Button_Save}
    Wait Until Page Contains    ${Trx_InvalidNumeric_AccountNumber_Text}    15s    Account Number must be in numeric format error message not displayed.
    Capture Page Screenshot
    Clear Element Text    ${Trx_AccountNumber_TextBox}
    Press Key    ${Trx_AccountNumber_TextBox}    \\09
    Input Text    ${Trx_AccountNumber_TextBox}    ${Trx_AllZero_AccountNumber}
    Press Key    ${Trx_AccountNumber_TextBox}    \\09
    Sleep    5s
    Click Button    ${Button_Save}
    Wait Until Page Contains    ${Trx_AllZero_AccountNumber_Text}    15s    Account Number cannot contain all zeroes error message not displayed.
    Capture Page Screenshot

Verify Company Legal Name (OCIF) and Company Legal Name are not same
    Wait Until Page Contains Element    ${Cus_CompanyLegalName_Text}    15s    Company Legal Name not displayed.
    Clear Element Text    ${Cus_CompanyLegalName_Text}
    ${CompanyLegalName_Diff}    Catenate    ${Company_Name}    TEST
    Input Text    ${Cus_CompanyLegalName_Text}    ${CompanyLegalName_Diff}
    Press Key    ${Cus_CompanyLegalName_Text}    \\09
    Capture Page Screenshot

Verify Company Legal Name (OCIF) and Company Legal Name are same
    Wait Until Page Contains Element    ${Cus_CompanyLegalName_Text}    15s    Company Legal Name not displayed.
    Clear Element Text    ${Cus_CompanyLegalName_Text}
    Input Text    ${Cus_CompanyLegalName_Text}    ${Company_Name}
    Press Key    ${Cus_CompanyLegalName_Text}    \\09
    Capture Page Screenshot

Validate the Booked status on Masterline - Takedown Portlet
    [Documentation]    Validating the status of Booked takedown that is added under Masterline - Takedown Portlet
    Wait Until Page Contains Element    ${Masterline_Takedown_Portlet_Status_Booked}    60s    Pending or Booked Takedown not available

Validate the Pending status on Masterline - Takedown Portlet
    [Documentation]    Validating the status of Pending takedown that is added under Masterline - Takedown Portlet
    Wait Until Page Contains Element    ${Masterline_Takedown_Portlet_Status_Pending}    60s    Pending or Booked Takedown not available

Validate Modify Takedown screen
    Wait Until Page contains Element    ${Masterline_Modify_Takedown_Button}    60s    Modify Takedown button is not available
    click button    ${Masterline_Modify_Takedown_Button}
    Wait Until Page contains    ${Modify_Takedown}    60s    Modify Takedown screen is not displayed

Validate Create Takedown screen
    Select Finance Center Frame
    Wait Until Page contains Element    ${Masterline_Create_Takedown_Button}    60s    Create Takedown button is not available
    click button    ${Masterline_Create_Takedown_Button}
    Wait Until Page contains    ${Create_Takedown}    60s    Loan screen is not displayed for takedown to be created

Validation of Is Masterline Readvancable field
    Wait Until Page Contains Element    ${Masterline_Is Masterline Readvancable}    60s    Is Masterline re-advancable? field is not available in Masterline Summary Portlet

Validation of Minimum Drawdown Amount in ML Summary Portlet
    Wait Until Page Contains Element    ${Masterline_Minimum Drawdown Amount_MLS}    60s    Minimum Drawdown Amount field is not available in Masterline Summary Portlet

Validation of Minimum Drawdown Amount in Term n Str Portlet
    Element Should Not Be Visible    ${Masterline_Minimum Drawdown Amount_TnS}    Minimum Drawdown Amount field is \ available in Term and Structure Portlet

Validation of Authorized Amount
    Wait Until Page Contains Element    ${Masterline_Authorized Amount}    60s    Authorized Amount field is not available
    Element should be Enabled    ${Masterline_Authorized Amount_Editability}

Validation of Outstanding Limit/Balance
    Wait Until Page Contains Element    ${Masterline_Outstanding Limit Balance}    60s    Outstanding Limit\Balance field is not available
    #Element should be Disabled    ${Masterline_Outstanding Limit Balance_Editability}
    ${Bln_Status}    Run Keyword and Return Status    Page Should Not Contain Textfield    ${Masterline_Outstanding Limit Balance_Editability}
    Run Keyword If    ${Bln_Status}    Element Should be Visible    ${Masterline_Outstanding Limit Balance_Editability}

Validation of Available Amount
    Wait Until Page Contains Element    ${Masterline_Available Amount}    60s    Available Amount field is not available
    ${Bln_Status}    Run Keyword and Return Status    Page Should Not Contain Textfield    ${Masterline_Available Amount_Editability}
    Run Keyword If    ${Bln_Status}    Element Should be Visible    ${Masterline_Available Amount_Editability}

Validation of Available Amount LESS takedowns in progress
    Wait Until Page Contains Element    ${Masterline_ Available Amount LESS takedowns in progress}    60s    Available Amount LESS takedowns in progress field is not available
    ${Bln_Status}    Run Keyword and Return Status    Page Should Not Contain Textfield    ${Masterline_ Available Amount LESS takedowns in progress_Editability}
    Run Keyword If    ${Bln_Status}    Element Should be Visible    ${Masterline_ Available Amount LESS takedowns in progress_Editability}

Verify Invalid Acc No Error Message
    [Documentation]    This keyword will validate that the error message "Invalid Account Number" is triggered successfully.
    Wait Until Page Contains    ${Trx_Invalid_AccNo_Text}    30s    "Invalid Account Number." error message is not displayed

Verify Acc No cannot contain all zeroes Error Message
    [Documentation]    This keyword will validate that the error message "Account Number cannot contain all zeroes (i.e. 0000000)" is triggered successfully.
    Wait Until Page Contains    ${Trx_AllZero_AccountNumber_Text}    30s    "Account Number cannot contain all zeroes (i.e. 0000000)." error message is not displayed

Ensure Number of Employees field is blank
    Navigate to Customer tab through Navigation Frame
    Click Edit Button
    ${NoEmpVal}    Get Value    ${Customer_TextBox_Number_of_Employees}
    Run Keyword If    "${NoEmpVal}"<>"${EMPTY}"    Clear Element Text    ${Customer_TextBox_Number_of_Employees}
    Click Save Button

Verify that Bureau Report Generated
    Page Should Contain Element    ${Credit_Bureau_Status_Success}    Bureau Report Not Available/Generated
    Page Should Contain Element    ${Credit_Bureau_ENG_Report}
    Page Should Contain Element    ${Credit_Bureau_FRE_Report}

Verify the users are copied to Teams tab
    Navigate to App Details tab
    Click Edit Button
    Expand Portlet    ${Sales Info Portlet Expand_Element}
    Wait Until Page Contains Element    ${AppDetails_CAM_Text}    10s    CAM field failed to display.
    ${AppDetails_CAM_Name}    Get Value    ${AppDetails_CAM_Text}
    Wait Until Page Contains Element    ${AppDetails_Analyst_Text}    10s    Analyst field failed to display.
    ${AppDetails_Analyst_Name}    Get Value    ${AppDetails_Analyst_Text}
    Wait Until Page Contains Element    ${AppDetails_CreditWriter_Text}    10s    Credit Writer field failed to display.
    ${AppDetails_CreditWriter_Name}    Get Value    ${AppDetails_CreditWriter_Text}
    Wait Until Page Contains Element    ${AppDetails_Funder_Text}    10s    Funder field failed to display.
    ${AppDetails_Funder_Name}    Get Value    ${AppDetails_Funder_Text}
    Wait Until Page Contains Element    ${AppDetails_CSO_Text}    10s    CSO field failed to display.
    ${AppDetails_CSO_Name}    Get Value    ${AppDetails_CSO_Text}
    Click Save Button
    Navigate to Teams tab
    Wait Until Page Contains Element    ${Teams_CAM_RespPrimMem}    10s    CAM Responsibility with Primary Member is not displayed.
    Element Should Contain    ${Teams_CAM_RespPrimMem}    ${AppDetails_CAM_Name}
    Element Should Contain    ${Teams_Analyst_RespPrimMem}    ${AppDetails_Analyst_Name}
    Element Should Contain    ${Teams_CreditWriter_RespPrimMem}    ${AppDetails_CreditWriter_Name}
    Element Should Contain    ${Teams_Funder_RespPrimMem}    ${AppDetails_Funder_Name}
    Element Should Contain    ${Teams_CSO_RespPrimMem}    ${AppDetails_CSO_Name}
    #${TeamsTab_CAM_Name}    Get Text    ${Teams_CAM_RespPrimMem}
    #Wait Until Page Contains Element    ${Teams_Analyst_RespPrimMem}    10s    Analyst Responsibility with Primary Member is not displayed.
    #${TeamsTab_Analyst_Name}    Get Text    ${Teams_Analyst_RespPrimMem}
    #Wait Until Page Contains Element    ${Teams_CreditWriter_RespPrimMem}    10s    Credit Writer Responsibility with Primary Member is not displayed.
    #${TeamsTab_CreditWriter_Name}    Get Text    ${Teams_CreditWriter_RespPrimMem}
    #Wait Until Page Contains Element    ${Teams_Funder_RespPrimMem}    10s    Funder Responsibility with Primary Member is not displayed.
    #${TeamsTab_Funder_Name}    Get Text    ${Teams_Funder_RespPrimMem}
    #Wait Until Page Contains Element    ${Teams_CSO_RespPrimMem}    10s    CSO Responsibility with Primary Member is not displayed.
    #${TeamsTab_CSO_Name}    Get Text    ${Teams_CSO_RespPrimMem}
    #${TeamsTab_CAM_Name_String}    Convert to string    ${TeamsTab_CAM_Name}
    #${TeamsTab_Analyst_Name_String}    Convert to string    ${TeamsTab_Analyst_Name}
    #${TeamsTab_CreditWriter_Name_String}    Convert to string    ${TeamsTab_CreditWriter_Name}
    #${TeamsTab_Funder_Name_String}    Convert to string    ${TeamsTab_Funder_Name}
    #${TeamsTab_CSO_Name_String}    Convert to string    ${TeamsTab_CSO_Name}
    #Should be equal as strings    ${AppDetails_CAM_Name}    ${TeamsTab_CAM_Name_String}    CAM Responsibility with valid Primary Member is not displayed.
    #Should be equal as strings    ${AppDetails_Analyst_Name}    ${TeamsTab_Analyst_Name_String}    Analyst Responsibility with valid Primary Member is not displayed.
    #Should be equal as strings    ${AppDetails_CreditWriter_Name}    ${TeamsTab_CreditWriter_Name_String}    Credit Writer Responsibility with valid Primary Member is not displayed.
    #Should be equal as strings    ${AppDetails_Funder_Name}    ${TeamsTab_Funder_Name_String}    Funder Responsibility with valid Primary Member is not displayed.
    #Should be equal as strings    ${AppDetails_CSO_Name}    ${TeamsTab_CSO_Name_String}    CSO Responsibility with valid Primary Member is not displayed.
    Navigate to Workflow Tab

Verify Application Priority in To Dos tab
    Navigate to Work Center
    Wait Until Page Contains Element    ${Tab_MyDeals}    60s    Work Center screen did not appear
    Navigate to To Do tab
    Get Current Date Info
    Input Start Date in To Do tab    ${Current_Date}
    Click Filter Button
    ${ToDo_Fin_Req_Due}    Catenate    SEPARATOR=    ${ToDo_FinReq_Prefix}    ${Fin_Req_No}    ${ToDo_FinReq_Suffix}    ${ToDo_Due_Img_Suffix}
    ${ToDo_Fin_Req_Purpose}    Catenate    SEPARATOR=    ${ToDo_FinReq_Prefix}    ${Fin_Req_No}    ${ToDo_FinReq_Suffix}    ${ToDo_Purpose_Suffix}
    Page Should Contain Element    ${ToDo_Fin_Req_Due}
    Page Should Contain Element    ${ToDo_Fin_Req_Purpose}

Verifying_Products_App_details
    wait until page contains    ${Product_1_AppDetails}    10s    page does not exists
    wait until page contains    ${Product_2_AppDetails}    10s    page does not exists
    wait until page contains    ${Product_3_AppDetails}    10s    page does not exists

Validating Samu Team Lead field with blank value
    wait until page contains    ${Samu_Team_Lead_Error}    10s    page does not exists

Error message while selecing Non SAMU CAM user in the Search Field
    wait until page contains    ${Error_Non SAMU_CAM_User}    10s    Field should contain Non SAMU CAM

Risk rating information comparison between Customer and Analysis tab
    Run Keyword If    '${cust_MSE_str}'=='${anal_MSE_str}'    log    both values has same value
    Run keyword If    '${cust_model_str}'=='${analysis_model_str}'    log    both values has same value
    Run Keyword If    '${cust_rating_str}'=='${analysis_rating_str}'    Unselect Frame

Risk rating information comparison between Customer and Analysis tab with updated data
    run keyword Unless    '${cust_MSE_str}'=='${anal_MSE_str}'    log    both values has different values
    run keyword Unless    '${cust_model_str}'=='${analysis_model_str}'    log    both values has different values
    Comment    ${date}=    Convert Date    03/02/2017    %m/%d/%Y    %m/%d/%y
    run keyword Unless    '${cust_rating_str}'=='${analysis_rating_str}'    log    both values has different values

Verify Guarantor for FACT Risk Assessment Checkbox(es)
    [Arguments]    ${row_number}    ${is_enabled}    ${is_checked}    # row_number - row in which the checkbox is present | is_enabled - TRUE if expected to be enabled else FALSE | is_checked - TRUE if expected to be checked \ else FALSE
    ${ele_checkbox}=    catenate    SEPARATOR=    ${Analysis_Guarantors_for_FACT_Risk_Assessment_CheckBox_Prefix}    ${row_number}    ']
    Wait Until Page Contains Element    ${ele_checkbox}
    Run keyword if    '${is_enabled}'=='TRUE'    Element Should Be Enabled    ${ele_checkbox}
    Run keyword if    '${is_enabled}'=='FALSE'    Element Should Be Disabled    ${ele_checkbox}
    Run keyword if    '${is_checked}'=='TRUE'    Checkbox Should Be Selected    ${ele_checkbox}
    Run keyword if    '${is_checked}'=='FALSE'    Checkbox Should Not Be Selected    ${ele_checkbox}

Verify Guarantor for Adjudication Checkbox(es)
    [Arguments]    ${row_number}    ${is_enabled}    ${is_checked}    # row_number - row in which the checkbox is present | is_enabled - TRUE if expected to be enabled else FALSE | is_checked - TRUE if expected to be checked \ else FALSE
    ${ele_checkbox}=    catenate    SEPARATOR=    ${Analysis_Guarantor_for_Adjudication_CheckBox_Prefix}    ${row_number}    ']
    Wait Until Page Contains Element    ${ele_checkbox}
    Run keyword if    '${is_enabled}'=='TRUE'    Element Should Be Enabled    ${ele_checkbox}
    Run keyword if    '${is_enabled}'=='FALSE'    Element Should Be Disabled    ${ele_checkbox}
    Run keyword if    '${is_checked}'=='TRUE'    Checkbox Should Be Selected    ${ele_checkbox}
    Run keyword if    '${is_checked}'=='FALSE'    Checkbox Should Not Be Selected    ${ele_checkbox}

Verify Text Field
    [Arguments]    ${Field_Name}    ${Locator_Textfield}
    ${Actual_Field_Name}    Get Text    ${Field_Name}
    ${Expected_Element}    CATENATE    SEPARATOR=    ${Field_Name}    ${Locator_Textfield}
    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Expected_Element}
    Run Keyword if    ${Bln_Status}    Page Should Contain Textfield    ${Expected_Element}    20s    ${Actual_Field_Name} is not a Textfield
    ...    ELSE    Fail    ${Actual_Field_Name} failed to display

Verify Checkbox field
    [Arguments]    ${Field_Name}    ${Locator_Checkbox}
    ${Actual_Field_Name}    Get Text    ${Field_Name}
    ${Expected_Element}    CATENATE    SEPARATOR=    ${Field_Name}    ${Locator_Checkbox}
    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Expected_Element}
    Run Keyword if    ${Bln_Status}    Page Should Contain Checkbox    ${Expected_Element}    20s    ${Actual_Field_Name} is not a Checkbox
    ...    ELSE    Fail    ${Actual_Field_Name} failed to display

Verify Dropdown field
    [Arguments]    ${Field_Name}    ${Locator_Dropdown}
    ${Actual_Field_Name}    Get Text    ${Field_Name}
    ${Expected_Element}    CATENATE    SEPARATOR=    ${Field_Name}    ${Locator_Dropdown}
    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Expected_Element}
    Run Keyword if    ${Bln_Status}    Page Should Contain List    ${Expected_Element}    20s    ${Actual_Field_Name} is not a Listbox
    ...    ELSE    Fail    ${Actual_Field_Name} failed to display

Verify the field is not displayed
    [Arguments]    ${Field_Name}    ${Locator_Textfield}
    ${Expected_Element}    CATENATE    SEPARATOR=    ${Field_Name}    ${Locator_Textfield}
    Element Should Not Be Visible    ${Expected_Element}    Field is displayed but it should not be displayed as per the requirement

Verify Documents are carried forward from Previous Deal to Current Deal
    Run Keyword If    ${Docs_Count_Curr_Deal}==${Docs_Count_Prev_Deal}    Verify Document Information in Previous & Current FRs if No. of Documents are same
    ...    ELSE    Verify Document Information in Previous & Current FRs if No. of Documents are different
    Run Keyword If    ${Uploaded_Docs_Count_Curr_Deal}==${Uploaded_Docs_Count_Prev_Deal}    Verify Document Information in Previous & Current FRs if No. of Uploaded Documents are same
    ...    ELSE    Verify Document Information in Previous & Current FRs if No. of Uploaded Documents are different
    Verify Documents with Released, No Longer Required and Added in Error status are not carried forward to subsequent deal

Verify Display Cancelled Records Checkbox field
    Verify Checkbox field    ${App_Details_Display_Cancelled_Records_Label}    ${App_Details_Display_Cancelled_Records_Checkbox}
    Checkbox Should Not Be Selected    ${App_Details_Display_Cancelled_Records_Checkbox}

Verify Cancelled Transactions are displayed when Display Cancelled Record is checked
    Select Checkbox    ${App_Details_Display_Cancelled_Records_Checkbox}
    Wait Until Element is Visible    ${App_Details_Display_Cancelled_Records_Checkbox}    25s    Page did not refresh
    ${Cancelled_Trx_Count}    Get Matching Xpath Count    ${App_Details_Cancelled_Trx_Xpath}
    Run Keyword If    ${Cancelled_Trx_Count}>0    Comment    Deal Contains ${Cancelled_Trx_Count} Cancelled Transactions
    ...    ELSE    Comment    No Cancelled Transactions are available in this deal

Verify Cancelled Transactions are displayed when Display Cancelled Record is Unchecked
    Unselect Checkbox    ${App_Details_Display_Cancelled_Records_Checkbox}
    Wait Until Element is Visible    ${App_Details_Display_Cancelled_Records_Checkbox}    25s    Page did not refresh
    Xpath Should Match X Times    ${App_Details_Cancelled_Trx_Xpath}    0

Verify Existing Cash Management Relationships field
    Verify Dropdown field    ${App_Details_Existing_Cash_Mgmt_Label}    ${App_Details_Existing_Cash_Mgmt_Dropdown}
    @{Expected_List_Values}    Create List    ${General_Text_Select_Option}    ${General_Text_No}    ${General_Text_Yes}
    @{Actual_List_Values}    Get List Items    ${App_Details_Existing_Cash_Mgmt_Dropdown}
    Lists Should be Equal    ${Expected_List_Values}    ${Actual_List_Values}
    Run Keyword If    "${WizLit_Appl_Type_ENG}"=="Initial Application"    List Selection Should Be    ${App_Details_Existing_Cash_Mgmt_Dropdown}    ${General_Text_Select_Option}

Verify New Cash Management Opportunity field
    Verify Dropdown field    ${App_Details_New_Cash_Mgmt_Label}    ${App_Details_New_Cash_Mgmt_Dropdown}
    @{Expected_List_Values}    Create List    ${General_Text_Select_Option}    ${General_Text_No}    ${General_Text_Yes}
    @{Actual_List_Values}    Get List Items    ${App_Details_New_Cash_Mgmt_Dropdown}
    Lists Should be Equal    ${Expected_List_Values}    ${Actual_List_Values}
    List Selection Should Be    ${App_Details_New_Cash_Mgmt_Dropdown}    ${General_Text_Select_Option}

Verify the error message "Please identify if there is an existing Cash Management relationship"
    Select Existing Cash Mgmt field    ${General_Text_Select_Option}
    Click Button    ${Button_Save}
    Wait Until Page Contains Element    ${App_Details_Existing_Cash_Mgmt_Error_Msg}    25s    Error Message "Please identify if there is an existing Cash Management relationship" is not displayed

Verify the error message "Please identify if there is a new opportunity for Cash Management"
    Select New Cash Mgmt field    ${General_Text_Select_Option}
    Click Button    ${Button_Save}
    Wait Until Page Contains Element    ${App_Details_New_Cash_Mgmt_Error_Msg}    25s    Error Message "Please identify if there is a new opportunity for Cash Management" is not displayed

Verify RE Codes Purpose field
    Verify Dropdown field    ${Loan_Details_Label_RECodes_Purpose}    ${Loan_Details_DropDown_RECodes_Purpose}
    @{Actual_List_Values}    Get List Items    ${Loan_Details_DropDown_RECodes_Purpose}
    @{Expected_List_Values}    Split String    ${Loan_Details_RECodes_Purpose_DropDown_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should Be Enabled    ${Loan_Details_DropDown_RECodes_Purpose}
    Select RE Codes Purpose    ${Loan_Details_RECodes_Purpose}

Verify RE Codes Property Type field
    Verify Dropdown field    ${Loan_Details_Label_RECodes_Property_Type}    ${Loan_Details_DropDown_RECodes_Property_Type}
    @{Actual_List_Values}    Get List Items    ${Loan_Details_DropDown_RECodes_Property_Type}
    @{Expected_List_Values}    Split String    ${Loan_Details_RECodes_Property_Type_DropDown_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should be Enabled    ${Loan_Details_DropDown_RECodes_Property_Type}
    Select RE Codes Property Type    ${Loan_Details_RECodes_Property_Type}

Verify RE Codes Property Status field
    Verify Dropdown field    ${Loan_Details_Label_RECodes_Property_Status}    ${Loan_Details_DropDown_RECodes_Property_Status}
    @{Actual_List_Values}    Get List Items    ${Loan_Details_DropDown_RECodes_Property_Status}
    @{Expected_List_Values}    Split String    ${Loan_Details_RECodes_Property_Status_DropDown_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should be Enabled    ${Loan_Details_DropDown_RECodes_Property_Status}
    Select RE Codes Property Status    ${Loan_Details_RECodes_Property_Status}

Verify RE Codes Property Location field
    Verify Dropdown field    ${Loan_Details_Label_RECodes_Property_Location}    ${Loan_Details_DropDown_RECodes_Property_Location}
    @{Actual_List_Values}    Get List Items    ${Loan_Details_DropDown_RECodes_Property_Location}
    @{Expected_List_Values}    Split String    ${Loan_Details_RECodes_Property_Location_DropDown_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should be Enabled    ${Loan_Details_DropDown_RECodes_Property_Location}
    Select RE Codes Property Location    ${Loan_Details_RECodes_Property_Location}

Verify RE Codes Demographic field
    Verify Dropdown field    ${Loan_Details_Label_RECodes_Demographics}    ${Loan_Details_DropDown_RECodes_Demographics}
    @{Actual_List_Values}    Get List Items    ${Loan_Details_DropDown_RECodes_Demographics}
    @{Expected_List_Values}    Split String    ${Loan_Details_RECodes_Demographics_DropDown_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should be Enabled    ${Loan_Details_DropDown_RECodes_Demographics}
    Select RE Codes Demographic    ${Loan_Details_RECodes_Demographics}

Verify RE Codes Postal /Zip Code field
    Verify Text Field    ${Loan_Details_Label_RECodes_Postal_ZIP_Code}    ${Loan_Details_TextBox_RECodes_Postal_ZIP_Code}
    Element Should be Enabled    ${Loan_Details_TextBox_RECodes_Postal_ZIP_Code}
    Input RE Codes Postal/Zip Code    ${Loan_Details_RECodes_Postal_ZIP_Code}

Verify the field Keep Current Customer Rate
    Verify Checkbox field    ${Loan_Details_Label_KCCR}    ${Loan_Details_Checkbox_KCCR}
    Element Should Be Enabled    ${Loan_Details_Checkbox_KCCR}
    Checkbox Should Be Selected    ${Loan_Details_Checkbox_KCCR}

Verify Current Customer Rate field
    Log    ${Prev_ACR_Value}
    Element Should Be Visible    ${Loan_Details_CCR_Non_Edit}    Current Customer Rate field is not displayed
    Element Should Contain    ${Loan_Details_CCR_Non_Edit}    ${Prev_ACR_Value}

Verify Actual Customer Rate field is not displayed
    Verify the field is not displayed    ${Loan_Details_ACR_NonEdit}    ${EMPTY}

Verify Cost of Funds field is not displayed
    Verify the field is not displayed    ${Loan_Details_Label_Cost_Of_Funds}    ${Loan_Details_TextBox_Cost_Of_Funds}

Verify Fixed Interest Rate field is not displayed
    Verify the field is not displayed    ${Loan_Details_FIR_Non_Edit}    ${EMPTY}

Verify Matrix Spread field is not displayed
    Verify the field is not displayed    ${Loan_Details_Matrix_Spread_Non_Edit}    ${EMPTY}

Verify Spread Discount field is not displayed
    Verify the field is not displayed    ${Loan_Details_Label_Spread_Discount}    ${Loan_Details_TextBox_Spread_Discount}

Verify the field PaymentType
    Verify Dropdown field    ${Loan_Details_Label_Payment_Type}    ${Loan_Details_DropDown_Payment_Type}
    @{Actual_List_Values}    Get List Items    ${Loan_Details_DropDown_Payment_Type}
    @{Expected_List_Values}    Split String    ${Loan_Details_Payment_Type_DropDown_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should be Enabled    ${Loan_Details_DropDown_RECodes_Demographics}
    Select Payment Type    ${Loan_Details_Payment_Type}

Verify the error message Personal and Corporate Guarantees must have a security classification of specific, please amend.
    Wait Until Page Contains Element    ${Tab_Security_Analysis_error_message}    20s    Error message 'Personal and Corporate Guarantees must have a security classification of specific, please amend.' is not displayed

Verify Checkbox field Insurance Required
    Verify Checkbox field    ${Tab_Security_Analysis_Insurance_Required_Label}    ${Tab_Security_Analysis_Insurance_Required_Checkbox}

Verify Checkbox field Insurance Already Provided
    Verify Checkbox field    ${Tab_Security_Analysis_Insurance_Already_Provided_Label}    ${Tab_Security_Analysis_Insurance_Already_Provided_Checkbox}

Verify Dropdown field Currency
    Verify Dropdown field    ${Tab_Security_Analysis_Currency_Label}    ${Tab_Security_Analysis_Currency_Listbox}

Verify Dropdown Field Type of Insurance
    Verify Dropdown field    ${Tab_Security_Analysis_Type of Insurance_Label}    ${Tab_Security_Analysis_Type of Insurance_Listbox}

Verify checkbox field Inactive
    Verify Checkbox field    ${Tab_Security_Analysis_Inactive_Label}    ${Tab_Security_Analysis_Inactive_Checkbox}

Verify dropdown field Security Classification
    Verify Dropdown field    ${Tab_Security_Analysis_Security_Classification_Label}    ${Tab_Security_Analysis_Security_Classification_Checkbox}
    ${Def_Specific}    Get Selected List Label    ${Tab_Security_Analysis_Security_Classification}
    Run Keyword If    "${Def_Specific}" =="Specific"    Log    ${Tab_Security_Analysis_Security_Classification_Label} is Specific by default
    ...    ELSE    Fail    ${Tab_Security_Analysis_Security_Classification_Label} is NOT Specific by default

Verify Checkbox field Security is part of GSA
    Verify Checkbox field    ${Tab_Security_Analysis_Security is part of GSA_Label}    ${Tab_Security_Analysis_Security is part of GSA_Checkbox}

Verify Textfield Security Name
    Verify Text Field    ${Tab_Security_Analysis_Security Name_Label}    ${Tab_Security_Analysis_Security Name_TextField}

Verify Textarea Description
    Element should be Visible    ${Tab_Security_Analysis_Description_Label}    Description field failed to display

Verify Textarea Additional Lienholder Information
    Element should be Visible    ${Tab_Security_Analysis_Additional Lienholder Information_Label}    Additional Lienholder Information field failed to display

Verify Textarea Details of Lending Value Calculation
    Element should be Visible    ${Tab_Security_Analysis_Details of Lending Value Calc_TextField}    Details of Lending Value Calculation field failed to display

Validate the text field between Security Details and Create Security
    ${SD_Desc}    Get Text    ${Trx_Security_Description_TextBox}
    Click on the expand button
    ${SD_Add_Lienholder_info}    Get Text    ${Tab_Security_Analysis_Additional Lienholder Information_TextField}
    ${SD_Details of Len value Calc}    Get Text    ${Tab_Security_Analysis_Details of Lending Value Calc_TextField}
    Should be equal as strings    ${SD_Desc}    ${Trx3_Security_Description}
    Should be equal as strings    ${SD_Add_Lienholder_info}    ${Trx3_Security_Additional_Lienholder_Information}
    Should be equal as strings    ${SD_Details of Len value Calc}    ${Trx3_Details of Lending Value Calc}

Validating fields under the Valuation Portlet
    Wait Until Page Contains Element    ${Valuation_Portlet_Direct_Cap_Approach}    15s    Field Direct Cap Aprroach not found
    Page Should Contain Element    ${Valuation_Portlet_Direct_Cap_Approach}
    Page Should Contain Element    ${Valuation_Portlet_Direct_Cap_Rate}
    Page Should Contain Element    ${Valuation_Portlet_Cost_ Approach_Not_Applicable}
    Page Should Contain Element    ${Valuation_Portlet_Cost_ Approach_Amount}
    Page Should Contain Element    ${Valuation_Portlet_Comparable_Sales_Not_Applicable}
    Page Should Contain Element    ${Valuation_Portlet_Comparable_Sales_Amount}
    Page Should Contain Element    ${Valuation_Portlet_Income_Approach_Not_Applicable}
    Page Should Contain Element    ${Valuation_Portlet_Income_Approach}
    Page Should Contain Element    ${Valuation_Portlet_As_Is Condition_Amount:}
    Page Should Contain Element    ${Valuation_Portlet_Effective}
    Page Should Contain Element    ${Valuation_Portlet_As_Improved_Not_ Applicable}
    Page Should Contain Element    ${Valuation_Portlet_As_Improved}

Validating fields under the Appraisal Report Status Portlet
    Wait Until Page Contains Element    ${Appraisal_Report_Status_Portlet_Submitted}    15s    Field Direct Cap Aprroach not found
    Page Should Contain Element    ${Appraisal_Report_Status_Portlet_Requested_Completion}
    Page Should Contain Element    ${Appraisal_Report_Status_Portlet_Actual_Completion}
    Page Should Contain Element    ${Appraisal_Report_Status_Portlet_Actual_Cost}

Funder - Product level Docs Tab Validation
    ${Docs_Count_Curr_Trx}    Get Matching Xpath Count    ${Select_Checkbox_docs_tab}
    Set Test Variable    ${Docs_Count_Curr_Trx}
    @{CurrTrx_Doc_Info}    Create List
    Set Test Variable    ${CurrTrx_Doc_Info}
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count_Curr_Trx}+1
    \    ${Check}    catenate    SEPARATOR=    ${Select_Checkbox_docs_tab_prefix}    ${Itr}    ${Select_Checkbox_docs_tab_sufix}
    \    Verify Field Editable    ${Check}
    \    Click element    ${Check}
    \    ${Status}    catenate    SEPARATOR=    ${Select_Status_docs_tab_prefix}    ${Itr}    ${Select_Status_docs_tab_sufix}
    \    Verify Field Editable    ${Status}
    \    Select from list by label    ${Status}    ${DocsList_StatusFilter_No Longer_Required}

Verify Assign Work Menu is available in My Tools-> Transactions menu for the user with Reassignment Privilege user role
    Click on My Tools Menu
    Click on My Tools-> Transactions menu
    Element Should Be Visible    ${Menu_Assign_Work}    Assign Work Menu is not available for the user

Verify Assign Work Menu is not available in My Tools-> Transactions menu for CAM
    Click on My Tools Menu
    Click on My Tools-> Transactions menu
    Element Should Not Be Visible    ${Menu_Assign_Work}    Assign Work Menu is available for the user

Verify that Reassign Work Button is Visible
    Element Should Be Visible    ${Button_ReassignWork}    Reassign Work Button is not available
    Element Should Be Enabled    ${Button_ReassignWork}

Verify that Reassign Work Button is not Visible
    Element Should Not Be Visible    ${Button_ReassignWork}    Reassign Work Button is available

Verify Snapshot Generation on Trx Snapshots tab
    [Arguments]    ${Snapshot_Name}    ${Snapshot_Generation_Time}
    Navigate to Trx Snapshots Tab
    Make Selection on Trx Snapshots tab    ${Snapshot_Name}
    Click Get Snapshots Button
    Wait Until Page Contains Element    ${Tab_Snapshots_Compare_Portlet}    30s    "Select Snapshots to Compare" portlet is not displayed.
    Page Should Contain    ${Snapshot_Generation_Time}    30s

Verify documents are copied from Takedown Docs List to FR Docs List
    Search Finance Trx No
    Navigate to Takedown DocsList Tab
    Get Document Information from Takedown Docs List tab    ${Search_Finance_Trx_No}
    Search Request No
    Navigate to Docs List tab
    Get Document Information linked to single transaction in Docs List tab    ${Search_Finance_Trx_No}
    : FOR    ${Index}    IN    @{Takedown_Docs_Info}
    \    List Should Contain Value    ${Docs_Info}    ${Index}

Docs tab validation - Credit Decision & LaserPro exports performed on this transaction Portlets
    Page should not contain    Credit Decision    60s
    Page should not contain    LaserPro exports performed on this transaction    60s

Validation of non Existance of Final Due Diligence - Title Report Portlet
    Page should not contain    ${Final Due Diligence - Title Report_Portlet Text}    Page contains${Final Due Diligence - Title Report_Portlet Text}Portlet

Compare Appraiser field value between Security and Appraiser details tab
    ${Appraiser_App_Det}=    get text    ${Appraisal_Details_Appraisal_Field}
    ${Appraiser_App_Det_str}=    Convert to string    ${Appraiser_App_Det}
    Set Test Variable    ${Appraiser_App_Det_str}
    run keyword if    '${Appraiser_Sec_Det_str}'=='${Appraiser_App_Det_str}'    log    both Fields has same value

Check Editability of the Appraiser field in the Appraiser Details tab
    Page Should Contain Textfield    ${Appraisal_Details_Appraisal_Textbox}

Validate Final Appraised Value field in the Appraisal Details tab
    Page Should Contain Textfield    ${Final_Appraised_Value}

Validate Size and Editability of the fields in the Appraisal Summary portlet of the Appraisal Details tab
    Page Should Contain Textfield    ${Appraisal Details_Address Line 1_Text box}
    ${Address line 1_length}=    Selenium2Library. Get Element Attribute    ${Appraisal Details_Address Line 1_Length_Text box}
    ${Address line 1_length_str}=    Convert to string    ${Address line 1_length}
    Set Test Variable    ${Address line 1_length_str}
    run keyword if    '${Address line 1_length_str}'=='32'    log    Address line 1 textbox length is 32
    Page Should Contain Textfield    ${Appraisal Details_Address Line 2_Text box}
    ${Address line 2_length}=    Selenium2Library. Get Element Attribute    ${Appraisal Details_Address Line 2_Length_Text box}
    ${Address line 2_length_str}=    Convert to string    ${Address line 2_length}
    Set Test Variable    ${Address line 2_length_str}
    run keyword if    '${Address line 2_length_str}'=='32'    log    Address line 2 textbox length is 32
    Page Should Contain Element    ${Appraisal Details_City_Text box}
    Comment    ${City_length}=    Selenium2Library. Get Element Attribute    ${Appraisal Details_City_Length_Text box}
    Comment    ${City_length_str}=    Convert to string    ${City_length}
    Comment    Set Test Variable    ${City_length_str}
    Input Text    ${Appraisal Details_City_Text box}    ${Appraiser Details_City_Textbox_Value}
    Comment    run keyword if    '${City_length_str}'=='32'    log    City textbox length is 32
    Page Should Contain Textfield    ${Appraisal Details_Phone_Text box}
    ${Phone_length}=    Selenium2Library. Get Element Attribute    ${Appraisal Details_Phone_Length_Text box}
    ${Phone_length_str}=    Convert to string    ${Phone_length}
    Set Test Variable    ${Phone_length_str}
    run keyword if    '${Phone_length_str}'=='32'    log    Phone textbox length is 32
    Page Should Contain Textfield    ${Appraisal Details_Fax_Text box}
    ${Fax_length}=    Selenium2Library. Get Element Attribute    ${Appraisal Details_Fax_Length_Text box}
    ${Fax_length_str}=    Convert to string    ${Fax_length}
    Set Test Variable    ${Fax_length_str}
    run keyword if    '${Fax_length_str}'=='32'    log    Fax textbox length is 32
    Page Should Contain Element    ${Appraisal Details_City_Text box}
    Page Should Contain Element    ${Appraisal Details_Province_Dropdown}

Validate Address Line1 below Appraiser field in the Appraisal Details tab
    Page Should Contain Element    ${ Appraisal Details_Address Line 1_Below_Appraiser_Field}    loglevel=Address line1 field under Appraiser

Validate Address Line 2 between Address line 1 and City field in the Appraisal Details tab
    Page Should Contain Element    ${ Appraisal Details_Address Line 2_Below_Address Line 1_Field}
    Page Should Contain Element    ${ Appraisal Details_City_Below_Address Line 2_Field}

Validate City between Address Line 2 & Province fields in Appraisal Details tab
    Page Should Contain Element    ${Appraisal Details_City_Below_Address Line 2_Field}
    Page Should Contain Element    ${Appraisal Details_Province_Below_City_Field}

Validate Province between City and Phone Field in the Appraisal Details tab
    Page Should Contain Element    ${Appraisal Details_Province_Below_City_Field}
    Page Should Contain Element    ${Appraisal Details_Phone_Below_Province_Field}

Validate Phone between Province & Fax Field and Fax is below Phone Field in the Appraisal Details tab
    Page Should Contain Element    ${Appraisal Details_Fax_Below_Phone_Field}
    Page Should Contain Element    ${Appraisal Details_Phone_Below_Province_Field}

Verify Recipient / Beneficiary field
    Verify Text Field    ${Funds_Label_RecipientBeneficiary}    ${Funds_TextBox_RecipientBeneficiary}
    Element Should be Enabled    ${Funds_TextBox_RecipientBeneficiary}

Verify Product at Other Bank field
    Verify Text Field    ${Funds_Label_ProductOtherBank}    ${Funds_TextBox_ProductOtherBank}
    Element Should be Enabled    ${Funds_TextBox_ProductOtherBank}

Verify Loan Proceeds Amount field
    Verify Text Field    ${Funds_Label_LoanProceedsAmount}    ${Funds_TextBox_LoanProceedsAmount}
    Element Should be Enabled    ${Funds_TextBox_LoanProceedsAmount}

Verify Loan Proceeds Currency field
    Verify Dropdown field    ${Funds_Label_LoanProceedsCurrency}    ${Funds_Dropdown_LoanProceedsCurrency}
    @{Actual_List_Values}    Get List Items    ${Funds_Dropdown_LoanProceedsCurrency}
    @{Expected_List_Values}    Split String    ${Funds_Dropdown_LoanProceedsCurrency_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should Be Enabled    ${Funds_Dropdown_LoanProceedsCurrency}

Verify that screen is redirected to Customer Wizard screen
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Customer_Customer_Wizard_GrpHeader}

Verify that Multiple Results are returned relavant to text given in Company Name field
    Select Search Result Frame within Finance Center Frame
    ${Element_Expected}    Catenate    SEPARATOR=    ${Search_Result_Name_Link_Prefix}    ${Company_Name_Multiple_Results}    ${Search_Result_Name_Link_Suffix}
    Wait Until Page Contains Element    ${Element_Expected}    50s    Search did not return any result in Saerch Result screen
    ${Result_Count}    Get Matching Xpath Count    ${Element_Expected}
    Should be True    ${Result_Count}>>1    Result Contains Multiple results

Verify Editability of fields in the Condition Screen
    Wait until page contains element    ${Condition_Condition_Label}    30s    Condition field is not Displayed
    Verify Field Editable    ${Condition_Condition_Dropdown}
    Verify Dropdown field    ${Condition_Condition_Label}    ${Condition_Condition_Dropdown}
    Verify Field Editable    ${Condition_Description_Textbox}
    Verify Field Editable    ${Condition_Responsibility_Dropdown}
    Verify Dropdown field    ${Condition_Responsibility_Label}    ${Condition_Responsibility_Dropdown}
    Verify Field Editable    ${Condition_Cleared By_Dropdown}
    Verify Dropdown field    ${Condition_Cleared By_Label}    ${Condition_Cleared By_Dropdown}
    Verify Field Editable    ${Condition_Stage to be cleared by_Dropdown}
    Verify Dropdown field    ${Condition_Stage to be cleared by_Label}    ${Condition_Stage to be cleared by_Dropdown}
    Verify Field Editable    ${Condition_Applies To_Textbox}
    Verify Field Editable    ${Condition_Condition Status_Dropdown}
    Verify Dropdown field    ${Condition_Condition Status_Label}    ${Condition_Condition Status_Dropdown}
    Verify Field Editable    ${Condition_Condition Comment_TextArea}
    Page Should Not Contain Textfield    ${Condition_Created By_Value}

Validation of Status and Custom Document Clauses in Custom Docs tab
    Page Should Not Contain Element    ${CustomDocs_Status_Field}    Status field is available in Custom Docs tab
    Page Should Not Contain Element    ${CustomDocs_Customdocumentclauses_Portlet}    Custom document clauses portlet \ is available in Custom Docs tab

Validation of Status and Required in Document/Item Details
    Page Should Not Contain Element    ${DocItemDetails_Status_Field}    Status field is available in Custom Docs tab
    Page Should Not Contain Element    ${DocItemDetails_Required_Portlet}    Custom document clauses portlet \ is available in Custom Docs tab

Validation of fields in Engg Report Details Tab
    Page Should Contain Element    ${EnngRptDetails_Engineering_Company_Label}    Engineering Company is not available in Custom Docs tab
    Page Should Contain Element    ${EnngRptDetails_DateofEngineeringReport_Label}    Date of Engineering Report is not available in Custom Docs tab
    Page Should Contain Element    ${EnngRptDetails_GeneralComments_Label}    General Comments is not available in Custom Docs tab
    Page Should Contain Element    ${EnngRptDetails_VendorLocation_Label}    Vendor Location is not available in Custom Docs tab

Validate Supplier search screen for Outside Solicitor/Notary
    Unselect Frame
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Verify Dropdown field for Supplier Type Outside Solicitor/Notary
    Verify the Text Field Supplier Number
    Verify the Text Field Supplier Name
    Verify Dropdown field Province/State
    Verify text field City - Supplier Screen
    Close Window
    Select Window    ${Window_ComC_Title_ENG}
    Select Frame    ${Frame_Finance_Center}
    Click cancel button

Validate Supplier search screen for Environmental Company
    Unselect Frame
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Verify Dropdown field for Supplier Type Environmental Company
    Verify the Text Field Supplier Number
    Verify the Text Field Supplier Name
    Verify Dropdown field Province/State
    Verify text field City - Supplier Screen
    Close Window
    Select Window    ${Window_ComC_Title_ENG}
    Select Frame    ${Frame_Finance_Center}
    Click cancel button

Verify Dropdown field for Supplier Type Environmental Company
    Verify dropdown field    ${Supplier_Type_Dropdown_Name}    ${Supplier_Type_Dropdown_Field}
    ${Expected_Element}    CATENATE    SEPARATOR=    ${Supplier_Type_Dropdown_Name}    ${Supplier_Type_Dropdown_Field}
    ${Actual_Value}    Get value    ${Expected_Element}
    run keyword if    '${Actual_Value}'!='${Supplier_Type_Dropdown_Field_Value}'    Fail    Selected option is not Environmental Company

Verify text field City - Supplier Screen
    Verify text field    ${City_Field_Name}    ${City_Text_field}
    ${Expected_Element}    CATENATE    SEPARATOR=    ${City_Field_Name}    ${City_Text_field}
    ${Actual_Value}    Get value    ${Expected_Element}
    run keyword if    '${Actual_Value}'!='${EMPTY}'    Fail    Default value is not blank

Verify the text field Supplier Number
    Verify text field    ${Supplier_Number_Text_Field_Name}    ${Supplier_Number_Text_Field}

Verify the Text field Supplier Name
    Verify text field    ${Supplier_Name_Field_Name}    ${Supplier_Name_Text_Field}

Verify Dropdown Field Province/State
    Verify Dropdown field    ${Province/State_Field_Name}    ${Province/State_Dropdown}

Verify Dropdown field for Supplier Type Outside Solicitor/Notary
    Verify dropdown field    ${Supplier_Type_Dropdown_Name}    ${Supplier_Type_Dropdown_Field}
    ${Expected_Element}    CATENATE    SEPARATOR=    ${Supplier_Type_Dropdown_Name}    ${Supplier_Type_Dropdown_Field}
    ${Actual_Value}    Get value    ${Expected_Element}
    run keyword if    '${Actual_Value}'!='${Supplier_Type_Dropdown_Field_Value}'    Fail    Selected option is not Outside Solicitor/Notary

Verify Custom Docs_Screen fields
    [Arguments]    ${DocType_DropDown_Value}
    Wait Until Page Contains Element    ${CustomDocs_Document Type_Element}    120s
    Click element    ${CustomDocs_Document Type_Element}
    Select From List By Label    ${CustomDocs_Document Type_Element}    ${DocType_DropDown_Value}
    Page Should Not Contain TextField    ${CustomDocs_Status_Field}
    Page Should Not Contain TextField    ${CustomDocs_Customdocumentclauses_Portlet}
    Capture Page Screenshot
    click element    ${Button_Cancel}

Validate Error message while entering invalid City as a search criteria for the Environmental Company Supplier Type
    Unselect Frame
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    input text    ${Search_Supplier_City_Textbox}    ${Search_Supplier_City_Value}
    Click Button    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    wait until page contains    ${Error_Non SAMU_CAM_User}    10s    Invalid City

Verify the status of the Workflow is Request Approved
    Verify the current status of workflow    ${Request_Approved_Text}

Validation of Status field in Upload Document tab
    Wait Until Page Contains Element    ${Tabs_UploadDocument}    20s    Upload Document is not available
    Page Should Not Contain Element    ${UploadDocument_Status_Field}    Status field is available in Upload Document tab

Validation of fields in Engg Report Details_Status Portlet
    Page Should Contain Element    ${EnngRptDetails_Submitted_Label}
    Page Should Contain Element    ${EnngRptDetails_Requested completion_Label}
    Page Should Contain Element    ${EnngRptDetails_Actual Completion}
    Page Should Contain Element    ${EnngRptDetails_Actual Cost_Label}

Validating fields under Apprisal report Valuation portlet
    Wait Until Page Contains Element    ${Valuation_Portlet_Direct_Cap_Approach}    15s    Field Direct Cap Aprroach not found
    Page Should Contain Element    ${Valuation_Portlet_Direct_Cap_Rate}
    Page Should Contain Element    ${Valuation_Portlet_Cost_ Approach_Not_Applicable}
    Page Should Contain Element    ${Valuation_Portlet_Cost_ Approach_Amount}
    Page Should Contain Element    ${Valuation_Portlet_Comparable_Sales_Not_Applicable}
    Page Should Contain Element    ${Valuation_Portlet_Comparable_Sales_Amount}
    Page Should Contain Element    ${Valuation_Portlet_Income_Approach_Not_Applicable}
    Page Should Contain Element    ${Valuation_Portlet_Income_Approach}
    Page Should Contain Element    ${Valuation_Portlet_As_Is Condition_Amount:}
    Page Should Contain Element    ${Valuation_Portlet_Effective}
    Page Should Contain Element    ${Valuation_Portlet_As_Improved_Not_ Applicable}
    Page Should Contain Element    ${Valuation_Portlet_As_Improved}

Validation of fields under Due Diligence -Title Report Portlet
    Wait Until Page Contains Element    ${Final Due Diligence_Title Report_Portlet_ Ownership Type}    120s    Page doesn't contain Ownership Type
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Borrower Ownership Interest}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Title Insurance held}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Insured Party}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Policy Amount}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Property Interest Insured}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Prelim. Title Opin/Comm. Obtained}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_Date of Title Search}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Title Company}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Title Search Completed By}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_Title Commitments (Comments)}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Solicitor /Notary Comments obtained}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_Solicitor/Notary Comments}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_Lien Position}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Reinsurance Company}
    Page Should Contain Element    ${Final Due Diligence_Title Report_Portlet_ Reinsurance Amount}

Filter with supplier name in the search screen
    Unselect Frame
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    input text    ${Search_Supplier_Name_Textbox}    ${Search_Supplier_Name_Value}
    Click Button    ${Search_Btn_Search}
    Clear Element Text    ${Search_Supplier_Name_Textbox}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Name_Rows_Count}    Get Matching Xpath Count    ${Search_Supplier_Name_Count}
    ${Name_Value}=    Catenate    SEPARATOR=    ${Search_Supplier_Name_Prefix}    ${Search_Supplier_Name_Value}    ${Search_Supplier_Name_Suffix}
    Xpath Should Match X Times    ${Name_Value}    ${Name_Rows_Count}

Filter with supplier Number in supplier search screen
    Unselect Frame
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    input text    ${Search_Supplier_Number_Textbox}    ${Search_Supplier_Number_Value}
    Click Button    ${Search_Btn_Search}
    Clear Element Text    ${Search_Supplier_Number_Textbox}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Number_Rows_Count}    Get Matching Xpath Count    ${Search_Supplier_Number_Count}
    ${Number_Value}=    Catenate    SEPARATOR=    ${Search_Supplier_Number_Prefix}    ${Search_Supplier_Number_Value}    ${Search_Supplier_Number_Suffix}
    Xpath Should Match X Times    ${Number_Value}    ${Number_Rows_Count}

Filter with province/state in the search screen
    Unselect Frame
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Select From List By Value    ${Search_Supplier_State_DropDown}    ${Search_Supplier_State_Value}
    Click Button    ${Search_Btn_Search}
    Select From List By Label    ${Search_Supplier_State_DropDown}    ${General_Text_Select_Option}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Province_Rows_Count}    Get Matching Xpath Count    ${Search_Supplier_Province_Count}
    ${Province_Value}=    Catenate    SEPARATOR=    ${Search_Supplier_State_Prefix}    ${Search_Supplier_State_Value}    ${Search_Supplier_State_Suffix}
    Xpath Should Match X Times    ${Province_Value}    ${Province_Rows_Count}

Add Required Documents in FR Docs List tab
    [Arguments]    ${Documents}    ${DocStatus}
    Click Edit Button
    @{Req_Docs}    Split String    ${Documents}    |
    ${List_Count}    Get Length    ${Req_Docs}
    : FOR    ${INDEX}    IN    @{Req_Docs}
    \    Log    ${INDEX}
    \    ${List_Index}    Get Index From List    ${Req_Docs}    ${INDEX}
    \    ${Doc_Index}    Evaluate    ${List_Index}+1
    \    Click Add Line Button
    \    Wait Until Page Contains Element    ${DocsList_Document_Title_Empty_TextBox}    10s    "Document Entry is not available"
    \    Click Element    ${DocsList_Empty_DocSearchLink}
    \    Search for New Documents    ${INDEX}
    Update Document Status    ${DocStatus}
    Apply Transactions to Documents
    Select Programs    1
    Click Save Button

Verify Final Decision tab in Deals tab is blank
    ${Fin_Req_No_Count}    Get Matching Xpath Count    ${Deals_FinReq_Column}
    ${Actual_Fin_Req_Count}    Evaluate    ${Fin_Req_No_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Fin_Req_Count}
    \    ${Fin_Req}    Get Text    ${Deals_FinReq_Column_Xpath}[${Itr}]
    \    ${Fin_Req}    Strip String    ${Fin_Req}
    \    ${Fin_Req_Link}    Catenate    SEPARATOR=    ${Deals_FinReq_Column_Xpath}    [${Itr}]    ${Deals_Fin_Req_Suffix_Link}
    \    ${Fin_Req_Link_Status}    Run Keyword and Return Status    Element Should be Visible    ${Fin_Req_Link}
    \    Run Keyword If    ${Itr}<>1    Exit For Loop If    ${Fin_Req_Link_Status}
    \    ${Final_Date}    Get Final Decision Date    ${Itr}
    \    Should be True    "${Final_Date}"=="${EMPTY}"    Final Decision Date is not blank

Verify Final Decision tab in Deals tab is displayed with Notify FACT date
    ${Fin_Req_No_Count}    Get Matching Xpath Count    ${Deals_FinReq_Column}
    ${Actual_Fin_Req_Count}    Evaluate    ${Fin_Req_No_Count}+1
    Log    ${Actual_Date}
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Fin_Req_Count}
    \    ${Fin_Req}    Get Text    ${Deals_FinReq_Column_Xpath}[${Itr}]
    \    ${Fin_Req}    Strip String    ${Fin_Req}
    \    ${Fin_Req_Link}    Catenate    SEPARATOR=    ${Deals_FinReq_Column_Xpath}    [${Itr}]    ${Deals_Fin_Req_Suffix_Link}
    \    ${Fin_Req_Link_Status}    Run Keyword and Return Status    Element Should be Visible    ${Fin_Req_Link}
    \    Run Keyword If    ${Itr}<>1    Exit For Loop If    ${Fin_Req_Link_Status}
    \    ${Final_Date}    Get Final Decision Date    ${Itr}
    \    Continue For Loop If    "${Itr}"=="1" and "${Final_Date}"=="${EMPTY}"
    \    Should Be True    "${Final_Date}"=="${Actual_Date}"    Final Decision Date is displayed with incorrect value

Validate Environment Summary Portlet
    Click Edit Button
    Wait until page contains Element    ${Common_TopRight_Save_Button}
    Page should contain Element    ${Environmental_Report_Details_Environmental Questionnaire Completed}
    Page should contain Element    ${Environmental_Report_Details_Environmental Review Level}
    Verify field editable    ${Environmental_Report_Details_Environmental company approved/unapproved?}
    Select from list by label    ${Environmental_Report_Details_Environmental company approved/unapproved?}    ${Environmental_Report_Details_Environmental company approved/unapproved?_value1}
    Click Search icon of the Environmental Company field in the Environmental Report Details Screen
    Filter with supplier name in the search screen
    Close window
    Select Window    ${Window_ComC_Title_ENG}
    Select Frame    ${Frame_Finance_Center}
    Page should not contain Element    ${Environmental_Report_Details_Addressline1}
    Page should not contain Element    ${Environmental_Report_Details_City}
    Page should not contain Element    ${Environmental_Report_Details_State/province}
    Page should not contain Element    ${Environmental_Report_Details_phone}
    Page should not contain Element    ${Environmental_Report_Details_Ext}
    Page should not contain Element    ${Environmental_Report_Details_Fax}
    Select from list by label    ${Environmental_Report_Details_Environmental company approved/unapproved?}    ${Environmental_Report_Details_Environmental company approved/unapproved?_value2}
    Wait until page contains Element    ${Environmental_Report_Details_Environmental company}
    Verify field editable    ${Environmental_Report_Details_Environmental company}
    Verify field editable    ${Environmental_Report_Details_Addressline1}
    Verify field editable    ${Environmental_Report_Details_City}
    Verify field editable    ${Environmental_Report_Details_State/province}
    Verify field editable    ${Environmental_Report_Details_phone}
    Verify field editable    ${Environmental_Report_Details_Ext}
    Verify field editable    ${Environmental_Report_Details_Fax}
    Page should contain Element    ${Environmental_Report_Details_date}
    Page should contain Element    ${Environmental_Report_Details_comments}
    Click save and close button

Validation of non Existance of Final Due Diligence - Environmental Report Portlet
    Page should not contain    ${Final Due Diligence - Environmental Report_Portlet Text}    Page contains${Final Due Diligence - Environmental Report_Portlet Text}Portlet

Validation of Analysis Portlet in the FR_Docs tab
    Page Should Not Contain Element    ${FRDocsTab_AnalysisPortlet}

Verifying fields under Report Source/Company and Overview portlet in the \ Final Due Diligence-Other Report screen
    Wait Until Page Contains Element    ${Other Report Details_Report Source/Company_Label}
    Page Should Contain Element    ${Other Report Details_Report Source/Company_Label}
    Page Should Contain Element    ${Other Report Details_Address Line 1_Label}
    Page Should Contain Element    ${Other Report Details_Address Line 2_Label}
    Page Should Contain Element    ${Other Report Details_City_Label}
    Page Should Contain Element    ${Other Report Details_State_Label}
    Page Should Contain Element    ${Other Report Details_Phone_Label}
    Page Should Contain Element    ${Other Report Details_Fax_Label}
    Page Should Contain Element    ${Other Report Details_Report Date_Label}
    Page Should Contain Element    ${Other Report Details_Comments_Label}
    Page Should Contain Element    ${Other Report Details_Report Type_Label}

Verify the size and edit Description Field in Custom Docs Tab
    Wait Until Page Contains Element    ${CustomDocs_Document Type_Element}    60s
    Select From List By Label    ${CustomDocs_Document Type_Element}    ${Docs_Custom Docs_DocType_Finance Request level Document}
    Wait Until Page Contains Element    ${CustomDocs_Document Type_Element}    20s
    Page Should Contain Element    ${CustomDocs_Description_Element}
    Input Text    ${CustomDocs_Description_Element}    ${Description of Use}
    ${value}    get value    ${CustomDocs_Description_Element}
    ${length}    get length    ${value}
    ${Description_length_str}=    Convert to string    ${length}
    Set Test Variable    ${Description_length_str}
    run keyword if    '${Description_length_str}'<'1025'    FAIL    Description textbox length is not greater than 1024

Validate Discripton field in Custom Docs Tab through Details Link
    wait until page contains element    ${CustomDocs_Description_Element}
    ${value}    get value    ${CustomDocs_Description_Element}
    ${value_str}    Convert to string    ${value}
    ${length}    get length    ${value_str}
    ${Description_length_str}=    Convert to string    ${length}
    Set Test Variable    ${Description_length_str}
    run keyword if    '${Description_length_str}'!='1024'    FAIL    Description textbox length is not greater than 1024
    click edit button
    wait until page contains element    ${Common_TopRight_Save_Button}
    input text    ${CustomDocs_Description_Element}    ${Description of Use}
    ${value}    get value    ${CustomDocs_Description_Element}
    ${value_str}    Convert to string    ${value}
    ${length}    get length    ${value_str}
    log    ${length}
    click save button
    ${value}    get value    ${CustomDocs_Description_Element}
    ${value_str}    Convert to string    ${value}
    ${length}    get length    ${value_str}
    ${Description_length_str}=    Convert to string    ${length}
    Set Test Variable    ${Description_length_str}
    run keyword if    '${Description_length_str}'!='1024'    FAIL    Description textbox length is not greater than 1024

Validate Discripton field in Document/Item Details Tab through Details Link
    wait until page contains element    ${CustomDocs_Description_Element}
    ${value}    get value    ${CustomDocs_Description_Element}
    ${value_str}    Convert to string    ${value}
    ${length}    get length    ${value_str}
    ${Description_length_str}=    Convert to string    ${length}
    Set Test Variable    ${Description_length_str}
    run keyword if    '${Description_length_str}'!='1024'    FAIL    Description textbox length is not greater than 1024
    click edit button
    wait until page contains element    ${Common_TopRight_Save_Button}
    input text    ${CustomDocs_Description_Element}    ${Description of Use}
    ${value}    get value    ${CustomDocs_Description_Element}
    ${value_str}    Convert to string    ${value}
    ${length}    get length    ${value_str}
    log    ${length}
    click save button
    ${value}    get value    ${CustomDocs_Description_Element}
    ${value_str}    Convert to string    ${value}
    ${length}    get length    ${value_str}
    ${Description_length_str}=    Convert to string    ${length}
    Set Test Variable    ${Description_length_str}
    run keyword if    '${Description_length_str}'!='1024'    FAIL    Description textbox length is not greater than 1024

Validating fields under the Other Report Status Portlet
    Wait Until Page Contains Element    ${Appraisal_Report_Status_Portlet_Submitted}    15s    Field Direct Cap Aprroach not found
    Page Should Contain Element    ${Appraisal_Report_Status_Portlet_Requested_Completion}
    Page Should Contain Element    ${Appraisal_Report_Status_Portlet_Actual_Completion}
    Page Should Contain Element    ${Appraisal_Report_Status_Portlet_Actual_Cost}

Verify the value of Status field in FR Docs Tab - Req Internal prep or Req External Prep
    Wait until page contains Element    ${Common_Help_Btn}
    ${Docs_Count_Curr_Trx}    Get Matching Xpath Count    ${Select_Checkbox_docs_tab}
    Set Test Variable    ${Docs_Count_Curr_Trx}
    @{Curr_Doc_Info}    Create List    REQ_INT_PREAPARED    REQ_EXT_PREAPARED
    Set Test Variable    ${Curr_Doc_Info}
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count_Curr_Trx}+1
    \    ${Status}    catenate    SEPARATOR=    ${Select_Status_docs_tab_prefix}    ${Itr}    ${Select_Status_docs_tab_sufix}
    \    Verify Field Editable    ${Status}
    \    ${Status value}    get value    ${Status}
    \    ${Status value str}    convert to string    ${Status value}
    \    List should contain value    ${Curr_Doc_Info}    ${Status value str}

Validate the Custom Document Details portlet in Custom Docs Tab
    Wait until page contains element    ${CustomDocs_LastUpdatedOn}
    page should contain element    ${CustomDocs_LastUpdatedOn}
    page should contain element    ${CustomDocs_LastGeneratedOn}
    page should contain element    ${CustomDocs_DescriptionFieldName}
    page should contain element    ${CustomDocs_CustomDocumentName}

Verify that No results are returned
    Select Search Result Frame within Finance Center Frame
    Wait Until Page Contains Element    ${Search_Result_NoResult_Text}    50s    Search Returned Results
    Element Should Not be Visible    ${Search_Result_Link}
    Select Search Panel Frame within Finance Center Frame

Verify that Inactivated Date is set to Current Date
    ${Inactivated_Date}    Get Inactivated Date
    ${Current_Date}    Get Current Date as String
    Should be Equal    ${Inactivated_Date}    ${Current_Date}

Verify that Inactivated Date is set to Blank
    ${Inactivated_Date}    Get Inactivated Date
    Should be Equal    ${Inactivated_Date}    ${EMPTY}

Verify Customer tab is saved when Emp Since in Yrs > 3
    Click Edit Button
    Input Employment Since (Years)    ${Customer_Emp_Since_Yrs_Greater_Than_3}
    Click Save Button

Verify the Error Msgs in Customer tab when Emp Since in Yrs < 3
    Click Edit Button
    Input Employment Since (Years)    ${Customer_Emp_Since_Yrs_Lesser_Than_3}
    Click Save Button and Expect Error
    Verify the error msg "Enter Prior Employer Name"
    Verify the error msg "Enter Prior Employer Address"

Verify the error msg "Enter Prior Employer Name"
    Wait Until Element is Visible    ${Customer_Prior_Employer_Name_Error}

Verify the error msg "Enter Prior Employer Address"
    Wait Until Element is Visible    ${Customer_Prior_Employer_Address_Error}

Verify the changes to the field is saved successfully
    [Arguments]    ${Field_Name}    ${Field_Value}
    ${Field_Locator}    Catenate    SEPARATOR=    ${CommonField_Non_Edit_Value_Prefix}    ${Field Name}    ${CommonField_Non_Edit_Value_Suffix}
    ${Value}    Get Text    ${Field_Locator}
    ${Value}    Strip String    ${Value}
    Should Be Equal    ${Value}    ${Field_Value}

Verify the changes to Specialized Financing is saved successfully
    Verify the changes to the field is saved successfully    Specialized Financing    ${Customer_Specialized_Financing}

Verify the changes to Jurisdiction of Registration is saved successfully
    Verify the changes to the field is saved successfully    Jurisdiction of Registration    ${Customer_Jurisdiction_of_Registration}

Verify the changes to Number of Signatories is saved successfully
    Verify the changes to the field is saved successfully    Number of Signatories Required    ${Customer_Number_of_Signatories}

Verify the changes to New Business Expiry Date is saved successfully
    Verify the changes to the field is saved successfully    New Business Expiry Date    ${Customer_New_Business_Expiry_Date}

Verify the changes to Environment Risk Indicator is saved successfully
    Verify the changes to the field is saved successfully    * Environment Risk Indicator (ERI)    ${Customer_ERI}

Verify the changes to Fiscal Year End is saved successfully
    Verify the changes to the field is saved successfully    Fiscal Year End    ${Customer_Fiscal_Year_End}

Verify the changes to Industry/Franchise Code is saved successfully
    Verify the changes to the field is saved successfully    Industry/Franchise Name    ${Customer_Industry_Franchise_Name}

Verify the changes to Life Cycle is saved successfully
    Verify the changes to the field is saved successfully    Life Cycle    ${Customer_Life_Cycle}

Verify the changes to SIC Code is saved successfully
    Verify the changes to the field is saved successfully    SIC Code    ${Customer_SIC_Code}

Verify the changes to Public Sector Entity(PSE) is saved successfully
    Verify the changes to the field is saved successfully    Public Sector Entity (PSE)    ${Customer_PSE}

Verify the changes to Restructured is saved successfully
    Verify the changes to the field is saved successfully    Restructured    ${Customer_Restuctured}

Verify the Edit,Help,Close and Security Documentation Manual buttons in the Takedown Docs List tab
    page should contain element    ${Button_Edit}
    page should contain element    ${Button_Back}
    page should contain element    ${Button_Help}
    page should contain element    ${Button_Security_Doc_Manual}

Verify Portlets in the Takedown Docs list tab
    page should contain element    ${TakedownDocsList_Actions_Portlet}
    page should contain element    ${TakedownDocsList_Filters - Takedown Documents list_Portlet}
    page should contain element    ${TakedownDocsList_Takedown Document List - Takedown_Portlet}

Verify Save,Help,Cancel and Security Documentation Manual buttons in the Takedown Docs List tab
    page should contain element    ${Button_Save}
    page should contain element    ${Button_Cancel}
    page should contain element    ${Common_Help_Btn}
    page should contain element    ${Button_Security_Doc_Manual}

Verify buttons under the Actions Portlet in the Takedown Docs list tab
    page should contain element    ${TakedownDocsList_Update Status For Selected Docs_Button}
    page should contain element    ${TakedownDocsList_Select All_Button}
    page should contain element    ${TakedownDocsList_Delete Selected Docs_Button}
    page should contain element    ${TakedownDocsList_Clear Select_Button}

Verify buttons under the Filters - Takedown Documents list portlet in Takedown Docs List tab
    page should contain element    ${TakedownDocsList_Filter_Button}
    page should contain element    ${TakedownDocsList_Clear_Button}

Verify selected checkbox status under Takedown Document List - Takedown[] portlet in the Takedown Docs List tab
    Wait until page contains Element    ${Common_Help_Btn}
    ${Docs_Count_Curr_Trx}    Get Matching Xpath Count    ${TakedownDocsList_Takedown Document List - Takedown_portlet_Select_Checkbox}
    Set Test Variable    ${Docs_Count_Curr_Trx}
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count_Curr_Trx}+1
    \    Checkbox Should Be Selected    ${TakedownDocsList_Takedown Document List - Takedown_portlet_Select_Checkbox}

Verify the buttons under Takedown Document List - Takedown[] in the Takedown Docs List tab
    page should contain element    ${TakedownDocsList_Addline_Button}
    page should contain element    ${TakedownDocsList_Search From Document List_Button}

Verify De-selected checkbox status under Takedown Document List - Takedown[] portlet in the Takedown Docs List tab
    Wait until page contains Element    ${Common_Help_Btn}
    ${Docs_Count_Curr_Trx}    Get Matching Xpath Count    ${TakedownDocsList_Takedown Document List - Takedown_portlet_Select_Checkbox}
    Set Test Variable    ${Docs_Count_Curr_Trx}
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count_Curr_Trx}+1
    \    Checkbox Should Not Be Selected    ${TakedownDocsList_Takedown Document List - Takedown_portlet_Select_Checkbox}

Verify Fields position under the Takedown Document List - Takedown[] portlet in Takedown Docs list tab
    page should contain element    ${TakedownDocsList_Document Title_Next to_Select_Field}    #Document title is next to Select
    page should contain element    ${TakedownDocsList_Status_Next to_Document Title_Field}
    page should contain element    ${TakedownDocsList_Comments_Next to_Status_Field}
    page should contain element    ${TakedownDocsList_View Edit_Next to_Comments_Field}
    page should contain element    ${TakedownDocsList_To Be Obtained_Next to_Comments_Field}
    page should contain element    ${TakedownDocsList_Date To Be Obtained_Next to_To Be Obtained_Field}
    page should contain element    ${TakedownDocsList_Status at Decision_Next to_Date To Be Obtained_Field}
    page should contain Textfield    ${TakedownDocsList_Document title_Textfield}
    Page Should Contain List    ${TakedownDocsList_Status_List}

Verify Size of Comments Field in the Takedown Docs list tab
    Click Link    ${TakedownDocsList_View Edit_Link}
    Click Add Line Button
    Input Text    ${Additional Document Comments_Text Area}    ${Additional Document Comments_Textarea_message}
    Click Element    ${Button_Save_and_Close}
    ${Comments_Text}    Get Text    ${TakedownDocsList_Comments_Value}
    Set Test Variable    ${Comments_Text}
    run keyword if    '${Comments_Text}'=='${Takedown Docslist_Comments_Textarea_message}'    log    Comment field displays the first 1000 characters

Verify Error message in the Programs tab
    Wait Until Page Contains    ${Programs_Error_msg_Text}
    Page Should Contain    ${Programs_Error_msg_Text}

Verify the Error message "Applied for Amount exceeds product Cap Amount, please adjust"
    click element    ${Button_Save}
    page should contain    ${Error Message_Applied for Exceeds Cap}    Page does not Contains "${Error Message_Applied for Exceeds Cap}"
    select frame    ${Frame_Finance_Center}

Verify the Error message "Applied for Amount exceeds Masterline Limit, please adjust"
    click element    ${Button_Save}
    page should contain    ${Error Message_Applied for Exceeds Masterline Limit}    Page does not Contain "${Error Message_Applied for Exceeds Masterline Limit}"
    select frame    ${Frame_Finance_Center}

Verify the read-only field
    [Arguments]    ${Field_Locator}
    Element Should Be Visible    ${Field_Locator}

Verify the field "Entity UEN" in Customer tab
    Verify the read-only field    ${Customer_Entity_UEN}

Verify the field "Connection UEN" in Customer tab
    Verify the read-only field    ${Customer_Connection UEN}

Verify the changes to Company Legal Name is saved successfully
    Verify the changes to the field is saved successfully    * Company Legal Name    ${Company_Name}

Verify the changes to Ownership Structure is saved successfully
    Verify the changes to the field is saved successfully    Ownership Structure    ${Customer_Ownership_Structure}

Verify the changes to New Business Indicator is saved successfully
    Verify the changes to the checkbox is saved successfully    New Business Indicator    ${Customer_New Business_Indicator}

Verify the changes to Number of Employees field is saved successfully
    Verify the changes to the field is saved successfully    Number of Employees    ${Customer_Number_of_Employees}

Verify the changes to In Business field is saved successfully
    Verify the changes to the field is saved successfully    In Business Since    ${Customer_In_Business_Date}

Verify the changes to the checkbox is saved successfully
    [Arguments]    ${Field_Name}    ${Field_Value}
    ${Value}    Set Variable
    ${Field_Locator}    Catenate    SEPARATOR=    ${CommonField_Non_Edit_Value_Prefix}    ${Field Name}    ${CommonField_Non_Edit_Value_Suffix}    ${CommonField_Non_Edit_Value_Checkbox_Suffix}
    ${Bln_Status}    Run Keyword and Return Status    Checkbox Should be Selected    ${Field_Locator}
    Run Keyword If    ${Bln_Status}    Set Test Variable    ${Value}    ON
    ...    ELSE    Set Test Variable    ${Value}    OFF
    Should Be Equal    ${Value}    ${Field_Value}

Verify Lookup Codes
    [Arguments]    ${Lookup_Code_Requirement}    ${Lookup_Code_Configuration}
    @{Lookup_Code_Data}    Split String    ${Lookup_Code_Requirement}    |
    Lists Should be Equal    ${Lookup_Code_Data}    ${Lookup_Code_Configuration}

Verify Lookup Description
    [Arguments]    ${Lookup_Values_Screen}    ${Lookup_Values_Config}    # ${Lookup_Values_Screen} - Lookup Values from the screen/requirement, ${Lookup_Values_Config} - Lookup Desc from Config screen
    Remove Values From List    ${Lookup_Values_Screen}    ${General_Text_Select_Option}
    Lists Should Be Equal    ${Lookup_Values_Config}    ${Lookup_Values_Screen}

Verify Fee Names are displayed as expected
    [Arguments]    ${Fee_Names_Screen}    ${Fee_Names_Expected}    # ${Fee_Names_Screen} - List of Fee Names in screen, ${Fee_Names_Expected} - List of Expected Fee Names
    Lists Should Be Equal    ${Fee_Names_Screen}    ${Fee_Names_Expected}
