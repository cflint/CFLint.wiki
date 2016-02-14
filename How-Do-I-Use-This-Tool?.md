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

    java -jar CFLint-0.6.1-all.jar -folder c:\source
### Switches Available

 -config              list of rules in config file  
 -configfile <arg>    specify the location of the config file  
 -e                   log parsing errors as bugs  
 -excludeRule <arg>   specify rules to exclude  
 -extensions <arg>    specify the extensions of the CF source files  
                      (default: .cfm,.cfc)  
 -file <arg>          file(s) to scan  
 -filterFile <arg>    filter file  
 -folder <arg>        folder(s) to scan  
 -h                   display this help  
 -help                display this help  
 -html                output in html format (default)  
 -htmlfile <arg>      specify the output html file (default:  
                      cflint-results.html)  
 -htmlstyle <arg>     default,plain  
 -includeRule <arg>   specify rules to include  
 -json                output in json format  
 -jsonfile <arg>      specify the output json file (default:  
                      cflint-results.json)  
 -logerror            log parsing errors as bugs  
 -q                   quiet  
 -quiet               quiet  
 -rules               list of all supported rules  
 -showprogress        show progress bar  
 -singlethread        show progress bar  
 -stdin <arg>         use stdin for file input (default: source.cfc)  
 -stdout              output to stdout only  
 -text                output in plain text  
 -textfile <arg>      specify the output text file (default:  
                      cflint-results.txt)  
 -ui                  show UI  
 -v                   verbose  
 -verbose             verbose  
 -version             show the version number  
 -xml                 output in xml format  
 -xmlfile <arg>       specify the output xml file (default:  
                      cflint-results.xml)  
 -xmlstyle <arg>      cflint,findbugs  