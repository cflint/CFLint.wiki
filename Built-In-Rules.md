* ArgDefChecker
* ArgVarChecker
* **CFQueryChecker** _message: "Don't use <cfquery> in .cfm files. Database should not be coupled with view"_
* **CFSwitchDefaultChecker**
_message: "Not having a Default statement defined for a switch could pose potential issues"_

* **CFTagLowercaseChecker** _message: "Tag <" + cfTag + "> should be written in lowercase or camelCase for consistency in code."_
* **CFTagUppercaseChecker** _message: "Tag <" + cfTag + "> should be written in uppercase or camelCase for consistency in code."_
* CFXTagChecker
* **FunctionLengthChecker** _message: "Function is ' + total + ' lines. Should be less than ' + LENGTH_THRESHOLD + ' lines."_
* GlobalVarChecker
* NestedCFOutput
* OutputParamMissing
* QueryParamChecker
* ScriptTagChecker
* SelectStarChecker
* TypedQueryNew
* VarScoper