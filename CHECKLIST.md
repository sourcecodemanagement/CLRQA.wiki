*** Settings ***
Library           String
Library           BuiltIn
Library           ExcelLibrary
Library           Selenium2Library
Library           Collections
Resource          Atomic.txt
Resource          Workflow.txt
Resource          ExcelDataSetup.txt
Resource          GeneralVerifications.txt
Resource          Checklist.txt
Library           DateTime

*** Keywords ***
Verify Checklist Group and Checklist Name
    [Arguments]    ${Checklist_Group}    ${Checklist_Name}
    Navigate to Checklist tab
    Wait Until Element is Visible    ${Checklist_Group}    50s    ${Checklist_Group} Checklist Group link is not available
    Click Element    ${Checklist_Group}
    Wait Until Page Contains Element    ${Checklist_Name}    50s    ${Checklist_Name} Checklist Name link is not available

Verify Checklist Group - BMO 02Credit Analysis 2Product - Not available
    Page should not Contain Element    ${ChecklistGroup_BMO 02Credit Analysis 2Product_Link}    30s    Checklist Group link "BMO 02Credit Analysis 2Product" is available on Checklist tab

Verify Checklist Group - BMO 02Credit Analysis 3Product - Not available
    Page should not Contain Element    ${ChecklistGroup_BMO 02Credit Analysis 3Product_Link}    30s    Checklist Group link "BMO 02Credit Analysis 2Product" is available on Checklist tab

Verify and clear CLR-CI-001 Legal Name is different between Customer Connect and CapitalStream checklist
    Verify Checklist Group and Checklist Name    ${ChecklistGroup_BMO 02Credit Analysis 1Customer_Link}    ${ChecklistName_CLR-CI-001_Link}
    Click Element    ${ChecklistName_CLR-CI-001_Link}
    Click Edit Button
    Wait Until Page Contains    ${Cus_Customer Type_Org_Text}    30s    Customer Type is not Organization.
    Verify Company Legal Name (OCIF) and Company Legal Name are same
    Click Save Button
    Click Back Button
    Wait Until Page Contains Element    ${ChecklistGroup_BMO 02Credit Analysis 1Customer_Link}    10s    BMO 02Credit Analysis 1Customer link failed to display.
    Click Element    ${ChecklistGroup_BMO 02Credit Analysis 1Customer_Link}
    Click Save and Refresh Button
    Page should not contain element    ${ChecklistName_CLR-CI-001_Link}    CLR-CI-001 Legal Name is different between Customer Connect and CapitalStream checklist is not cleared.
    Click Save and Close Button

Verify Checklist Group - BMO 02Credit Analysis 3Product
    Page Should Contain Element    ${ChecklistGroup_BMO 02Credit Analysis 3Product_Link}    30s    Checklist Group link "BMO 02Credit Analysis 3Product" is not available

Verify Checklist Group - BMO 02Credit Analysis 3Product is not present
    Page should not contain element    ${ChecklistGroup_BMO 02Credit Analysis 3Product_Link}    10s    BMO 02Credit Analysis 3Product link is displayed.

Verify and clear CLR-PR-054_The Term of Loan (in months) cannot be greater than the Maximum Term
    Verify Checklist Group and Checklist Name    ${ChecklistGroup_BMO 02Credit Analysis 3Product_Link}    ${ChecklistName_CLR-PR-054_Link}
    Click Element    ${ChecklistName_CLR-PR-054_Link}
    Verify Checklist Message - CLR-PR-054
    Click Edit Button
    Set Term Of Loan    ${Trx_Term_Of_Loan}
    Click Save Button
    Click Back Button
    Click Save and Refresh Button
    Verify Checklist Name - CLR-PR-054 - Not available
    Click Save and Close Button

Verify Checklist Name - CLR-PR-054 - Not available
    Page Should not Contain Element    ${ChecklistName_CLR-PR-054_Link}    30s    Checklist Name link "CLR-PR-054" is available

Verify and Clear CLR-RC-005 Checklist
    Verify Checklist Group and Checklist Name    ${Cklst_BMO02CA1Customer}    ${Cklst_CLR_RC_005}
    Click Element    ${Cklst_CLR_RC_005}
    Wait Until Page Contains Element    ${Cklst_CLR_RC_005_Message}
    Click Edit Button
    Input Number of Employees    ${Customer_Number_of_Employees}
    Click Save Button
    Click Back Button
    Wait Until Page Contains Element    ${Cklst_BMO02CA1Customer}
    Click Element    ${Cklst_BMO02CA1Customer}
    Wait Until Page Contains Element    ${Cklst_CLR_RC_005}
    Click Save and Refresh Button
    Page Should Not Contain Element    ${Cklst_CLR_RC_005}
    Click Save and Close Button

Verify Checklist Message - CLR-PR-054
    Page should contain Element    ${Checklist_CLR-PR-054_Link_Txt}    30s    Checklist message is not displayed on Loan Details tab

Verify and Clear CLR-PR-055 Checklist
    Verify Checklist Group and Checklist Name    ${ChecklistGroup_BMO 02Credit Analysis 3Product_Link}    ${ChecklistName_CLR-PR-055_Link}
    Click Element    ${ChecklistName_CLR-PR-055_Link}
    Wait Until Page Contains Element    ${Checklist_CLR-PR-055_Message}    50s    Loan Details tab did not appear
    Click Edit Button
    Set Amortization Period(in months)(Booked)    ${Trx_Amortization_Period_Booked}
    Click Save Button
    Click Back Button
    Wait Until Page Contains Element    ${ChecklistName_CLR-PR-055_Link}
    Click Save and Refresh Button
    Page Should Not Contain Element    ${ChecklistName_CLR-PR-055_Link}
    Click Save and Close Button

Verify Checklist Group and Checklist Name - "Please select Guarantor for FACT Risk Assessment or indicate that No guarantor Qualify for FACT Risk Assessment" is not triggered
    [Arguments]    ${Checklist_Group}    ${Checklist_Name}
    Navigate to Checklist tab
    Page Should Contain Element    ${Checklist_Group}    50s    ${Checklist_Group} Checklist Group link is not available
    Click Element    ${Checklist_Group}
    Page should not contain    ${Checklist_Name}
    unselect frame
    select frame    ${Frame_Finance_Center}
    Click Element    ${Common_SaveAndClose_Btn}

Verify Checklist - BMO CLR-DD-002 The Company Legal Name is identified as "To be confirmed"
    Wait Until Page Contains Element    ${Checklist_Item_Due_Diligence_Application_Link}    120s    Due Diligence - Application List Item should be present
    Click Element    ${Checklist_Item_Due_Diligence_Application_Link}
    Wait Until Page Contains Element    ${Checklist_CLR-DD-002_Legal_Name_Must_Be_Confirmed_Link}    120s    BMO CLR-DD-002 The Company Legal Name is identified as "To be confirmed". The Company Legal Name must be confirmed prior to generating documents. Update the Legal name and remove the Company Legal Name to be confirmed checkmark. should be present
    ${Details_Link}    Catenate    SEPARATOR=    ${Checklist_CLR-DD-002_Legal_Name_Must_Be_Confirmed_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Checklist_Details_Link}
    Click Element    ${Details_Link}
    Wait Until Page Contains Element    ${Checklist_Item_Checkbox_Override}    120s    Override checkbox should be present
    Element Should Be Enabled    ${Checklist_Item_Checkbox_Override}
    Element Text Should Be    ${Checklist_Processing_Type_Text}    Auto
    Click Element    ${Common_Cancel_Btn}
    Wait Until Page Contains Element    ${Button_Save_and_Close}    120s    Checklist Tab should be visible

Verify Checklist - CLR-SPO-002 and CLR-SPO-003 - Not Generated
    ${Booking2_Link}    Run Keyword and Return Status    Page Should Contain Element    ${ChecklistGroup_Booking2_Link}
    Run Keyword If    ("${Booking2_Link}"=="True")    Page Should not Contain Element    ${ChecklistName_CLR-SPO-002_Link}    30s    Checklist Name link "CLR-SPO-002" is available
    Run Keyword If    ("${Booking2_Link}"=="True")    Page Should not Contain Element    ${ChecklistName_CLR-SPO-003_Link}    30s    Checklist Name link "CLR-SPO-003" is available

Verify Checklist BMO - CLR-DD- 001 and Clear Checklist
    Verify Checklist Group and Checklist Name    ${ChecklistGroup_Due_Diligence_Application}    ${Checklist_Number_Of_Signatories_Link}
    Click Element    ${Checklist_Number_Of_Signatories_Link}
    Click Edit Button
    Wait Until Element is Visible    ${Checklist_Number_Of_Signatories_Message}    50s
    Input Number of Signatories    5
    Click Save Button
    Click Back Button
    ${Bln_Status}    Run Keyword and Return Status    Wait Until Element is Visible    ${ChecklistGroup_Due_Diligence_Application}    10s
    Run Keyword Unless    ${Bln_Status}    Click Back Button
    Run Keyword Unless    ${Bln_Status}    Wait Until Element is Visible    ${ChecklistGroup_Due_Diligence_Application}    20s
    Click Element    ${ChecklistGroup_Due_Diligence_Application}
    Wait Until Element is Visible    ${Checklist_Number_Of_Signatories_Link}    20s
    Click Save and Refresh Button
    #Wait Until Element is Not Visible    ${Checklist_Number_Of_Signatories_Link}    10s
    Click Save and Close Button
