*** Settings ***
Library           String
Library           Selenium2Library
Library           BuiltIn
Library           Collections
Library           ExcelLibrary
Resource          ExcelDataSetup.txt
Library           DateTime
Library           AutoItLibrary

*** Variables ***
${Browser}        gc
@{Window_Titles}
${Single_Space}    ${EMPTY}

*** Keywords ***
SuiteTeardown
    Close All Browsers

CreateTestDataScalar
    [Arguments]    ${TestCaseName}
    SetupTestDataFile    ${testDataFilename}
    GetTestcaseData    ${Testdata_Sheet}    ${TestCaseName}
    GetTestcaseData    ${Testdata_Sheet2}    ${TestCaseName}

Login
    [Arguments]    ${Username}    ${Password}
    Input Text    ${Login_Page_UserName}    ${Username}
    Input Text    ${Login_Page_password}    ${Password}
    Click Button    ${Login_Page_Login_btn}
    Wait Until Page Contains Element    ${Login_Page_VerifyObject}    30s    Login failed

Login as CAM
    Login    ${Username_CAM}    ${Password_CAM}

Login As Credit Writer
    Login    ${Username_CW}    ${Password_CW}

Login as Funder
    Login    ${Username_Funder}    ${Password_Funder}

Login as Community Manager
    Login    ${Username_CM}    ${Password_CM}

Login as Analyst
    Login    ${Username_Analyst}    ${Password_Analyst}

Login as SAMU CAM
    Login    ${Username_SAMU CAM}    ${Password_ SAMU CAM}

Login as CSO
    Login    ${Username_CSO}    ${Password_CSO}

Login as DocPrep PSO
    Login    ${Username_DocPrepPSO}    ${Password_DocPrepPSO}

Login As Doc Update PSO
    Login    ${Username_DocUpdatePSO}    ${Password_DocUpdatePSO}

Login as Booking PSO
    Login    ${Username_BookingPSO}    ${Password_BookingPSO}

Login as Super Admin
    Login    ${Username_admin}    ${Password_admin}

Login as user with Re-assigment Privilege
    Login    ${UserName_Reassignment_Privilege}    ${Password_Reassignment_Privilege}

Login as PAPC PSO
    Login    ${Username_PAPCPSO}    ${Password_PAPCPSO}

Login as Industry/Franchise
    Login    ${UserName_Industry}    ${Password_Industry}

Login as Credit Reviewer
    Login    ${Username_CR1}    ${Password_CR1}

Login as Line Reviewer
    Login    ${Username_LR1}    ${Password_LR1}

Launch Application
    Open Browser    ${URL}    ${Browser}    alias=first
    Comment    Open Browser    https://qa1commercialconnect.bmogc.net/CapitalStream/wbs/template/login.vm    ${Browser}    alias=first
    Maximize Browser Window
    Run Keyword If    '${Browser}' == 'ie'    Click Element    ${Login_Page_IE_Server_Continue}
    Wait Until Element Is Visible    ${Login_Page_UserName}    30s    Username field does not appear
    sleep    3s

Return To WorkCenter
    Select Frame    ${Frame_Navigation}
    Click Element    ${nav_ReturnToWorkCenter}
    Unselect Frame

Click Create FL Finance Request Button
    select Frame    ${Frame_Finance_Center}
    Wait Until Element Is Enabled    ${Deals_CreateFinanceRequest_Button}    20s
    Click Element    ${Deals_CreateFinanceRequest_Button}
    Wait Until Page Contains Element    ${Deals_Customer_Search}    30s    Deal Creation - Customer Search page did not load
    Unselect Frame

Navigate to My Deals Tab
    Select Frame    ${Frame_Finance_Center}
    Click Element    ${Tab_MyDeals}
    Wait Until Page Contains Element    ${Deals_CreateFinanceRequest_Button}    30s    Create FL Finance Request should appear
    Unselect Frame

Select Customer for Deal Creation
    Select Frame    ${Frame_Finance_Center}
    Select From List By Label    ${Deals_Customer_SearchType}    ${Customer_Search_Type_ENG}
    Click Element    ${Deals_Customer_Search_Image}
    Unselect Frame
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Input Text    ${Search_Company_Name_TextBox}    ${Company_Name}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Company_Name}    ${Search_Result_Link_Suffix}
    Wait Until Page Contains Element    ${Search_Result_Element}    30s    Search did not return results
    Click Element    ${Search_Result_Element}

Fill Wizard Lite
    Select ComC Window
    Select Finance Center Frame
    Wait Until Page Contains Element    ${WizLit_Curr_Resp_Code_TextBox}    30s    Wait until Wizard Lite Page is loaded
    Fill Wizard Lite Customer Information
    Fill Wizard Lite Request Information
    Fill Wizard Lite Deal Team
    Fill Collapse Rationale from the Complete Conversation
    Fill QCA

Fill Wizard Lite Customer Information
    Input Text    ${WizLit_Curr_Resp_Code_TextBox}    ${WizLit_Curr_Resp_Code}
    Click Element    ${WizLit_SIC_Search_Image}    #clicks the SIC search lens image
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Input Text    ${Search_Company_Name_TextBox}    ${WizLit_SIC_Code}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    Wait Until Page Contains Element    ${Search_Result_Link}    30s    Search Result link should be present
    Click Element    ${Search_Result_Link}

Fill Wizard Lite Request Information
    Select Window    ${Window_ComC_Title_ENG}
    Select Frame    ${Frame_Finance_Center}
    Select From List By Label    ${WizLit_Appl_Type_List}    ${WizLit_Appl_Type_ENG}    #Select Application Type
    Sleep    10s    Wait until the page loads the further lists
    Select From List By Label    ${WizLit_New_Money_List}    ${WizLit_New_Money_ENG}
    Sleep    10s    Wait until the page loads the further lists
    Run Keyword If    '${WizLit_New_Money_ENG}'=='Yes'    Input Text    ${WizLit_New_Money_Amount_TextBox}    ${WizLit_New_Money_Amount}
    Input Text    ${WizLit_Requested_Decision_DateField}    ${WizLit_Requested_Decision_Date}
    Input Text    ${WizLit_Desired_Funding_DateField}    ${WizLit_Desired_Funding_Date}
    Select From List By Label    ${WizLit_Woman_Owned_Business_List}    ${WizLit_Woman_Owned_Business_ENG}
    Unselect Frame

Fill Wizard Lite Deal Team
    Select Finance Center Frame
    @{Locators}=    Create List    ${WizLit_CAM_Search_Image}    ${WizLit_Analyst_Search_Image}    ${WizLit_CW_Search_Image}    ${WizLit_CSO_Search_Image}
    @{First_Names}    Create List    ${WizLit_CAM_First_Name}    ${WizLit_Analyst_First_Name}    ${WizLit_CW_First_Name}    ${WizLit_CSO_First_Name}
    @{Last_Names}    Create List    ${WizLit_CAM_Last_Name}    ${WizLit_Analyst_Last_Name}    ${WizLit_CW_Last_Name}    ${WizLit_CSO_Last_Name}
    : FOR    ${Loop_Index}    IN RANGE    0    4
    \    ${Loop_Value}=    Get From List    ${Locators}    ${Loop_Index}
    \    Click Element    ${Loop_Value}
    \    Select Search Window
    \    Select Search Panel Frame
    \    ${fname}=    Get From List    ${First_Names}    ${Loop_Index}
    \    Set First Name in Search Panel    ${fname}
    \    ${lname}=    Get From List    ${Last_Names}    ${Loop_Index}
    \    Set Last Name in Search Panel    ${lname}
    \    Click Search Button in Search Panel
    \    Select Search Result Frame
    \    ${Loop_Value}=    Catenate    ${fname}    ${lname}
    \    Click on the link from search results    ${Loop_Value}
    \    Select ComC Window
    \    Select Finance Center Frame
    Unselect Frame

Fill Collapse Rationale from the Complete Conversation
    Select Finance Center Frame
    Input Text    ${WizLit_Comp_Conv_DateField}    ${WizLit_Comp_Conv_Date}
    @{Locators}=    Create List    ${WizLit_Purpose_and_Structure_TextBox}    ${WizLit_Background_TextBox}    ${WizLit_Management_TextBox}    ${WizLit_Money_and_Financial_Analysis_TextBox}    ${WizLit_Market_TextBox}
    ...    ${WizLit_Materials_TextBox}    ${WizLit_Significant_Risks_TextBox}    ${WizLit_Pricing_Recommendation_TextBox}
    @{values}=    Create List    ${WizLit_Purpose_and_Structure}    ${WizLit_Background}    ${WizLit_Management}    ${WizLit_Money_and_Financial_Analysis}    ${WizLit_Market}
    ...    ${WizLit_Materials}    ${WizLit_Significant_Risks}    ${WizLit_Pricing_Recommendation}
    : FOR    ${Loop_Index}    IN RANGE    0    8
    \    ${loc}    Get From List    ${Locators}    ${Loop_Index}
    \    ${val}    Get From List    ${values}    ${Loop_Index}
    \    Click Element    ${loc}
    \    Input Text    ${loc}    ${val}
    Unselect Frame

Fill QCA
    Select Finance Center Frame
    Run Keyword If    $WizLit_QCA_Answered=='ON'    Select Checkbox    ${WizLit_QCA_Answered_Checkbox}
    Unselect Frame

Select ComC Window
    Select Window    ${Window_ComC_Title_ENG}

Select Search Window
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window

Select Finance Center Frame
    Unselect Frame
    Select Frame    ${Frame_Finance_Center}

Select Navigation Frame
    Unselect Frame
    Select Frame    ${Frame_Navigation}

Select Footer Frame
    Unselect Frame
    Select Frame    ${Frame_Footer}

Select Search Result Frame
    Unselect Frame
    Select Frame    ${Frame_SearchResult}

Select Search Panel Frame
    Unselect Frame
    Select Frame    ${Frame_SearchPanel}

Set First Name in Search Panel
    [Arguments]    ${First_Name}
    Input Text    ${Search_First_Name_TextBox}    ${First_Name}

Set Last Name in Search Panel
    [Arguments]    ${Last_Name}
    Input Text    ${Search_Last_Name_TextBox}    ${Last_Name}

Set Enterprise ID in Search Panel
    [Arguments]    ${Enterprise_ID}
    Input Text    ${Search_Enterprise_ID_TextBox}    ${Enterprise_ID}

Click Search Button in Search Panel
    Click Element    ${Search_Btn_Search}
    Unselect Frame

Click on the link from search results
    [Arguments]    ${Link_Text}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Link_Text}    ${Search_Result_Link_Suffix}
    Wait Until Page Contains Element    ${Search_Result_Element}    30s    Search did not return results
    Click Element    ${Search_Result_Element}

Click Submit Request Button in Wizard Lite
    Select Finance Center Frame
    Click Element    ${WizLit_Submit_Request_Button}
    Unselect Frame

Search Request No
    Unselect Frame
    Select Footer Frame
    Input Text    ${Footer_Reqest_No_Textbox}    ${Search_Finance_Request_No}
    Click Element    ${Footer_Reqest_No_Go_Button}
    Send    {ENTER}
    Unselect Frame
    Select Finance Center Frame
    Wait Until Page Contains Element    ${App_Details_Display_Cancelled_Records_Label}    120s    Request search not successful

Capture Request ID
    Select Finance Center Frame
    # capturing the request ID
    Wait Until Element Is Visible    ${Request_ID_Link}    120    error=The request ID link is not visible
    ${req_ID}    Get Text    ${Request_ID_Link}
    Set Suite Variable    ${req_ID}
    Click Element    ${Request_ID_Link}
    Log    ${req_ID}

Navigate to Analysis Tab
    Select Finance Center Frame
    sleep    5
    Wait Until Page Contains Element    ${Tab_Analysis}    5
    Click Element    ${Tab_Analysis}
    Wait Until Page Contains Element    ${Analysis_View_Analysis_Button}    30s    Create FL Finance Request should appear

Request Risk Rating
    Select Finance Center Frame
    #${Element_Present}=    Run Keyword And Return Status    Element Should Be Visible    ${FACT_URL_Link}
    #Run Keyword If    ${Element_Present}    Get FACT URL text
    #${Element_Text}=    Get Variable Value    ${FACT_Runtime_URL}
    Click Request Risk Rating Button
    Sleep    60s    "Wait for screen flicker after click ing Request Risk Rating Button"
    Wait Until Page Contains Element    ${FACT_URL_Link}    120s    "Wait until FACT URL appears"
    Get FACT URL text
    #${Element_Text2}=    Get Variable Value    ${FACT_Runtime_URL}
    #Wait For Condition    ${Element_Text}!=${Element_Text2}    360s    "FACT URL did not appear even after 6 minutes"
    Unselect Frame

Click Request Risk Rating Button
    Wait Until Page Contains Element    ${Request_Risk_Rating_Button}    120s
    Click Element    ${Request_Risk_Rating_Button}

Get FACT URL text
    Wait Until Element is Visible    ${FACT_URL_Link}    120s
    ${FACT_Runtime_URL}=    Get Text    ${FACT_URL_Link}
    Set Suite Variable    ${FACT_Runtime_URL}

Launch FACT
    Open Browser    ${FACT_Runtime_URL}    ie    ${FACT_Browser_Alias}

Select FACT Window
    Select Window    ${Window_Title_FACT}
    Maximize Browser Window

Select FACT Menu Frame
    Select Frame    ${Frame_FACT_Menu}

Select FACT Main Frame
    Select Frame    ${Frame_FACT_Main}

Navigate to FACT Report Tab
    Select FACT Menu Frame
    Click Element    ${Tab_FACT_Report}
    Unselect Frame
    Select FACT Main Frame
    Wait Until Page Contains Element    ${Report_Report_Listbox}    30s    FACT Report tab did not load properly
    Unselect Frame

Navigate to FACT Parameters Tab
    Select FACT Menu Frame
    Click Element    ${Tab_FACT_Parameters}
    Unselect Frame
    Select FACT Main Frame
    Wait Until Page Contains Element    ${Parameters_Listbox}    30s    FACT Parameters tab did not load properly
    Unselect Frame

Navigate to FACT Model Tab
    Select FACT Menu Frame
    Click Element    ${Tab_FACT_Model}
    Unselect Frame
    Select FACT Main Frame
    Wait Until Page Contains Element    ${Model_Tab_Verification}    30s    FACT Model tab did not load properly
    Unselect Frame

Navigate to FACT Archive Tab
    Select FACT Menu Frame
    Click Element    ${Tab_FACT_Archive}
    Unselect Frame
    Select FACT Main Frame
    Wait Until Page Contains Element    ${Archive_Tab_Verification}    30s    FACT Archive tab did not load properly
    Unselect Frame

Fill FACT
    Launch FACT
    Sleep    30s
    Select FACT Window
    Sleep    5s    Wait till FACT Page loads...
    Navigate to FACT Parameters Tab
    Select FACT Main Frame
    Select FACT Model and Report under Assignment
    Click FACT Save Button
    Select FACT Provider as MRA
    Click FACT Save Button
    Unselect Frame
    # Fill Model Tab
    Navigate to FACT Model Tab
    #Fill Header Date
    ${BSM_Model}
    Select FACT Main Frame
    Input Text    ${FACT_Model_DateField}    ${FACT_Model_Date}
    @{Score_Dropdown_Img}=    Create List    ${FACT_Management_Experience_Score_Dropdown_Img}    ${FACT_Company_Expansion_Plans_Score_Dropdown_Img}    ${FACT_Key_Person_Risk_Succession_plan_Score_Dropdown_Img}    ${FACT_Performance_Track_Record_Score_Dropdown_Img}    ${FACT_Financial_Sophistication_Awareness_Score_Dropdown_Img}
    ...    ${FACT_Transparency_of_Financial_Reporting_Score_Dropdown_Img}    ${FACT_Ability_to_Contact_Borrower_Score_Dropdown_Img}    ${FACT_Unusual_Personal_Account_Activity_Score_Dropdown_Img}    ${FACT_Supplier_Concentration_Score_Dropdown_Img}
    @{Score}=    Create List    ${FACT_Management_Experience_Score}    ${FACT_Company_Expansion_Plans_Score}    ${FACT_Key_Person_Risk_Succession_plan_Score}    ${FACT_Performance_Track_Record_Score}    ${FACT_Financial_Sophistication_Awareness_Score}
    ...    ${FACT_Transparency_of_Financial_Reporting_Score}    ${FACT_Ability_to_Contact_Borrower_Score}    ${FACT_Unusual_Personal_Account_Activity_Score}    ${FACT_Supplier_Concentration_Score}
    : FOR    ${Loop_Index}    IN RANGE    0    9
    \    ${Score_Dropdown_Img_Loop}=    Get From List    ${Score_Dropdown_Img}    ${Loop_Index}
    \    ${Score_Loop}=    Get From List    ${Score}    ${Loop_Index}
    \    Click Element    ${Score_Dropdown_Img_Loop}
    \    Sleep    5s
    \    Select Frame    ${Frame_MRA_Popup}
    \    ${Result_Element}=    Catenate    SEPARATOR=    ${FACT_Model_Score_Popup_Score_Prefix}    ${Score_Loop}    ${FACT_Model_Score_Popup_Score_Suffix}
    \    Click Element    ${Result_Element}
    \    Sleep    2s
    \    Unselect Frame
    \    Select FACT Main Frame
    Sleep    5s
    @{FACT_QCA_textarea}=    Create List    ${FACT_Management_Experience_Specific_Comments_textarea}    ${FACT_Company_Expansion_Plans_Specific_Comments_textarea}    ${FACT_Key_Person_Risk_Succession_plan_Specific_Comments_textarea}    ${FACT_Performance_Track_Record_Specific_Comments_textarea}    ${FACT_Financial_Sophistication_Awareness_Specific_Comments_textarea}
    ...    ${FACT_Transparency_of_Financial_Reporting_Specific_Comments_textarea}    ${FACT_Ability_to_Contact_Borrower_Specific_Comments_textarea}    ${FACT_Unusual_Personal_Account_Activity_Specific_Comments_textarea}    ${FACT_Supplier_Concentration_Specific_Comments_textarea}
    @{FACT_QCA_Comments}=    Create List    ${FACT_Management_Experience_Specific_Comments}    ${FACT_Company_Expansion_Plans_Specific_Comments}    ${FACT_Key_Person_Risk_Succession_plan_Specific_Comments}    ${FACT_Performance_Track_Record_Specific_Comments}    ${FACT_Financial_Sophistication_Awareness_Specific_Comments}
    ...    ${FACT_Transparency_of_Financial_Reporting_Specific_Comments}    ${FACT_Ability_to_Contact_Borrower_Specific_Comments}    ${FACT_Unusual_Personal_Account_Activity_Specific_Comments}    ${FACT_Supplier_Concentration_Specific_Comments}
    : FOR    ${Loop_Index}    IN RANGE    0    9
    \    ${FACT_QCA_textarea_Loop}=    Get From List    ${FACT_QCA_textarea}    ${Loop_Index}
    \    ${FACT_QCA_Comments_Loop}=    Get From List    ${FACT_QCA_Comments}    ${Loop_Index}
    \    Click Element    ${FACT_QCA_textarea_Loop}
    \    Input Text    ${FACT_QCA_textarea_Loop}    ${FACT_QCA_Comments_Loop}
    #Save changes
    Click FACT Save Button
    #Archive
    Click FACT Archive Button
    Select Frame    ${Frame_MRA_Popup}
    Click Element    ${FACT_Archive_OK_Button}
    Wait Until Page Does Not Contain Element    ${FACT_Archive_OK_Button}    120s    "Wait until the Archive Popup gets closed"
    Wait Until Page Contains Element    ${FACT_Archive_Table}    120s    "Wait until the Archive Table is displayed"
    Capture Page Screenshot

Select FACT Model and Report under Assignment
    #Select Assignment from Parameters:
    Select From List By Value    ${Parameters_Listbox}    1
    Sleep    5s
    @{List_Items}=    Get List Items    ${FACT_Assigned_Model_Listbox}
    Log    ${FACT_Assigned_Model}
    Select From List By Label    ${FACT_Assigned_Model_Listbox}    ${FACT_Assigned_Model}
    Sleep    5s
    @{List_Items}=    Get List Items    ${FACT_Assigned_Report_Listbox}
    Log    ${FACT_Assigned_Report}
    Select From List By Label    ${FACT_Assigned_Report_Listbox}    ${FACT_Assigned_Report}

Select FACT Provider as MRA
    #Select Assignment from Parameters:
    Select From List By Value    ${Parameters_Listbox}    4
    Sleep    5s
    Click Element    ${FACT_MRA_Link_Button}
    Sleep    5s
    Select Frame    ${Frame_MRA_Popup}
    Select From List By Value    ${FACT_MRA_Popup_Field_Listbox}    ${MRA_DropDown_Value}
    Sleep    5s
    Input Text    ${FACT_MRA_Popup_Value_Textbox}    ${MRA_ID}
    Sleep    5s
    Click Element    ${FACT_MRA_Popup_ShowResults_Button}
    Sleep    15s
    Click Element    ${FACT_MRA_Popup_Results_Checkbox1}
    Sleep    5s
    Click Element    ${FACT_MRA_Popup_OK_Button}
    Sleep    10s

Click FACT Save Button
    Wait Until Page Contains Element    ${FACT_Footer_Save_Button}
    Click Element    ${FACT_Footer_Save_Button}
    Sleep    10s    Wait until FACT changes are saved

Click FACT Archive Button
    Click Element    ${FACT_Footer_Archive_Button}
    Sleep    10s

Create Transaction One
    Select Finance Center Frame
    Click New Transaction Button
    Select Credit Action    ${Trx1_Credit_Action_ENG}
    #Fill Loan Tab
    Set Original Responsibility Code in Loan Tab    ${Trx1_Original_Responsibility_Code}
    Set Originating Transit in Loan Tab    ${Trx1_Originating_Transit_Code}    ${Trx1_Originating_Transit}
    Select Financing Type    ${Trx1_Financing_Type}
    Select Purpose Code    ${Trx1_Purpose_Code}
    Select Product    ${Trx1_Product}
    Select Documentation Prepared By    ${Trx1_Documentation_Prepared_By}
    Select Loan Indicator    ${Trx1_Loan_Indicator}
    Set Amended Applied for Amount    ${Trx1_Amended_Applied_For_Amount}
    Set Cost of Funds    ${Trx1_Cost_Of_Funds}
    Set Amended Maximum Term    ${Trx1_Amended_Maximum_Term}
    Set New Maximum Amortization    ${Trx1_New_Maximum_Amortization}
    Set New Term Structure Additional Comments    ${Trx1_NEW_Term_Structure_Additional_Comments}
    Click Next Button
    Wait Until Page Contains Element    ${Trx_Add_New_Security_Button}    120s    Add New Security is not available
    Comment    Click Add Security Button
    Comment    Select Security Type    ${Trx1_Security_Type}
    Comment    Select Security Sub Type    ${Trx1_Security_SubType}
    Comment    Select Security Currency    ${Trx1_Security_Currency}
    Comment    Set Security Name    ${Trx1_Security_Name}
    Comment    Set Security Description    ${Trx1_Security_Description}
    Comment    Set Security Gross Asset Value    ${Trx1_Valuation_Gross_Asset_Value}
    Comment    Select Security Valuation Method    ${Trx1_Valuation_Method}
    Comment    Set Security Valuation Date    ${Trx1_Valuation_Date}
    Comment    Set Security Lending Value    ${Trx1_Lending_Value}
    Comment    Set Security Lending Value Rationale    ${Trx1_Lending_Value_Rationale}
    Comment    Click Finish Button
    Comment    Wait Until Page Contains Element    ${Trx_Add_New_Security_Button}
    Click Next Button
    Wait Until Page Contains Element    ${Trx_Product_Level_Add_Fee_Item_Button}    120s    Add Fee Item in product level is not available
    Click Add Fee Item Button in Product Level Portlet
    Wait Until Page Contains Element    ${Trx_Product_Level_Fee1_Name_ListBox}    120s    Fee Name in product level is not available
    Select Product Level Fee Name - Row 1    ${Trx1_Product_Level_Fee1_Name}
    Click Add Fee Item Button in Other Fee Portlet
    Wait Until Page Contains Element    ${Trx_Other_Fee1_Recommended_Fee_ListBox}    120s    Fee Name in Other Fee portlet is not available
    Select Other Fee - \ Fee Name - Row 1    ${Trx1_Other_Fee1_Name}
    Click Save and Close Button

Click New Transaction Button
    Wait Until Element Is Visible    ${Trx_New_Transaction_Button}    120s    New Transaction button is not available
    Click Element    ${Trx_New_Transaction_Button}
    Wait Until Page Contains Element    ${Trx_Credit_Action_List}    120s    Credit Action Listbox is not available

Select Credit Action
    [Arguments]    ${Trx_Credit_Action_ENG}
    Select From List By Label    ${Trx_Credit_Action_List}    ${Trx_Credit_Action_ENG}
    Wait Until Page Contains Element    ${Trx_Original_Responsibility_Code_TextBox}

Set Original Responsibility Code in Loan Tab
    [Arguments]    ${Original_Responsibility_Code}
    Input Text    ${Trx_Original_Responsibility_Code_TextBox}    ${Original_Responsibility_Code}

Set Originating Transit in Loan Tab
    [Arguments]    ${Originating_Transit_Code}    ${Originating_Transit}
    Click Element    ${Trx_Originating_Transit_Search_Img}
    Unselect Frame
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Input Text    ${Search_Branch_Code_TextBox}    ${Originating_Transit_Code}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Originating_Transit}    ${Search_Result_Link_Suffix}
    Wait Until Page Contains Element    ${Search_Result_Element}    30s    Search did not return results
    Click Element    ${Search_Result_Element}
    Select ComC Window
    Select Finance Center Frame

Select Financing Type
    [Arguments]    ${Trx_Financing_Type}
    Select From List By Label    ${Trx_Financing_Type_ListBox}    ${Trx_Financing_Type}
    Sleep    3s    Wait for the page to blink and load

Select Purpose Code
    [Arguments]    ${Trx_Purpose_Code}
    Select From List By Label    ${Trx_Purpose_Code_ListBox}    ${Trx_Purpose_Code}
    Sleep    3s    Wait for the page to blink and load

Select Product
    [Arguments]    ${Trx_Product}
    Select From List By Label    ${Trx_Product_ListBox}    ${Trx_Product}
    Wait Until Page Contains Element    ${Trx_Documentation_Prepared_By_ListBox}    600s    After selecting product, wait until the remaining fields loaded.

Select Documentation Prepared By
    [Arguments]    ${Trx_Documentation_Prepared_By}
    Select From List By Label    ${Trx_Documentation_Prepared_By_ListBox}    ${Trx_Documentation_Prepared_By}
    Sleep    3s

Select Loan Indicator
    [Arguments]    ${Trx_Loan_Indicator}
    Select From List By Label    ${Trx_Loan_Indicator_ListBox}    ${Trx_Loan_Indicator}
    Sleep    3s

Set Amended Applied for Amount
    [Arguments]    ${Trx_Amended_Applied_For_Amount}
    Input Text    ${Trx_Amended_Applied_For_Amount_TextBox}    ${EMPTY}
    Input Text    ${Trx_Amended_Applied_For_Amount_TextBox}    ${Trx_Amended_Applied_For_Amount}

Set Cost of Funds
    [Arguments]    ${Trx_Cost_Of_Funds}
    Input Text    ${Trx_Cost_Of_Funds_TextBox}    ${Trx_Cost_Of_Funds}
    Press Key    ${Trx_Cost_Of_Funds_TextBox}    \\09
    Sleep    6s    Wait for the page to blink and populates other fields

Set Amended Maximum Term
    [Arguments]    ${Trx_Amended_Maximum_Term}
    Click Element    ${Trx_Amended_Maximum_Term_TextBox}
    Sleep    4s
    Input Text    ${Trx_Amended_Maximum_Term_TextBox}    ${Trx_Amended_Maximum_Term}

Set New Maximum Amortization
    [Arguments]    ${Trx_New_Maximum_Amortization}
    Input Text    ${Trx_New_Maximum_Amortization_TextBox}    ${Trx_New_Maximum_Amortization}

Set New Term Structure Additional Comments
    [Arguments]    ${Trx_NEW_Term_Structure_Additional_Comments}
    Input Text    ${Trx_NEW_Term_Structure_Additional_Comments_TextBox}    ${Trx_NEW_Term_Structure_Additional_Comments}

Click Next Button
    Wait Until Element Is Visible    ${Trx_Next_Button}    120s    Next button is not available
    Click Element    ${Trx_Next_Button}

Click Add Security Button
    Wait Until Element Is Visible    ${Trx_Add_New_Security_Button}    120s    Add New Security button is not available
    Click Element    ${Trx_Add_New_Security_Button}
    Wait Until Page Contains Element    ${Trx_Security_Type_ListBox}    120s    Security Type Listbox is not available

Select Security Type
    [Arguments]    ${Trx_Security_Type}
    Select From List By Label    ${Trx_Security_Type_ListBox}    ${Trx_Security_Type}
    Sleep    3s    Wait for the page to blink and load

Select Security Sub Type
    [Arguments]    ${Trx_Security_SubType}
    Select From List By Label    ${Trx_Security_SubType_ListBox}    ${Trx_Security_SubType}
    Sleep    3s    Wait for the page to blink and load

Select Security Currency
    [Arguments]    ${Trx_Security_Currency}
    Select From List By Label    ${Trx_Security_Currency_ListBox}    ${Trx_Security_Currency}
    Sleep    3s    Wait for the page to blink and load

Set Security Name
    [Arguments]    ${Trx_Security_Name}
    Input Text    ${Trx_Security_Name_TextBox}    ${Trx_Security_Name}

Set Security Description
    [Arguments]    ${Trx_Security_Description}
    Input Text    ${Trx_Security_Description_TextBox}    ${Trx_Security_Description}

Set Security Gross Asset Value
    [Arguments]    ${Trx_Valuation_Gross_Asset_Value}
    Input Text    ${Trx_Valuation_Gross_Asset_Value_TextBox}    ${Trx_Valuation_Gross_Asset_Value}

Select Security Valuation Method
    [Arguments]    ${Trx_Valuation_Method}
    Select From List By Label    ${Trx_Valuation_Method_ListBox}    ${Trx_Valuation_Method}
    Sleep    3s    Wait for the page to blink and load

Set Security Valuation Date
    [Arguments]    ${Trx_Valuation_Date}
    Input Text    ${Trx_Valuation_DateField}    ${EMPTY}
    Input Text    ${Trx_Valuation_DateField}    ${Trx_Valuation_Date}
    Sleep    5s

Set Security Lending Value
    [Arguments]    ${Trx_Lending_Value}
    Click Element    ${Trx_Lending_Value_TextBox}
    Sleep    2s
    Press Key    ${Trx_Lending_Value_TextBox}    \\1
    Press Key    ${Trx_Lending_Value_TextBox}    \\127
    Press Key    ${Trx_Lending_Value_TextBox}    ${Trx_Lending_Value}
    Press Key    ${Trx_Lending_Value_TextBox}    \\09
    Sleep    5s    Wait for the blink to load after the lending value is set

Set Security Lending Value Rationale
    [Arguments]    ${Trx_Lending_Value_Rationale}
    Input Text    ${Trx_Lending_Value_Rationale_TextBox}    ${Trx_Lending_Value_Rationale}
    Sleep    5s    Wait for the blink to load after the lending value is set

Click Finish Button
    Wait Until Element Is Visible    ${Trx_Finish_Button}    120s    Next button is not available
    Click Element    ${Trx_Finish_Button}

Click Add Fee Item Button in Product Level Portlet
    Wait Until Element Is Visible    ${Trx_Product_Level_Add_Fee_Item_Button}    120s    Product Level Add Fee Item button is not available
    Click Element    ${Trx_Product_Level_Add_Fee_Item_Button}

Select Product Level Fee Name - Row 1
    [Arguments]    ${Trx_Product_Level_Fee_Name}
    Select From List By Label    ${Trx_Product_Level_Fee1_Name_ListBox}    ${Trx_Product_Level_Fee_Name}
    Sleep    5s

Click Add Fee Item Button in Other Fee Portlet
    Wait Until Element Is Visible    ${Trx_Other_Fee_Add_Fee_Item_Button}    120s    Other Fee - Add Fee Item button is not available
    Click Element    ${Trx_Other_Fee_Add_Fee_Item_Button}

Select Other Fee - \ Fee Name - Row 1
    [Arguments]    ${Trx_Other_Fee_Name}
    Select From List By Label    ${Trx_Other_Fee1_Recommended_Fee_ListBox}    ${Trx_Other_Fee_Name}
    Sleep    5s

Input Text after clearing contents
    [Arguments]    ${Input_Locator}    ${Input_Text}
    [Documentation]    This function clears the existing contents in the input field using press key. After clearing, it sets the given input text.
    #Enables the element
    Click Element    ${Input_Locator}
    Sleep    2s
    #Press 'Ctrl+A'
    Press Key    ${Input_Locator}    \\1
    #Press Delete key
    Press Key    ${Input_Locator}    \\127
    #Input the Text Value
    Press Key    ${Input_Locator}    ${Input_Text}
    #Press Tab key
    Press Key    ${Input_Locator}    \\09

Get Transaction ID - 1
    ${Transaction_ID_1}=    Selenium2Library.Get Element Attribute    ${App_Details_Trx1_Link}@text
    Log    ${Transaction_ID_1}
    Set Suite Variable    ${Transaction_ID_1}

Get Transaction ID - 2
    ${Transaction_ID_2}=    Selenium2Library.Get Element Attribute    ${App_Details_Trx2_Link}@text
    Log    ${Transaction_ID_2}
    Set Suite Variable    ${Transaction_ID_2}

Navigate to Workflow Tab
    Wait Until Page Contains Element    ${Tab_Workflow}    120s    Workflow Tab failed to display
    Mouse Down    ${Tab_Workflow}
    Mouse Up    ${Tab_Workflow}
    #Wait Until Page Does Not Contain Element    ${Workflow_Processing_Text}    600s    Workflow tab did not load within 10 minutes
    #Wait Until Page Contains Element    ${Workflow_Table_Footer_Block}    600s    Workflow tab did not load within 10 minutes
    ${Bln_Status}    Run Keyword and Return Status    Wait until page contains element    ${Workflow_Refresh_Button}    20s    Refresh button not displayed.
    Run Keyword If    "${Bln_Status}"=="False"    Mouse Down    ${Tab_Workflow}
    Run Keyword If    "${Bln_Status}"=="False"    Mouse Up    ${Tab_Workflow}
    Run Keyword If    "${Bln_Status}"=="False"    Wait until page contains element    ${Workflow_Refresh_Button}    120s    Refresh button not displayed.

Navigate to Status Tab
    Click Element    ${Tab_Status}
    Wait Until Page Contains Element    ${Tab_Status_Page_Verification_Object}    30s    Status Page did not load properly

Click Edit Button
    Wait Until Element is Visible    ${Button_Edit}    20s
    Click Element    ${Button_Edit}
    ${Bln_Status}    Run Keyword and Return Status    Wait Until Element is Visible    ${Button_Save}    10s
    Run Keyword Unless    ${Bln_Status}    Click Element    ${Button_Edit}
    Run Keyword Unless    ${Bln_Status}    Wait Until Element is Visible    ${Button_Save}    50s

Click Save Button
    Wait Until Keyword Succeeds    2x    5s    Wait Until Element is Visible    ${Button_Save}    50s
    Wait Until Keyword Succeeds    2x    5s    Click Element    ${Button_Save}
    ${Bln_Status}    Run Keyword and Return Status    Wait Until Element is Visible    ${Button_Edit}    10s
    Run Keyword Unless    ${Bln_Status}    Wait Until Keyword Succeeds    2x    5s    Click Element    ${Button_Save}
    Run Keyword Unless    ${Bln_Status}    Wait Until Element is Visible    ${Button_Edit}    20s

Check No Guarantor Qualifies for FACT Risk Assessment Checkbox
    Wait Until Page Contains Element    ${Analysis_No_Guarantor_Qualifies_Checkbox}
    Select Checkbox    ${Analysis_No_Guarantor_Qualifies_Checkbox}

Uncheck No Guarantor Qualifies for FACT Risk Assessment Checkbox
    Wait Until Page Contains Element    ${Analysis_No_Guarantor_Qualifies_Checkbox}
    UnSelect Checkbox    ${Analysis_No_Guarantor_Qualifies_Checkbox}

Verify Active Task - Clear credit analysis checklist
    ${Element_Expected}=    Catenate    SEPARATOR=    ${Workflow_Clear_credit_analysis_checklist_Link}    ${Workflow_Suffix_Ancestor_TR1}    ${Workflow_Suffix_Active_Status}
    Wait Until Page Contains Element    ${Element_Expected}    300s    Clear credit analysis checklist task is active
    Click Element    ${Element_Expected}
    Capture Page Screenshot

Navigate to Checklist Tab
    Click Element    ${Tab_Checklist}
    ${Bln_Status}    Run Keyword and Return Status    Wait Until Page Contains Element    ${Tab_Checklist_Page_Verification_Object}    20s    Checklist Page did not load properly
    Run Keyword Unless    ${Bln_Status}    Click Element    ${Tab_Checklist}
    Run Keyword Unless    ${Bln_Status}    Wait Until Page Contains Element    ${Tab_Checklist_Page_Verification_Object}    30s

Wait for Workflow Processing
    ${Bln_Status}    Run Keyword and Return Status    Wait Until element is Visible    ${Workflow_Processing_Text}    10s    Workflow Processing text is not visible
    Run Keyword if    ${Bln_Status}    Wait Until Page Does Not Contain Element    ${Workflow_Processing_Text}    600s    Workflow tab did not load within 10 minutes
    Sleep    10s

Click FACT Edit Button
    Wait Until Page Contains Element    ${FACT_Footer_Edit_Button}
    Click Element    ${FACT_Footer_Edit_Button}
    Wait Until Page Contains Element    ${FACT_Footer_Save_Button}

Verify No Guarantor Qualifies for FACT Risk Assessment Checkbox is Checked
    Wait Until Page Contains Element    ${Analysis_No_Guarantor_Qualifies_Checkbox}
    Checkbox Should Be Selected    ${Analysis_No_Guarantor_Qualifies_Checkbox}

Verify No Guarantor Qualifies for FACT Risk Assessment Checkbox is Not Checked
    Wait Until Page Contains Element    ${Analysis_No_Guarantor_Qualifies_Checkbox}
    Checkbox Should Not Be Selected    ${Analysis_No_Guarantor_Qualifies_Checkbox}

Navigate to Relationship Tab
    Click Element    ${Tab_Relationships}
    Wait Until Page Contains Element    ${Tab_Relationships_Page_Verification_Object}    30s    Relationships Tab did not load properly

Click Add New Relationships Button
    Wait Until Element Is Visible    ${Relationships_Add_New_Relationships_Button}    120s    Add New Relationships button is not available
    Click Element    ${Relationships_Add_New_Relationships_Button}

Add New Relationships - Individual
    [Arguments]    ${Customer_Search_Type}    ${First_Name}    ${Last_Name}    # ${Customer_Search_Type} - Choose the type of search that should occur i.e. Customer Connect or Commercial Connect
    Click Add New Relationships Button
    Select From List By Label    ${Deals_Customer_SearchType}    ${Customer_Search_Type}
    Click Element    ${Deals_Customer_Search_Image}
    Unselect Frame
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Set First Name in Search Panel    ${First_Name}
    Set Last Name in Search Panel    ${Last_Name}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${First_Name}    \    ${Last_Name}
    ...    ${Search_Result_Link_Suffix}
    Wait Until Page Contains Element    ${Search_Result_Element}    30s    Search did not return results
    Click Element    ${Search_Result_Element}

Click First Transaction ID
    Comment    This keyword click the first transaction present in the Finance Request
    Wait Until Page Contains Element    ${App_Details_Trx1_Link}    15s    Transaction ID is not displayed.
    Click Element    ${App_Details_Trx1_Link}

Set Industry/Franchise Name
    Wait Until Page Contains Element    ${Cus_IndustryFranchiseName_TextBox}    15s    Industry/Franchise Name field not displayed.
    Wait Until Page Contains Element    ${Cus_IndustryFranchiseName_SearchImage}    15s    Industry/Franchise Name search image not displayed.
    Click Element    ${Cus_IndustryFranchiseName_SearchImage}
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Input Text    ${Searh_IndustryFranchise Name_TextBox}    ${Cus_IndustryFranchise_Name}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    Wait Until Page Contains Element    ${Search_Result_Link}    30s    Search Result link should be present
    Click Element    ${Search_Result_Link}
    Capture Page Screenshotick Save button to verify error message
    Wait Until Page Contains Element    ${Button_Save}    15s    Save button not displayed.
    Click Element    ${Button_Save}

Click Current Customer
    Select Navigation Frame
    Wait Until Page Contains Element    ${Common_TopLeft_CustomerName}    15s    Customer Link is not displayed.
    Click Element    ${Common_TopLeft_CustomerName}
    Select Finance Center Frame
    Wait Until Page Contains    ${Cus_Customer Type_Org_Text}    15s    Customer Type is not Organization.

Set Specialized Financing
    Wait Until Page Contains Element    ${Cus_SpecializedFinancing_List}    15s    Specialized Financing field not displayed.
    Select From List By Label    ${Cus_SpecializedFinancing_List}    ${Cus_SpecializedFinancing}
    Sleep    5s
    Capture Page Screenshot

Click Back Button
    Wait Until Page Contains Element    ${Button_Back}    15s    Back button not displayed.
    Click Element    ${Button_Back}

Uncheck the active checkbox if checked
    Select Finance Center Frame
    Comment    Wait until page contains element    ${Workflow_Refresh_Button}    10s    Refresh button not displayed.
    Comment    Click Element    ${Workflow_Refresh_Button}
    Sleep    5
    Wait until page contains element    ${Workflow_Active_Checkbox}    120s    Active checkbox not displayed.
    ${ActiveChecked}    Run Keyword and Return Status    Checkbox should be selected    ${Workflow_Active_Checkbox}
    Run Keyword If    ${ActiveChecked}    Unselect checkbox    ${Workflow_Active_Checkbox}
    Click Element    ${Workflow_Refresh_Button}
    Sleep    10s
    Wait until page contains element    ${Workflow_Active_Checkbox}    120s    Active checkbox not displayed.

Check the active checkbox if unchecked
    Select Finance Center Frame
    Wait until page contains element    ${Workflow_Refresh_Button}    10s    Refresh button not displayed.
    #Click Element    ${Workflow_Refresh_Button}
    Sleep    5s
    Wait until page contains element    ${Workflow_Active_Checkbox}    10s    Active checkbox not displayed.
    ${ActiveUnchecked}    Run Keyword and Return Status    Checkbox should not be selected    ${Workflow_Active_Checkbox}
    Run keyword if    ${ActiveUnchecked}    Select checkbox    ${Workflow_Active_Checkbox}
    Click Element    ${Workflow_Refresh_Button}
    Sleep    5s
    Wait until page contains element    ${Workflow_Active_Checkbox}    120s    Active checkbox not displayed.

Input Exposure Details
    [Arguments]    ${Company_Name}
    Wait until page contains    ${Expo_CreditExposure_Text}    10s    Credit - Exposure screen failed to display.
    Wait until page contains element    ${Expo_CalculateExposure_Btn}    10s    Calculate Exposure button failed to display.
    Click Button    ${Expo_CalculateExposure_Btn}
    Wait until page contains    ${Expo_ConnectionSummary_Text}    10s    Connection Summary screen failed to display.
    Wait Until Element is Visible    ${Expo_Name_TextBox}    10s    Connection Summary screen failed to display.
    Input Text    ${Expo_Name_TextBox}    ${Company_Name}
    Press Key    ${Expo_Name_TextBox}    \\09
    ${DB_UAmt_Count}    Get Matching Xpath Count    ${Expo_DB_UAmt_TextBox_Count}
    : FOR    ${INDEX}    IN RANGE    1    ${DB_UAmt_Count}+1
    \    Log    ${INDEX}
    \    Run Keyword If    ${DB_UAmt_Count} > 0    Input Text    ${Expo_DB_UAmt_TextBox}[${INDEX}]    0
    Click Save Button
    Wait until page contains element    ${Expo_CalculateExposure_Btn}    10s    Calculate Exposure button failed to display.
    Navigate to Workflow tab

Click Save and Refresh Button
    Wait Until Page Contains Element    ${Button_Save_and_Refresh}    15s    Save and Refresh Button not displayed
    Click Element    ${Button_Save_and_Refresh}
    Wait Until Page Contains Element    ${Button_Save_and_Refresh}    15s    Save and Refresh Button not displayed

Click Save and Close Button
    Wait Until Page Contains Element    ${Button_Save_and_Close}    15s    Save and Close button not displayed.
    Click Element    ${Button_Save_and_Close}
    Wait Until Page Contains Element    ${Button_Edit}

Navigate to Teams tab
    Wait Until Page Contains Element    ${Tab_Teams_Text}    10s    Teams tab failed to display.
    Click Element    ${Tab_Teams_Text}
    Wait Until Element is Visible    ${Teams_CAM_RespPrimMem}    50s

Navigate to App Details tab
    Search Request No
    Comment    Wait Until Page Contains Element    ${Tab_AppDetails_Text}    10s    Application Details tab failed to display.
    Comment    Click Element    ${Tab_AppDetails_Text}
    Comment    Wait Until Page Contains Element    ${App_Details_Display_Cancelled_Records_Label}    120s    App Details tab is not displayed

Click Request Pricing Button
    Wait Until Page Contains Element    ${Analysis_RequestPricing_Btn}    15s    Request Pricing button not displayed.
    Click Element    ${Analysis_RequestPricing_Btn}
    Sleep    5s

Click Request Decision Button
    Wait Until Page Contains Element    ${Analysis_RequestDecision_Btn}    15s    Request Decision button not displayed.
    Click Element    ${Analysis_RequestDecision_Btn}
    Sleep    5s

Click View Decision/Pricing Messages Button
    Wait Until Page Contains Element    ${Analysis_ViewRequestDecisionMsg_Btn}    15s    View Decision/Pricing Messages Button button not displayed.
    Click Element    ${Analysis_ViewRequestDecisionMsg_Btn}

Verify portlet and business message in Decision/Pricing Messages screen
    Wait Until Page Contains    ${Analysis_Decision/Pricing Messages_Text}    15s    Decision/Pricing Messages screen failed to display.
    Wait Until Page Contains Element    ${Analysis_DateTime_Text}    15s    Date/Time field is not displayed in Decision/Pricing Messages screen.
    Wait Until Page Contains Element    ${Analysis_Message_Text}    15s    Message field is not displayed in Decision/Pricing Messages screen.
    Wait Until Page Contains Element    ${Analysis_SystemMessageCode_Text}    15s    System Message Code field is not displayed in Decision/Pricing Messages screen.
    Wait Until Page Contains    ${Analysis_DecisionPricingBusinessMsg_Text}    15s    Expected Decision or Pricing Business Message is not displayed.
    Wait Until Page Contains    ${Analysis_SystemMessageBusinessCode_Text}    15s    Expected System Message Code is not displayed.
    Click Back Button

Verify Personal Guarantors portlet in Analysis Tab
    Click Edit Button
    Wait Until Page Contains Element    ${Analysis_PersonalGuarantors_Text}    15s    Personal Guarantors portlet is not displayed.
    Wait Until page Contains Element    ${Analysis_NoGuarantorQualifies_Ckbox}    15s    No Guarantor Qualifies for FACT Risk Assessment checkbox failed to display.
    Click Cancel Button

Verify Personal Guarantors for FACT Risk Assessment and Adjudication portlet in Analysis tab
    Click Edit Button
    Select Finance Center Frame
    Wait Until page Contains Element    ${Analysis_NoGuarantorQualifies_Ckbox}    15s    No Guarantor Qualifies for FACT Risk Assessment checkbox failed to display.
    Unselect checkbox    ${Analysis_NoGuarantorQualifies_Ckbox}
    Sleep    2s
    Wait Until Page Contains Element    ${Analysis_PersonalGuarantorsFACT_Text}    15s    Personal Guarantors for FACT Risk Assessment and Adjudication portlet failed to display.
    Wait Until Page Contains Element    ${Analysis_GuarantorFACTRiskAssessment_Ckbox}    15s    Guarantor for FACT Risk Assessment checkbox failed to display.
    ${GuarantorFACTRiskAssessmentUnchecked}    Checkbox should not be selected    ${Analysis_GuarantorFACTRiskAssessment_Ckbox}
    Run keyword if    '${GuarantorFACTRiskAssessmentUnchecked}'    Select checkbox    ${Analysis_GuarantorFACTRiskAssessment_Ckbox}
    Sleep    2s
    ${GuarantorFACTRiskAssessmentChecked}    Checkbox should be selected    ${Analysis_GuarantorFACTRiskAssessment_Ckbox}
    Run keyword if    '${GuarantorFACTRiskAssessmentChecked}'    Unselect checkbox    ${Analysis_GuarantorFACTRiskAssessment_Ckbox}
    Sleep    2s
    Wait Until Page Contains Element    ${Analysis_GuarantorForAdjudication_Ckbox}    15s    Guarantor for Adjudication checkbox failed to display.
    ${GuarantorForAdjudicationChecked}    Checkbox should be selected    ${Analysis_GuarantorForAdjudication_Ckbox}
    Run keyword if    '${GuarantorForAdjudicationChecked}'    Unselect checkbox    ${Analysis_GuarantorForAdjudication_Ckbox}
    Sleep    2s
    ${GuarantorForAdjudicationUnchecked}    Checkbox should not be selected    ${Analysis_GuarantorForAdjudication_Ckbox}
    Run keyword if    '${GuarantorForAdjudicationUnchecked}'    Select checkbox    ${Analysis_GuarantorForAdjudication_Ckbox}
    Sleep    2s
    Click Cancel Button

Click Cancel Button
    Wait Until Page Contains Element    ${Button_Cancel}    15s    Cancel button not displayed.
    Click Element    ${Button_Cancel}
    Wait Until Page Contains Element    ${Button_Edit}

Click Second Transaction ID
    Comment    This keyword click the second transaction present in the Finance Request
    Wait Until Page Contains Element    ${App_Details_Trx2_Link}    15s    Transaction ID is not displayed.
    Click Element    ${App_Details_Trx2_Link}

Get User from Teams Tab
    [Arguments]    ${User_Locator}
    Select Finance Center Frame
    Navigate to Teams tab
    ${Expected_User}    Get Text    ${User_Locator}
    Set Test Variable    ${Expected_User}

Click Third Transaction ID
    Comment    This keyword click the third transaction present in the Finance Request
    Wait Until Page Contains Element    ${App_Details_Trx3_Link}    15s    Transaction ID is not displayed.
    Click Element    ${App_Details_Trx3_Link}

Navigate to Funds Tab
    Click Element    ${Tab_Funds_Text}
    ${Bln_Status}    Run Keyword and Return Status    Wait Until Element is Visible    ${Funds_LoanProceeds_PortletName}    10s    Funds tab is not displayed
    Run Keyword Unless    ${Bln_Status}    Click Element    ${Tab_Funds_Text}
    Run Keyword Unless    ${Bln_Status}    Wait Until Element is Visible    ${Funds_LoanProceeds_PortletName}    100s    Funds tab is not displayed

Verify the Loan Proceeds portlet
    Wait Until Page Contains Element    ${Funds_LoanProceeds_PortletName}    30s    Loan Proceeds portlet is not present.

Verify Loan Proceeds Type field
    Verify Dropdown field    ${Funds_Label_LoanProceedsType}    ${Funds_Dropdown_LoanProceedsType}
    @{Actual_List_Values}    Get List Items    ${Funds_Dropdown_LoanProceedsType}
    @{Expected_List_Values}    Split String    ${Funds_Dropdown_LoanProceedsType_Values}    |
    Lists Should be Equal    ${Actual_List_Values}    ${Expected_List_Values}    Dropdown Values do not match with the requirement
    Element Should Be Enabled    ${Funds_Dropdown_LoanProceedsType}

Search Finance Trx No
    Unselect Frame
    Select Footer Frame
    Input Text    ${Footer_Trx_No_Textbox}    ${Search_Finance_Trx_No}
    Click Element    ${Footer_Trx_No_Go_Button}
    Unselect Frame
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Tab_Loan Details_Masterline}    120s    Transaction search not successful

Set Term Of Loan
    [Arguments]    ${Trx_Term_Of_Loan}
    Click Element    ${Trx_Term_Of_Loan_TextBox}
    Sleep    4s
    Press Key    ${Trx_Term_Of_Loan_TextBox}    \\09
    Wait Until Keyword Succeeds    3x    5s    Input Text    ${Trx_Term_Of_Loan_TextBox}    ${Trx_Term_Of_Loan}
    Press Key    ${Trx_Term_Of_Loan_TextBox}    \\09

Navigate to Security Analysis Tab
    Click Element    ${Tab_Security_Analysis}
    Wait Until Page Contains Element    ${Tab_Security_Analysis_Verification_Object}    600s    Security Analysis tab did not load within 10 minutes

Click Security Item Link on Related party Security applied to this Product
    [Arguments]    ${Collateral_Link}
    Wait Until Page Contains Element    ${SecurityAnalysis_RelatedParty_Portlet}    30s    "Related party Security Applied to this product" portlet is not displayed on Security Analysis tab
    Wait Until Page Contains Element    ${Collateral_Link}
    Click Element    ${Collateral_Link}

Select Customer for Security Owner
    Click Element    ${Security_Owner_Search_Image}
    Unselect Frame
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Input Text    ${Search_Company_Name_TextBox}    ${Company_Name}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Company_Name}    ${Search_Result_Link_Suffix}
    Wait Until Page Contains Element    ${Search_Result_Element}    30s    Search did not return results
    Click Element    ${Search_Result_Element}

Click Close Button
    Wait Until Page Contains Element    ${Button_Close}    30s    Back Button is not available
    Click Button    ${Button_Close}

Verify Field Label
    [Arguments]    ${Field_Label}
    Element Should be Visible    ${Field_Label}

Verify Field Editable
    [Arguments]    ${Field}
    Element Should be Enabled    ${Field}

Click App Details ViewEdit Link
    Wait Until Page Contains Element    ${App_Details_Trx1_ViewEdit_Link}    30s    Back Button is not available
    Click Element    ${App_Details_Trx1_ViewEdit_Link}

Click Workflow Refresh Button
    Wait Until Page Contains Element    ${Workflow_Refresh_Button}    30s    Back Button is not available
    Click Button    ${Workflow_Refresh_Button}
    Sleep    10s

Fill Masterline - Description of Use
    Wait Until Page Contains Element    ${Masterline_Description of Use}    60s    Master Line - Description of Use portlet not available in Masterline tab
    Input Text    ${Masterline_Description of Use}    ${Description of Use}

Select from List Yes if Is Masterline Readvancable Empty
    Sleep    10s
    ${Bln_Status}    Run Keyword and Return Status    Element should be visible    ${Masterline_Select_Yes_Is Masterline Readvancable}
    Run Keyword If    ${Bln_Status}    Run Keyword    Get Value from Readvanceable field
    Run Keyword If    ${Bln_Status}    Run Keyword    Select Masterline Readvanceable field
    Sleep    10s

Get Value from Readvanceable field
    ${Yes_ML Re}    Get Selected List Value    ${Masterline_Select_Yes_Is Masterline Readvancable}
    Set Test Variable    ${Yes_ML Re}

Select Masterline Readvanceable field
    Run Keyword If    "${Yes_ML Re}" =="${EMPTY}"    Select From List by Label    ${Masterline_Select_Yes_Is Masterline Readvancable}    ${Yes to Is Masterline Readvancable}

Fill benefit a Third Party in Masterline
    Select from List by Label    ${Masterline_Third Party}    Yes
    Sleep    10s

Input Account Number in Loan Details tab
    [Arguments]    ${AccNo_Value}
    ${Bln_Status}    Run Keyword and Return Status    Textfield Value Should Be    ${Trx_AccountNumber_TextBox}    ${EMPTY}
    Run Keyword If    ${Bln_Status}==False    Clear Element Text    ${Trx_AccountNumber_TextBox}
    Press Key    ${Trx_AccountNumber_TextBox}    ${AccNo_Value}
    Click Element    ${LoanDetails_AccNo_Label}

Click Finance Request No in Loan Details
    Wait Until Page Contains Element    ${LoanDetails_FinReq_Link}
    ${Fin_Req_No}    Get Text    ${LoanDetails_FinReq_Link}
    Click Link    ${LoanDetails_FinReq_Link}
    Wait Until Page Contains Element    ${App_Details_Trx1_Link}    150s    Application Details tab is not displayed
    Set Test Variable    ${Fin_Req_No}

Add New Relationships - Customer Relationships(Individual)
    [Arguments]    ${Customer_Search_Type}    ${First_Name}    ${Last_Name}    # ${Customer_Search_Type} - Choose the type of search that should occur i.e. Customer Connect or Commercial Connect
    Click Add New Relationships Button
    Select Customer Search Type Before Search    ${Customer_Search_Type}
    Search Customer by First and Last Name    ${First_Name}    ${Last_Name}
    Select ComC Window
    Select Finance Center Frame

Search Customer by First and Last Name
    [Arguments]    ${First_Name}    ${Last_Name}
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Set First Name in Search Panel    ${First_Name}
    Set Last Name in Search Panel    ${Last_Name}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Full_Name}=    Catenate    ${First_Name}    ${Last_Name}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Full_Name}    ${Search_Result_Link_Suffix}
    Wait Until Page Contains Element    ${Search_Result_Element}    30s    Search did not return results
    Click Element    ${Search_Result_Element}

Select Customer Search Type Before Search
    [Arguments]    ${Customer_Search_Type}    # ${Customer_Search_Type} - Choose the type of search that should occur i.e. Customer Connect or Commercial Connect
    Select From List By Label    ${Deals_Customer_SearchType}    ${Customer_Search_Type}
    Click Element    ${Deals_Customer_Search_Image}
    Unselect Frame

Click Application Relationships Add Line Button
    Wait Until Element Is Visible    ${Relationships_Application_Add_Line_Button}    120s    Application - Relationships : Add Line button is not available
    Click Element    ${Relationships_Application_Add_Line_Button}
    Sleep    3s    Wait until the row gets added

Add Application Relationship and update Ownership
    [Arguments]    ${Relationship_Name_To_Select}    ${Relationship_Type_To_Select}
    Wait Until Page Contains Element    ${Relationships_Application_Row_1_Name_Listbox}    120s    Application - Relationships : Row 1- Name listbox is not available
    ${Rel_Count}    Get Matching Xpath Count    ${Relationships_Application_Row_1_Name_Listbox}
    ${Actual_RelnName}    Catenate    xpath=(${Relationships_Application_Row_1_Name_Listbox})    [${Rel_Count}]
    ${Actual_Owner}    Catenate    xpath=(${Relationships_Application_Row_1_Relationship_Owner_TextBox})    [${Rel_Count}]
    ${Actual_RelnType}    Catenate    xpath=(${Relationships_Application_Row_1_Relationship_Type_Listbox})    [${Rel_Count}]
    ${Actual_Signer}    Catenate    xpath=(${Relationships_Application_Row_1_Signer_Checkbox})    [${Rel_Count}]
    ${Actual_Authorization}    Catenate    xpath=(${Relationships_Application_Row_1_Relationship_Authorization_Checkbox})    [${Rel_Count}]
    Select From List By Label    ${Actual_RelnName}    ${Relationship_Name_To_Select}
    Input Text    ${Actual_Owner}    ${Relationships_1_Owner}
    Select From List By Label    ${Actual_RelnType}    ${Relationship_Type_To_Select}
    Run Keyword If    '${Relationships_1_Signer}'=='ON'    Select Checkbox    ${Actual_Signer}
    Run Keyword If    '${Relationships_1_Signer}'=='OFF'    Unselect Checkbox    ${Actual_Signer}
    Run Keyword If    '${Relationships_1_Authorization}'=='ON'    Select Checkbox    ${Actual_Authorization}
    Run Keyword If    '${Relationships_1_Authorization}'=='OFF'    Unselect Checkbox    ${Actual_Authorization}

Navigate to Credit Bureau tab
    Navigate to Analysis Tab
    Click View Analysis Detail Button
    Wait Until Page Contains Element    ${Tab_Credit_Bureau}    30s    Analysis Details screen did not appear
    Click Element    ${Tab_Credit_Bureau}

Click View Analysis Detail Button
    Wait Until Page Contains Element    ${Analysis_View_Analysis_Button}    30s    View Analysis Detail Button is not displayed
    Click Button    ${Analysis_View_Analysis_Button}

Navigate to Work Center
    Select Navigation Frame
    Click Image    ${nav_ReturnToWorkCenter}
    Unselect Frame
    Select Finance Center Frame

Navigate to To Do tab
    Click Element    ${Tab_ToDo}
    Wait Until Page Contains Element    ${ToDo_BlueRibbon_ToDo_Items}    200s    To Do tab did not appear

Click Finance Request No from Navigation Frame
    Select Navigation Frame
    Wait Until Element is Visible    ${Nav_Finance_Request_No}    15s
    Click Element    ${Nav_Finance_Request_No}
    Select Finance Center Frame
    Wait Until Element is Visible    ${App_Details_AppFee_Grp_Header}    120s    Application Details tab not displayed

Input Start Date in To Do tab
    [Arguments]    ${Date}
    Input Text    ${ToDo_TextBox_Start_Date}    ${Date}

Get Current Date Info
    ${Current_Date} =    Get Current Date
    ${Current_Date} =    Convert Date    ${Current_Date}    result_format=%m/%d/%Y
    ${Current_Date}=    Convert to String    ${Current_Date}
    Set Test Variable    ${Current_Date}

Click Filter Button
    Wait Until Page Contains Element    ${Button_Filter}    50s    Filter Button is not available
    Click Button    ${Button_Filter}

Clicking on Exposure Link
    click link    ${Exposure_Link}

Adding amount for Settlement Risk in Exposure
    Input Text    ${Settlement Risk_Product1}    ${Product1_Settlement Risk_Amt}
    Input Text    ${Settlement Risk_Product2}    ${Product2_Settlement Risk_Amt}
    Input Text    ${Settlement Risk_Product3}    ${Product3_Settlement Risk_Amt}

Enter the data in Background text field
    Input text    ${Analysis_Background_Textbox}    ${Analysis_Background}

Enter the data in Management text field
    Input text    ${Analysis_Management_Textbox}    ${Analysis_Management}

Enter the data in Money_Financial text field
    Input text    ${Analysis_Money_Financial_Textbox}    ${Analysis_Money_and_Financial}

Enter the data in Marketl text field
    Input text    ${Analysis_Market_Textbox}    ${Analysis_Market}

Enter the data in Materials text field
    Input text    ${Analysis_Materials_Textbox}    ${Analysis_Materials}

Click Request Decision button in the Analysis tab
    click button    ${Request_Decision_Button}
    Wait Until Page Contains Element    ${View Decision/Pricing Messages_Button}    40s    Error occured

Click Request Pricing button in the Analysis tab
    click button    ${Request_Pricing_Button}
    set selenium timeout    40s

Click Request Risk Rating button in the Analysis tab
    click button    ${Request_Risk_Rating_Button}
    set selenium timeout    40s

Clicking Clear button for Samu Team Lead Field
    click button    ${Samu_Team_Lead_Clear}

Clicking Search icon for Samu Team Lead Field
    click element    ${Samu_Team_Lead_Search}
    unselect frame
    select window    ${Search_Window_Title_ENG}
    select frame    ${Frame_SearchPanel}

Selecting Non Samu CAM
    Input text    ${Search_First_Name_TextBox}    ${Non_SAMU_CAM_User}

Selecting SAMU CAM
    Input text    ${Search_First_Name_TextBox}    ${SAMU_CAM_User}

Clicking link \ in the Search Results Frame
    click link    ${Search_Result_Link}
    set selenium timeout    10s

Navigate to the Customer tab
    click element    ${Tab_Customer}
    set selenium timeout    40s

Getting value of Risk Rating from the Customer tab
    ${cust_rating}=    Get text    ${Customer_Risk_Rating_Value}
    ${cust_rating_str}=    Convert to string    ${cust_rating}
    Set Test Variable    ${cust_rating_str}

Getting value of MSE from the Customer tab
    ${cust_MSE}=    get text    ${Customer_MSE_Value}
    ${cust_MSE_str}=    Convert to string    ${cust_MSE}
    Set Test Variable    ${cust_MSE_str}

Getting value of Risk Model from the Customer tab
    ${cust_model}=    get text    ${Customer_Model_Value}
    ${cust_model_str}=    Convert to string    ${cust_model}
    Set Test Variable    ${cust_model_str}

Getting value of Last Approved Risk rating Date from the Customer tab
    ${cust_date}=    get text    ${Customer_Last_Approved_Rating_Value}
    ${cust_date_str}=    Convert to string    ${cust_date}
    Set Test Variable    ${cust_date_str}

Getting value of Risk Rating from the Analysis tab
    ${analysis_rating}=    get text    ${Analysis_Risk_Rating}
    ${analysis_rating_str}=    Convert to string    ${analysis_rating}
    Set Test Variable    ${analysis_rating_str}

Getting value of MSE from the Analysis tab
    ${anal_MSE}=    get text    ${Analysis_MSE}
    ${anal_MSE_str}=    Convert to string    ${anal_MSE}
    Set Test Variable    ${anal_MSE_str}

Getting value of Risk Model from the Analysis tab
    ${analysis_model}=    get text    ${Analysis_Model}
    ${analysis_model_str}=    Convert to string    ${analysis_model}
    Set Test Variable    ${analysis_model_str}

Getting value of Last Approved Risk rating Date from the Analysis tab
    ${analysis_date}=    get text    ${Analysis_Rating_Date}
    ${analysis_date_str}=    Convert to string    ${analysis_date}
    Set Test Variable    ${analysis_date_str}

Changing the values of risk rating in Customer tab
    Input text    ${Cutomer_Rating_Textbox}    ${Customer_risk_rating_Updated}

Changing the values of MSE in Customer tab
    Input text    ${Cutomer_MSE_Textbox}    ${Customer_MSE_Updated}

Changing the values of Model in Customer tab
    Input text    ${Cutomer_Risk_Model_Textbox}    ${Customer_Model_Updated}

Changing the values of risk date in Customer tab
    Input text    ${Cutomer_Risk_Date_Edit}    ${Customer_Risk_date_Updated}

Check Guarantor for FACT Risk Assessment Checkbox(es)
    [Arguments]    ${row_number}    # row_number - row in which the checkbox is present
    ${ele_checkbox}=    catenate    SEPARATOR=    ${Analysis_Guarantors_for_FACT_Risk_Assessment_CheckBox_Prefix}    ${row_number}    ']
    Wait Until Page Contains Element    ${ele_checkbox}
    Select Checkbox    ${ele_checkbox}

Uncheck Guarantor for FACT Risk Assessment Checkbox(es)
    [Arguments]    ${row_number}    # row_number - row in which the checkbox is present
    ${ele_checkbox}=    catenate    SEPARATOR=    ${Analysis_Guarantors_for_FACT_Risk_Assessment_CheckBox_Prefix}    ${row_number}    ']
    Wait Until Page Contains Element    ${ele_checkbox}
    UnSelect Checkbox    ${ele_checkbox}

Navigate to Exceptions Tab
    Click Element    ${Tab_Trx_Exceptions}
    Wait Until Page Contains Element    ${Tab_Trx_Exceptions}    600s    Exceptions tab did not load within 10 minutes

Select Policy Checklist Name
    [Arguments]    ${Policy_Checklist_Name}
    Select From List By Label    ${Policy_Checklist_Name_Listbox}    ${Policy_Checklist_Name}

Click Generate List Button
    Wait Until Page Contains Element    ${Button_Generate_List}    30s    Generate List Button is not available
    Click Button    ${Button_Generate_List}

Fill Customer tab with Mandatory Inputs
    Click Edit Button
    Input Company Legal Name    ${Company_Name}
    Select Urban from Customer tab    ${General_Text_Yes}
    Search SIC Code    ${Customer_SIC_Code}
    Select Public Sector Entity(PSE)    ${Customer_PSE}
    Run Keyword Unless    "${Customer_Program_Code}"=="${EMPTY}"    Select Program Code    ${Customer_Program_Code}
    Run Keyword Unless    "${Customer_Number_of_Signatories}"=="${EMPTY}"    Input Number of Employees    ${Customer_Number_of_Signatories}
    Run Keyword Unless    "${Customer_Fiscal_Year_End}"=="${EMPTY}"    Input Fiscal Year End    ${Customer_Fiscal_Year_End}
    Select Ownership Structure    ${Customer_Ownership_Structure}
    Select Jurisdiction of Registration    ${Customer_Jurisdiction_of_Registration}
    Run Keyword Unless    "${Customer_Number_of_Signatories}"=="${EMPTY}"    Input Number of Signatories    ${Customer_Number_of_Signatories}
    Select/Deselect New Business Indicator Checkbox    ${Customer_New Business_Indicator}
    Input New Business Expiry Date    ${Customer_New_Business_Expiry_Date}
    Select Environment Risk Indicator    ${Customer_ERI}
    Run Keyword Unless    "${Customer_Industry_Franchise_Name}"=="${EMPTY}"    Search Industry/Franchise Name    ${Customer_Industry_Franchise_Name}
    Run Keyword Unless    "${Customer_Specialized_Financing}"=="${EMPTY}"    Select Specialized Financing    ${Customer_Specialized_Financing}
    Select Entity Segment    ${Customer_Entity_Segment}
    Select Restructured    ${General_Text_Yes}
    Run Keyword Unless    "${Customer_Customer_Since}"=="${EMPTY}"    Input Customer Since Date    ${Customer_Customer_Since}
    Input In Business Since Date    ${Customer_In_Business_Date}
    Run Keyword Unless    "${Customer_Yr_Mgmt_Strtd_Ind}"=="${EMPTY}"    Select Year Management Started in Industry    ${Customer_Yr_Mgmt_Strtd_Ind}
    Run Keyword Unless    "${Customer_Life_Cycle}"=="${EMPTY}"    Select Life Cycle    ${Customer_Life_Cycle}
    Input Annual Sales/Revenue    ${Customer_Annual_Sales_Revenue}
    Input Annual Sales/Revenue As of Date    ${Customer_Annual_Sales_Revenue_Date}
    Run Keyword Unless    "${Customer_Resp_Code}"=="${EMPTY}"    Input Responsibility Code    ${Customer_Resp_Code}
    Search Branch/Transit Code    ${Customer_Transit_Code}
    Run Keyword Unless    "${Customer_Initial_WatchList_Date}"=="${EMPTY}"    Input Initial Watch List Date    ${Customer_Initial_WatchList_Date}
    Run Keyword Unless    "${Customer_SAMU_Trfrd_Date}"=="${EMPTY}"    Input Date Transferred to SAMU    ${Customer_SAMU_Trfrd_Date}
    Run Keyword Unless    "${Customer_SAMU_Division}"=="${EMPTY}"    Select SAMU Division    ${Customer_SAMU_Division}
    Click Save Button

Navigate to Customer tab through Navigation Frame
    Search Request No
    Select Navigation Frame
    ${Customer_Name}    Get Text    ${Nav_Customer_Link}
    Click Element    ${Nav_Customer_Link}
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Button_Edit}    100s    Customer tab did not appear
    ${Customer_Name}    Split String    ${Customer_Name}
    Set Test Variable    ${Customer_Name}

Input Company Legal Name
    [Arguments]    ${Legal_Name}
    Input Text    ${Customer_TextBox_Legal_Name}    ${Legal_Name}

Select Urban from Customer tab
    [Arguments]    ${Y\N}
    Select From List By Label    ${Customer_ListBox_Urban}    ${Y\N}

Input Number of Employees
    [Arguments]    ${Number}
    Input Text    ${Customer_TextBox_Number_of_Employees}    ${Number}

Click Save and Refresh - Generic
    Click Button    ${Button_Save_and_Refresh}

Click Save and Close - Generic
    Click Button    ${Button_Save_and_Close}

Search SIC Code
    [Arguments]    ${SIC_Code}
    Click Link    ${Customer_SearchLink_SIC_Code}
    Select Search Window
    Select Search Panel Frame
    Input Text    ${Search_First_TextBox}    ${SIC_Code}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Search Result Frame
    Wait Until Page Contains Element    ${Search_Result_Link}
    Click Element    ${Search_Result_Link}
    #Unselect Frame
    Select ComC Window
    Select Finance Center Frame

Select Public Sector Entity(PSE)
    [Arguments]    ${PSE_Value}
    Select From List By Label    ${Customer_ListBox_PSE}    ${PSE_Value}

Select Ownership Structure
    [Arguments]    ${Ownership_Structure}
    Select From List By Label    ${Customer_ListBox_Ownership_Structure}    ${Ownership_Structure}
    Wait Until Page Contains Element    ${Customer_ListBox_Jurisdiction_of_Registration}    40s    Screen refresh after selection not successful

Select Jurisdiction of Registration
    [Arguments]    ${Jurisdiction_of_Registration}
    Select From List By Label    ${Customer_ListBox_Jurisdiction_of_Registration}    ${Jurisdiction_of_Registration}
    Wait Until Page Contains Element    ${Customer_ListBox_Ownership_Structure}    40s    Screen refresh after selection not successful

Input Number of Signatories
    [Arguments]    ${Number}
    Wait Until Element is Visible    ${Customer_TextBox_Number_of_Signatories}    20s
    InputText    ${Customer_TextBox_Number_of_Signatories}    ${Number}

Select/Deselect New Business Indicator Checkbox
    [Arguments]    ${ON/OFF}
    ${Bln_Status}    Run Keyword and Return Status    Checkbox Should Not Be Selected    ${Customer_Checkbox_New_Business_Indicator}
    Run Keyword If    '${Customer_New Business_Indicator}'=='ON' and ${Bln_Status}==True    Select Checkbox    ${Customer_Checkbox_New_Business_Indicator}
    Run Keyword If    '${Customer_New Business_Indicator}'=='OFF' and ${Bln_Status}==False    Unselect Checkbox    ${Customer_Checkbox_New_Business_Indicator}

Input New Business Expiry Date
    [Arguments]    ${Date}
    ${Bln_Status}    Run Keyword and Return Status    Checkbox Should Be Selected    ${Customer_Checkbox_New_Business_Indicator}
    Run Keyword If    ${Bln_Status}    Input Text    ${Customer_Checkbox_New_Business_Expiry_Date}    ${Date}

Select Environment Risk Indicator
    [Arguments]    ${ERI}
    Select From List By Label    ${Customer_Listbox_ERI}    ${ERI}

Search Industry/Franchise Name
    [Arguments]    ${Industry/Franchise_Code}
    Click Link    ${Customer_Link_Industry_Franchise_Name}
    Select Search Window
    Select Search Panel Frame
    Input Text    ${Search_First_TextBox}    ${Industry/Franchise_Code}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Search Result Frame
    Wait Until Page Contains Element    ${Search_Result_Link}
    Click Element    ${Search_Result_Link}
    #Unselect Frame
    Select ComC Window
    Select Finance Center Frame

Select Specialized Financing
    [Arguments]    ${Specialized_Financing}
    Select From List By Label    ${Customer_Listbox_Specialized_Financing}    ${Specialized_Financing}

Select Entity Segment
    [Arguments]    ${Entity_Segment}
    Select From List By Label    ${Customer_Listbox_Entity_Segment}    ${Entity_Segment}

Input Customer Since Date
    [Arguments]    ${Customer_Since}
    Input Text    ${Customer_Textbox_Customer_Since}    ${Customer_Since}

Input In Business Since Date
    [Arguments]    ${Date}
    Input Text    ${Customer_Textbox_In_Business_Date}    ${Date}

Select Year Management Started in Industry
    [Arguments]    ${Year}
    Select From List By Label    ${Customer_ListBox_Year_Mgmt_Strtd}    ${Year}

Select Life Cycle
    [Arguments]    ${Life_Cycle}
    Select From List By Label    ${Customer_Listbox_Life_Cycle}    ${Life_Cycle}

Input Annual Sales/Revenue
    [Arguments]    ${Annual_Sales/Revenue}
    Click Element    ${Customer_Textbox_Annual_Sales_Revenue}
    Clear Element Text    ${Customer_Textbox_Annual_Sales_Revenue}
    ${BackSpace}    Catenate    SEPARATOR=    \\    ${Key_Backspace_Suffix}
    ${BackSpace}    Convert to String    ${BackSpace}
    Press Key    ${Customer_Textbox_Annual_Sales_Revenue}    ${BackSpace}
    Press Key    ${Customer_Textbox_Annual_Sales_Revenue}    ${BackSpace}
    Press Key    ${Customer_Textbox_Annual_Sales_Revenue}    ${BackSpace}
    Press Key    ${Customer_Textbox_Annual_Sales_Revenue}    ${BackSpace}
    Press Key    ${Customer_Textbox_Annual_Sales_Revenue}    ${Annual_Sales/Revenue}
    Click Element    ${Customer_Textbox_Customer_Since}
    Wait Until Page Contains Element    ${Customer_Textbox_Annual_Sales_Revenue}    20s

Input Annual Sales/Revenue As of Date
    [Arguments]    ${Date}
    Input Text    ${Customer_Textbox_Annual_Sales_Date}    ${Date}

Input Responsibility Code
    [Arguments]    ${Resp_Code}
    Input Text    ${Customer_Textbox_Resp_Code}    ${Resp_Code}

Search Branch/Transit Code
    [Arguments]    ${Branch_Code}
    Click Link    ${Customer_Link_Transit_Code}
    Select Search Window
    Select Search Panel Frame
    Input Text    ${Search_First_TextBox}    ${Branch_Code}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Search Result Frame
    Wait Until Page Contains Element    ${Search_Result_Link}
    Click Element    ${Search_Result_Link}
    #Unselect Frame
    Select ComC Window
    Select Finance Center Frame

Input Initial Watch List Date
    [Arguments]    ${Date}
    Input Text    ${Customer_Textbox_Watchlist_Date}    ${Date}

Input Date Transferred to SAMU
    [Arguments]    ${Date}
    ${Bln_Status}    Run Keyword and Return Status    Element Should Be Visible    ${Customer_Textbox_SAMU_Trfrd_Date}
    Run Keyword If    ${Bln_Status}    Input Text    ${Customer_Textbox_SAMU_Trfrd_Date}    ${Date}

Select SAMU Division
    [Arguments]    ${SAMU_Division}
    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Customer_Textbox_SAMU_Division}
    Run Keyword If    ${Bln_Status}    Select From List By Label    ${Customer_Textbox_SAMU_Division}    ${SAMU_Division}

Input Fiscal Year End
    [Arguments]    ${DD-MMM}
    Input Text    ${Customer_Textbox_Fiscal_Year_End}    ${DD-MMM}

Select Program Code
    [Arguments]    ${Program_Code}
    Select From List By Label    ${Customer_Listbox_Program_Code}    ${Program_Code}

Search for Customer from Footer
    [Arguments]    ${Tracking_ID}
    Select Footer Frame
    Click Button    ${Footer_Customer_Go_Button}
    Select Search Panel Frame within Finance Center Frame
    Wait Until Element is Visible    ${Search_First_TextBox}    20s
    Clear Element Text    ${Search_First_TextBox}
    Input Text    ${Search_Fifth_TextBox}    ${Tracking_ID}
    Click Button    ${Search_Btn_Search}
    Select Finance Center Frame
    Wait Until Element is Visible    ${Customer_Grp_Header_Business_Details}    200s    Customer tab is not displayed

Select Restructured
    [Arguments]    ${Y/N}
    Select From List By Label    ${Customer_Listbox_Restructured}    ${Y/N}

Select Search Panel Frame within Finance Center Frame
    Unselect Frame
    Select Finance Center Frame
    #Unselect Frame
    Select Frame    ${Frame_SearchPanel}

Search for Previous Finance Request No.
    Unselect Frame
    Select Footer Frame
    Input Text    ${Footer_Reqest_No_Textbox}    ${Search_Prev_Finance_Request_No}
    Click Element    ${Footer_Reqest_No_Go_Button}
    Unselect Frame
    Select Finance Center Frame
    Wait Until Page Contains Element    ${Tab_App_Details}    120s    Request search not successful

Navigate to Docs List tab
    Click Element    ${Tab_DocsList}
    Wait Until Page Contains Element    ${Button_Security_Doc_Manual}    200s    Docs List tab did not appear

Select Status Filter from Docs List
    [Arguments]    ${Doc_Status}
    Select From List By Label    ${DocsList_StatusFilter_Listbox}    ${Doc_Status}

Get Document Information from Previous Deal Docs List tab
    Ensure Display Coversheet Checkbox is checked
    ${Docs_Count_Prev_Deal}    Get Matching Xpath Count    ${DocsList_Docs_Count}
    Set Test Variable    ${Docs_Count_Prev_Deal}
    @{PrevDeal_Doc_Info}    Create List
    Set Test Variable    ${PrevDeal_Doc_Info}
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count_Prev_Deal}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_LinkedTrx}    Get Existing and Applies to New of all the Documents    ${Itr}
    \    ${Doc_Status}    Get Text    ${DocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Program}    Get Text    ${DocsList_DocProgram_Non_Edit}[${Itr}]
    \    ${Doc_Program}    Strip String    ${Doc_Program}
    \    ${Doc_Comment}    Get Text    ${DocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_TBO}    Get Text    ${DocsList_TBO_Non_Edit}
    \    ${Doc_TBO}    Strip String    ${Doc_TBO}
    \    ${Doc_TBO_Date}    Get Text    ${DocsList_TBODate_Non_Edit}
    \    ${Doc_TBO_Date}    Strip String    ${Doc_TBO_Date}
    \    ${Doc_Record}    Catenate    SEPARATOR=~    ${Doc_Name}    ${Doc_LinkedTrx}    ${Doc_Status}
    \    ...    ${Doc_Program}    ${Doc_Comment}    ${Doc_TBO}    ${Doc_TBO_Date}
    \    Run Keyword Unless    "${Doc_Status}"=="${DocsList_StatusFilter_Added in error}"    Append to List    ${PrevDeal_Doc_Info}    ${Doc_Record}
    \    Set Test Variable    ${PrevDeal_Doc_Info}
    \    Log    ${PrevDeal_Doc_Info}
    Log    ${PrevDeal_Doc_Info}
    ${Added_In_Error_Count}    Get Matching Xpath Count    ${DocsList_Status_AddedinError_Count}
    ${Docs_Count_Prev_Deal}    Evaluate    ${Docs_Count_Prev_Deal}-${Added_In_Error_Count}
    Set Test Variable    ${Docs_Count_Prev_Deal}
    Get Uploaded Document Information from Previous Deal

Get Uploaded Document Information from Previous Deal
    Select Status Filter from Docs List    ${DocsList_StatusFilter_Uploaded}
    Click Filter Button
    Wait Until Page Contains Element    ${Button_Security_Doc_Manual}    10s
    ${Uploaded_Docs_Count_Prev_Deal}    Get Matching Xpath Count    ${DocsList_Docs_Count}
    Set Test Variable    ${Uploaded_Docs_Count_Prev_Deal}
    @{Uploaded_PrevDeal_Doc_Info}    Create List
    Set Test Variable    ${Uploaded_PrevDeal_Doc_Info}
    : FOR    ${Itr}    IN RANGE    1    ${Uploaded_Docs_Count_Prev_Deal}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_LinkedTrx}    Get Existing and Applies to New of all the Documents    ${Itr}
    \    ${Doc_Status}    Get Text    ${DocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Comment}    Get Text    ${DocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_Record}    Catenate    SEPARATOR=~    ${Doc_Name}    ${Doc_LinkedTrx}    ${Doc_Status}
    \    ...    ${Doc_Comment}
    \    Append to List    ${Uploaded_PrevDeal_Doc_Info}    ${Doc_Record}
    \    Set Test Variable    ${Uploaded_PrevDeal_Doc_Info}
    \    Log    ${Uploaded_PrevDeal_Doc_Info}
    Log    ${Uploaded_PrevDeal_Doc_Info}

Get Document Information from Current Deal Docs List tab
    Ensure Display Coversheet Checkbox is checked
    ${Docs_Count_Curr_Deal}    Get Matching Xpath Count    ${DocsList_Docs_Count}
    Set Test Variable    ${Docs_Count_Curr_Deal}
    @{CurrDeal_Doc_Info}    Create List
    Set Test Variable    ${CurrDeal_Doc_Info}
    Get Previous Transactions of all Modified Transactions
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count_Curr_Deal}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_Existing}    Get Existing of a document    ${Itr}
    \    ${Doc_Status}    Get Text    ${DocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Program}    Get Text    ${DocsList_DocProgram_Non_Edit}[${Itr}]
    \    ${Doc_Program}    Strip String    ${Doc_Program}
    \    ${Doc_Comment}    Get Text    ${DocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_TBO}    Get Text    ${DocsList_TBO_Non_Edit}
    \    ${Doc_TBO}    Strip String    ${Doc_TBO}
    \    ${Doc_TBO_Date}    Get Text    ${DocsList_TBODate_Non_Edit}
    \    ${Doc_TBO_Date}    Strip String    ${Doc_TBO_Date}
    \    ${Doc_Record}    Catenate    SEPARATOR=~    ${Doc_Name}    ${Doc_Existing}    ${Doc_Status}
    \    ...    ${Doc_Program}    ${Doc_Comment}    ${Doc_TBO}    ${Doc_TBO_Date}
    \    Append to List    ${CurrDeal_Doc_Info}    ${Doc_Record}
    \    Set Test Variable    ${CurrDeal_Doc_Info}
    \    Log    ${CurrDeal_Doc_Info}
    Log    ${CurrDeal_Doc_Info}
    Get Uploaded Document Information from Current Deal

Get Uploaded Document Information from Current Deal
    Select Status Filter from Docs List    ${DocsList_StatusFilter_Uploaded}
    Click Filter Button
    Wait Until Page Contains Element    ${Button_Security_Doc_Manual}    10s
    ${Uploaded_Docs_Count_Curr_Deal}    Get Matching Xpath Count    ${DocsList_Docs_Count}
    Set Test Variable    ${Uploaded_Docs_Count_Curr_Deal}
    @{Uploaded_CurrDeal_Doc_Info}    Create List
    Set Test Variable    ${Uploaded_CurrDeal_Doc_Info}
    : FOR    ${Itr}    IN RANGE    1    ${Uploaded_Docs_Count_Curr_Deal}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_Existing}    Get Existing of a document    ${Itr}
    \    Select Status Filter from Docs List    ${DocsList_StatusFilter_Uploaded}
    \    Click Filter Button
    \    Wait Until Page Contains Element    ${Button_Security_Doc_Manual}    10s
    \    ${Doc_Status}    Get Text    ${DocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Comment}    Get Text    ${DocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_Record}    Catenate    SEPARATOR=~    ${Doc_Name}    ${Doc_Existing}    ${Doc_Status}
    \    ...    ${Doc_Comment}
    \    Append to List    ${Uploaded_CurrDeal_Doc_Info}    ${Doc_Record}
    \    Set Test Variable    ${Uploaded_CurrDeal_Doc_Info}
    \    Log    ${Uploaded_CurrDeal_Doc_Info}
    Log    ${Uploaded_CurrDeal_Doc_Info}

Get Existing and Applies to New of all the Documents
    [Arguments]    ${INDEX}
    Get Existing of a document    ${INDEX}
    ${Bln_Status}    Run Keyword and Return Status    Variable Should Exist    ${Uploaded_PrevDeal_Doc_Info }
    Run Keyword If    ${Bln_Status}    Select Status Filter from Docs List    ${DocsList_StatusFilter_Uploaded}
    Run Keyword If    ${Bln_Status}    Click Filter Button
    Get Applies to New of a document    ${INDEX}
    Log    ${Trx_List}
    @{Trx_List}    Remove Duplicates    ${Trx_List}
    Log    ${Trx_List}
    Sort List    ${Trx_List}
    Log    ${Trx_List}
    [Return]    ${Trx_List}

Get Applies to New of a document
    [Arguments]    ${INDEX}
    ${Expected_Element1}    Catenate    SEPARATOR=    ${DocsList_DocNewTrx_Non_Edit_Prefix_Count}    [${INDEX}]    ${DocsList_DocNewTrx_Non_Edit_Suffix1}    ${DocsList_DocNewTrx_Non_Edit_Suffix2}
    ${Trx_Count}    Get Matching Xpath Count    ${Expected Element1}
    Set Test Variable    ${Trx_Count}
    @{Trx_List}    Copy List    ${Existing_Trx_List}
    Set Test Variable    ${Trx_List}
    : FOR    ${Itr}    IN RANGE    1    ${Trx_Count}+1
    \    Exit For Loop If    ${Trx_Count}==0
    \    Exit For Loop If    ${Itr}==${Trx_Count}+1
    \    ${Expected_Element2}    Catenate    SEPARATOR=    ${DocsList_DocNewTrx_Non_Edit_Prefix}    [${INDEX}]    ${DocsList_DocNewTrx_Non_Edit_Suffix1}
    \    ...    [${Itr}]    ${DocsList_DocNewTrx_Non_Edit_Suffix2}
    \    ${New_Trx}    Get Text    ${Expected_Element2}
    \    ${New_Trx}    Strip String    ${New_Trx}
    \    Append to List    ${Trx_List}    ${New_Trx}
    \    Set Test Variable    ${Trx_List}
    Log    ${Trx_List}

Get Existing of a document
    [Arguments]    ${INDEX}
    Click Link    ${Docs_List_Link_Details}[${INDEX}]
    Wait Until Page Contains Element    ${Doc_Details_Page_Verification_Header}
    ${Trx_Count}    Get Matching Xpath Count    ${Doc_Details_Existing_Trx_Count}
    Set Test Variable    ${Trx_Count}
    @{Existing_Trx_List}    Create List
    Set Test Variable    ${Existing_Trx_List}
    Run Keyword If    ${Trx_Count}<>0    Get Existing Trx from Doument Details
    Run Keyword If    ${Trx_Count}<>0    Set Test Variable    ${Existing_Trx_List}
    Click Close Button
    Run Keyword If    ${Trx_Count}<>0    Log    ${Existing_Trx_List}
    [Return]    ${Existing_Trx_List}

Get Prev Trx ID
    ${Prev_Trx}    Get Text    ${LoanDetails_Prev_Trx_ID_Link}
    ${Prev_Trx}    Strip String    ${Prev_Trx}
    Set Test Variable    ${Prev_Trx}

Get Previous Transactions of all Modified Transactions
    ${FinTrx_Count}    Get Matching Xpath Count    ${App_Details_Trx_Link_Count}
    &{Trx_Dict}    Create Dictionary
    @{Current_Trx_List}    Create List
    : FOR    ${Itr}    IN RANGE    1    ${FinTrx_Count}+1
    \    ${Curr_Trx}    Get Text    ${App_Details_Trx_Link}[${Itr}]
    \    ${Curr_Trx}    Strip String    ${Curr_Trx}
    \    Append to List    ${Current_Trx_List}    ${Curr_Trx}
    \    Set Test Variable    ${Current_Trx_List}
    \    Click Link    ${App_Details_Trx_Link}[${Itr}]
    \    ${Link_Status}    Run Keyword and Return Status    Element Should Be Visible    ${LoanDetails_Prev_Trx_ID_Link}
    \    Run Keyword If    ${Link_Status}    Get Prev Trx ID
    \    Run Keyword If    ${Link_Status}    Set to Dictionary    ${Trx_Dict}    ${Curr_Trx}=${Prev_Trx}
    \    Run Keyword If    ${Link_Status}    Set Test Variable    ${Trx_Dict}
    \    ${Bln_Status}    Run Keyword and Return Status    Element Should be Visible    ${Button_Back}
    \    Run Keyword If    ${Bln_Status}    Click Back Button
    \    ...    ELSE    Click Close Button
    \    Wait Until Page Contains Element    ${App_Details_Trx_Link}

Get Existing Trx from Doument Details
    Log    ${Existing_Trx_List}
    : FOR    ${INDEX}    IN RANGE    1    ${Trx_Count}+1
    \    ${Existing_Trx}    Get Text    ${Doc_Details_Existing_Trx}[${INDEX}]
    \    ${Existing_Trx}    Strip String    ${Existing_Trx}
    \    Set Test Variable    ${Existing_Trx}
    \    ${Bln_Status}    Run Keyword and Return Status    List Should Contain Value    ${Current_Trx_List}    ${Existing_Trx}
    \    ${Var_Status}    Run Keyword and Return Status    Variable Should Exist    ${Trx_Dict}
    \    Run Keyword If    ${Bln_Status} and ${Var_Status}    Log Many    ${Current_Trx_List}    ${Trx_Dict}
    \    Run Keyword If    ${Bln_Status} and ${Var_Status}    Map Previous Transaction to Current Transaction if Modification available
    \    ...    ELSE    Retain Previous Transaction if no Modification available
    Log    ${Existing_Trx_List}
    Sort List    ${Existing_Trx_List}
    Set Test Variable    ${Existing_Trx_List}

Map Previous Transaction to Current Transaction if Modification available
    ${Prev_Fin_Trx}    Get From Dictionary    ${Trx_Dict}    ${Existing_Trx}
    Append to List    ${Existing_Trx_List}    ${Prev_Fin_Trx}
    Set Test Variable    ${Existing_Trx_List}

Retain Previous Transaction if no Modification available
    Append to List    ${Existing_Trx_List}    ${Existing_Trx}
    Set Test Variable    ${Existing_Trx_List}

Verify Document Information in Previous & Current FRs if No. of Documents are different
    ${Difference}    Evaluate    ${Docs_Count_Curr_Deal}-${Docs_Count_Prev_Deal}
    : FOR    ${Itr}    IN RANGE    1    ${Difference}+1
    \    Remove from List    ${CurrDeal_Doc_Info}    0
    \    Set Test Variable    ${CurrDeal_Doc_Info}
    #Lists Should Be Equal    ${CurrDeal_Doc_Info}    ${PrevDeal_Doc_Info}    Document Name, Status, Program and Comment field in Docs List tab are not same between the previous deal and the current deal
    #Set Test Variable    ${INDEX}    0
    : FOR    ${INDEX}    IN    @{CurrDeal_Doc_Info}
    \    List Should Contain Value    ${PrevDeal_Doc_Info}    ${INDEX}

Verify Document Information in Previous & Current FRs if No. of Uploaded Documents are different
    ${Difference}    Evaluate    ${Uploaded_Docs_Count_Curr_Deal}-${Uploaded_Docs_Count_Prev_Deal}
    : FOR    ${Itr}    IN RANGE    1    ${Difference}+1
    \    Remove from List    ${Uploaded_CurrDeal_Doc_Info}    0
    \    Set Test Variable    ${Uploaded_CurrDeal_Doc_Info}
    #Lists Should Be Equal    ${Uploaded_CurrDeal_Doc_Info}    ${Uploaded_PrevDeal_Doc_Info}    Document Name, Status, Program and Comment field in Docs List tab are not same between the previous deal and the current deal
    #Set Test Variable    ${INDEX}    0
    : FOR    ${INDEX}    IN    @{Uploaded_CurrDeal_Doc_Info}
    \    List Should Contain Value    ${Uploaded_PrevDeal_Doc_Info}    ${INDEX}

Verify Document Information in Previous & Current FRs if No. of Documents are same
    #Lists Should Be Equal    ${CurrDeal_Doc_Info}    ${PrevDeal_Doc_Info}    Document Name, Status, Program and Comment field in Docs List tab are not same between the previous deal and the current deal
    #Set Test Variable    ${INDEX}    0
    : FOR    ${INDEX}    IN    @{CurrDeal_Doc_Info}
    \    List Should Contain Value    ${PrevDeal_Doc_Info}    ${INDEX}

Verify Document Information in Previous & Current FRs if No. of Uploaded Documents are same
    #Lists Should Be Equal    ${Uploaded_CurrDeal_Doc_Info}    ${Uploaded_PrevDeal_Doc_Info}    Document Name, Status, Program and Comment field in Docs List tab are not same between the previous deal and the current deal
    #Set Test Variable    ${INDEX}    0
    : FOR    ${INDEX}    IN    @{Uploaded_CurrDeal_Doc_Info}
    \    List Should Contain Value    ${Uploaded_PrevDeal_Doc_Info}    ${INDEX}

Verify Documents with Released, No Longer Required and Added in Error status are not carried forward to subsequent deal
    Select Status Filter from Docs List    ${DocsList_StatusFilter_Released}
    Click Filter Button
    Wait Until Page Contains Element    ${DocsList_StatusFilter_Listbox}    20s
    Xpath Should Match X Times    ${DocsList_DocExisting_Trx}    0
    Select Status Filter from Docs List    ${DocsList_StatusFilter_No Longer_Required}
    Click Filter Button
    Wait Until Page Contains Element    ${DocsList_StatusFilter_Listbox}    20s
    Xpath Should Match X Times    ${DocsList_DocExisting_Trx}    0
    Select Status Filter from Docs List    ${DocsList_StatusFilter_Added in error}
    Click Filter Button
    Wait Until Page Contains Element    ${DocsList_StatusFilter_Listbox}    20s
    Xpath Should Match X Times    ${DocsList_DocExisting_Trx}    0

Ensure Display Coversheet Checkbox is checked
    ${Bln_Status}    Run Keyword and Return Status    Checkbox Should Not be Selected    ${DocsList_Display_Coversheet_Checkbox}
    Run Keyword If    ${Bln_Status}    Select Checkbox    ${DocsList_Display_Coversheet_Checkbox}

Clear/Override All Generated Checklists
    Click Filter Button
    ${CL_Group_Link_Count}    Get Matching XPath Count    ${Cklst_Group_Link}
    Log    ${CL_Group_Link_Count}
    : FOR    ${Itr}    IN RANGE    1    ${CL_Group_Link_Count}+1
    \    Wait Until Keyword Succeeds    2x    2s    Wait Until Element is Visible    ${Cklst_Group_Link_Xpath}    20s
    \    Sleep    2s
    \    Wait Until Keyword Succeeds    2x    2s    Click Element    ${Cklst_Group_Link_Xpath}
    \    ${Links_Status}    Run Keyword and Return Status    Wait Until Page Contains Element    ${Cklst_Details_Link}
    \    Run Keyword Unless    ${Links_Status}    Click Element    ${Cklst_Group_Link}
    \    ${CL_Link_Count}    Get Matching Xpath Count    ${Cklsts_Link_Count}
    \    Run Keyword If    ${CL_Link_Count}>0    Click Details link and select Override checkbox    ${CL_Link_Count}
    \    Wait Until Element is Visible    ${Button_Save_and_Close}    25s
    \    Click Save and Close - Generic

Click Details link and select Override checkbox
    [Arguments]    ${Link_Count}
    Log    ${Link_Count}
    : FOR    ${Itr}    IN RANGE    1    ${Link_Count}+1
    \    Wait Until Element is Visible    ${Cklst_Details_Link_Xpath}[${Itr}]    20s
    \    Click Link    ${Cklst_Details_Link_Xpath}[${Itr}]
    \    Wait Until Page Contains Element    ${Checklist_Item_Checkbox_Override}    20s
    \    Wait Until Keyword Succeeds    2x    2s    Select Checkbox    ${Checklist_Item_Checkbox_Override}
    \    Click Close Button
    \    Wait Until Page Contains Element    ${Tab_Checklist_Page_Verification_Object}

Get Task Header
    [Arguments]    ${Task_Header}
    ${Actual_Name}    Get Text    ${Task_Header}
    Set Test Variable    ${Actual_Name}

Get Task Name
    [Arguments]    ${Task_Name}
    ${Actual_Name}    Get Text    ${Task_Name}
    Set Test Variable    ${Actual_Name}

Close Browser and Login as Funder
    Close Browser
    Launch Application
    Login as Funder
    Search Request No

Close Browser and Login as CAM
    Close Browser
    Launch Application
    Login as CAM
    Search Request No

Close Browser and Login as Credit Writer
    Close Browser
    Launch Application
    Login as Credit Writer
    Search Request No

Close Browser and Login as Analyst
    Close Browser
    Launch Application
    Login as Analyst
    Search Request No

Close Browser and Login as CSO
    Close Browser
    Launch Application
    Login as CSO
    Search Request No

Close Browser and Login as DocPrep PSO
    Close Browser
    Launch Application
    Login as DocPrep PSO
    Search Request No

Close Browser and Login as Booking PSO
    Close Browser
    Launch Application
    Login as Booking PSO
    Search Request No

Close Browser and Login as Industry/Franchise
    Close Browser
    Launch Application
    Login as Industry/Franchise
    Search Request No

Close Browser and Login as Credit Reviewer
    Close Browser
    Launch Application
    Login as Credit Reviewer
    Search Request No

Close Browser and Login as Line Reviewer
    Close Browser
    Launch Application
    Login as Line Reviewer
    Search Request No

Close Browser and Login as Admin
    Close Browser
    Launch Application
    Login as Super Admin
    Search Request No

Select Existing Cash Mgmt field
    [Arguments]    ${Y/N}
    Select From List By Label    ${App_Details_Existing_Cash_Mgmt_Dropdown}    ${Y/N}

Select New Cash Mgmt field
    [Arguments]    ${Y/N}
    Select From List By Label    ${App_Details_New_Cash_Mgmt_Dropdown}    ${Y/N}

Select RE Codes Purpose
    [Arguments]    ${Purpose}
    Select From List By Label    ${Loan_Details_DropDown_RECodes_Purpose}    ${Purpose}

Select RE Codes Property Type
    [Arguments]    ${Property_Type}
    Select From List By Label    ${Loan_Details_DropDown_RECodes_Property_Type}    ${Property_Type}

Select RE Codes Property Status
    [Arguments]    ${Property_Status}
    Select From List By Label    ${Loan_Details_DropDown_RECodes_Property_Status}    ${Property_Status}

Select RE Codes Property Location
    [Arguments]    ${Property_Location}
    Select From List By Label    ${Loan_Details_DropDown_RECodes_Property_Location}    ${Property_Location}

Select RE Codes Demographic
    [Arguments]    ${Demographic}
    Select From List By Label    ${Loan_Details_DropDown_RECodes_Demographics}    ${Demographic}

Input RE Codes Postal/Zip Code
    [Arguments]    ${Postal/Zip_Code}
    Input Text    ${Loan_Details_TextBox_RECodes_Postal_ZIP_Code}    ${Postal/Zip_Code}

Click Previous Transaction Link from Loan Details/Masterline tab
    Click Link    ${LoanDetails_Prev_Trx_ID_Link}
    Wait Until Page Contains    ${Trx_Loan Request_Text}    100s

Get Actual Customer Rate from Previous Transaction
    Click Previous Transaction Link from Loan Details/Masterline tab
    ${Prev_ACR_Value}    Get Text    ${Loan_Details_ACR_NonEdit}
    Set Test Variable    ${Prev_ACR_Value}
    Click Back Button

Select Payment Type
    [Arguments]    ${Payment_Type}
    Select From List By Label    ${Loan_Details_DropDown_Payment_Type}    ${Payment_Type}

Set Amortization Period(in months)(Booked)
    [Arguments]    ${Months}
    Input Text    ${Trx_Amort_Period_Booked_TextBox}    ${Months}

Security Details Screen validation
    [Arguments]    ${SecurityItem_Corporate}    ${SecurityItem_Personal}
    unselect frame
    select frame    ${Frame_Finance_Center}
    Click Link    ${Tab_App_Details}
    Click Link    ${App_Details_Trx1_Link}
    Click Link    ${Tab_Security_Analysis}
    Click on Security Item (Subtype - Personal Guarantee) in Security Items Applied to this Product Portlet    ${SecurityItem_Personal}
    Click Edit Button
    page should contain checkbox    ${insurance_req_checkbox}    Insurance Required - Checkbox Not Found
    page should contain checkbox    ${insurance_provided_checkbox}    Insurance Already Provided - Checkbox Not Found
    page should contain element    ${SecurityDetails_currency}    currency field Not found
    page should contain element    ${SecurityDetails_collateral_ID}    collateral ID Not found
    page should contain checkbox    ${SecurityDetails_Inactive}    Inactive not found
    page should contain element    ${SecurityDetails_security_classification}    security classification not found
    ${sec_cla}    get value    ${SecurityDetails_security_classification}
    run keyword if    '${sec_cla}'!='${Security_Classification_Value_2}'    Fail    Selected option is not SPECIFIC
    page should contain checkbox    ${SecurityDetails_sec_gsa_flag_b_checkbox}    GSA checkbox not found
    page should contain element    ${SecurityDetails_Security_name}    Security name not found
    page should contain element    ${SecurityDetails_description}    Description not found
    page should contain    ${SecurityDetails_Additional Lienholder Information_text}    Additional Lienholder Information is not present
    page should not contain    ${SecurityDetails_Supplementery Lender Information_Text}    Supplementery Lender Information still exist
    page should not contain    ${SecurityDetails_Additional Description/instructions:_Text}    "Additional Description/instructions:" still exist
    page should contain    ${SecurityDetails_Details of Lending Value Calculation:_Text}    Details of Lending Value Calculation: is not Displayed
    unselect frame
    select frame    ${Frame_Finance_Center}
    Input Text    ${SecurityDetails_DetailsofLendingValueCalculation}    ${SecurityDetails_Test_Description_257Char}
    sleep    10s
    click button    ${SecurityDetails_Save_button}
    sleep    10s
    page should contain    ${SecurityDetails_DetailsofLendingValueCalculation_Error}
    Capture Page Screenshot
    sleep    10s
    unselect frame
    select frame    ${Frame_Finance_Center}
    Clear Element Text    ${SecurityDetails_DetailsofLendingValueCalculation}
    Input Text    ${SecurityDetails_DetailsofLendingValueCalculation}    ${Trx1_Security_Description}
    sleep    10s
    click button    ${SecurityDetails_Save_button}
    Click button    ${Common_TopRight_Edit_Button}
    Select From List By Value    ${SecurityDetails_security_classification}    ${Security_Classification_Value_1}
    click button    ${SecurityDetails_Save_button}
    Page should contain    ${SecurityDetails_MustHaveSpecific_Error}
    Capture Page Screenshot
    unselect frame
    select frame    ${Frame_Finance_Center}
    Select From List By Value    ${SecurityDetails_security_classification}    ${Security_Classification_Value_2}
    click button    ${SecurityDetails_Save_button}
    Page should not contain    ${SecurityDetails_MustHaveSpecific_Error}
    unselect frame
    select frame    ${Frame_Finance_Center}
    Click Element    ${SecurityDetails_Close_Button}
    Click on Security Item (Subtype - Corporate Guarantee) in Security Items Applied to this Product Portlet    ${SecurityItem_Corporate}
    Click button    ${Common_TopRight_Edit_Button}
    Select From List By Value    ${SecurityDetails_security_classification}    ${Security_Classification_Value_1}
    click button    ${SecurityDetails_Save_button}
    Page should contain    ${SecurityDetails_MustHaveSpecific_Error}
    Capture Page Screenshot
    unselect frame
    select frame    ${Frame_Finance_Center}
    Select From List By Value    ${SecurityDetails_security_classification}    ${Security_Classification_Value_2}
    click button    ${SecurityDetails_Save_button}
    Page should not contain    ${SecurityDetails_MustHaveSpecific_Error}

Expand Portlet
    [Arguments]    ${Tab_Security_Analysis_Expand_Button}
    ${Bln_Status}    Run Keyword and Return Status    Element should be visible    ${Tab_Security_Analysis_Expand_Button}    portlet is already expanded
    Run Keyword If    ${Bln_Status}    Click Element    ${Tab_Security_Analysis_Expand_Button}

Validate Acceptance Date is Empty
    Navigate to App details tab
    click edit button
    Expand portlet    ${Credit Application - Details Portlet Expand_Element}
    ${Acceptance date value}    get text    ${Acceptance date_Text Box}
    should be equal    ${Acceptance date value}    ${EMPTY}

Validate the Material Change Checkbox, Status and Description
    Page should contain checkbox    ${Material Change_Checkbox}
    Page should contain    ${Material Change Status_Text}
    Page should not contain    ${Material Change Description_Text}
    unselect frame
    select frame    ${Frame_Finance_Center}
    Expand portlet    ${Credit Application - Details Portlet Expand_Element}
    select checkbox    ${Material Change_Checkbox}
    sleep    10s
    Page should contain    ${Material Change Description_Text}
    Page should not contain    ${Communication Details_Text}
    unselect frame
    select frame    ${Frame_Finance_Center}
    Click element    ${Common_Cancel_Btn}

Validate Acceptance Date is set by system
    Navigate to App details tab
    click edit button
    click cancel button
    click edit button
    Expand portlet    ${Credit Application - Details Portlet Expand_Element}
    ${Acceptance date value}    get value    ${Acceptance date_Text Box}
    Get Current Date Info
    should be equal    ${Acceptance date value}    ${Current_Date}

Input Annual Sales/Revenue in App Details Screen
    [Arguments]    ${Amount}
    Input Text    ${App_Details_AnnualSales/Revenue_TextBox}    ${Amount}

Input Annual Sales/Revenue - Connection in App Details Screen
    [Arguments]    ${Amount}
    Input Text    ${App_Details_AnnualSales/Revenue_Connection_TextBox}    ${Amount}

Ensure Annual Sales and Annual Sales Connection fields are filled
    ${ASR_Status}    Run Keyword and Return Status    Element Should Contain    ${App_Details_AnnualSales/Revenue_TextBox}    ${EMPTY}
    Run Keyword If    ${ASR_Status}    Input Annual Sales/Revenue in App Details Screen    ${App_Details_AnnualSales_Revenue}
    ${ASRC_Status}    Run Keyword and Return Status    Element Should Contain    ${App_Details_AnnualSales/Revenue_Connection_TextBox}    ${EMPTY}
    Run Keyword If    ${ASRC_Status}    Input Annual Sales/Revenue - Connection in App Details Screen    ${App_Details_AnnualSales_Revenue_Connection}

To Do - Clear Filter
    Wait Until Page Contains Element    ${ToDo_ClearFilter_Button}    120s    Clear Filter Button is not present
    Click Element    ${ToDo_ClearFilter_Button}

To Do - Filter By User
    [Arguments]    ${fname}    ${lname}    ${enterprise_id}    # first name | last name | enterprise id
    Wait Until Page Contains Element    ${ToDo_User_Search_Img}    120s    Search User Image is not present
    Click Element    ${ToDo_User_Search_Img}
    Select Search Window
    Select Search Panel Frame
    Input Text    ${Search_First_TextBox}    ${fname}
    Input Text    ${Search_Second_TextBox}    ${lname}
    Input Text    ${Search_Third_TextBox}    ${enterprise_id}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Search Result Frame
    Wait Until Page Contains Element    ${Search_Result_Link}
    Click Element    ${Search_Result_Link}
    Select ComC Window
    Select Finance Center Frame

To Do - Filter By ID No
    [Arguments]    ${ID_No}    # ID No to be filtered
    Wait Until Page Contains Element    ${ToDo_IDNo_Search_Img}    120s    Search ID No. Image is not present
    Click Element    ${ToDo_IDNo_Search_Img}
    Select Search Window
    Select Search Panel Frame
    Input Text    ${Search_First_TextBox}    ${ID_No}
    Click Element    ${Search_Btn_Search}
    Unselect Frame
    Select Search Result Frame
    Wait Until Page Contains Element    ${Search_Result_Link}
    Click Element    ${Search_Result_Link}
    #Unselect Frame
    Select ComC Window
    Select Finance Center Frame
    Selenium2Library.Element Text Should Be    ${ToDo_Table_FirstRow_IDNo}    ${ID_No}

Verify To Do Purpose
    [Arguments]    ${Exp_Purpose}    # Expected Purpose string
    Selenium2Library.Element Text Should Be    ${ToDo_Table_FirstRow_Purpose}    ${Exp_Purpose}

Verify To Do Customer Name
    [Arguments]    ${Exp_CustomerName}    # Expected Customer Name
    Selenium2Library.Element Text Should Be    ${ToDo_Table_FirstRow_CustomerName}    ${Exp_CustomerName}

Verify To Do Amount
    [Arguments]    ${Exp_Amount}    # Expected Amount
    Selenium2Library.Element Text Should Be    ${ToDo_Table_FirstRow_Amount}    ${Exp_Amount}

Verify To Do Product
    [Arguments]    ${Exp_Product}    # Expected Product
    Selenium2Library.Element Text Should Be    ${ToDo_Table_FirstRow_Product}    ${Exp_Product}

Verify To Do Task
    [Arguments]    ${Exp_Task}    # Expected Task
    Selenium2Library.Element Should Contain    ${ToDo_Table_FirstRow_Task}    ${Exp_Task}

Verify To Do Action Description
    [Arguments]    ${Exp_ActionDesc}    # Expected Action Description
    Selenium2Library.Element Should Contain    ${ToDo_Table_FirstRow_ActionDesc}    ${Exp_ActionDesc}

Verify To Do Funding Date
    [Arguments]    ${Exp_FundingDate}    # Expected Funding Date
    Selenium2Library.Element Text Should Be    ${ToDo_Table_FirstRow_FundingDate}    ${Exp_FundingDate}

Verify To Do Created Date
    [Arguments]    ${Exp_CreatedDate}    # Expected Created Date
    Selenium2Library.Element Should Contain    ${ToDo_Table_FirstRow_CreatedDate}    ${Exp_CreatedDate}

Click To Do Action Description
    [Arguments]    ${Exp_ActionDesc}    # Expected Action Description
    ${Link_ActionDesc}=    Catenate    SEPARATOR=    ${ToDo_Table_ActionDesc_Prefix}    ${Exp_ActionDesc}    ${ToDo_FinReq_Suffix}
    Wait Until Page Contains Element    ${Link_ActionDesc}    120s    '${Exp_ActionDesc}' is not present
    Click Element    ${Link_ActionDesc}

Fill Security screen for sec type Secured by Personal Guarantee
    Select Security Type    ${Trx1_Security_Type}
    Select Security Sub Type    ${Trx1_Security_SubType}
    Set Security Classification to general if it is Specific by Default
    Select Security Currency    ${Trx1_Security_Currency}
    Set Security Name    ${Trx1_Security_Name}
    Set Security Description    ${Trx1_Security_Description}
    Set Security Gross Asset Value    ${Trx1_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx1_Valuation_Method}
    Set Security Valuation Date    ${Trx1_Valuation_Date}
    Set Security Lending Value    ${Trx1_Lending_Value}
    Set Security Lending Value Rationale    ${Trx1_Lending_Value_Rationale}
    Click Finish Button - Generic

Fill Security screen for sec type Secured by Corporate Guarantee
    Select Security Type    ${Trx2_Security_Type}
    Select Security Sub Type    ${Trx2_Security_SubType}
    Set Security Classification to general if it is Specific by Default
    Select Security Currency    ${Trx2_Security_Currency}
    Set Security Name    ${Trx2_Security_Name}
    Set Security Description    ${Trx2_Security_Description}
    Set Security Gross Asset Value    ${Trx2_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx2_Valuation_Method}
    Set Security Valuation Date    ${Trx2_Valuation_Date}
    Set Security Lending Value    ${Trx2_Lending_Value}
    Set Security Lending Value Rationale    ${Trx2_Lending_Value_Rationale}
    Click Finish Button - Generic

Fill Security screen for security type Cash Collateral
    Select Security Type    ${Trx3_Security_Type}
    Select Security Sub Type    ${Trx3_Security_SubType}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Finish Button - Generic
    Click Save Button

To get the Security Item Name and Click
    [Arguments]    ${Security_Item_Text}
    ${SI_Text}    Strip String    ${Security_Item_Text}
    ${Expected_element}    CATENATE    SEPARATOR=    ${Contains_Text_locator_prefix}    ${SI_Text}    ${Contains_Text_locator_suffix}
    Element should be visible    ${Expected_element}    ${SI_Text} is not available
    Click Element    ${Expected_element}

Click Finish Button - Generic
    Wait Until Page Contains Element    ${Button_Finish}    60s    Cancel button is not available
    Click Element    ${Button_Finish}

Click on Security Item of RE 1st Charge Security Subtype
    Wait Until Page Contains Element    ${RE-1st_Charge_Residential_Security_Item}    15s    No Row added under the portlet
    Click Link    ${RE-1st_Charge_Residential_Security_Item}

Click Details link under the Final Due Diligence - Appraisal portlet
    Wait Until Page Contains Element    ${Final_Due_Diligence _Appraisal_Details_Link}    15s    No Row added under the portlet
    Click Link    ${Final_Due_Diligence _Appraisal_Details_Link}

Click on Security Item of Mobile Homes Security Subtype
    Wait Until Page Contains Element    ${Mobile_Homes_Security_Item}    15s    No Row added under the portlet
    Click Link    ${Mobile_Homes_Security_Item}

Set Security Classification to general if it is Specific by Default
    ${Def_Specific}    Get Selected List Label    ${Tab_Security_Analysis_Security_Classification}
    Run Keyword If    "${Def_Specific}" =="Specific"    Select From List by Label    ${Tab_Security_Analysis_Security_Classification}    ${General to Security Classification}

Navigate to Docs tab
    Wait until page contains element    ${Tab_Docs}    30s    Product level Docs tab is not Displayed
    Click Element    ${Tab_Docs}
    Wait until Page contains element    ${Merge selected documents_Button}    25s    Merge selected documents not available

Fill Additional Lienholder Information
    [Arguments]    ${Trx_Security_Additional_Lienholder_Information}
    Input Text    ${Tab_Security_Analysis_Additional Lienholder_Information_TextField}    ${Trx_Security_Additional_Lienholder_Information}

Fill Details of Lending Value Calculation
    [Arguments]    ${Trx_Security_Lending Value Calculation}
    Input Text    ${Tab_Security_Analysis_Details of Lending Value Calc_TextField}    ${Trx_Security_Lending Value Calculation}

Click on the expand button
    ${Bln_Status}    Run Keyword and Return Status    Element should be visible    ${Tab_Security_Analysis_Expand_Button}    Additional Lienholder Information is already expanded
    Run Keyword If    ${Bln_Status}    Click Element    ${Tab_Security_Analysis_Expand_Button}

Click on My Tools Menu
    Select Navigation Frame
    Click Element    ${Menu_MyToolsMenu}

Click on My Tools-> Transactions menu
    Select Finance Center Frame
    Click Element    ${Menu_Transactions}

Click on My Tools-> Transactions-> Assign Work Menu
    Click Element    ${Menu_Assign_Work}

Navigate to Assign Work tab through My Tools menu
    Click on My Tools Menu
    Click on My Tools-> Transactions menu
    Click on My Tools-> Transactions-> Assign Work Menu
    Wait Until Page Contains Element    ${AssignWork_EntityNo_TextArea}    20s    Navigation to Assign Work screen did not happen

Input Entity No. in Assign Work screen
    Input Text    ${AssignWork_EntityNo_TextArea}    ${Search_Finance_Request_No}

Reassign Primary User Work
    [Arguments]    ${NewPrimMember_Locator}    ${User_FirstName}    ${User_SecondName}
    Click Element    ${NewPrimMember_Locator}
    Select Search Window
    Select Search Panel Frame
    Input Text    ${Search_First_TextBox}    ${User_FirstName}
    Input Text    ${Search_Second_TextBox}    ${User_SecondName}
    Click Button    ${Search_Btn_Search}
    Select Search Result Frame
    ${Full_Name}    Catenate    ${User_FirstName}    ${User_SecondName}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Full_Name}    ${Search_Result_Link_Suffix}
    Click Element    ${Element_Expected}
    Select ComC Window
    Select Finance Center Frame

Reassign Primary Analyst Work
    Check Assign Checkbox in Assign Work Screen    Analyst
    Reassign Primary User Work    ${AssignWork_Analyst_NewPrimMember_Link}    ${Analyst_Fname}    ${Analyst_Lname}

Reassign Primary Funder Work
    Check Assign Checkbox in Assign Work Screen    Funder
    Reassign Primary User Work    ${AssignWork_Funder_NewPrimMember_Link}    ${Funder_Fname}    ${Funder_Lname}

Reassign Primary CAM Work
    Check Assign Checkbox in Assign Work Screen    CAM
    Reassign Primary User Work    ${AssignWork_CAM_NewPrimMember_Link}    ${CAM_Fname}    ${CAM_Lname}

Navigate to My Team tab
    Click Element    ${Tab_MyTeam}
    Wait Until Page Contains Element    ${MyTeam_SelectRespFilter_GrpHeader}

Click Reassign Work Button
    Click Button    ${Button_ReassignWork}
    Wait Until Page Contains Element    ${AssignWork_EntityNo_TextArea}    20s    Navigation to Assign Work screen did not happen

Check Assign Checkbox in Assign Work Screen
    [Arguments]    ${User}
    Run Keyword If    "${User}"=="Funder"    Select Checkbox    ${AssignWork_Assign_CheckBox_Funder}
    Run Keyword If    "${User}"=="Analyst"    Select Checkbox    ${AssignWork_Assign_CheckBox_Analyst}
    Run Keyword If    "${User}"=="CAM"    Select Checkbox    ${AssignWork_Assign_CheckBox_CAM}

Click Clear Button
    Click Button    ${Button_Clear}

Click Trx More Button
    Wait Until Page Contains Element    ${Button_More}    30s    More Button is not available
    Click Button    ${Button_More}

Navigate to Trx Snapshots Tab
    Click Trx More Button
    Wait Until Page Contains Element    ${Tab_Trx_Snapshots}    30s    Snapshots tab is not displayed
    Click Element    ${Tab_Trx_Snapshots}
    Wait Until Page Contains Element    ${Tab_Snapshots_Page_Verification_Object}    30s    Snapshots screen is not displayed

Make Selection on Trx Snapshots tab
    [Arguments]    ${Selection_Value}
    Wait Until Page Contains Element    ${Trx_Snapshots_Listbox}    15s    Specialized Financing field not displayed.
    Select From List By Label    ${Trx_Snapshots_Listbox}    ${Selection_Value}

Click Get Snapshots Button
    Wait Until Page Contains Element    ${Button_GetSnapshots}    30s    More Button is not available
    Click Button    ${Button_GetSnapshots}

Navigate to Takedown DocsList Tab
    Click Element    ${Tab_Takedown_DocsList}
    Wait Until Page Contains Element    ${Button_Security_Doc_Manual}    30s    Status Page did not load properly

Get Document Information from Takedown Docs List tab
    [Arguments]    ${Transaction_ID}
    Ensure Display Coversheet Checkbox is checked
    ${Takedown_Docs_Count}    Get Matching Xpath Count    ${DocsList_Docs_Count}
    Set Test Variable    ${Takedown_Docs_Count}
    @{Takedown_Docs_Info}    Create List
    : FOR    ${Itr}    IN RANGE    1    ${Takedown_Docs_Count}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_AppliestoNew}    Strip String    ${Transaction_ID}
    \    ${Doc_Status}    Get Text    ${TakedownDocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Comment}    Get Text    ${TakedownDocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_TBO}    Get Text    ${TakedownDocsList_TBO_Non_Edit}[${Itr}]
    \    ${Doc_TBO}    Strip String    ${Doc_TBO}
    \    ${Doc_TBO_Date}    Get Text    ${TakedownDocsList_TBODate_Non_Edit}[${Itr}]
    \    ${Doc_TBO_Date}    Strip String    ${Doc_TBO_Date}
    \    ${Doc_Record}    Catenate    SEPARATOR=|    ${Doc_Name}    ${Doc_AppliestoNew}    ${Doc_Status}
    \    ...    ${Doc_Comment}    ${Doc_TBO}    ${Doc_TBO_Date}
    \    Append to List    ${Takedown_Docs_Info}    ${Doc_Record}
    \    Set Test Variable    ${Takedown_Docs_Info}
    \    Log    ${Takedown_Docs_Info}
    Log    ${Takedown_Docs_Info}
    Get Document Information by Status from Takedown Docs List tab    ${Transaction_ID}    ${DocsList_StatusFilter_Uploaded}
    Get Document Information by Status from Takedown Docs List tab    ${Transaction_ID}    ${DocsList_StatusFilter_No Longer_Required}
    Get Document Information by Status from Takedown Docs List tab    ${Transaction_ID}    ${DocsList_StatusFilter_Released}

Get Document Information by Status from Takedown Docs List tab
    [Arguments]    ${Transaction_ID}    ${Filter_Status}
    Select Status Filter from Docs List    ${Filter_Status}
    Click Filter Button
    Wait Until Page Contains Element    ${Button_Security_Doc_Manual}    10s
    ${ByStatus_Docs_Count}    Get Matching Xpath Count    ${DocsList_Docs_Count}
    : FOR    ${Itr}    IN RANGE    1    ${ByStatus_Docs_Count}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_AppliestoNew}    Strip String    ${Transaction_ID}
    \    ${Doc_Status}    Get Text    ${TakedownDocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Comment}    Get Text    ${TakedownDocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_TBO}    Get Text    ${TakedownDocsList_TBO_Non_Edit}[${Itr}]
    \    ${Doc_TBO}    Strip String    ${Doc_TBO}
    \    ${Doc_TBO_Date}    Get Text    ${TakedownDocsList_TBODate_Non_Edit}[${Itr}]
    \    ${Doc_TBO_Date}    Strip String    ${Doc_TBO_Date}
    \    ${Doc_Record}    Catenate    SEPARATOR=|    ${Doc_Name}    ${Doc_AppliestoNew}    ${Doc_Status}
    \    ...    ${Doc_Comment}    ${Doc_TBO}    ${Doc_TBO_Date}
    \    Append to List    ${Takedown_Docs_Info}    ${Doc_Record}
    \    Set Test Variable    ${Takedown_Docs_Info}
    \    Log    ${Takedown_Docs_Info}
    Log    ${Takedown_Docs_Info}

Get Document Information linked to single transaction in Docs List tab
    [Arguments]    ${Transaction_ID}
    Ensure Display Coversheet Checkbox is checked
    ${Expected_Element}    Catenate    SEPARATOR=    ${DocsList_SingleDocNewTrx_Non_Edit_Prefix}    ${Transaction_ID}    ${DocsList_SingleDocNewTrx_Non_Edit_Suffix}
    ${Docs_Count}    Get Matching Xpath Count    ${Expected_Element}
    @{Docs_Info}    Create List
    Set Test Variable    ${Docs_Info}
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_AppliestoNew}    Get Text    xpath=${Expected_Element}[${Itr}]
    \    ${Doc_AppliestoNew}    Strip String    ${Doc_AppliestoNew}
    \    ${Doc_Status}    Get Text    ${DocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Comment}    Get Text    ${DocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_TBO}    Get Text    ${DocsList_TBO_Non_Edit}[${Itr}]
    \    ${Doc_TBO}    Strip String    ${Doc_TBO}
    \    ${Doc_TBO_Date}    Get Text    ${DocsList_TBODate_Non_Edit}[${Itr}]
    \    ${Doc_TBO_Date}    Strip String    ${Doc_TBO_Date}
    \    ${Doc_Record}    Catenate    SEPARATOR=|    ${Doc_Name}    ${Doc_AppliestoNew}    ${Doc_Status}
    \    ...    ${Doc_Comment}    ${Doc_TBO}    ${Doc_TBO_Date}
    \    Append to List    ${Docs_Info}    ${Doc_Record}
    \    Set Test Variable    ${Docs_Info}
    \    Log    ${Docs_Info}
    Log    ${Docs_Info}
    Get Document Information by Status linked to single transaction in Docs List tab    ${Transaction_ID}    ${DocsList_StatusFilter_Uploaded}
    Get Document Information by Status linked to single transaction in Docs List tab    ${Transaction_ID}    ${DocsList_StatusFilter_No Longer_Required}
    Get Document Information by Status linked to single transaction in Docs List tab    ${Transaction_ID}    ${DocsList_StatusFilter_Released}
    Log    ${Docs_Info}

Get Document Information by Status linked to single transaction in Docs List tab
    [Arguments]    ${Transaction_ID}    ${Filter_Status}
    Select Status Filter from Docs List    ${Filter_Status}
    Click Filter Button
    Wait Until Page Contains Element    ${Button_Security_Doc_Manual}    10s
    Ensure Display Coversheet Checkbox is checked
    ${Expected_Element}    Catenate    SEPARATOR=    ${DocsList_SingleDocNewTrx_Non_Edit_Prefix}    ${Transaction_ID}    ${DocsList_SingleDocNewTrx_Non_Edit_Suffix}
    ${ByStatus_Docs_Count}    Get Matching Xpath Count    ${Expected_Element}
    : FOR    ${Itr}    IN RANGE    1    ${ByStatus_Docs_Count}+1
    \    ${Doc_Name}    Get Text    ${DocsList_Document_Title_Non_Edit}[${Itr}]
    \    ${Doc_Name}    Strip String    ${Doc_Name}
    \    ${Doc_AppliestoNew}    Get Text    xpath=${Expected_Element}[${Itr}]
    \    ${Doc_AppliestoNew}    Strip String    ${Doc_AppliestoNew}
    \    ${Doc_Status}    Get Text    ${DocsList_DocStatus_Non_Edit}[${Itr}]
    \    ${Doc_Status}    Strip String    ${Doc_Status}
    \    ${Doc_Comment}    Get Text    ${DocsList_DocComments_Non_Edit}[${Itr}]
    \    ${Doc_Comment}    Strip String    ${Doc_Comment}
    \    ${Doc_TBO}    Get Text    ${DocsList_TBO_Non_Edit}[${Itr}]
    \    ${Doc_TBO}    Strip String    ${Doc_TBO}
    \    ${Doc_TBO_Date}    Get Text    ${DocsList_TBODate_Non_Edit}[${Itr}]
    \    ${Doc_TBO_Date}    Strip String    ${Doc_TBO_Date}
    \    ${Doc_Record}    Catenate    SEPARATOR=|    ${Doc_Name}    ${Doc_AppliestoNew}    ${Doc_Status}
    \    ...    ${Doc_Comment}    ${Doc_TBO}    ${Doc_TBO_Date}
    \    Append to List    ${Docs_Info}    ${Doc_Record}
    \    Set Test Variable    ${Docs_Info}
    \    Log    ${Docs_Info}
    Log    ${Docs_Info}

Click on Security Item (Subtype - Corporate Guarantee) in Security Items Applied to this Product Portlet
    [Arguments]    ${Security_Item_Subtype_Corporate Guarantee_Name}
    ${Security_Item_Link}    Catenate    SEPARATOR=    ${Security_Item_Subtype_Corporate Guarantee_prefix}    ${Security_Item_Subtype_Corporate Guarantee_Name}    ${Security_Item_Subtype_Corporate Guarantee_suffix}
    wait until page contains element    ${Security_Item_Link}    40s    Security Item not found
    Click Element    ${Security_Item_Link}
    wait until page contains element    ${Button_Security Details_Refresh}

Click on Security Item (Subtype - Personal Guarantee) in Security Items Applied to this Product Portlet
    [Arguments]    ${Security_Item_Subtype_Corporate Guarantee_Name}
    ${Security_Item_Link}    Catenate    SEPARATOR=    ${Security_Item_Subtype_Personal Guarantee_prefix}    ${Security_Item_Subtype_Corporate Guarantee_Name}    ${Security_Item_Subtype_Personal Guarantee_suffix}
    wait until page contains element    ${Security_Item_Link}    40s    Security Item not found
    Click Element    ${Security_Item_Link}
    wait until page contains element    ${Button_Security Details_Refresh}

Click Add Loan Proceeds Button
    Wait Until Page Contains Element    ${Button_AddLoanProceeds}    15s    Add Loan Proceeds button not displayed.
    Click Element    ${Button_AddLoanProceeds}
    Wait Until Page Contains Element    ${Funds_AddLoanProceeds_PortletName}    15s    Loan Proceeds screen failed to display.

Verify Loan Proceeds Date (if not closing date) field
    Verify Text Field    ${Funds_Label_LoanProceedsDate}    ${Funds_TextBox_LoanProceedsDate}
    Page Should Contain Element    ${Funds_Calendar_LoanProceedsDate}
    Element Should Be Enabled    ${Funds_TextBox_LoanProceedsDate}

Get the Value of Appraiser field from Security Details tab
    ${Appraiser_Sec_Det}=    get text    ${Final_Due_Diligence _Appraisal_Appraisal_Field}
    ${Appraiser_Sec_Det_str}=    Convert to string    ${Appraiser_Sec_Det}
    Set Test Variable    ${Appraiser_Sec_Det_str}

Get the Dropdown values of Appraiser Accreditation
    ${Appraiser_Acc1}=    get text    ${Appraiser_Accreditation_Selected_Value1}
    ${Appraiser_Acc_str1}=    Convert to string    ${Appraiser_Acc1}
    Set Test Variable    ${Appraiser_Acc_str1}
    ${Appraiser_Acc_sheet_str1}=    Convert to string    ${Appraiser Details_Appraiser Accreditation_dropdown1}
    Set Test Variable    ${Appraiser_Acc_sheet_str1}
    run keyword if    '${Appraiser_Acc_str1}'=='${Appraiser_Acc_sheet_str1}'    log    Appraiser Accreditation field has AACI lookup value
    ${Appraiser_Acc2}=    get text    ${Appraiser_Accreditation_Selected_Value2}
    ${Appraiser_Acc_str2}=    Convert to string    ${Appraiser_Acc2}
    Set Test Variable    ${Appraiser_Acc_str2}
    ${Appraiser_Acc_sheet_str2}=    Convert to string    ${Appraiser Details_Appraiser Accreditation_dropdown2}
    Set Test Variable    ${Appraiser_Acc_sheet_str2}
    run keyword if    '${Appraiser_Acc_str2}'=='${Appraiser_Acc_sheet_str2}'    log    Appraiser Accreditation field has CRV lookup value
    ${Appraiser_Acc3}=    get text    ${Appraiser_Accreditation_Selected_Value3}
    ${Appraiser_Acc_str3}=    Convert to string    ${Appraiser_Acc3}
    Set Test Variable    ${Appraiser_Acc_str3}
    ${Appraiser_Acc_sheet_str3}=    Convert to string    ${Appraiser Details_Appraiser Accreditation_dropdown3}
    Set Test Variable    ${Appraiser_Acc_sheet_str3}
    run keyword if    '${Appraiser_Acc_str3}'=='${Appraiser_Acc_sheet_str3}'    log    Appraiser Accreditation field has Other lookup value

Click on Security Item of Automobile - Daily Rental New Vehicles Security Subtype
    Wait Until Page Contains Element    ${Security Analysis_Daily Rental New Vehicles_Subtype_Link}    15s    No Row added under the portlet
    Click Link    ${Security Analysis_Daily Rental New Vehicles_Subtype_Link}

Click on Search Link in Navigation Frame
    Select Navigation Frame
    Click Element    ${Nav_Search_Link}
    Select Search Panel Frame within Finance Center Frame
    Wait Until Page Contains Element    ${SearchBy_DropDown}    40s    Search Panel is not displayed

Select Search By from Search Panel
    [Arguments]    ${Search_By}
    Select From List By Label    ${SearchBy_DropDown}    ${Search_By}

Input Company Name in Search Panel
    [Arguments]    ${Customer_Name}
    Input Text    ${Search_First_TextBox}    ${Customer_Name}

Select Search Result Frame within Finance Center Frame
    Unselect Frame
    Select Finance Center Frame
    Select Frame    ${Frame_SearchResult}

Navigate to Decision tab
    Wait until page contains element    ${Tab_Decision}    30s    Decision tab is not Displayed
    Click Element    ${Tab_Decision}

Click Add New Decision Button in Decision tab
    Wait until page contains element    ${Button_Add New Decision}    30s    Add new Decision button is not Displayed
    Click Element    ${Button_Add New Decision}

Click Add Line Button of Application Decisions Conditions portlet in the Decsion tab
    Wait until page contains element    ${Decision_Application Decisions Conditions_Add Line_Button}    30s    Add new Decision button is not Displayed
    Click Element    ${Decision_Application Decisions Conditions_Add Line_Button}

Navigate to Application Docs tab
    Wait until page contains element    ${Tab_Docs}    30s    Application level Docs tab is not displayed
    Click Element    ${Tab_Docs}
    Wait until Page contains element    ${Merge selected documents_Button}    25s    Merge selected documents not available

Click on the Details link of the first document in Docs tab under Finance Request Portlet
    Wait until Page contains element    ${DocsTab_Finance RequestPortlet_Doc1_Details_Link}    20s    FR Document details link not available
    Click Element    ${DocsTab_Finance RequestPortlet_Doc1_Details_Link}
    Wait until Page contains element    ${Tabs_Custom_Docs}    20s    Custom Docs is not displayed upon clicking FR Docs Details link

Navigate to Document/Item Details tab
    Wait until Page contains element    ${Tabs_Document_Item_Details}    20s    Document/Item Details tab not available
    Click Element    ${Tabs_Document_Item_Details}

Click on the Details link of the first document in Docs tab under Financial Transaction Portlet
    Wait until Page contains element    ${DocsTab_Finance TransactionPortlet_Doc1_Details_Link}    20s    FT Document details link not available
    Click Element    ${DocsTab_Finance TransactionPortlet_Doc1_Details_Link}
    Wait until Page contains element    ${Tabs_Custom_Docs}    20s    Custom Docs is not displayed upon clicking FT Docs Details link

Click on the Details link of the first document in Docs tab under Customer Portlet
    ${Expected_Element}    Catenate    SEPARATOR=    ${DocsTab_CustomerPortlet_Doc1_Details_Prefix_Link}    ${Company_Name}    ${DocsTab_CustomerPortlet_Doc1_Details_Suffix_Link}
    Wait until Page contains element    ${Expected_Element}    20s    Customer Document details link not available
    Click Element    ${Expected_Element}
    Wait until Page contains element    ${Tabs_Custom_Docs}    20s    Custom Docs is not displayed upon clicking Customer Docs Details link

Click on the Details link of the first report in Security Details tab under Final Due Diligence - Engineering Report Portlet
    Wait until Page contains element    ${SecurityDetails_EnggReport_Details1_Link}    20s    Final Due Diligence - Engineering Report Portlet \ details link not available
    Click Element    ${SecurityDetails_EnggReport_Details1_Link}
    Wait until Page contains element    ${Tabs_EnggRpt_Details}    20s    Engineering Report Details tab is not available

Click Search Image for Name of Outside Solicitors/Notary Field
    Wait until page contains Element    ${Name of Outside Solicitors/Notary_search_img}
    Click Element    ${Name of Outside Solicitors/Notary_search_img}

Click on Security Item (Subtype - Real Estate - 1st Charge Comm/MURM/Farm) in Security Items Applied to this Product Portlet
    [Arguments]    ${Security_Item_Subtype_Name}
    ${Security_Item_Link}    Catenate    SEPARATOR=    ${Security_Item_Subtype_Real Estate - 1st Charge Comm/MURM/Farm_prefix}    ${Security_Item_Subtype_Name}    ${Security_Item_Subtype_Real Estate - 1st Charge Comm/MURM/Farm_suffix}
    wait until page contains element    ${Security_Item_Link}    40s    Security Item not found
    Click Element    ${Security_Item_Link}
    wait until page contains element    ${Button_Security Details_Refresh}

Click Details Link - Environmental Report Portlet
    Wait until page contains element    ${Environmental_Reports_Details_Link}    40s    Details Link does not appear
    Click Element    ${Environmental_Reports_Details_Link}
    Wait Until page contains Element    ${Environmental_Reports_Details_Tab_verification Object}    40s    Environmental Report Tab does not appear

Click Search Img - Environmental Company Field_Environmental Report Details Tab
    Wait until page contains element    ${Environmental_Company_Search_img}
    Click Element    ${Environmental_Company_Search_img}

To Do - Filter By User and ID No.
    [Arguments]    ${fname}    ${lname}    ${enterprise_id}    ${ID_No}    # first name | last name | enterprise id | ID No to be filtered
    To Do - Clear Filter
    To Do - Filter By User    ${fname}    ${lname}    ${enterprise_id}
    To Do - Filter By ID No    ${ID_No}

Filter Supplier Name with City field in the Search Screen
    Unselect Frame
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    input text    ${Search_Supplier_City_Textbox}    ${Search_Supplier_City_Value}
    Click Button    ${Search_Btn_Search}
    Clear Element Text    ${Search_Supplier_Number_Textbox}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${City_Rows_Count}    Get Matching Xpath Count    ${Search_Supplier_City_Count}
    ${City_Value}=    Catenate    SEPARATOR=    ${Search_Supplier_City_Prefix}    ${Search_Supplier_City_Value}    ${Search_Supplier_City_Suffix}
    Xpath Should Match X Times    ${City_Value}    ${City_Rows_Count}

Click Add Document Button_At product Level
    Wait Until Page Contains Element    ${Button_Add Document_At product level}    120s
    click element    ${Button_Add Document_At product level}

Click Add Document Button_At Customer Level
    Wait Until Page Contains Element    ${Button_Add Document_At Customer level}    120s
    click element    ${Button_Add Document_At Customer level}

Click Details link under the Final Due Diligence - Environmental Report
    Wait Until Page Contains Element    ${SecurityDetails_Final Due Diligence_Environmental Report_Details1_Link}    15s    No Row added under the portlet
    Click Link    ${SecurityDetails_Final Due Diligence_Environmental Report_Details1_Link}

Click Search icon of the Environmental Company field in the Environmental Report Details Screen
    Wait Until Page Contains Element    ${Env_Report_Details_Env_Company_Search_img}    15s    No Row added under the portlet
    Click Element    ${Env_Report_Details_Env_Company_Search_img}

Click on the Details link of the first document in Product Level Docs tab under Customer Portlet
    ${Expected_Element}    Catenate    SEPARATOR=    ${DocsTab_CustomerPortlet_Doc1_Details_Prefix_Link}    ${Company_Name}    ${Product_DocsTab_CustomerPortlet_Doc1_Details_Suffix_Link}
    Wait until Page contains element    ${Expected_Element}    20s    Customer Document details link not available
    Click Element    ${Expected_Element}
    Wait until Page contains element    ${Tabs_Custom_Docs}    20s    Custom Docs is not displayed upon clicking Customer Docs Details link

Click Add Document Button_At Finance Request Level
    Wait Until Page Contains Element    ${Button_Add Document_Finance Request level}    120s
    click element    ${Button_Add Document_Finance Request level}

Click on Quick Upload under FR portlet
    Wait Until Page Contains Element    ${DocsTab_FinanceRequestPortlet_QuickUpload_Button}    20s    Qucik Upload button not available in FR portlet
    click element    ${DocsTab_FinanceRequestPortlet_QuickUpload_Button}

Click on Quick Upload under FT portlet
    Wait Until Page Contains Element    ${DocsTab_FinancialTransactionPortlet_QuickUpload_Button}    20s    Qucik Upload button not available in FT portlet
    click element    ${DocsTab_FinancialTransactionPortlet_QuickUpload_Button}

Click on Quick Upload under Customer portlet
    Wait Until Page Contains Element    ${DocsTab_CustomerPortlet_QuickUpload_Button}    20s    Qucik Upload button not available in Customer portlet
    click element    ${DocsTab_CustomerPortlet_QuickUpload_Button}

Click on Quick Upload under Trx-FT portlet
    Wait Until Page Contains Element    ${DocsTab_Trx_FinancialTransactionPortlet_QuickUpload_Button}    20s    Qucik Upload button not available in transacetion portlet
    click element    ${DocsTab_Trx_FinancialTransactionPortlet_QuickUpload_Button}

Click on Security Item Inventory Type
    ${Security_Item_Link}    Catenate    SEPARATOR=    ${Security_Item_Subtype_Inventory_prefix}    ${Security_Item_Subtype_Inventory_Name}    ${Security_Item_Subtype_Inventory_suffix}
    wait until page contains element    ${Security_Item_Link}    40s    Security Item not found
    Click Element    ${Security_Item_Link}
    wait until page contains element    ${Button_Security Details_Refresh}

Click (Auto Complete) Action Link
    wait until page contains element    ${Workflow_Clear_credit_analysis_checklist_Action_Link}    25s
    Click element    ${Workflow_Clear_credit_analysis_checklist_Action_Link}

Click on Add Document under Trx-FT portlet
    Wait Until Page Contains Element    ${Button_Add Document_Finance Request level}    120s
    click element    ${Button_Add Document_Finance Request level}

Click on Security Item Fixed Asset
    [Arguments]    ${Security_Item_Subtype_Name}
    ${Security_Item_Link}    Catenate    SEPARATOR=    ${Security_Item_Subtype_FixedAsset_prefix}    ${Security_Item_Subtype_Name}    ${Security_Item_Subtype_FixedAsset_suffix}
    wait until page contains element    ${Security_Item_Link}    40s    Security Item not found
    Click Element    ${Security_Item_Link}
    wait until page contains element    ${Button_Security Details_Refresh}

Click on details link under Due Diligence -Title Report Portlet
    Wait Until Page Contains Element    ${Final_Due_Diligence _Title Report_Details_Link}    15s    No Row added under the portlet
    Click Link    ${Final_Due_Diligence _Title Report_Details_Link}

Navigate to To Do tab from Application Tabset
    Unselect Frame
    Return To WorkCenter
    Select Finance Center Frame
    Navigate to To Do tab

Click Add Line Button
    Click Button    ${Button_Add_Line}

Search for New Documents
    [Arguments]    ${Document}
    Select Search Window
    Select Search Panel Frame
    Input Text    ${Search_First_TextBox}    ${Document}
    Click Button    ${Search_Btn_Search}
    Select Search Result Frame
    Click Link    ${Search_Result_Link}
    Select ComC Window
    Select Finance Center Frame

Update Document Status
    [Arguments]    ${Status}
    @{Doc_Status}    Split String    ${Status}    |
    ${Docs_Count}    Get Matching Xpath count    ${DocsList_Docs_Count}
    ${Actual_Doc_Count}    Evaluate    ${Docs_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Doc_Count}+1
    \    Continue For Loop If    ${Itr}==1
    \    ${Status_Index}    Evaluate    ${Itr}-2
    \    Select From List By Label    ${DocsList_Status_Dropdown_New_Document}[${Itr}]    ${Doc_Status[${Status_Index}]}
    \    Wait Until Page Contains Element    ${Button_Add_Line}    10s

Apply Transactions to Documents
    ${Docs_Count}    Get Matching Xpath count    ${DocsList_Docs_Count}
    : FOR    ${Itr}    IN RANGE    1    ${Docs_Count}+1
    \    ${Status_Index}    Evaluate    ${Itr}+1
    \    ${TBODraw_Status}    Run Keyword and Return Status    List Selection Should Be    ${DocsList_Status_Dropdown_New_Document}[${Status_Index}]    ${FR_Docs_List_Doc_Status_TBO_Draw}
    \    Click Link    ${DocsList_Applies to New_Link}
    \    Run Keyword if    ${TBODraw_Status}==True    Search for Masterline Trx
    \    Run Keyword If    ${TBODraw_Status}==False    Select All Transactions

Search for Masterline Trx
    Select Search Window
    Select Search Result Frame
    ${Result_Count}    Get Matching Xpath Count    ${Search_Product_Name_Count}
    @{ML_PROD}    Split String    ${Masterline_Products}    |
    : FOR    ${Itr}    IN RANGE    1    ${Result_Count}+1
    \    ${PROD}    Get Text    ${Search_Product_Name_Element}[${Itr}]
    \    ${PROD}    Strip String    ${PROD}
    \    ${ML_Status}    Run Keyword and Return Status    List Should Contain Value    ${ML_PROD}    ${PROD}
    \    Run Keyword If    ${ML_Status}==True    Select Checkbox    ${Search_Select_Checkbox}[${Itr}]
    \    Exit For Loop If    ${ML_Status}==True
    Click Button    ${Button_Select}
    Select ComC Window
    Select Finance Center Frame

Select All Transactions
    Select Search Window
    Select Search Result Frame
    Wait Until Element is Visible    ${Button_CheckAll}    10s
    Click Button    ${Button_CheckAll}
    Click Button    ${Button_Select}
    Select ComC Window
    Select Finance Center Frame

Select Programs
    [Arguments]    ${INDEX}
    ${Prog_Count}    Get Matching Xpath Count    ${DocsList_DropDown_Programs_Count}
    : FOR    ${Itr}    IN RANGE    1    ${Prog_Count}+1
    \    Select From List By Index    ${DocsList_DropDown_Programs}[${Itr}]    ${INDEX}

Navigate to Deals tab
    Click Element    ${Tab_Deals}
    ${Bln_Status}    Run Keyword and Return Status    Wait until page contains element    ${Deals_Grp_Header_Deals}    20s    Deals tab is not opened
    Run Keyword If    "${Bln_Status}"=="False"    Click Element    ${Tab_Deals}
    Run Keyword If    "${Bln_Status}"=="False"    Wait until page contains element    ${Deals_Grp_Header_Deals}    50s    Deals tab is not opened

Get Final Decision Date
    [Arguments]    ${INDEX}
    ${Final_Date}    Catenate    SEPARATOR=    ${Deals_Final_Decision_Date_Column_Xpath}    [    ${INDEX}    ]
    ${Actual_Final_Date}    Get Text    ${Final_Date}
    ${Actual_Final_Date}    Strip String    ${Actual_Final_Date}
    [Return]    ${Actual_Final_Date}

Click on the latest FR in Deals tab
    ${Latest_FR_Link}    Catenate    SEPARATOR=    ${Deals_FinReq_Column_Xpath}    [1]    ${Deals_Fin_Req_Suffix_Link}
    Click Link    ${Latest_FR_Link}
    Select Finance Center Frame
    Wait Until Page Contains Element    ${App_Details_AppFee_Grp_Header}    120s    Application Tab failed to display

Capture Final Decison Date from the latest FR
    ${Fin_Req_No_Count}    Get Matching Xpath Count    ${Deals_FinReq_Column}
    ${Actual_Fin_Req_Count}    Evaluate    ${Fin_Req_No_Count}+1
    @{Final_Date}    Create List
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Fin_Req_Count}
    \    ${Fin_Req}    Get Text    ${Deals_FinReq_Column_Xpath}[${Itr}]
    \    ${Fin_Req}    Strip String    ${Fin_Req}
    \    ${Fin_Req_Link}    Catenate    SEPARATOR=    ${Deals_FinReq_Column_Xpath}    [${Itr}]    ${Deals_Fin_Req_Suffix_Link}
    \    ${Fin_Req_Link_Status}    Run Keyword and Return Status    Element Should be Visible    ${Fin_Req_Link}
    \    Run Keyword If    ${Itr}<>1    Exit For Loop If    ${Fin_Req_Link_Status}
    \    ${Final_Dec_Date}    Get Final Decision Date    ${Itr}
    \    Continue For Loop If    "${Itr}"=="1" and "${Final_Dec_Date}"=="${EMPTY}"
    \    Append to List    ${Final_Date}    ${Final_Dec_Date}
    \    Set Test Variable    ${Final_Date}
    @{Actual_Date}    Remove Duplicates    ${Final_Date}
    Log    ${Actual Date}
    ${Actual Date}    Get From List    ${Actual Date}    0
    [Return]    ${Actual Date}

Select a Decision from Decision Type
    [Arguments]    ${Decision_Type}
    Select From List By Label    ${Decision_DropDown_Decision_Type}    ${Decision_Type}

Get Decision Type
    [Arguments]    ${INDEX}
    @{Dec_Type}    Split String    ${Decision_Type}    |
    ${Actual_Decsion}    Get From List    ${Dec_Type}    ${INDEX}
    [Return]    ${Actual_Decsion}

Click Refresh Button in Workflow tab
    Click Element    ${Workflow_Refresh_Button}

Capture Page Screenshot with Name
    [Arguments]    ${Note}
    [Documentation]    Captures page screenshot with a name that is created as follows;
    ...    Suite Name + _ + Test Case Number + Note(passed as argument to this keyword) + screenshot counter (a number that is incremented from 1)
    ${ScreenshotCounter}=    Evaluate    ${ScreenshotCounter}+1
    ${TC_Number}=    Fetch From Left    ${TEST_NAME}    _
    ${Screenshot_File_Name}=    Catenate    SEPARATOR=    ${SUITE_NAME}    _    ${TC_Number}    _
    ...    ${Note}    _    ${ScreenshotCounter}    .png
    Capture Page Screenshot    ${Screenshot_File_Name}

Create Deal
    [Arguments]    ${strUserRole}    # valid user roles : CAM
    Launch Application
    Run Keyword If    $strUserRole=='CAM'    Login as CAM
    Navigate to My Deals Tab
    Click Create FL Finance Request Button
    Select Customer for Deal Creation
    Fill Wizard Lite
    Click Submit Request Button in Wizard Lite
    Capture Request ID

Create Transactions
    Select Finance Center Frame
    Click New Transaction Button
    @{list_credit_action_ENG}=    Run Keyword If    $strLang=='ENG'    Split String    ${Trx_Credit_Action_ENG}    ${Delimiter_Tilde}
    @{list_Product}=    Split String    ${Trx_Product}    ${Delimiter_Tilde}
    @{list_Original_Responsibility_Code}=    Split String    ${Trx_Original_Responsibility_Code}    ${Delimiter_Tilde}
    @{list_Originating_Transit_Code}=    Split String    ${Trx_Originating_Transit_Code}    ${Delimiter_Tilde}
    @{list_Originating_Transit_ENG}=    Run Keyword If    $strLang=='ENG'    Split String    ${Trx_Originating_Transit_ENG}    ${Delimiter_Tilde}
    ${TransactionsCount}    Get Length    ${list_credit_action_ENG}
    : FOR    ${TransactionIndex}    IN RANGE    0    ${TransactionsCount}
    \    Select Credit Action    @{list_credit_action_ENG}[${TransactionIndex}]
    \    Set Original Responsibility Code in Loan Tab    @{list_Original_Responsibility_Code}[${TransactionIndex}]
    \    Set Originating Transit in Loan Tab    @{list_Originating_Transit_Code}[${TransactionIndex}]    @{list_Originating_Transit_ENG}[${TransactionIndex}]
    \    Select Financing Type, Purpose Code and Product using Product Acronym    @{list_Product}[${TransactionIndex}]
    \    Comment    Select Documentation Prepared By    ${Trx1_Documentation_Prepared_By}
    \    Comment    Select Loan Indicator    ${Trx1_Loan_Indicator}
    \    Comment    Set Amended Applied for Amount    ${Trx1_Amended_Applied_For_Amount}
    \    Comment    Set Cost of Funds    ${Trx1_Cost_Of_Funds}
    \    Comment    Set Amended Maximum Term    ${Trx1_Amended_Maximum_Term}
    \    Comment    Set New Maximum Amortization    ${Trx1_New_Maximum_Amortization}
    \    Comment    Set New Term Structure Additional Comments    ${Trx1_NEW_Term_Structure_Additional_Comments}
    \    Comment    Click Next Button
    \    Wait Until Page Contains Element    ${Trx_Add_New_Security_Button}    120s    Add New Security is not available
    Comment    Click Add Security Button
    Comment    Select Security Type    ${Trx1_Security_Type}
    Comment    Select Security Sub Type    ${Trx1_Security_SubType}
    Comment    Select Security Currency    ${Trx1_Security_Currency}
    Comment    Set Security Name    ${Trx1_Security_Name}
    Comment    Set Security Description    ${Trx1_Security_Description}
    Comment    Set Security Gross Asset Value    ${Trx1_Valuation_Gross_Asset_Value}
    Comment    Select Security Valuation Method    ${Trx1_Valuation_Method}
    Comment    Set Security Valuation Date    ${Trx1_Valuation_Date}
    Comment    Set Security Lending Value    ${Trx1_Lending_Value}
    Comment    Set Security Lending Value Rationale    ${Trx1_Lending_Value_Rationale}
    Comment    Click Finish Button
    Comment    Wait Until Page Contains Element    ${Trx_Add_New_Security_Button}
    Comment    Click Next Button
    Comment    Wait Until Page Contains Element    ${Trx_Product_Level_Add_Fee_Item_Button}    120s    Add Fee Item in product level is not available
    Comment    Click Add Fee Item Button in Product Level Portlet
    Comment    Wait Until Page Contains Element    ${Trx_Product_Level_Fee1_Name_ListBox}    120s    Fee Name in product level is not available
    Comment    Select Product Level Fee Name - Row 1    ${Trx1_Product_Level_Fee1_Name}
    Comment    Click Add Fee Item Button in Other Fee Portlet
    Comment    Wait Until Page Contains Element    ${Trx_Other_Fee1_Recommended_Fee_ListBox}    120s    Fee Name in Other Fee portlet is not available
    Comment    Select Other Fee - \ Fee Name - Row 1    ${Trx1_Other_Fee1_Name}
    Comment    Click Save and Close Button

Add record under Final Due Diligence-Other Report portlet while creating Cash Collateral Security type
    Click Add Security Button
    Select Security Type    ${Trx3_Security_Type}
    Select Security Sub Type    ${Trx3_Security_SubType}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Add record under Final Due Diligence-Other Report portlet while creating Bank Guarantee Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Bank Guarantee}
    Select Security Sub Type    ${Security_Sub_Type_Bank Guarantee}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Add record under Final Due Diligence-Other Report portlet while creating Marketable Security_Margined Daily Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Marketable Security_Margined Daily}
    Select Security Sub Type    ${Security_Sub_Type_Marketable Security_Margined Daily}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Add record under Final Due Diligence-Other Report portlet while creating Margined Inventory Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Margined Inventory}
    Select Security Sub Type    ${Security_Sub_Type_Margined Inventory}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Add record under Final Due Diligence-Other Report portlet while creating Govt_Guaranteed Loans Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Govt_Guaranteed Loans}
    Select Security Sub Type    ${Security_Sub_Type_Govt_Guaranteed Loans}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Add record under Final Due Diligence-Other Report portlet while creating Secured_Personal Guarantee Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Secured_Personal Guarantee}
    Select Security Sub Type    ${Security_Sub_Type_Secured_Personal Guarantee}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Cancel Button

Add record under Final Due Diligence-Other Report portlet while creating Fixed Assets Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Fixed Assets}
    Select Security Sub Type    ${Security_Sub_Type_Fixed Assets}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Add record under Final Due Diligence-Other Report portlet while creating Residential_RE2nd charge Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Residential_RE2nd charge}
    Select Security Sub Type    ${Security_Sub_Type_Residential_RE2ndst charge}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Add record under Final Due Diligence-Other Report portlet while creating Secured and Margined A/R Security type
    Click Add Security Button
    Select Security Type    ${Security_Type_Secured and Margined A/R}
    Select Security Sub Type    ${Security_Sub_Type_Secured and Margined A/R}
    Select Security Currency    ${Trx3_Security_Currency}
    Set Security Name    ${Trx3_Security_Name}
    Set Security Description    ${Trx3_Security_Description}
    Click on the expand button
    Fill Additional Lienholder Information    ${Trx3_Security_Additional_Lienholder_Information}
    Set Security Gross Asset Value    ${Trx3_Valuation_Gross_Asset_Value}
    Select Security Valuation Method    ${Trx3_Valuation_Method}
    Set Security Valuation Date    ${Trx3_Valuation_Date}
    Set Security Lending Value    ${Trx3_Lending_Value}
    Set Security Lending Value Rationale    ${Trx3_Lending_Value_Rationale}
    Fill Details of Lending Value Calculation    ${Trx3_Details of Lending Value Calc}
    Click Button    ${SecurityDetails_Other Report Portlet_Add Line_Button}
    Wait Until Page Contains Element    ${SecurityDetails_Other Report Portlet_Date of Report}
    Input Text    ${SecurityDetails_Other Report Portlet_Date of Report}    ${Trx3_Valuation_Date}
    Click Finish Button - Generic
    Click Save Button

Click add button
    Wait until page contains Element    ${Button_Add_Custom Docs}
    Click element    ${Button_Add_Custom Docs}

Click on the details link under Due Diligence -Other Report Portlet
    Wait Until Page Contains Element    ${Final Due Diligence _Other Report_Portlet_Details_Link}    5s    No Row added under the portlet
    Click Link    ${Final Due Diligence _Other Report_Portlet_Details_Link}

Select Document in Document Type field in Custom Docs Tab
    Wait Until Page Contains Element    ${CustomDocs_Document Type_Element}    60s
    Select From List By Label    ${CustomDocs_Document Type_Element}    ${Docs_Custom Docs_DocType_Finance Request level Document}
    Wait Until Page Contains Element    ${CustomDocs_Document Type_Element}    20s

Upload Document in Custom Docs Tab
    Wait until page contains Element    ${CustomDocs_Browse_button}
    Choose file    ${CustomDocs_Browse_button}    ${Upload_File_Path}
    input text    ${CustomDocs_DisplayName}    ${Comments}
    Click Upload button
    Wait until page contains Element    ${Button_Close}
    page should contain    ${Upload_document_success_message}
    select frame    ${Frame_Finance_Center}
    click close button
    Wait until page contains Element    ${Common_Help_Btn}

Click Upload button
    Wait until page contains element    ${Common_Upload_Btn}
    click element    ${Common_Upload_Btn}

Clear First Name
    Clear Element Text    ${Search_First_Name_TextBox}

Set Customer Status to Inactive
    Select From List By Label    ${Customer_Drop_Down_Inactive_Status}    Inactive
    Wait Until Element is Visible    ${Customer_Inactivated_Date_Element_With_Date}    20s

Set Customer Status to Active
    Select From List By Label    ${Customer_Drop_Down_Inactive_Status}    Active
    Wait Until Element is Not Visible    ${Customer_Inactivated_Date_Element_With_Date}    20s

Get Inactivated Date
    ${Date}    Get Text    ${Customer_Inactivated_Date_Element}
    ${Date}    Strip String    ${Date}
    [Return]    ${Date}

Get Current Date as String
    ${Current_Date}    Get Current Date    local    0    %m/%d/%Y    False
    ${Date}    Convert to String    ${Current_Date}
    [Return]    ${Date}

Input Employment Since (Years)
    [Arguments]    ${Yrs}
    Input Text    ${Customer_Emp_Since_Yrs_TextBox}    ${Yrs}

Click Save Button and Expect Error
    Click Element    ${Button_Save}

Input Prior Employee Name
    [Arguments]    ${Name}
    Input Text    ${Customer_TextBox_Prior_Emp_Name}    ${Name}

Input Prior Employee Address
    [Arguments]    ${Address}
    Input Text    ${Customer_TextBox_Prior_Emp_Address}    ${Address}

Capture Decision Date from Decision tab
    ${Decision_Date}    Get Text    ${Decision_Decision_Date}
    ${Decision_Date}    Strip String    ${Decision_Date}
    [Return]    ${Decision_Date}

Select Material Change Checkbox
    ${Bln_Status}    Run Keyword and Return Status    Checkbox Should Not be Selected    ${Material Change_Checkbox}
    Run Keyword If    ${Bln_Status}    Select Checkbox    ${Material Change_Checkbox}
    Run Keyword If    ${Bln_Status}    Wait Until Element is Visible    ${App_Details_Material_Change_Status_In_Progress}    25s

Request Risk Rating New
    Select Finance Center Frame
    Comment    Check if the FACT URL Link is present
    ${status}=    Run Keyword And Return Status    Page Should Contain Element    ${FACT_URL_Link}
    Comment    If present, then get the text into a scalar
    Run Keyword If    ${status}    Get FACT URL text
    Click Request Risk Rating Button
    Comment    Wait until the text is not present
    Run Keyword If    ${status}    Wait Until Page Does Not Contain    ${FACT_Runtime_URL}    120s
    ...    ELSE    Wait Until Page Contains Element    ${FACT_URL_Link}    120s
    Get FACT URL text
    Unselect Frame

Add New Relationships - Customer Relationships using Tracking ID
    [Arguments]    ${Tracking_ID}
    Click Add New Relationships Button
    Select Customer Search Type Before Search    ${Customer_Search_Type}
    Search Customer By Tracking ID    ${Tracking_ID}
    Select ComC Window
    Select Finance Center Frame

Search Customer By Tracking ID
    [Arguments]    ${Tracking_ID}
    Input Text    ${Search_Fifth_TextBox}    ${Tracking_ID}
    Click Button    ${Search_Btn_Search}
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Input Text    ${Search_Fifth_TextBox}    ${Tracking_ID}
    Click Button    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    Wait Until Page Contains Element    ${Search_Result_Link}    30s    Search did not return results
    Click Element    ${Search_Result_Link}

Search Customer By Company Legal Name
    [Arguments]    ${Company_Name}
    @{Window_Titles}=    Get Window Titles
    Select Window    ${Search_Window_Title_ENG}
    Maximize Browser Window
    Select Frame    ${Frame_SearchPanel}
    Wait Until Page Contains Element    ${Search_Btn_Search}    30s    Search Button did not appear
    Input Text    ${Search_First_TextBox}    ${Company_Name}
    Click Button    ${Search_Btn_Search}
    Unselect Frame
    Select Frame    ${Frame_SearchResult}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Company_Name}    ${Search_Result_Link_Suffix}
    Wait Until Page Contains Element    ${Search_Result_Element}    30s    Search did not return results
    Click Element    ${Search_Result_Element}

Add New Relationships - Customer Relationships(Commercial)
    [Arguments]    ${Customer_Search_Type}    ${Company_Name}    # ${Customer_Search_Type} - Choose the type of search that should occur i.e. Customer Connect or Commercial Connect
    Click Add New Relationships Button
    Select Customer Search Type Before Search    ${Customer_Search_Type}
    Search Customer By Company Legal Name    ${Company_Name}
    Select ComC Window
    Select Finance Center Frame

Add Relationships - Customer Level
    @{Commericial_Relationships}    Split String    ${Relationship_Company_Legal_Names}    |
    @{Personal_Relationships_FN}    Split String    ${Relationships_1_FirstName}    |
    @{Personal_Relationships_LN}    Split String    ${Relationships_1_LastName}    |
    @{Reln_Cust_Type}    Split String    ${Relationships_1_SearchType}    |
    ${INDEX}=    Set Variable    0
    @{Reln_Entities}    Create List
    : FOR    ${Comm_Reln}    IN    @{Commericial_Relationships}
    \    Add New Relationships - Customer Relationships(Commercial)    ${Reln_Cust_Type[${INDEX}]}    ${Comm_Reln}
    \    ${INDEX}    Evaluate    ${INDEX}+1
    \    Set Test Variable    ${INDEX}
    \    Append to List    ${Reln_Entities}    ${Comm_Reln}
    ${INDEX1}=    Set Variable    0
    : FOR    ${First_Name}    IN    @{Personal_Relationships_FN}
    \    Add New Relationships - Customer Relationships(Individual)    ${Reln_Cust_Type[${INDEX}]}    ${First_Name}    ${Personal_Relationships_LN[${INDEX1}]}
    \    ${Actual_Name}    Catenate    ${First_Name}    ${Personal_Relationships_LN[${INDEX1}]}
    \    ${INDEX}    Evaluate    ${INDEX}+1
    \    Set Test Variable    ${INDEX}
    \    ${INDEX1}    Evaluate    ${INDEX1}+1
    \    Set Test Variable    ${INDEX1}
    \    Append to List    ${Reln_Entities}    ${Actual_Name}
    ${Reln_Entities}    Set Test Variable    ${Reln_Entities}

Add an Entry in Application Level
    [Arguments]    ${Relationship_Name_To_Select}    ${Relationship_Type_To_Select}    ${Signer_Required}    ${Authorization Required}
    Click Add Line Button
    Wait Until Page Contains Element    ${Relationships_Application_Row_1_Name_Listbox}    120s    Application - Relationships : Row 1- Name listbox is not available
    ${Rel_Count}    Get Matching Xpath Count    ${Relationships_Application_Row_1_Name_Listbox}
    ${Actual_RelnName}    Catenate    xpath=(${Relationships_Application_Row_1_Name_Listbox})    [${Rel_Count}]
    ${Actual_Owner}    Catenate    xpath=(${Relationships_Application_Row_1_Relationship_Owner_TextBox})    [${Rel_Count}]
    ${Actual_RelnType}    Catenate    xpath=(${Relationships_Application_Row_1_Relationship_Type_Listbox})    [${Rel_Count}]
    ${Actual_Signer}    Catenate    xpath=(${Relationships_Application_Row_1_Signer_Checkbox})    [${Rel_Count}]
    ${Actual_Authorization}    Catenate    xpath=(${Relationships_Application_Row_1_Relationship_Authorization_Checkbox})    [${Rel_Count}]
    Select From List By Label    ${Actual_RelnName}    ${Relationship_Name_To_Select}
    Input Text    ${Actual_Owner}    ${Relationships_1_Owner}
    Select From List By Label    ${Actual_RelnType}    ${Relationship_Type_To_Select}
    Run Keyword If    '${Signer_Required}'=='Yes'    Select Checkbox    ${Actual_Signer}
    Run Keyword If    '${Signer_Required}'=='No'    Unselect Checkbox    ${Actual_Signer}
    Run Keyword If    '${Authorization Required}'=='Yes'    Select Checkbox    ${Actual_Authorization}
    Run Keyword If    '${Authorization Required}'=='No'    Unselect Checkbox    ${Actual_Authorization}

Add All Relationships in Application Level
    Log    ${Reln_Entities}
    @{Relationship_Signer}    Split String    ${Relationships_1_Signer}    |
    @{Relationship_Authorization}    Split String    ${Relationships_1_Authorization}    |
    @{Relationship_Type}    Split String    ${Relationships_1_Type}    |
    ${INDEX}=    Set Variable    0
    : FOR    ${Relation}    IN    @{Reln_Entities}
    \    Add an Entry in Application Level    ${Relation}    ${Relationship_Type[${INDEX}]}    ${Relationship_Signer[${INDEX}]}    ${Relationship_Authorization[${INDEX}]}
    \    ${INDEX}    Evaluate    ${INDEX}+1
    \    Set Test Variable    ${INDEX}

Click Fourth Transaction ID
    Comment    This keyword click the fourth transaction present in the Finance Request
    Wait Until Page Contains Element    ${App_Details_Trx4_Link}    15s    Transaction ID is not displayed.
    Click Element    ${App_Details_Trx4_Link}

Upload Document in the Upoad Document Screen at Trx level
    Wait until page contains Element    ${CustomDocs_Brows_button}
    Choose file    ${CustomDocs_Brows_button}    ${Upload_File_Path}
    input text    ${CustomDocs_DisplayName}    ${Comments}
    input text    ${CustomDocs_Description_Element}    ${Comments}
    Click Upload button
    Click Close Button

Navigate to the Customer Level Docs tab
    Wait until Page contains element    ${Tab_Customer_Docs}    5s    Document/Item Details tab not available
    Click Element    ${Tab_Customer_Docs}

Click on Upload hyper link uder the Finance transaction portlet in Trx Docs tab
    Click Link    ${DocsTab_FinancialTransactionPortlet_Upload_Link}

Click Select All button in the Takedown Docs List tab
    Wait until page contains element    ${TakedownDocsList_Select All_Button}
    click Button    ${TakedownDocsList_Select All_Button}

Click Clear Select button in the Takedown Docs List tab
    Wait until page contains element    ${TakedownDocsList_Clear Select_Button}
    click Button    ${TakedownDocsList_Clear Select_Button}

Navigate to the Programs tab
    Click Element    ${Tab_Programs}
    Wait Until Page Contains Element    ${Programs_Facility_Public_Finance_Programs_portlet}    10s    Programs Page did not load properly

Ente the Cap Amount in the Programs tab
    [Arguments]    ${Cap_amount}
    Wait Until Page Contains Element    ${Programs_Cap Amount_Textbox}
    InputText    ${Programs_Cap Amount_Textbox}    ${Cap_amount}

Get the latest FR in Deals tab
    ${Bln_Status}    Run Keyword and Return Status    Checkbox Should Not be Selected    ${App_Details_Display_Cancelled_Records_Checkbox}
    Run Keyword If    ${Bln_Status}    Unselect Checkbox    ${App_Details_Display_Cancelled_Records_Checkbox}
    ${Latest_FR_Link}    Catenate    SEPARATOR=    ${Deals_FinReq_Column_Xpath}    [1]    ${Deals_Fin_Req_Suffix_Link}
    ${Latest_Approved_FR}    Get Text    ${Latest_FR_Link}
    ${Latest_Approved_FR}    Strip String    ${Latest_Approved_FR}
    [Return]    ${Latest_Approved_FR}

Get CRG Information from Application Details tab
    @{CRG_FR_Data}    Create List
    ${CRG_Count}    Get Matching Xpath Count    ${App_Details_CRG_Members_Count}
    ${Actual_CRG_Count}    Evaluate    ${CRG_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_CRG_Count}
    \    ${CRG_Member_Name_Locator}    Catenate    SEPARATOR=    ${App_Details_CRG_Members_Xpath}    [${Itr}]    ${App_Details_CRG_Grp_Member_Name_Suffix}
    \    ${CRG_Member_Name}    Get Text    ${CRG_Member_Name_Locator}
    \    ${CRG_Member_Name}    Strip String    ${CRG_Member_Name}
    \    ${CRG_Tracking_ID_Locator}    Catenate    SEPARATOR=    ${App_Details_CRG_Members_Xpath}    [${Itr}]    ${App_Details_CRG_TrackingNo_Suffix}
    \    ${CRG_Tracking_ID}    Get Text    ${CRG_Tracking_ID_Locator}
    \    ${CRG_Tracking_ID}    Strip String    ${CRG_Tracking_ID}
    \    ${CRG_Lead_Entity}    Get Status of Lead Entity Radio Button in App Details    ${Itr}
    \    ${CRG_Data}    Catenate    SEPARATOR=~    ${CRG_Member_Name}    ${CRG_Tracking_ID}    ${CRG_Lead_Entity}
    \    Append to List    ${CRG_FR_Data}    ${CRG_Data}
    \    Set Test Variable    ${CRG_FR_Data}
    Log List    ${CRG_FR_Data}
    [Return]    @{CRG_FR_Data}

Navigate to Connection Details tab
    Click Element    ${Tab_ConnectionDetails}
    Wait Until Page Contains Element    ${Connection_Details_Final_Prop_Conn_Oview_GrpHeader}    25s

Get Entity UEN of the Subject Borrower from Connection Details
    ${EntityUEN_Locator}    Catenate    SEPARATOR=    ${Connection_Details_Conn_setup_Entity_UEN}    [1]
    ${EntityUEN}    Get Text    ${EntityUEN_Locator}
    ${EntityUEN}    Strip String    ${EntityUEN}
    [Return]    ${EntityUEN}

Get Connection UEN of the Subject Borrower from Connection Details
    ${ConnectionUEN_Locator}    Catenate    SEPARATOR=    ${Connection_Details_Conn_setup_Connection_UEN}    [1]
    ${ConnectionUEN}    Get Text    ${ConnectionUEN_Locator}
    ${ConnectionUEN}    Strip String    ${ConnectionUEN}
    [Return]    ${ConnectionUEN}

Get Finance Request No. from Customer tab
    ${FinReqNo}    Get Text    ${Customer_Finance_Request_No}
    ${FinReqNo}    Strip String    ${FinReqNo}
    [Return]    ${FinReqNo}

Get Entity UEN from Customer tab
    ${EntityUEN}    Get Text    ${Customer_Entity_UEN}
    ${EntityUEN}    Strip String    ${EntityUEN}
    [Return]    ${EntityUEN}

Get Connection UEN from Customer tab
    ${ConnectionUEN}    Get Text    ${Customer_Connection UEN}
    ${ConnectionUEN}    Strip String    ${ConnectionUEN}
    [Return]    ${ConnectionUEN}

Navigate to Connection Overview tab
    Click Element    ${Tab_ConnectionOverview}
    Wait Until Page Contains Element    ${Connection_Oview_Connection_Overview_Grp_Header}    25s

Get CRG Information from Connection Overview tab
    @{CRG_Customer_Data}    Create List
    ${CRG_Count}    Get Matching Xpath Count    ${Connection_Oview_CRG_Members_Count}
    ${Actual_CRG_Count}    Evaluate    ${CRG_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_CRG_Count}
    \    ${CRG_Member_Name_Locator}    Catenate    SEPARATOR=    ${Connection_Oview_CRG_Members_Xpath}    [${Itr}]    ${Connection_Oview_CRG_Grp_Member_Name_Suffix}
    \    ${CRG_Member_Name}    Get Text    ${CRG_Member_Name_Locator}
    \    ${CRG_Member_Name}    Strip String    ${CRG_Member_Name}
    \    ${CRG_Tracking_ID_Locator}    Catenate    SEPARATOR=    ${Connection_Oview_CRG_Members_Xpath}    [${Itr}]    ${Connection_Oview_CRG_TrackingNo_Suffix}
    \    ${CRG_Tracking_ID}    Get Text    ${CRG_Tracking_ID_Locator}
    \    ${CRG_Tracking_ID}    Strip String    ${CRG_Tracking_ID}
    \    ${CRG_Lead_Entity}    Get Status of Lead Entity Radio Button in Connection Overview    ${Itr}
    \    ${CRG_Data}    Catenate    SEPARATOR=~    ${CRG_Member_Name}    ${CRG_Tracking_ID}    ${CRG_Lead_Entity}
    \    Append to List    ${CRG_Customer_Data}    ${CRG_Data}
    \    Set Test Variable    ${CRG_Customer_Data}
    Log List    ${CRG_Customer_Data}
    [Return]    @{CRG_FR_Data}

Get Last Updated Date from Connection Overview tab
    ${Last_Updated_Date}    Get Text    ${Connection_Oview_Last_Updated_Date}
    ${Last_Updated_Date}    Strip String    ${Last_Updated_Date}
    [Return]    ${Last_Updated_Date}

Get Status of Lead Entity Radio Button in App Details
    [Arguments]    ${Order}
    ${CRG_Lead_Entity_Locator_Checked}    Catenate    SEPARATOR=    ${App_Details_CRG_Members_Xpath}    [${Order}]    ${App_Details_CRG_LeadEntity_Checked_Suffix}
    ${CRG_Lead_Entity_Locator_Unchecked}    Catenate    SEPARATOR=    ${App_Details_CRG_Members_Xpath}    [${Order}]    ${App_Details_CRG_LeadEntity_Unchecked_Suffix}
    ${Checked_Status}    Run Keyword and Return Status    Element Should Be Visible    ${CRG_Lead_Entity_Locator_Checked}
    ${Unchecked_Status}    Run Keyword and Return Status    Element Should Be Visible    ${CRG_Lead_Entity_Locator_Unchecked}
    [Return]    ${Checked_Status}

Get Status of Lead Entity Radio Button in Connection Overview
    [Arguments]    ${Order}
    ${CRG_Lead_Entity_Locator_Checked}    Catenate    SEPARATOR=    ${Connection_Oview_CRG_Members_Xpath}    [${Order}]    ${Connection_Oview_CRG_LeadEntity_Checked_Suffix}
    ${CRG_Lead_Entity_Locator_Unchecked}    Catenate    SEPARATOR=    ${Connection_Oview_CRG_Members_Xpath}    [${Order}]    ${Connection_Oview_CRG_LeadEntity_Unchecked_Suffix}
    ${Checked_Status}    Run Keyword and Return Status    Element Should Be Visible    ${CRG_Lead_Entity_Locator_Checked}
    ${Unchecked_Status}    Run Keyword and Return Status    Element Should Be Visible    ${CRG_Lead_Entity_Locator_Unchecked}
    [Return]    ${Checked_Status}

Add Line Reviewer(s) to the teams tab
    [Arguments]    ${Number_of_LRs}
    Click Edit Button
    @{FN_Line_Reviewers}    Split String    ${LR_First_Name}    |
    @{LN_Line_Reviewers}    Split String    ${LR_Last_Name}    |
    ${Itr}    Set Variable    0
    ${First_Line_Reviewer}    Catenate    Line Reviewer    /    Réviseur hiérarchique
    ${Actual_Count}    Evaluate    ${Number_of_LRs}+1
    : FOR    ${INDEX}    IN RANGE    1    ${Actual_Count}
    \    Click Add Line Button
    \    ${Resp_Dropdown_Count}    Get Matching Xpath Count    ${Teams_responsibility_DropDown_Count}
    \    ${Last_Resp_Drop_Down_Locator}    Catenate    SEPARATOR=    ${Teams_responsibility_DropDown}    [    ${Resp_Dropdown_Count}
    \    ...    ]
    \    ${Line_Reviewer}    Catenate    Line Reviewer    ${INDEX}    /    Réviseur hiérarchique
    \    ...    ${INDEX}
    \    ${LR1_Locator}    Catenate    SEPARATOR=    ${Last_Resp_Drop_Down_Locator}    ${Teams_Resp_Selection_Prefix}    Line Reviewer / Réviseur hiérarchique
    \    ...    ${Teams_Resp_Selection_Suffix}
    \    ${LRs_Locator}    Catenate    SEPARATOR=    ${Last_Resp_Drop_Down_Locator}    ${Teams_Resp_Selection_Prefix}    ${Line_Reviewer}
    \    ...    ${Teams_Resp_Selection_Suffix}
    \    Run Keyword If    "${INDEX}"=="1"    Click Element    ${LR1_Locator}
    \    Run Keyword If    "${INDEX}"<>"1"    Click Element    ${LRs_Locator}
    \    ${Prim_Mem_Search_Count}    Get Matching Xpath Count    ${Teams_Primary_Member_Search_Icon_Count}
    \    ${Last_Prim_Mem_Search_Locator}    Catenate    SEPARATOR=    ${Teams_Primary_Member_Search_Icon}    [    ${Prim_Mem_Search_Count}
    \    ...    ]
    \    Click Element    ${Last_Prim_Mem_Search_Locator}
    \    Select Search Window
    \    Select Search Panel Frame
    \    Set First Name in Search Panel    ${FN_Line_Reviewers[${Itr}]}
    \    Set Last Name in Search Panel    ${LN_Line_Reviewers[${Itr}]}
    \    Click Search Button in Search Panel
    \    ${LR_Name}    Catenate    ${FN_Line_Reviewers[${Itr}]}    ${LN_Line_Reviewers[${Itr}]}
    \    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${LR_Name}    ${Search_Result_Link_Suffix}
    \    Select Search Result Frame
    \    Wait Until Page Contains Element    ${Search_Result_Element}    20s
    \    Click Element    ${Search_Result_Element}
    \    Select ComC Window
    \    Select Finance Center Frame
    \    ${Itr}    Evaluate    ${Itr}+1
    \    Set Test Variable    ${Itr}
    Click Save Button

Click Add New Decision Button
    Click Button    ${Button_Add_New_Decision}

Add Line Decision
    [Arguments]    ${Approve/Recommend}
    Click Add New Decision Button
    ${Approve_Locator}    Catenate    SEPARATOR=    ${Decision_DropDown_Decision_Type_Prefix}    Unilateral Approval    ${Decision_DropDown_Decision_Type_Suffix}
    ${Recommend_Locator}    Catenate    SEPARATOR=    ${Decision_DropDown_Decision_Type_Prefix}    Recommend    ${Decision_DropDown_Decision_Type_Suffix}
    Run Keyword If    "${Approve/Recommend}"=="Approve"    Click Element    ${Approve_Locator}
    Run Keyword If    "${Approve/Recommend}"=="Recommend"    Click Element    ${Recommend_Locator}

Add Credit Reviewer to the teams tab
    [Arguments]    ${INDEX_CR}    # Number of Credit Writer to be entered (i.e.) For adding Credit Reviewer input 1 and for adding Credit Reviewer 2 input 2 sand so on
    Click Edit Button
    @{FN_Credit_Reviewers}    Split String    ${CR_First_Name}    |
    @{LN_Credit_Reviewers}    Split String    ${CR_Last_Name}    |
    Click Add Line Button
    ${Resp_Dropdown_Count}    Get Matching Xpath Count    ${Teams_responsibility_DropDown_Count}
    ${Last_Resp_Drop_Down_Locator}    Catenate    SEPARATOR=    ${Teams_responsibility_DropDown}    [    ${Resp_Dropdown_Count}    ]
    ${CR_Locator}    Catenate    SEPARATOR=    ${Last_Resp_Drop_Down_Locator}    ${Teams_Resp_Selection_Prefix}    Credit Reviewer / Réviseur de crédit    ${Teams_Resp_Selection_Suffix}
    ${CR2_Locator}    Catenate    SEPARATOR=    ${Last_Resp_Drop_Down_Locator}    ${Teams_Resp_Selection_Prefix}    Credit Reviewer 2 / Réviseur de crédit 2    ${Teams_Resp_Selection_Suffix}
    ${CR3_Locator}    Catenate    SEPARATOR=    ${Last_Resp_Drop_Down_Locator}    ${Teams_Resp_Selection_Prefix}    Credit Reviewer 3 / Réviseur de crédit 3    ${Teams_Resp_Selection_Suffix}
    ${CR4_Locator}    Catenate    SEPARATOR=    ${Last_Resp_Drop_Down_Locator}    ${Teams_Resp_Selection_Prefix}    Credit Reviewer 4 / Réviseur de crédit 4    ${Teams_Resp_Selection_Suffix}
    ${CR5_Locator}    Catenate    SEPARATOR=    ${Last_Resp_Drop_Down_Locator}    ${Teams_Resp_Selection_Prefix}    Credit Reviewer 5 / Réviseur de crédit 5    ${Teams_Resp_Selection_Suffix}
    Run Keyword If    "${INDEX_CR}"=="1"    Click Element    ${CR_Locator}
    Run Keyword If    "${INDEX_CR}"=="2"    Click Element    ${CR2_Locator}
    Run Keyword If    "${INDEX_CR}"=="3"    Click Element    ${CR3_Locator}
    Run Keyword If    "${INDEX_CR}"=="4"    Click Element    ${CR4_Locator}
    Run Keyword If    "${INDEX_CR}"=="5"    Click Element    ${CR5_Locator}
    ${Prim_Mem_Search_Count}    Get Matching Xpath Count    ${Teams_Primary_Member_Search_Icon_Count}
    ${Last_Prim_Mem_Search_Locator}    Catenate    SEPARATOR=    ${Teams_Primary_Member_Search_Icon}    [    ${Prim_Mem_Search_Count}    ]
    Click Element    ${Last_Prim_Mem_Search_Locator}
    Select Search Window
    Select Search Panel Frame
    Run Keyword If    "${INDEX_CR}"=="1"    Set First Name in Search Panel    ${FN_Credit_Reviewers[0]}
    Run Keyword If    "${INDEX_CR}"=="1"    Set Last Name in Search Panel    ${LN_Credit_Reviewers[0]}
    Run Keyword If    "${INDEX_CR}"=="2"    Set First Name in Search Panel    ${FN_Credit_Reviewers[1]}
    Run Keyword If    "${INDEX_CR}"=="2"    Set Last Name in Search Panel    ${LN_Credit_Reviewers[1]}
    Run Keyword If    "${INDEX_CR}"=="3"    Set First Name in Search Panel    ${FN_Credit_Reviewers[2]}
    Run Keyword If    "${INDEX_CR}"=="3"    Set Last Name in Search Panel    ${LN_Credit_Reviewers[2]}
    Run Keyword If    "${INDEX_CR}"=="4"    Set First Name in Search Panel    ${FN_Credit_Reviewers[3]}
    Run Keyword If    "${INDEX_CR}"=="4"    Set Last Name in Search Panel    ${LN_Credit_Reviewers[3]}
    Run Keyword If    "${INDEX_CR}"=="5"    Set First Name in Search Panel    ${FN_Credit_Reviewers[4]}
    Run Keyword If    "${INDEX_CR}"=="5"    Set Last Name in Search Panel    ${LN_Credit_Reviewers[4]}
    Click Search Button in Search Panel
    ${Itr}    Evaluate    ${INDEX_CR}-1
    ${Credit_Reviewer_Name}    Catenate    ${FN_Credit_Reviewers[${Itr}]}    ${LN_Credit_Reviewers[${Itr}]}
    ${Search_Result_Element}=    Catenate    SEPARATOR=    ${Search_Result_Link_Prefix}    ${Credit_Reviewer_Name}    ${Search_Result_Link_Suffix}
    Select Search Result Frame
    Wait Until Page Contains Element    ${Search_Result_Element}    20s
    Click Element    ${Search_Result_Element}
    Select ComC Window
    Select Finance Center Frame
    Click Save Button

Add Credit Reviewer Decision
    [Arguments]    ${Approve/Decline}    # For Approval input "Approve" or "Approve Exception" and for Approval Withheld input "Decline"
    Click Add New Decision Button
    ${Approve_Locator}    Catenate    SEPARATOR=    ${Decision_DropDown_Decision_Type_Prefix}    Approval    ${Decision_DropDown_Decision_Type_Suffix}
    ${ApproveException_Locator}    Catenate    SEPARATOR=    ${Decision_DropDown_Decision_Type_Prefix}    Approve Exception    ${Decision_DropDown_Decision_Type_Suffix}
    ${ApproveWithheld_Locator}    Catenate    SEPARATOR=    ${Decision_DropDown_Decision_Type_Prefix}    Approval Withheld    ${Decision_DropDown_Decision_Type_Suffix}
    Run Keyword If    "${Approve/Decline}"=="Approve"    Click Element    ${Approve_Locator}
    Run Keyword If    "${Approve/Decline}"=="Approve Exception"    Click Element    ${ApproveException_Locator}
    Run Keyword If    "${Approve/Decline}"=="Decline"    Click Element    ${ApproveWithheld_Locator}
    Click Save Button

Navigate to Accounts Tab
    Select Finance Center Frame
    Click Element    ${Tab_Accounts}
    Wait Until Page Contains Element    ${Accounts_MasterLine_Shared_Authentication_Management}    30s    Masterline Shared Authorization Management should appear

Click on Modified Loan Transaction ID
    Wait Until Element is Visible    ${App_Details_Modified_Trx_ID}    20s
    Click Element    ${App_Details_Modified_Trx_ID}

Click on New Loan Transaction ID
    Wait Until Element is Visible    ${App_Details_New_Trx_ID}    20s
    Click Element    ${App_Details_New_Trx_ID}

Get Application Level Matrix Fee
    [Arguments]    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${App_Details_Fee_Entry}    [    ${INDEX}    ]
    ...    ${App_Details_Matrix_Fee_Suffix}
    ${Matrix_Fee}    Get Text    ${Element_Expected}
    ${Matrix_Fee_Value}    Strip String    ${Matrix_Fee}
    [Return]    ${Matrix_Fee_Value}

Input Application Level Recommend Fee with Matrix Fee
    [Arguments]    ${INDEX}
    ${Matrix Fee}    Get Application Level Matrix Fee    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${App_Details_Fee_Entry}    [    ${INDEX}    ]
    ...    ${App_Details_Recommend_Fee_Suffix}
    Input Text    ${Element_Expected}    ${Matrix Fee}
    Press Key    ${Element_Expected}    \\09
    Wait Until Element is Visible    ${App_Details_AppFee_Grp_Header}    10s

Get Application Level Recommend Fee Value
    [Arguments]    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${App_Details_Fee_Entry}    [    ${INDEX}    ]
    ...    ${App_Details_Recommend_Fee_Suffix}
    ${RFee_Value}    Get Value    ${Element_Expected}
    ${RFee_Value}    Strip String    ${RFee_Value}
    [Return]    ${RFee_Value}

Update FR Level Fee
    Wait Until Element is Visible    ${App_Details_AppFee_Grp_Header}    10s
    Click Edit Button
    Wait Until Element is Visible    ${App_Details_AppFee_Grp_Header}    10s
    ${Fee_Count}    Get Matching Xpath Count    ${App_Details_Fee_Entry_Count}
    ${Actual_Fee_Count}    Evaluate    ${Fee_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Fee_Count}
    \    ${Recommend_Fee}    Get Application Level Recommend Fee Value    ${Itr}
    \    Run Keyword If    "${Recommend_Fee}"==""    Input Application Level Recommend Fee with Matrix Fee    ${Itr}
    Click Save Button

Get Product Matrix Fee
    [Arguments]    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Funds_Product_Fee_Entry}    [    ${INDEX}    ]
    ...    ${Funds_Matrix_Fee_Suffix}
    ${Matrix_Fee}    Get Text    ${Element_Expected}
    ${Matrix_Fee_Value}    Strip String    ${Matrix_Fee}
    [Return]    ${Matrix_Fee_Value}

Input Product Recommend Fee with Matrix Fee
    [Arguments]    ${INDEX}
    ${Matrix Fee}    Get Product Matrix Fee    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Funds_Product_Fee_Entry}    [    ${INDEX}    ]
    ...    ${Funds_Recommend_Fee_Suffix}
    InputText    ${Element_Expected}    ${Matrix Fee}
    Press Key    ${Element_Expected}    \\09
    Wait Until Element is Visible    ${Funds_ProdFee_Grp_Header}    10s

Get Product Recommend Fee Value
    [Arguments]    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Funds_Product_Fee_Entry}    [    ${INDEX}    ]
    ...    ${Funds_Recommend_Fee_Suffix}
    ${RFee_Value}    Get Value    ${Element_Expected}
    ${RFee_Value}    Strip String    ${RFee_Value}
    [Return]    ${RFee_Value}

Update Product Fee
    Wait Until Element is Visible    ${Funds_ProdFee_Grp_Header}    10s
    Click Edit Button
    Wait Until Element is Visible    ${Funds_ProdFee_Grp_Header}    10s
    ${Fee_Count}    Get Matching Xpath Count    ${Funds_Product_Fee_Entry_Count}
    ${Actual_Fee_Count}    Evaluate    ${Fee_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Fee_Count}
    \    ${Recommend_Fee}    Get Product Recommend Fee Value    ${Itr}
    \    Run Keyword If    "${Recommend_Fee}"==""    Input Product Recommend Fee with Matrix Fee    ${Itr}
    Click Save Button

Get Non-Funding Matrix Fee
    [Arguments]    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Funds_Non_Funding_Fee_Entry}    [    ${INDEX}    ]
    ...    ${Funds_Matrix_Fee_Suffix}
    ${Matrix_Fee}    Get Text    ${Element_Expected}
    ${Matrix_Fee_Value}    Strip String    ${Matrix_Fee}
    [Return]    ${Matrix_Fee_Value}

Input Non-Funding Recommend Fee with Matrix Fee
    [Arguments]    ${INDEX}
    ${Matrix Fee}    Get Non-Funding Matrix Fee    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Funds_Non_Funding_Fee_Entry}    [    ${INDEX}    ]
    ...    ${Funds_Recommend_Fee_Suffix}
    Input Text    ${Element_Expected}    ${Matrix Fee}
    Press Key    ${Element_Expected}    \\09
    Wait Until Element is Visible    ${Funds_NFFee_Grp_Header}    10s

Get Non-Funding Recommend Fee Value
    [Arguments]    ${INDEX}
    ${Element_Expected}    Catenate    SEPARATOR=    ${Funds_Non_Funding_Fee_Entry}    [    ${INDEX}    ]
    ...    ${Funds_Recommend_Fee_Suffix}
    ${RFee_Value}    Get Value    ${Element_Expected}
    ${RFee_Value}    Strip String    ${RFee_Value}
    [Return]    ${RFee_Value}

Update Non-Funding Fee
    Wait Until Element is Visible    ${Funds_NFFee_Grp_Header}    10s
    Click Edit Button
    Wait Until Element is Visible    ${Funds_NFFee_Grp_Header}    10s
    ${Fee_Count}    Get Matching Xpath Count    ${Funds_Non_Funding_Fee_Entry_Count}
    ${Actual_Fee_Count}    Evaluate    ${Fee_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Fee_Count}
    \    ${Recommend_Fee}    Get Non-Funding Recommend Fee Value    ${Itr}
    \    Run Keyword If    "${Recommend_Fee}"==""    Input Non-Funding Recommend Fee with Matrix Fee    ${Itr}
    Click Save Button

Update FT Level Fee
    ${New_FRTL_ODL_MLRV_Status}    Run Keyword and Return Status    Element Should Be Visible    ${App_Details_New_FRTL_ODL_MLRV}
    ${Prod_Count}    Get Matching Xpath Count    ${App_Details_New_FRTL_ODL_MLRV_Count}
    ${Actual_Prod_Count}    Evaluate    ${Prod_Count}+1
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Prod_Count}
    \    ${Prod_Name}    Get Text    ${App_Details_Product_Name_Xpath}[${Itr}]
    \    ${Prod_Name}    Strip String    ${Prod_Name}
    \    Run Keyword If    ${New_FRTL_ODL_MLRV_Status}    Click Element    ${App_Details_New_FRTL_ODL_MLRV}[${Itr}]
    \    Wait Until Element is Visible    ${LoanDetails_FinReq_Link}    100s    Loan Details tab is not displayed
    \    Navigate to Funds tab
    \    Run Keyword If    "${Prod_Name}"=="Fixed Rate Term Loan"    Update Product Fee
    \    Run Keyword Unless    "${Prod_Name}"=="Fixed Rate Term Loan"    Update Non-Funding Fee
    \    Click Back Button
    \    Wait Until Page Contains Element    ${App_Details_Display_Cancelled_Records_Label}    120s    App Details tab is not displayed

Update Recommend Fee for both FR and FT level
    Navigate to App Details tab
    Update FR Level Fee
    Update FT Level Fee

Navigate to Exposure tab
    Click Element    ${Tab_Exposure}
    Wait until page contains    ${Expo_CreditExposure_Text}    10s    Credit - Exposure screen failed to display.
    Wait until page contains    //*[@id='add_exposure_button']    3
    Click Element    //*[@id='add_exposure_button']
    Wait until page contains    //*[contains(text(),'EDT AM')]    3
    Click Element    //*[contains(text(),'EDT AM')]

Scroll Down in App Details tab
    Execute Java Script    window.scrollBy(0,500)

Navigate to User List Lookup Screen
    Click on My Tools Menu
    Click on My Tools-> System Setup
    Click on My Tools-> SystemSetup-> Lookups Setup
    Click on My Tools-> System Setup -> Lookups Setup -> User List Lookups
    Wait Until Element is Visible    ${Lookup_List_Lookup_Grp_Header}    20s    User List Lookup Details Screen is not displayed

Navigate to System List Lookup Screen
    Click on My Tools Menu
    Click on My Tools-> System Setup
    Click on My Tools-> SystemSetup-> Lookups Setup
    Click on My Tools-> System Setup -> Lookups Setup -> System List Lookups
    Wait Until Element is Visible    ${Lookup_List_Lookup_Grp_Header}    20s    System List Lookup Details Screen is not displayed

Click on My Tools-> System Setup
    Select Finance Center Frame
    Click Element    ${Menu_SystemSetup}

Click on My Tools-> SystemSetup-> Lookups Setup
    Click Element    ${Menu_LookupsSetup}

Click on My Tools-> System Setup -> Lookups Setup -> User List Lookups
    Click Element    ${Menu_User_List_Lookups}

Click on My Tools-> System Setup -> Lookups Setup -> System List Lookups
    Click Element    ${Menu_System_List_Lookups}

Select Lookup
    [Arguments]    ${Lookup_Name}
    #${Element_Expected}    Catenate    SEPARATOR=    ${Lookup_Lookup_Dropdown_Prefix}    ${Lookup_Name}    ${Lookup_Lookup_Dropdown_Suffix}
    #Click Element    ${Element_Expected}
    Click Element    ${Lookup_Lookup_Dropdown}
    Select From List By Label    ${Lookup_Lookup_Dropdown}    ${Lookup_Name}
    Sleep    5s

Get Lookup Description
    ${Lookup_Count}    Get Matching Xpath Count    ${Lookup_Count}
    ${Actual_Lookup_Count}    Evaluate    ${Lookup_Count}+1
    @{Lookup_Desc_Config}    Create List
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Lookup_Count}
    \    ${Suspend_Check_status}    Run Keyword and Return Status    Checkbox Should Be Selected    ${Lookup_Suspend_Checkbox_Checked}
    \    ${Desc}    Get Text    ${Lookup_Desc_Xpath}[${Itr}]
    \    ${Desc}    Strip String    ${Desc}
    \    Run Keyword Unless    ${Suspend_Check_status}    Append to List    ${Lookup_Desc_Config}    ${Desc}
    \    Set Test Variable    ${Lookup_Desc_Config}
    Log    ${Lookup_Desc_Config}
    [Return]    @{Lookup_Desc_Config}

Get Lookup Code
    ${Lookup_Count}    Get Matching Xpath Count    ${Lookup_Count}
    ${Actual_Lookup_Count}    Evaluate    ${Lookup_Count}+1
    @{Lookup_Code_Config}    Create List
    : FOR    ${Itr}    IN RANGE    1    ${Actual_Lookup_Count}
    \    ${Suspend_Check_status}    Run Keyword and Return Status    Checkbox Should Be Selected    ${Lookup_Suspend_Checkbox_Checked}
    \    ${Code}    Get Text    ${Lookup_Code_Xpath}[${Itr}]
    \    ${Code}    Strip String    ${Code}
    \    Run Keyword Unless    ${Suspend_Check_status}    Append to List    ${Lookup_Code_Config}    ${Code}
    \    Set Test Variable    ${Lookup_Code_Config}
    Log    ${Lookup_Code_Config}
    [Return]    @{Lookup_Code_Config}

Get Lookup Values from Screen
    [Arguments]    ${Field_Locator}
    @{Lookup_Desc_Screen}    Get List Items    ${Field_Locator}
    [Return]    @{Lookup_Desc_Screen}

Click on Finance Transaction No. of the specific Product
    [Arguments]    ${Product_Name}
    ${Product_Link_Locator}    Catenate    SEPARATOR=    ${App_Details_Product_Name_Prefix}    ${Product_Name}    ${App_Details_Product_Name_Suffix}
    Wait Until Element is Visible    ${Product_Link_Locator}    50s
    Click Element    ${Product_Link_Locator}
    Wait Until Element is Visible    ${LoanDetails_FinReq_Link}    50s

Get List of Non-Funding Fee Names
    Click Add Fee Item Button in Non Funding Fee portlet
    ${Non_Funding_Fee_Count}    Get Matching Xpath Count    ${Funds_Non_Funding_Fee_Entry_Count}
    #${Actual_NF_Count}    Evaluate    ${Non_Funding_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${Funds_Non_Funding_Fee_Entry}    [    ${Non_Funding_Fee_Count}    ]
    ...    ${Funds_Fee_Name_Dropdown_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    @{Non_Funding_Fee_List_Items}    Get List Items    ${Fee_Name_Locator}
    Remove Values From List    ${Non_Funding_Fee_List_Items}    ${General_Text_Select_Option}
    Log    ${Non_Funding_Fee_List_Items}
    [Return]    @{Non_Funding_Fee_List_Items}

Click Add Fee Item Button in Non Funding Fee portlet
    Wait Until Element is Visible    ${Button_Add_Fee_Item_Non_Funding}    20s
    Click Button    ${Button_Add_Fee_Item_Non_Funding}

Get Expected List of Fee Names
    @{List_Values}    Split String    ${Cards_Expected_Fee_List}    |
    [Return]    @{List_Values}

Get List of Product Fee Names
    Click Add Fee Item Button in Product Level Fee portlet
    ${Prod_Level_Fee_Count}    Get Matching Xpath Count    ${Funds_Product_Fee_Entry_Count}
    #${Actual_PL_Count}    Evaluate    ${Prod_Level_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${Funds_Product_Fee_Entry}    [    ${Prod_Level_Fee_Count}    ]
    ...    ${Funds_Fee_Name_Dropdown_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    @{Product_Level_Fee_Items}    Get List Items    ${Fee_Name_Locator}
    Remove Values From List    ${Product_Level_Fee_Items}    ${General_Text_Select_Option}
    [Return]    @{Product_Level_Fee_Items}

Click Add Fee Item Button in Product Level Fee portlet
    Click Button    ${Button_Add_Fee_Item_Product_Level}

Get List of Application Fee Names
    Click Add Fee Item Button in Application Level Fee portlet
    ${Application_Level_Fee_Count}    Get Matching Xpath Count    ${App_Details_Fee_Entry_Count}
    #${Actual_PL_Count}    Evaluate    ${Application_Level_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${App_Details_Fee_Entry}    [    ${Application_Level_Fee_Count}    ]
    ...    ${Funds_Fee_Name_Dropdown_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    @{Application_Level_Fee_Items}    Get List Items    ${Fee_Name_Locator}
    Remove Values From List    ${Application_Level_Fee_Items}    ${General_Text_Select_Option}
    [Return]    @{Application_Level_Fee_Items}

Click Add Fee Item Button in Application Level Fee portlet
    Click Button    ${Button_Add_Fee_Item_Application_Level}

Select Non-Funding Fee
    [Arguments]    ${Non_Funding_Fee}
    ${Non_Funding_Fee_Count}    Get Matching Xpath Count    ${Funds_Non_Funding_Fee_Entry_Count}
    #${Actual_NF_Count}    Evaluate    ${Non_Funding_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${Funds_Non_Funding_Fee_Entry}    [    ${Non_Funding_Fee_Count}    ]
    ...    ${Funds_Fee_Name_Dropdown_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    Select From List By Label    ${Fee_Name_Locator}    ${Non_Funding_Fee}

Select Product Fee
    [Arguments]    ${Prod_Level_Fee}
    ${Prod_Level_Fee_Count}    Get Matching Xpath Count    ${Funds_Product_Fee_Entry_Count}
    #${Actual_PL_Count}    Evaluate    ${Prod_Level_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${Funds_Product_Fee_Entry}    [    ${Prod_Level_Fee_Count}    ]
    ...    ${Funds_Fee_Name_Dropdown_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    Select From List By Label    ${Fee_Name_Locator}    ${Prod_Level_Fee}

Select Application Fee
    [Arguments]    ${Application_Level_Fee}
    ${Application_Level_Fee_Count}    Get Matching Xpath Count    ${App_Details_Fee_Entry_Count}
    #${Actual_AL_Count}    Evaluate    ${Application_Level_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${App_Details_Fee_Entry}    [    ${Application_Level_Fee_Count}    ]
    ...    ${Funds_Fee_Name_Dropdown_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    Select From List By Label    ${Fee_Name_Locator}    ${Application_Level_Fee}

Input Non-Funding Recommended Fee
    [Arguments]    ${Non_Funding_Fee}
    ${Non_Funding_Fee_Count}    Get Matching Xpath Count    ${Funds_Non_Funding_Fee_Entry_Count}
    #${Actual_NF_Count}    Evaluate    ${Non_Funding_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${Funds_Non_Funding_Fee_Entry}    [    ${Non_Funding_Fee_Count}    ]
    ...    ${Funds_Recommend_Fee_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    Input Text    ${Fee_Name_Locator}    ${Non_Funding_Fee}

Input Product Recommended Fee
    [Arguments]    ${Prod_Level_Fee}
    ${Prod_Level_Fee_Count}    Get Matching Xpath Count    ${Funds_Product_Fee_Entry_Count}
    #${Actual_PL_Count}    Evaluate    ${Prod_Level_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${Funds_Product_Fee_Entry}    [    ${Prod_Level_Fee_Count}    ]
    ...    ${Funds_Recommend_Fee_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    Input Text    ${Fee_Name_Locator}    ${Prod_Level_Fee}

Input Application Rrecommended Fee
    [Arguments]    ${Application_Level_Fee}
    ${Application_Level_Fee_Count}    Get Matching Xpath Count    ${App_Details_Fee_Entry_Count}
    #${Actual_AL_Count}    Evaluate    ${Application_Level_Fee_Count}+1
    ${Fee_Name_Locator}    Catenate    SEPARATOR=    ${App_Details_Fee_Entry}    [    ${Application_Level_Fee_Count}    ]
    ...    ${App_Details_Recommend_Fee_Suffix}
    Wait Until Element is Visible    ${Fee_Name_Locator}    15s
    Input Text    ${Fee_Name_Locator}    ${Application_Level_Fee}

Navigate to App Details tab from Funds tab
    Click Back Button
    ${Bln_Status}    Run Keyword and Return Status    Wait Until Element is Visible    ${App_Details_AppFee_Grp_Header}    15s
    Run Keyword Unless    ${Bln_Status}    Click Back Button
    Run Keyword Unless    ${Bln_Status}    Wait Until Element is Visible    ${App_Details_AppFee_Grp_Header}    25s
