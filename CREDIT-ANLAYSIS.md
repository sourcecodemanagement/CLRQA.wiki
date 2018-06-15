*** Settings ***
Library           Selenium2Library
Library           AutoItLibrary
Resource          Atomic.txt
Library           String
Library           BuiltIn
Library           Collections
Library           DateTime
Library           ExcelLibrary

*** Keywords ***
Edit Button from Analysis Tab
    sleep    2
    Wait Until Element Is Visible    //*[@id="Edit_edit::0"]    2
    Click Element    //*[@id="Edit_edit::0"]

Verifying Fields are editable
    : FOR    ${var}    IN RANGE    1    10
    \    sleep    2
    \    Selenium2Library.Mouse Down    xpath=(//*[@class="ui-resizable-handle ui-resizable-e"])[${var}]
    \    sleep    1
    \    Mouse Click Drag    LEFT    1    1    1    1
    \    ...    -1
    sleep    2
    : FOR    ${x}    IN RANGE    1    10
    \    sleep    2
    \    Input Text    xpath=(//*[@contenteditable="true"])[${x}]    Text

Guarantor Options in Analysis
    Sleep    2
    #Edit button
    Click Element    //*[@value="Edit"]
    #Selecting Check box
    Wait Until Element Is Visible    //*[@name="finance_request.guar_sub_flag_b_checkbox"]    2
    Click Element    //*[@name="finance_request.guar_sub_flag_b_checkbox"]
    #Verifying guarantor field
    Wait Until Element Is Visible    //*[@name="finance_request.guar_code_b"]    2
    Click Element    //*[@name="finance_request.guar_code_b"]
    sleep    2
    Click Element    //*[contains(text(),'CLR COMPANY 069')]
    ${Guarantor}=    Get Text    //*[contains(text(),'CLR COMPANY 069')]
    Run Keyword If    '${Guarantor}'=='CLR COMPANY 069'    Positve log
    #Verifying Guarantor waning message
    Guarantor warning
    Comment    Saving Guarantor value

Positve log
    log    pass

Guarantor warning
    Wait Until Element Is Visible    //*[@name="finance_request.guar_code_b"]
    Click Element    //*[@name="finance_request.guar_code_b"]
    sleep    2
    Click Element    //*[contains(text(),'--Select Option--')]
    Wait Until Element Is Visible    //*[@id="Save_save::0"]
    Click Element    //*[@id="Save_save::0"]
    sleep    2
    Page Should Contain    Guarantor must be selected when the Guarantor Substitution applies. Please amend

Scroll Down To Element
    [Documentation]    Function to Scroll to element, allowing selenium to select/click it. Don't add 'xpath=' when suppling input
    ${XPath_Element}=    Set Variable    //*[@name="finance_request.guar_code_b"]
    ${QuoteSafeXPath}    Replace String    ${XPath_Element}    "    '
    Execute Javascript    var elem = document.evaluate("${QuoteSafeXPath}", document, null, XPathResult.FIRST_ORDERED_NODE_TYPE, null).singleNodeValue;    var rect = elem.getBoundingClientRect();    window.scrollTo(0, rect.top);

Saving Guarantor value
    Comment    Search Request No
    Comment    Navigate to Analysis Tab
    Comment    Execute Javascript    window.scrollTo(0,500)
    Comment    Execute Javascript    window.scrollTo(0,2000)
    Comment    Search Request No
    Comment    sleep    2
    Comment    Send    {ENTER}
    Comment    Comment    Click Element    xpath=(//*[@alt="Expand"])[1]
    sleep    3
    Comment    Execute Javascript    window.scrollTo(500,500)
    Comment    Scroll Down To Element
    Comment    Mouse Wheel    DOWN    3
    sleep    2
    Wait Until Element Is Visible    xpath=//*[@name="finance_request.guar_code_b"]    2
    Click Element    xpath=//*[@name="finance_request.guar_code_b"]
    sleep    2
    Click Element    //*[contains(text(),'CLR COMPANY 069')]
    Wait Until Element Is Visible    //*[@id="Save_save::0"]
    Click Element    //*[@id="Save_save::0"]

Login again using Credit Writer
    Comment    Click Element    //*[@id="cs_logout"]
    Comment    sleep    2
    Close Browser
    sleep    2
    #Loading Test Data
    Runkeywords    Strate_GetSuiteNM
    ...    AND    Strata_CreateScalarTestData    ${SuiteNM}    ${TEST_NAME}
    #Launch Application and Login with Normal User
    Runkeywords    Launch Application
    ...    AND    Sleep    3
    ...    AND    Login as CAM
    Search Request No
    Navigate to Analysis Tab
    Sleep    2
    #Edit button
    Click Element    //*[@value="Edit"]
    #Selecting Check box
    Wait Until Element Is Visible    //*[@name="finance_request.guar_sub_flag_b_checkbox"]    2
    Click Element    //*[@name="finance_request.guar_sub_flag_b_checkbox"]
    Click Element    //*[contains(text(),'CLR COMPANY 069')]
    Wait Until Element Is Visible    //*[@name="finance_request.risk_rating_to_used"]    2
    Click Element    //*[@name="finance_request.risk_rating_to_used"]
    Wait Until Element Is Visible    //*[contains(text(),'Currently Approved')]    2
    Click Element    //*[contains(text(),'Currently Approved')]
    Wait Until Element Is Visible    //*[@id="Save_save::0"]
    Click Element    //*[@id="Save_save::0"]

Options Unavailabiliy Check in Analysis Tab
    Sleep    2
    #Edit button
    Click Element    //*[@value="Edit"]
    #Saving values
    #Verifying Absence of Lender Recommendation \ field
    Page Should Not Contain    Lender Recommendation
    Sleep    2
    Page Should Not Contain    Analysis Name field
    Sleep    2
    Page Should Not Contain    Sources and Uses of Funds in Deal Justification portlet
    Sleep    2
    Page Should Not Contain    Source of Repayment field in Deal Justification portlet
    Sleep    2
    Page Should Not Contain    Covenant Summary portlet

Scrolling to Guarantor using Javascript
    [Arguments]    ${aligntotop}=true    ${locator}=//*[@name="finance_request.guar_code_b"]
    ${custom message}    run keyword and return status    should not be empty    pass
    run keyword if    ${custom message}    wait until page contains element    ${locator}    30    pass
    ...    ELSE    wait until page contains element    ${locator}    30
    scroll into view    ${locator}    ${aligntotop}

scroll into view
    [Arguments]    ${locator}    ${aligntotop}=true
    ${aligntotop}    set variable if    '${aligntotop}'=='True'    true    '${aligntotop}'=='False'    false    ${aligntotop}
    ${minute}    ${second}    get time    minute,second    NOW
    ${temp_id}    set variable    sivid_${minute}${second}
    ${locatorid}    set variable    //*[@name="finance_request.guar_code_b"]
    ${locator uses id}    evaluate    '${locatorid}'!='None'
    ${temp_id}    set variable if    ${locator uses id}    ${locatorid}    ${temp_id}
    wait until page contains element    ${locator}    60
    sleep    1
    assign id to element    ${locator}    ${temp_id}
    execute javascript    window.document.getElementById('${temp_id}').scrollIntoView(${aligntotop})
