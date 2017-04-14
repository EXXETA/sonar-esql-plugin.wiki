Welcome to the sonar-esql-plugin wiki!

## Installation

Simply place the plugin-jar in the plugin directory of SonarQube. (<SonarQube install-directory>\extensions\plugins)

## Analyzing ESQL code
### Standalone using SonarQubeRunner
- Follow the instructions here: https://docs.sonarqube.org/display/SONARQUBE45/Installing+and+Configuring+SonarQube+Runner
- Start SonarQube runner as described here: https://docs.sonarqube.org/display/SONARQUBE45/Analyzing+with+SonarQube+Runner
### Using Jenkins and SonarQubeRunner
TBD

## Checks

* CommentRegularExpressionCheck
* ElseIfWithoutElseCheck
* FileNameCheck
* FunctionNameCheck
* IterateStatementCheck
* LineLengthCheck
* ModuleNameCheck
* NestedIfDepthCheck
* NonReservedKeywordCheck
* OneStatementPerLineCheck
* ParsingErrorCheck
* ProcedureNameCheck
* TooManyIterateOrLeaveInLoopCheck
* TooManyLinesInFileCheck
* UpperCaseKeywordCheck
* UseBrokerSchemaCheck
* VariableNameCheck
* PropagateToLabelCheck
* ConstantNameCheck