*** Settings ***
Suite Setup
Suite Teardown
Library           Selenium2Library
Library           XML
Library           DateTime
Resource          ../../conf/resources/ComC/Atomic.txt
Resource          ../../conf/resources/ComC/Checklist.txt
Resource          ../../conf/resources/ComC/ExcelDataSetup.txt
Resource          ../../conf/resources/ComC/GeneralVerifications.txt
Resource          ../../conf/resources/ComC/Workflow.txt
Resource          ../../conf/resources/ComC/Snapshot.txt
Library           AutoItLibrary

*** Test Cases ***
TC001_CR35_FvP_BMO Corporate MasterCard Product_MasterCard Diners Club -CDN & USD
    CreateTestDataScalar    ${TEST_NAME}
    Launch Application
    Login as CAM
    Search for Customer from Footer    ${Customer_Tracking_ID}
    Navigate to Deals tab
    Click on the latest FR in Deals tab
    Click on Finance Transaction No. of the specific Product    BMO Corporate MasterCard
    Navigate to Funds tab
    Click Edit Button
    @{MCBC_NonFunding_Fee_List}    Get List of Non-Funding Fee Names
    @{MCBC_MCDC_Expected_NonFunding_List}    Get Expected List of Fee Names
    Verify Fee Names are displayed as expected    ${MCBC_NonFunding_Fee_List}    ${MCBC_MCDC_Expected_NonFunding_List}
    Select Non-Funding Fee    ${MCBC_NonFunding_Fee_List[0]}
    Click Save Button
    Navigate to App Details tab from Funds tab
    Click on Finance Transaction No. of the specific Product    MasterCard Diners Club (CDN & USD)
    Navigate to Funds tab
    Click Edit Button
    @{MCDC_NonFunding_Fee_List}    Get List of Non-Funding Fee Names
    Verify Fee Names are displayed as expected    ${MCDC_NonFunding_Fee_List}    ${MCBC_MCDC_Expected_NonFunding_List}
    Select Non-Funding Fee    ${MCDC_NonFunding_Fee_List[0]}
    Click Save Button

TC001_Customer Information_Application Information_section of the snapshot A
    [Setup]    Setup
    #Loading Page name list
    CurrentInfo
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Comment    Navigate to Workflow Tab
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values
    #Analysis tab verification
    Search Request No
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values with Analysis Tab

TC002_Application Information_Relationship Information section of the snapshot A
    [Setup]    Setup
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Loading Page name list
    CurrentInfo
    CurrentInfo_NoFields
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    storing date
    Search Request No
    Navigating till Snapshot
    Clicking in Snapshot page and comparing values

TC003_Product Information section of the snapshot A
    [Setup]    Setup
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Loading Page name list
    runkeyword if    '${PageName}'!='${EMPTY}'    CurrentInfo
    runkeyword if    '${PageName_NoFields}'!='${EMPTY}'    CurrentInfo_NoFields
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    CurrentInfo_PageValidation
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Login as CAM
    #Navigate to Workflow tab
    Runkeywords    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    ...    AND    storing date
    #Navigate to Snapshot A page
    Navigating till Snapshot A
    #Store Snapshot value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchSnapShot_Values_FromApp    0
    #Navigate to Loan page
    Navigate to Loan
    #Store Loan value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchScreen_Values_FromApp    1
    #Compare Snapshot values with Loan details screen values
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${ListItem1}    ${ListItem2}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    runkeyword if    '${Boolean}'=='True'    log    Elements match
    Log List    ${ListItem1}
    Log List    ${ListItem2}

TC004_Collateral Information section of the snapshot A
    [Setup]    Setup
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Loading Page name list
    runkeyword if    '${PageName}'!='${EMPTY}'    CurrentInfo
    runkeyword if    '${PageName_NoFields}'!='${EMPTY}'    CurrentInfo_NoFields
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    CurrentInfo_PageValidation
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Login as CAM
    #Navigate to Workflow tab
    Runkeywords    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    ...    AND    storing date
    #Navigate to Snapshot A page
    Navigating till Snapshot A
    #Store Snapshot value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchSnapShot_Values_FromApp    0
    #Navigate to Loan page
    Navigate to Loan
    #Store Loan value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchScreen_Values_FromApp    1
    #Compare Snapshot values with Loan details screen values
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${ListItem1}    ${ListItem2}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    runkeyword if    '${Boolean}'=='True'    log    Elements match
    Log List    ${ListItem1}
    Log List    ${ListItem2}

sample
    ${PageName}    Set Variable    TC003_Snapshot_Loan_Request=TC003_Page_Loan_Request_Xpath;TC003_Snapshot_Loan_TandS=TC003_Page_Loan_TandS_Xpath;TC003_Snapshot_Funds_ProductLevelFee=TC003_Page_Funds_ProductLevelFee_Xpath;TC003_Snapshot_Funds_NonFundingFee=TC003_Page_Funds_NonFundingFee_Xpath
    @{List}    Split String    ${PageName}    ;
    &{sdf}    Create Dictionary
    Set Test Variable    ${sdf}
    @{SplitedList}    Create List
    : FOR    ${var}    IN    @{List}
    \    @{varlist}    Split String    ${var}    =
    \    ${SnapShot}    Set Variable    @{varlist}[0]
    \    ${SnapShot1}    Set Variable    @{varlist}[1]
    \    CreateList_AddValues    ${SnapShot}    ${SnapShot1}
    Log Dictionary    ${sdf}

TC005_Exposure Information section of the snapshot A
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Loading Page name list
    runkeyword if    '${PageName}'!='${EMPTY}'    CurrentInfo
    runkeyword if    '${PageName_NoFields}'!='${EMPTY}'    CurrentInfo_NoFields
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    CurrentInfo_PageValidation
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Login as CAM
    #Navigate to Workflow tab
    Runkeywords    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    ...    AND    storing date
    #Navigate to Snapshot A page
    Navigating till Snapshot A
    #Store Snapshot value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchSnapShot_Values_FromApp    0
    #Navigate to Loan page
    Atomic.Navigate to Exposure tab
    #Store Loan value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchScreen_Values_FromApp    1
    #Compare Snapshot values with Loan details screen values
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${ListItem1}    ${ListItem2}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    runkeyword if    '${Boolean}'=='True'    log    Elements match
    Log List    ${ListItem1}
    Log List    ${ListItem2}

TC020_Application Information_Customer Information_Product Information_Snapshot_A
    [Setup]    Setup
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Loading Page name list
    runkeyword if    '${PageName}'!='${EMPTY}'    CurrentInfo
    runkeyword if    '${PageName_NoFields}'!='${EMPTY}'    CurrentInfo_NoFields
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    CurrentInfo_PageValidation
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Login as CAM
    #Navigate to Workflow tab
    Runkeywords    Navigate to Workflow Tab - Uncheck Active Checkbox - Refresh
    ...    AND    storing date
    #Navigate to Snapshot A page
    Navigating till Snapshot A
    #Store Snapshot value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchSnapShot_Values_FromApp    0
    #Navigate to Loan page
    Navigate to App Details tab
    #Store Loan value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchScreen_Values_FromApp    1
    #Compare Snapshot values with Loan details screen values
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${ListItem1}    ${ListItem2}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    runkeyword if    '${Boolean}'=='True'    log    Elements match
    Log List    ${ListItem1}
    Log List    ${ListItem2}
    Navigating till Snapshot A
    #Store Snapshot value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchSnapShot_Values_FromApp    0
    #Navigate to Loan page
    Navigate to Exceptions Tab
    #Store Loan value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchScreen_Values_FromApp    1
    #Compare Snapshot values with Loan details screen values
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${ListItem1}    ${ListItem2}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    runkeyword if    '${Boolean}'=='True'    log    Elements match
    Log List    ${ListItem1}
    Log List    ${ListItem2}

TC006_Customer Information_Application Information_section of the snapshot B
    [Setup]    Setup
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Loading Page name list
    runkeyword if    '${PageName}'!='${EMPTY}'    CurrentInfo
    runkeyword if    '${PageName_NoFields}'!='${EMPTY}'    CurrentInfo_NoFields
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    CurrentInfo_PageValidation
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Login as CAM
    #Navigate to Workflow tab
    Runkeywords    Navigate to Workflow Tab
    ...    AND    storing date
    #Navigate to Snapshot A page
    Navigating till Snapshot B
    #Store Snapshot value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchSnapShot_Values_FromApp    0
    #Navigate to Loan page
    NavigatingToCustomerPage
    #Store Loan value in list from App
    runkeyword if    '${VerificationPage}'!='${EMPTY}'    FetchScreen_Values_FromApp    1
    #Compare Snapshot values with Loan details screen values
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${ListItem1}    ${ListItem2}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    runkeyword if    '${Boolean}'=='True'    log    Elements match
    Log List    ${ListItem1}
    Log List    ${ListItem2}

*** Keywords ***
