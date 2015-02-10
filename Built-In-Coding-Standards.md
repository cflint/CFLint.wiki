**MISSING_VAR**

    <cffunction name="function1">
      <cfset unsafeVar = 123>
    </cffunction>

_***Message:*** "Variable assigned without a scope. This puts in a large scope that is usually intended. Suggest using the 'var name' statement of explicit 'LOCAL.name' statement."_

***


**QUERYNEW_DATATYPE**

    <cfset var qry = QueryNew('SomeColum','VarChar')>

_***Message:*** QueryNew should specify the datatypes of the columns._

***


**ARG_VAR_CONFLICT**

    <cffunction name="function1">
      <cfargument name="arg1">
      <cfset var arg1 = 123>
    </cffunction>

_***Message***: "Variable is varr'd with the same name as one of the arguments. This is confusing or incorrect."_

***


**ARG_VAR_MIXED**

    <cffunction name="function1">
      <cfargument name="arg1">
      <cfset arg1 = 123>
      <cfset var y = arguments.arg1>
    </cffunction>

_***Message***: "Variable referenced both as an unscoped (local) and an argument. Code should consistently use one or the other."_

***


**code: ARG_DEFAULT_MISSING**

    <cffunction name="function1">
      <cfargument name="arg1" required="false" default="somestring"/>
    </cffunction>

_***Message:*** "Arguments that are not required should specify a default value (@default)"_

***


**code: OUTPUT_ATTR**

    <cffunction name="function1" output="false">
    ..
    </cffunction>

_***Message:***"Functions should specify @output='false'"_

***


**code: QUERYPARAM_REQ**

    <cfquery name=\"LOCAL.categories\">
       SELECT * FROM product_categories p
       WHERE p.id = #LOCAL.id#
    </cfquery>

_***Message:*** "Should use <cfqueryparam value="#LOCAL.id#"/>"_

***


**code: CFTAG_SHOULD_BE_LOWERCASE**

    <CFQUERY name=\"LOCAL.categories\">
       SELECT * FROM product_categories p
       WHERE p.id = #LOCAL.id#
    </CFQUERY>

_***Message:*** "Tag <CFQUERY> should be written in lowercase or camelCase for consistency in code."_

***
