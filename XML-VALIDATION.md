*** Settings ***
Library           BuiltIn
Library           String
Library           ExcelLibrary
Library           Collections
Library           Selenium2Library
Resource          Atomic.txt
Library           DateTime
Resource          ../FACT/FACTv5_Components.txt
Library           OperatingSystem
Library           AutoItLibrary

*** Keywords ***
Click on My Tools->Feature->Integration->Message Administrator
    Select Navigation Frame
    Sleep    3
    Wait Until Element Is Visible    ${Tools_Arrow}
    Click Element    ${Tools_Arrow}
    Sleep    3
    Select Finance Center Frame
    Click Element    //*[@id="elMenu1"]//*[@title="Menu Item Feature Setup"][contains(text(),'Feature Setup')]
    sleep    2
    Click Element    //*[@id="elMenu1_3"]//*[@title="Menu Item Integrations Setup"][contains(text(),'Integrations Setup')]
    sleep    2
    Click Element    //*[@id="elMenu1_3_7"]//*[@title="Menu Item Message Administrator"][contains(text(),'Message Administrator')]

Filter Button after Intergration Admin
    Sleep    3
    Wait Until Element Is Visible    //*[@value='Filter']    5
    Click Element    //*[@value='Filter']
    Sleep    3

Close Browser and open Admin without req
    Close Browser
    Download PDF
    Login as Super Admin

Integration Source drop down
    Sleep    3
    Wait Until Element Is Visible    //*[@name='_source']    5
    Click Element    //*[@name='_source']
    Wait Until Element Is Visible    //*[contains(text(),'BMO_STRATA')]    5
    Click Element    //*[contains(text(),'BMO_STRATA')]

Start Date selection
    Sleep    3
    Wait Until Element Is Visible    //*[@id='calendar___start_date::0']    5
    Click Element    //*[@id='calendar___start_date::0']
    Calender

EnterDate_MessageAdmin
    #Getting current date
    ${Currentdate}    Get Current Date as String
    #Selecting Finance Frame and Enter Start date
    Runkeywords    Select Finance Center Frame
    ...    AND    Input Text    //*[@id="formatted::__start_date::0"]    ${Currentdate}

End Date selection
    Sleep    3
    Wait Until Element Is Visible    //*[@id="calendar___end_date::0"]    5
    Click Element    //*[@id="calendar___end_date::0"]
    Calender

Calender
    \ \ \ ${Currentdate} \ \ \    Get Current Date as String
    \ \ \ Runkeywords \ \ \    Select Finance Center Frame    AND \ \ \    Input Text    //*[@id="formatted::__start_date::0"]    ${Currentdate}

Download should be done
    [Documentation]    Verifies that the directory has only one folder and it is not a temp file.
    ...
    ...    Returns path to the file
    ${directory}
    ${files}    List Files In Directory    ${directory}
    Length Should Be    ${files}    1    Should be only one file in the download folder
    Should Not Match Regexp    ${files[0]}    (?i).*\\.tmp    Chrome is still downloading a file
    ${file}    Join Path    ${directory}    ${files[0]}
    Log    File was successfully downloaded to ${file}
    [Return]    ${file}

Download PDF
    # create unique folder
    ${now}    Get Time    epoch
    ${download directory}    Join Path    ${XML download path}    downloads_${now}
    Set Suite Variable    ${download directory}
    Create Directory    ${download directory}
    ${chrome options}=    Evaluate    sys.modules['selenium.webdriver'].ChromeOptions()    sys, selenium.webdriver
    # list of plugins to disable. disabling PDF Viewer is necessary so that PDFs are saved rather than displayed
    ${disabled}    Create List    Chrome PDF Viewer
    ${prefs}    Create Dictionary    download.default_directory=${download directory}    plugins.plugins_disabled=${disabled}
    Call Method    ${chrome options}    add_experimental_option    prefs    ${prefs}
    Create Webdriver    Chrome    chrome_options=${chrome options}
    Runkeywords    Goto    ${URL}
    ...    AND    Maximize Browser Window
    Wait Until Element Is Visible    ${Login_Page_UserName}    30s    Username field does not appear
    # wait for download to finish
    Comment    ${file}    Wait Until Keyword Succeeds    1 min    2 sec    Download should be done    ${download directory}

Scrolling and Clicking the XML
    Select Finance Center Frame
    #Downloading XML
    sleep    5s
    #Clicking Send Date
    Focus    //*[@id="integration_process"]//*[@id='sort_integration_process_integration_process.creation_date::0']
    Wait Until Element Is Visible    //*[@id="integration_process"]//*[@id='sort_integration_process_integration_process.creation_date::0']    30
    click element    //*[@id="integration_process"]//*[@id='sort_integration_process_integration_process.creation_date::0']
    sleep    2s
    Runkeywords    click element    //*[@id="integration_process"]//*[@id='sort_integration_process_integration_process.creation_date::0']
    ...    AND    sleep    3s
    #Clicking View Message
    Runkeyword if    "${Message_Type}"=="OutBound"    runkeywords    click element    //*[@id="integration_process::1"]//td[9]//a
    ...    AND    log    Downloaded OutBound XML file
    Runkeyword if    "${Message_Type}"!="OutBound"    runkeywords    click element    //*[@id="integration_process::1"]//td[10]//a
    ...    AND    log    Downloaded InBound XML file
    sleep    3

XML_Validation
    #Digit Validation
    ${XML_NoOfDigits_Validation}    Set Variable    ${XML_NoOfDigits_Validation}
    ${length}    get length    ${XML_NoOfDigits_Validation}
    #Verify the XML texts/Characters
    runkeyword if    "${length}"!="0"    Runkeywords    XML_Load_Tag_From_Excel    ${XML_NoOfDigits_Validation}
    ...    AND    XML_Verify_NoOfDigits    ${Dictionary}
    ...    AND    Keep In Dictionary    ${Dictionary}
    #Case Validation
    ${XML_NoOfDigits_Validation}    Set Variable    ${XML_Case_Validation}
    ${length}    get length    ${XML_NoOfDigits_Validation}
    #Verify the No of Characters
    runkeyword if    "${length}"!="0"    Runkeywords    XML_Load_Tag_From_Excel    ${XML_NoOfDigits_Validation}
    ...    AND    XML_Case_Validation    ${Dictionary}
    ...    AND    Keep In Dictionary    ${Dictionary}
    #Value Validation
    ${XML_NoOfDigits_Validation}    Set Variable    ${XML_Value_Validation}
    ${length}    get length    ${XML_NoOfDigits_Validation}
    #Verify the Case of XML text
    runkeyword if    "${length}"!="0"    Runkeywords    XML_Load_Tag_From_Excel    ${XML_NoOfDigits_Validation}
    ...    AND    XML_Value_Validation    ${Dictionary}
    ...    AND    Keep In Dictionary    ${Dictionary}
    #Decimal Validation
    ${XML_DecimalDigits_Validation}    Set Variable    ${XML_Decimal_Validation}
    ${length}    get length    ${XML_DecimalDigits_Validation}
    #Verify No of Decimals after .
    runkeyword if    "${length}"!="0"    Runkeywords    XML_Load_Tag_From_Excel    ${XML_NoOfDigits_Validation}
    ...    AND    XML_Decmial_Digit_Validation    ${Dictionary}
    ...    AND    Keep In Dictionary    ${Dictionary}
    #verify presence of tag
    ${XML_NoOfDigits_Validation}    Set Variable    ${XML Tag presence }
    runkeyword if    "${length}"!="0"    Runkeywords    XML_Load_Tag_From_Excel    ${XML_NoOfDigits_Validation}
    ...    AND    XML Tag presence    ${Dictionary}
    ...    AND    Keep In Dictionary    ${Dictionary}

XML_Load_Tag_From_Excel
    [Arguments]    ${XML_NoOfDigits_Validation}
    @{No_Values_Digit}    Split String    ${XML_NoOfDigits_Validation}    ;
    &{Dictionary}    Create Dictionary
    ${SizeofDigit}    Get Length    ${No_Values_Digit}
    : FOR    ${VAR}    IN    @{No_Values_Digit}
    \    @{temp_LIST}    Split String    ${VAR}    =
    \    Set To Dictionary    ${Dictionary}    @{temp_LIST}[0]=@{temp_LIST}[1]
    Set Suite Variable    ${Dictionary}
    Log Dictionary    ${Dictionary}

XML_Value_Validation
    [Arguments]    ${Dictionary}
    @{list}    Get Dictionary Keys    ${Dictionary}
    : FOR    ${var}    IN    @{list}
    \    ${variable}    Get Element Text    ${XML_values}    .//${var}
    \    ${value}    Evaluate    ${Dictionary}.get("${var}")
    \    ${variable}    Convert To String    ${variable}
    \    ${value}    Convert To String    ${value}
    \    log    ${variable}
    \    log    ${value}
    \    Should Match    ${variable}    ${value}

XML_Verify_NoOfDigits
    [Arguments]    ${Dictionary}
    @{list}    Get Dictionary Keys    ${Dictionary}
    : FOR    ${var}    IN    @{list}
    \    ${variable}    Get Element Text    ${XML_values}    .//${var}
    \    ${value}    Evaluate    ${Dictionary}.get("${var}")
    \    ${variable}    Get Length    ${variable}
    \    ${value}    Convert To Integer    ${value}
    \    Should Be Equal    ${variable}    ${value}

XML_Case_Validation
    [Arguments]    ${Dictionary}
    @{list}    Get Dictionary Keys    ${Dictionary}
    : FOR    ${var}    IN    @{list}
    \    ${variable}    Get Element Text    ${XML_values}    .//${var}
    \    ${value}    Evaluate    ${Dictionary}.get("${var}")

XML_Decmial_Digit_Validation
    @{list}    Get Dictionary Keys    ${Dictionary}
    : FOR    ${var}    IN    @{list}
    \    ${variable}    Get Element Text    ${XML_values}    .//${var}
    \    ${value}    Evaluate    ${Dictionary}.get("${var}")
    \    @{list}    Split String    ${value}    .
    \    @{list1}    Split String    ${variable}    .
    \    ${length}    get length    @{list}[1]
    \    ${length1}    get length    @{list1}[1]
    \    Should Be Equal    ${length}    ${length1}

XML_Load_Downloaded
    #Loading XML
    ${XML_values}    Parse Xml    ${download directory}\\docs.htm
    Set Suite Variable    ${XML_values}

XML Tag presence
    [Arguments]    ${Dictionary}
    @{list}    Get Dictionary Keys    ${Dictionary}
    : FOR    ${var}    IN    @{list}
    ${EMPTY}
    \    ${variable}    Should Not Exist    ${XML_values}    .//${var}
    ${EMPTY}
    ${EMPTY}
    ${EMPTY}
    ${EMPTY}
    ${EMPTY}
    ${EMPTY}
    ${EMPTY}
