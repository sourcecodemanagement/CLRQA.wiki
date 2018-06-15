
*** Settings ***
Library           Collections
Library           C:/Python27/Lib/site-packages/ExcelLibrary/ExcelLibrary.py
Library           Dialogs
Library           BuiltIn
Library           Selenium2Library
Library           XML
Library           DateTime
Library           String

*** Variables ***
${testDataFilename}    ${EMPTY}
${Testdata_Sheet}    Testdata
${LocatorSetupFilename}    ${EMPTY}
${testDataFilename_ENG}    ${CURDIR}\\..\\..\\..\\data\\ComC\\ENG\\ENG_Testdata.xls    # Holds the English test data file path
${testDataFilename_FRE}    ${CURDIR}\\..\\..\\..\\data\\ComC\\FRE\\FRE_Testdata.xls    #Holds the French test data file path
${LocatorSetupFilename_ENG}    ${CURDIR}\\..\\..\\..\\data\\ComC\\ENG\\ENG_Locators_V2.0.xls    #Holds the English locator file path
${LocatorSetupFilename_FRE}    ${CURDIR}\\..\\..\\..\\data\\ComC\\FRE\\FRE_Locators_V2.0.xls    #Holds the French locator file path
${Testdata_Sheet2}    Testdata2
${XML download path}    ${CURDIR}\\..\\..\\..\\XML Downloads

*** Keywords ***
Strata_CreateScalarTestData
    [Arguments]    ${SuiteNM}    ${TestNM}
    SetupTestDataFile    ${testDataFilename_ENG}
    GetTestcaseData    ${SuiteNM}    ${TestNM}

Strate_GetSuiteNM
    @{SuiteName}    Split String    ${SUITE_NAME}    .
    ${ListLength}    Get Length    ${SuiteName}
    ${Index}    Evaluate    ${ListLength}-1
    Set Suite Variable    ${SuiteNM}    @{SuiteName}[${Index}]

SetupTestDataFile
    [Arguments]    ${filename}
    Open Excel    ${filename}    formatting_info=True
    Log    ${filename}

GetTestcaseData
    [Arguments]    ${sheetname}    ${testcasename}
    ${rcount}=    Get Row Count    ${sheetname}
    : FOR    ${row}    IN RANGE    1    ${rcount}
    \    ${stname}=    ExcelLibrary.Read Cell Data By Coordinates    ${sheetname}    0    ${row}
    \    Run Keyword If    '${stname}'=='${testcasename}'    CreateScalar    ${row}    ${sheetname}
    \    Run Keyword If    '${stname}'=='${testcasename}'    Exit For Loop

CreateScalar
    [Arguments]    ${RowNo}    ${SheetName}
    Log    row number is ${RowNo}
    ${ColCount}=    Get Column Count    ${SheetName}
    : FOR    ${Column}    IN RANGE    0    ${ColCount}
    \    ${ScalarName}=    Read Cell Data By Coordinates    ${SheetName}    ${Column}    0
    \    ${ScalarValue}=    Read Cell Data By Coordinates    ${SheetName}    ${Column}    ${RowNo}
    \    Set Suite Variable    ${${ScalarName}}    ${ScalarValue}

Setup
    # All the Web Elements are captured and stored in an excel file
    Set Suite Variable    ${ScreenshotCounter}    1
    Set Suite Variable    ${Delimiter_Tilde}    ~
    Comment    ${strLang}=    Get Selection From User    Select Language to execute    ENG    FRE
    Set Suite Variable    ${strLang}    ENG
    Run Keyword If    '${strLang}'=='ENG'    Set Locator and Testdata File to ENG
    Run Keyword If    '${strLang}'=='FRE'    Set Locator and Testdata File to FRE
    SetupTestDataFile    ${LocatorSetupFilename}
    @{Sheets}=    Get Sheet Names
    : FOR    ${Sheet}    IN    @{Sheets}
    \    GetTestcaseData    ${Sheet}    Element_Locators

Set Locator and Testdata File to ENG
    Set Suite Variable    ${LocatorSetupFilename}    ${LocatorSetupFilename_ENG}
    Set Suite Variable    ${testDataFilename}    ${testDataFilename_ENG}

Set Locator and Testdata File to FRE
    Set Suite Variable    ${LocatorSetupFilename}    ${LocatorSetupFilename_FRE}
    Set Suite Variable    ${testDataFilename}    ${testDataFilename_FRE}
