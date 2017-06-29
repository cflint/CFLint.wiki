# Installing CFLint & Sublime Linter Plugin

## Maven
(Optional) if Apache Maven is not already installed:
1. Download Maven:
[https://maven.apache.org/download.cgi/apache-maven-3.3.3-bin.zip](https://maven.apache.org/download.cgi/apache-maven-3.3.3-bin.zip)
2. Zip Extract
in folder in Windows Path, e.g. ``D:\apache-maven-3.3.3\bin``
3. Testing in the command line: ``mvn -version``

## CFLint
1. Create folder CFLint, e.g. ``D:\Program Files\CFLint``
2. Change to this folder in the command line
3. Run: ``git clone https://github.com/cflint/CFLint.git``
4. Run: ``mvn clean install``
5. Now your CFLint folder should have a new target folder Windows Path: ``D:\Program Files\cflint\target\appassembler\bin``
6. Testing the command line: ``cflint –h``

## CFLint Plugin
[https://github.com/ckaznocha/SublimeLinter-contrib-CFLint](https://github.com/ckaznocha/SublimeLinter-contrib-CFLint)
1. Install package "SublimeLinter-contrib-CFLint" in Sublime via PackageControl / InstallPackage
2. In the file "D:\Program Files\cflint\target\appassembler\bin\cfclint.bat":
``set CMD_LINE_ARGS=%CMD_LINE_ARGS% -includeRule="MISSING_VAR"``
over line
``%JAVACMD% %JAVA_OPTS% -classpath %CLASSPATH% -Dapp.name="cflint" -Dapp.repo="%REPO%" -Dapp.home="%BASEDIR%" -Dbasedir="%BASEDIR%" com.cflint.main.CFLintMain %CMD_LINE_ARGS%``
3. Here, commas separate different include or exclude rules.

[Command lines Arguments](https://github.com/cflint/CFLint/wiki/How-Do-I-Use-This-Tool%3F)

[Names of the rules](https://github.com/cflint/CFLint/wiki/Rule-Groups)

Only enable this rule:
``set CMD_LINE_ARGS=%CMD_LINE_ARGS% -includeRule="ARG_HINT_MISSING"``

Enable all rules except for this:
``set CMD_LINE_ARGS=%CMD_LINE_ARGS% -excludeRule="ARG_HINT_MISSING"``

Output in Sublime:
Critical problems are displayed with red icons, warnings in orange. Also in a drop-down and in the status line