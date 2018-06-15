*** Settings ***
Library           Selenium2Library
Library           ExcelLibrary
Library           Collections
Library           String
Library           AutoItLibrary
Resource          Atomic.txt

*** Variables ***
${ENG_TestData}    ${CURDIR}\\..\\..\\..\\data\\ComC\\ENG\\ENG_Testdata.xls

*** Keywords ***
CreateList_AddValues
    [Arguments]    ${SnapShot}    ${SnapShot1}
    Open Excel    ${ENG_TestData}
    ${NoOfRows}    Get Row Count    Pages
    : FOR    ${var}    IN RANGE    0    ${NoOfRows}
    \    ${FIrstCol}    Read Cell Data By Coordinates    Pages    0    ${var}
    \    log    ${SnapShot}
    \    log    ${SnapShot1}
    \    runkeyword if    "${FIrstCol}"=="${SnapShot}"    AddValues_FromExcel    Pages    ${var}    ${SnapShot}
    \    ...    ELSE IF    "${FIrstCol}"=="${SnapShot1}"    AddValues_FromExcel    Pages    ${var}
    \    ...    ${SnapShot1}

Navigate to Loan
    Search Request No
    Sleep    3
    Select Finance Center Frame
    Sleep    3
    Wait Until Element Is Visible    //*[@id="trxdetails_link::1"]    3
    Click Element    //*[@id="trxdetails_link::1"]

AddValues_FromExcel
    [Arguments]    ${Page}    ${RowNo}    ${ListName}
    Open Excel    ${ENG_TestData}
    ${getColumnCount}    Get Column Count    ${Page}
    @{List1}    Create list
    : FOR    ${var}    IN RANGE    1    ${getColumnCount}
    \    ${cellValue}    Read Cell Data By Coordinates    ${Page}    ${var}    ${RowNo}
    \    Exit For Loop If    '${cellValue}'=='${EMPTY}'
    \    Append To List    ${List1}    ${cellValue}
    Set To Dictionary    ${sdf}    ${ListName}=@{List1}

ListfromSnapshot A
    @{listnew}    Create List
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    ${var}=    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]')]/following::td[1])
    \    Append To List    ${listnew}    ${var}
    Set Suite Variable    ${listnew}
    [Return]    @{listnew}

ListfromCustomerPage
    sleep    3
    @{listfromcustomerpage}    Create List
    Select Finance Center Frame
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    Wait Until Element Is Visible    xpath=(//*[contains(text(),'@{listelements}[${i}]:')]/following::td)[1]    10
    \    ${var}    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]:')]/following::td)[1]
    \    Append To List    ${listfromcustomerpage}    ${var}
    Set Suite Variable    ${listfromcustomerpage}
    [Return]    @{listfromcustomerpage}

Listfromfundspage
    sleep    3
    @{Text_From_Page_Xpath}    Create List
    Select Finance Center Frame
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    Wait Until Element Is Visible    xpath=(//*[contains(text(),'@{listelements}[${i}]:')]/following::td)[1]    10
    \    ${var}    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]:')]/following::td)[1]
    \    Append To List    ${listfromcustomerpage}    ${var}
    Set Suite Variable    ${listfromcustomerpage}
    [Return]    @{listfromfundspage}

ListfromSnapshot
    @{listnew}    Create List
    sleep    5
    : FOR    ${i}    IN RANGE    0    ${ListLength}
    \    ${var}=    Get Text    xpath=(//*[contains(text(),'@{listelements}[${i}]')]/following::td[1])
    \    Append To List    ${listnew}    ${var}
    \    Comment    log    ${listnew}
    Set Suite Variable    ${listnew}
    [Return]    @{listnew}

Navigating till Snapshot A
    #Navigate to Request Search NO
    Search Request No
    #Navigate to Snapshot A page
    Sleep    3
    Wait Until Element Is Visible    //*[@value="More >|"]    5
    Click Button    //*[@value="More >|"]
    Sleep    3
    Wait Until Element Is Visible    Xpath=(//*[contains(text(),'Snapshot')])[1]    3
    Click Element    Xpath=(//*[contains(text(),'Snapshot')])[1]
    Sleep    3
    Wait Until Element Is Visible    //*[@name='_snapshotConfID']    3
    Click Element    //*[@name='_snapshotConfID']
    Sleep    3
    Wait Until Element Is Visible    //*[contains(text(),'BMO Snapshot Finance Request/Fiche éclair Demande de Financement BMO')]    3
    Click Element    //*[contains(text(),'BMO Snapshot Finance Request/Fiche éclair Demande de Financement BMO')]
    Wait Until Element Is Visible    //*[@value="Get Snapshots"]
    Click Element    //*[@value="Get Snapshots"]
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5

Navigating to Funds Page
    Search Request No
    Sleep    2
    Wait Until Element Is Visible    //*[@id="trxdetails_link::1"]    2
    Click Element    //*[@id="trxdetails_link::1"]
    Sleep    2
    Wait Until Element Is Visible    //*[@id='tab_Funding::0']    2
    Click Element    //*[@id='tab_Funding::0']

Navigating till Snapshot
    Sleep    3
    Wait Until Element Is Visible    //*[@value="More >|"]    5
    Click Button    //*[@value="More >|"]
    Sleep    3
    Wait Until Element Is Visible    Xpath=(//*[contains(text(),'Snapshot')])[1]    3
    Click Element    Xpath=(//*[contains(text(),'Snapshot')])[1]
    Sleep    3
    Wait Until Element Is Visible    //*[@name='_snapshotConfID']    3
    Click Element    //*[@name='_snapshotConfID']
    Sleep    3
    Wait Until Element Is Visible    //*[contains(text(),'BMO Snapshot Finance Request/Fiche éclair Demande de Financement BMO')]    3
    Click Element    //*[contains(text(),'BMO Snapshot Finance Request/Fiche éclair Demande de Financement BMO')]
    Wait Until Element Is Visible    //*[@value="Get Snapshots"]
    Click Element    //*[@value="Get Snapshots"]

storing date
    sleep    3
    ${date}=    Get Text    xpath=(//*[contains(text(),'- Generate Application Snapshot')]//parent::tr//parent::tbody//parent::table)//following-sibling::div[@class="QShow"]//tr[@align="middle"]//td[7]
    Set Suite Variable    ${date}
    log    ${date}

Clicking in Snapshot page and comparing values
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    Comment    Dismiss Alert    True
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    Comment    Send    {ENTER}
    Comment    Send    {ENTER}
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5
    #Verification of Fields displayed
    Runkeyword if    '${ListLength}'!='0'    runkeywords    ListfromSnapshot
    ...    AND    sleep    2
    NavigatingToCustomerPage
    Runkeyword if    '${ListLength}'!='0'    listfromcustomerpage
    sleep    2
    ${Boolean}    Run Keyword And Return Status    Lists Should Be Equal    ${listnew}    ${listfromcustomerpage}    msg=None
    runkeyword if    '${Boolean}'=='False'    log    Element mismatch
    ...    ELSE    log    Elements match
    #Verification of Fields not displayed
    Runkeyword if    '${ListLengthNoField}'!='0'    Verification_NoField

List from Excel
    @{list}=    Split String    ,    ${Fields To be verified}
    log list    @{list}

CurrentInfo
    Open Excel    ${ENG_TestData}
    ${PageName}    Set Variable    ${PageName}
    ${NoOfRows}    Get Row Count    Pages
    : FOR    ${var}    IN RANGE    0    ${NoOfRows}
    \    ${FIrstCol}    Read Cell Data By Coordinates    Pages    0    ${var}
    \    runkeyword if    '${FIrstCol}'=='${PageName}'    PutFiledValuesInList    Pages    ${var}

CurrentInfo_NoFields
    Open Excel    ${ENG_TestData}
    ${PageName}    Set Variable    ${PageName_NoFields}
    ${NoOfRows}    Get Row Count    Pages
    : FOR    ${var}    IN RANGE    0    ${NoOfRows}
    \    ${FIrstCol}    Read Cell Data By Coordinates    Pages    0    ${var}
    \    runkeyword if    '${FIrstCol}'=='${PageName}'    PutFiledValuesInList_NoFields    Pages    ${var}

CurrentInfo_PageValidation
    ${PageName}    Set Variable    ${VerificationPage}
    @{List}    Split String    ${PageName}    ;
    &{sdf}    Create Dictionary
    Set Test Variable    ${sdf}
    @{Locating_List}    Create List
    Set Test Variable    ${Locating_List}
    : FOR    ${var}    IN    @{List}
    \    @{varlist}    Split String    ${var}    =
    \    ${SnapShot}    Set Variable    @{varlist}[0]
    \    ${SnapShot1}    Set Variable    @{varlist}[1]
    \    CreateList_AddValues    ${SnapShot}    ${SnapShot1}
    \    Append To List    ${Locating_List}    ${SnapShot}    ${SnapShot1}
    Log Dictionary    ${sdf}
    Log List    ${Locating_List}

PutFiledValuesInList
    [Arguments]    ${Page}    ${RowNo}
    ${GetColCount}    Get Column Count    ${Page}
    @{listelements}    Create List
    : FOR    ${var}    IN RANGE    1    ${GetColCount}
    \    ${cellValue}    Read Cell Data By Coordinates    ${Page}    ${var}    ${RowNo}
    \    Exit For Loop If    '${cellValue}'=='${EMPTY}'
    \    Append To List    ${listelements}    ${cellValue}
    Log List    ${listelements}
    ${ListLength}    Get Length    ${listelements}
    Set Suite Variable    ${ListLength}
    Set Suite Variable    ${listelements}

PutFiledValuesInList_NoFields
    [Arguments]    ${Page}    ${RowNo}
    ${GetColCount}    Get Column Count    ${Page}
    @{listelementsNoField}    Create List
    : FOR    ${var}    IN RANGE    1    ${GetColCount}
    \    ${cellValue}    Read Cell Data By Coordinates    ${Page}    ${var}    ${RowNo}
    \    Exit For Loop If    '${cellValue}'=='${EMPTY}'
    \    Append To List    ${listelementsNoField}    ${cellValue}
    Log List    ${listelementsNoField}
    ${ListLengthNoField}    Get Length    ${listelementsNoField}
    Set Suite Variable    ${ListLengthNoField}
    Set Suite Variable    ${listelementsNoField}

PutFiledValuesInList_PageXpath
    [Arguments]    ${Page}    ${RowNo}
    ${GetColCount}    Get Column Count    ${Page}
    @{Page_Xpath}    Create List
    : FOR    ${var}    IN RANGE    1    ${GetColCount}
    \    ${cellValue}    Read Cell Data By Coordinates    ${Page}    ${var}    ${RowNo}
    \    Exit For Loop If    '${cellValue}'=='${EMPTY}'
    \    Append To List    ${Page_Xpath}    ${cellValue}
    Log List    ${Page_Xpath}
    ${ListLength_PageXpath}    Get Length    ${Page_Xpath}
    Set Suite Variable    ${ListLength_PageXpath}
    Set Suite Variable    ${Page_Xpath}

NavigatingToCustomerPage
    Select Navigation Frame
    sleep    3
    Wait Until Element Is Visible    xpath=(//*[@target="app_FinanceCenter"])[3]    6
    Click Element    xpath=(//*[@target="app_FinanceCenter"])[3]
    sleep    2

Verification_NoField
    Select Finance Center Frame
    : FOR    ${var}    IN    @{listelementsNoField}
    \    ${Boolean}    Run Keyword And Return Status    Page Should Not Contain    ${var}
    \    runkeyword if    '${Boolean}'=='False'    log    Element is present

FetchSnapShot_Values_FromApp
    [Arguments]    ${index}
    Select Finance Center Frame
    ${ListValue}    Set Variable    @{Locating_List}[${index}]
    @{DictValues}    Get From Dictionary    ${sdf}    ${ListValue}
    @{ListItem1}    Create List
    : FOR    ${var}    IN    @{DictValues}
    \    Wait Until Element Is Visible    xpath=(//*[contains(text(),'${var}')]/following::td)[1]    10
    \    ${text}    Get Text    xpath=(//*[contains(text(),'${var}')]/following::td)[1]
    \    Append To List    ${ListItem1}    ${text}
    Set Test Variable    ${ListItem1}

FetchScreen_Values_FromApp
    [Arguments]    ${index}
    Select Finance Center Frame
    ${ListValue}    Set Variable    @{Locating_List}[${index}]
    @{DictValues}    Get From Dictionary    ${sdf}    ${ListValue}
    @{ListItem2}    Create List
    : FOR    ${var}    IN    @{DictValues}
    \    Wait Until Element Is Visible    ${var}    10
    \    ${text}    Get Text    ${var}
    \    Append To List    ${ListItem2}    ${text}
    Set Test Variable    ${ListItem2}

Navigating to Exception Screen

Navigating till Snapshot B
    Sleep    3
    Wait Until Element Is Visible    //*[@id="trxdetails_link::1"]    5
    Click Button    //*[@id="trxdetails_link::1"]
    Sleep    3
    Sleep    3
    Wait Until Element Is Visible    //*[@value="More >|"]    5
    Click Button    //*[@value="More >|"]
    Wait Until Element Is Visible    Xpath=(//*[contains(text(),'Snapshot')])[1]    3
    Click Element    Xpath=(//*[contains(text(),'Snapshot')])[1]
    Sleep    3
    Wait Until Element Is Visible    //*[@name='_snapshotConfID']    3
    Click Element    //*[@name='_snapshotConfID']
    Sleep    3
    Wait Until Element Is Visible    //*[contains(text(),'BMO SnapShot B / Aperçu BMO B')]    3
    Click Element    //*[contains(text(),'BMO SnapShot B / Aperçu BMO B')]
    Wait Until Element Is Visible    //*[@value="Get Snapshots"]
    Click Element    //*[@value="Get Snapshots"]
    #Clicking correct date checkbox
    sleep    3
    Wait Until Element Is Visible    //*[@value="Take Snapshot"]
    Click Element    //*[@value="Take Snapshot"]
    sleep    5
    ${Boolean}    Run Keyword And Return Status    Alert Should Be Present
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/td[3]/input    5
    Click Element    //*[text()='${date}']/parent::tr/td[3]/input
    sleep    6
    Wait Until Element Is Visible    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input    3
    Click Element    //*[text()='${date}']/parent::tr/parent::tbody/tr[1]/td[3]/input
    #companre selected button
    sleep    3
    Wait Until Element Is Visible    //*[@value="Compare Selected"]
    Click Element    //*[@value="Compare Selected"]
    sleep    5

Navigate to Workflow Tab for Snapshot B
