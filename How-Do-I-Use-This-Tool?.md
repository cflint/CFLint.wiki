<p><b>Basic Usage</b></p>
<p>
### Quick Start

    cflint -folder <somefolder> 
    open cflint-result.html in your browser
### Usage

    cflint -folder c:\source\cfmx
    cflint-ui
    cflint -help
### Stand-alone Jar

    java -jar CFLint-0.4-all.jar -folder c:\source
### Switches Available

    -includeRule              "specify rules to include (separated by commas)"
    -excludeRule              "specify rules to exclue (separated by commas)"
    -folder                   "folder(s) to scan"
    -filterFile               "filter file"
    -v                        "verbose output"
    -verbose                  same as -v
    -version                  "show version number"
    -ui                       "use UI"
    -showprogress             "show progress bar"
    -e                        "log parsing errors as bugs"
    -logerror                 same as -e
    -q                        "quiet output"
    -quiet                    same as -q
    -h                        "display help"
    -help                     same as -h
    -xml                      "output as xml"
    -xmlfile                  "specify the output xml file name (default: cflint-results.xml)"
    -html                     "output as html"
    -htmlfile                 "specify the output html file name (default: cflint-results.html)"
    -text                     "output as text"
    -textfile                 "specify the output txt file name (default: cflint-results.txt)"
    -extensions               "specify the extensions to be checked (default: 'cfm' and 'cfc')"
    -configfile               "specify the location of the config file (modify rules used)"