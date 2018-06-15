*** Settings ***
Library           String
Library           OperatingSystem
Resource          ExcelDataSetup.txt
Library           ExcelLibrary

*** Keywords ***
Verify Header and Verify Row count
    #Opening the file
    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    ${x}=    Get Line Count    ${var}
    Log    ${x}
    Log    ${var}
    @{lines}=    Split to lines    ${var}
    : FOR    ${line}    IN    @{lines}
    \    VerifyHeader    ${line}

VerifyHeader
    [Arguments]    ${line}
    @{words} =    Split String    ${line}    ${SPACE}${SPACE}
    ${Y}=    Catenate    SEPARATOR=    @{words}[0]    @{words}[1]
    ${headervalue}=    Set Variable    HDRCSWDWIM_EXTRACTAPPLICATION_FEES
    log    ${headervalue}
    Run Keyword If    '${Y}'=='${headervalue}'    Log    pass
    Exit For Loop

Sample
    #Duplicate Rows Verification
    Comment    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    Comment    ${x}=    Get Line Count    ${var}
    Comment    Log    ${x}
    Comment    Log    ${var}
    Comment    @{lines}=    Split to lines    ${var}
    Comment    : FOR    ${line}    IN    @{lines}
    Comment    \    ${matches}=    Get Match Count    ${lines}    ${line}
    Comment    \    log    ${matches}
    Comment    \    Run Keyword If    '${matches}'=='1'    Log    pass
    Comment    ${l}    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    Comment    @{list}=    Strip String    ${l}    \\t${SPACE}
    Comment    Log List    @{list}
    Comment    Comment    List Should Not Contain Duplicates    @{list}    msg=None
    Comment    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    Comment    Log    ${var}
    Comment    @{lines}=    Split To Lines    ${var}
    Comment    :FOR    ${item}    IN    @{lines}
    Comment    \    Remove String Using Regexp    \${SPACE}\
    Comment    \    log    ${item}
    Comment    Comment    :FOR    ${item}    IN    @{lines}
    Comment    Comment    \    @{result}=    Split String    \\n
    Comment    Comment    log list    @{result}
    Comment    Comment    appender    @{result}    @{lines}
    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    log    ${var}
    @{words} =    Split String    ${var}    ${SPACE}
    log list    @{words}

appender
    [Arguments]    @{result}    @{lines}
    : FOR    ${item}    IN    @{result}
    \    Run Keyword If    ${item}!=${EMPTY}    Append To List    @lines

Duplicate Check
    ${var1}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    ${var}    Set Variable    ${var1}
    @{list}    Split String    ${var}    ${SPACE}
    log list    ${list}
    : FOR    ${var}    IN    @{list}
    \    Comment    Run Keyword If    '${var}'==''    Remove Values From List    ${list}    ${var}
    : FOR    ${var}    IN    @{list}
    \    Run Keyword And Ignore Error    List Should Not Contain Duplicates    ${list}
    \    log list    ${list}

BDY421232115641800
    200011816    1014079555769514986    APP_AR    0.00000    400.000001    0    0

Field Length Validation
    Log    @{list}[3]
    ${var2}    Get Line    @{list}[3]    1
    #Record Type Field Length
    log    ${var2}
    ${var3}    Get Substring    ${var2}    0    3
    LOG    ${var3}
    Run Keyword If    '${var3}'=='BDY'    log    1st field is Record Type
    ${Record Type}=    Get Length    ${var3}
    Run Keyword If    '${Record Type}'=='3'    Log    Record Length is correct
    #Borrower Tracking ID

Field Check
    ${var1}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    ${var}    Set Variable    ${var1}
    @{list}    Split String    ${var}    ${SPACE}
    : FOR    ${var}    IN    @{list}
    \    Remove Values From List    ${list}    ${EMPTY}
    Set Suite Variable    @{list}
    Field Length Validation

TrackingID and DealID presence

Positionvalidation
    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    Log    ${var}
    @{lines}=    Split to lines    ${var}
    ${listvariable}=    Set Variable    @{lines}
    log list    ${listvariable}
    ${new}=    Remove From List    ${listvariable}    1
    Log    ${new}
    @{list}    Split String To Characters    ${new}
    log list    ${list}
*** Settings ***
Library           String
Library           OperatingSystem
Resource          ExcelDataSetup.txt
Library           ExcelLibrary

*** Keywords ***
Verify Header and Verify Row count
    #Opening the file
    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    ${x}=    Get Line Count    ${var}
    Log    ${x}
    Log    ${var}
    @{lines}=    Split to lines    ${var}
    : FOR    ${line}    IN    @{lines}
    \    VerifyHeader    ${line}

VerifyHeader
    [Arguments]    ${line}
    @{words} =    Split String    ${line}    ${SPACE}${SPACE}
    ${Y}=    Catenate    SEPARATOR=    @{words}[0]    @{words}[1]
    ${headervalue}=    Set Variable    HDRCSWDWIM_EXTRACTAPPLICATION_FEES
    log    ${headervalue}
    Run Keyword If    '${Y}'=='${headervalue}'    Log    pass
    Exit For Loop

Sample
    #Duplicate Rows Verification
    Comment    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    Comment    ${x}=    Get Line Count    ${var}
    Comment    Log    ${x}
    Comment    Log    ${var}
    Comment    @{lines}=    Split to lines    ${var}
    Comment    : FOR    ${line}    IN    @{lines}
    Comment    \    ${matches}=    Get Match Count    ${lines}    ${line}
    Comment    \    log    ${matches}
    Comment    \    Run Keyword If    '${matches}'=='1'    Log    pass
    Comment    ${l}    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    Comment    @{list}=    Strip String    ${l}    \\t${SPACE}
    Comment    Log List    @{list}
    Comment    Comment    List Should Not Contain Duplicates    @{list}    msg=None
    Comment    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    Comment    Log    ${var}
    Comment    @{lines}=    Split To Lines    ${var}
    Comment    :FOR    ${item}    IN    @{lines}
    Comment    \    Remove String Using Regexp    \${SPACE}\
    Comment    \    log    ${item}
    Comment    Comment    :FOR    ${item}    IN    @{lines}
    Comment    Comment    \    @{result}=    Split String    \\n
    Comment    Comment    log list    @{result}
    Comment    Comment    appender    @{result}    @{lines}
    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\santy.txt
    log    ${var}
    @{words} =    Split String    ${var}    ${SPACE}
    log list    @{words}

appender
    [Arguments]    @{result}    @{lines}
    : FOR    ${item}    IN    @{result}
    \    Run Keyword If    ${item}!=${EMPTY}    Append To List    @lines

Duplicate Check
    ${var1}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    ${var}    Set Variable    ${var1}
    @{list}    Split String    ${var}    ${SPACE}
    log list    ${list}
    : FOR    ${var}    IN    @{list}
    \    Comment    Run Keyword If    '${var}'==''    Remove Values From List    ${list}    ${var}
    : FOR    ${var}    IN    @{list}
    \    Run Keyword And Ignore Error    List Should Not Contain Duplicates    ${list}
    \    log list    ${list}

BDY421232115641800
    200011816    1014079555769514986    APP_AR    0.00000    400.000001    0    0

Field Length Validation
    Log    @{list}[3]
    ${var2}    Get Line    @{list}[3]    1
    #Record Type Field Length
    log    ${var2}
    ${var3}    Get Substring    ${var2}    0    3
    LOG    ${var3}
    Run Keyword If    '${var3}'=='BDY'    log    1st field is Record Type
    ${Record Type}=    Get Length    ${var3}
    Run Keyword If    '${Record Type}'=='3'    Log    Record Length is correct
    #Borrower Tracking ID

Field Check
    ${var1}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    ${var}    Set Variable    ${var1}
    @{list}    Split String    ${var}    ${SPACE}
    : FOR    ${var}    IN    @{list}
    \    Remove Values From List    ${list}    ${EMPTY}
    Set Suite Variable    @{list}
    Field Length Validation

TrackingID and DealID presence

Positionvalidation
    ${var}=    Get File    C:\\Users\\skuma52\\Downloads\\Sample.txt
    Log    ${var}
    @{lines}=    Split to lines    ${var}
    ${listvariable}=    Set Variable    @{lines}
    log list    ${listvariable}
    ${new}=    Remove From List    ${listvariable}    1
    Log    ${new}
    @{list}    Split String To Characters    ${new}
    log list    ${list}
