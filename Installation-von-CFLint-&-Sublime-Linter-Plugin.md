# Installation von CFLint & Sublime Linter Plugin

**Maven**
(Optional) falls Apache Maven noch nicht installiert ist:
Maven herunterladen:
https://maven.apache.org/download.cgi / apache-maven-3.3.3-bin.zip
Zip Entpacken
Bin Ordner im Windows Path aufnehmen, z.B. D:\apache-maven-3.3.3\bin
Testen in der Kommandozeile: mvn -version

**CFLint**
https://github.com/cflint/CFLint
Ordner CFLint anlegen, z.B. d:\Programme\CFLint
In diesen Ordner in der Kommandozeile wechseln
Ausführen: git clone https://github.com/cflint/CFLint.git
Ausführen: mvn clean install
Nun müsste in eurem CFLint Ordner ein neuer target Ordner entstanden sein
Bin Ordner im Windows Path aufnehmen: D:\Programme\cflint\target\appassembler\bin
Testen in der Kommandozeile: cflint –h

**CFLint Plugin**
https://github.com/ckaznocha/SublimeLinter-contrib-CFLint
In Sublime über Package Control / Install Package das Package „SublimeLinter-contrib-CFLint“ installieren
In der Datei „D:\Programme\cflint\target\appassembler\bin\cfclint.bat“ folgende Zeile einfügen:
set CMD_LINE_ARGS=%CMD_LINE_ARGS% -includeRule="MISSING_VAR"
über der Zeile
%JAVACMD% %JAVA_OPTS% -classpath %CLASSPATH% -Dapp.name="cflint" -Dapp.repo="%REPO%" -Dapp.home="%BASEDIR%" -Dbasedir="%BASEDIR%" com.cflint.main.CFLintMain %CMD_LINE_ARGS%
Hier können kommagetrennt diverse include oder exclude Rules eingegeben werden.

Kommandozeilen Argumente:
https://github.com/cflint/CFLint/wiki/How-Do-I-Use-This-Tool%3F

Namen der Regeln:
Diese Regeln sind leider nicht vernünftig dokumentiert, man kann die Namen aber direkt im Code herausfinden.
In diesem Ordner liegen alle Regeln:
https://github.com/cflint/CFLint/tree/master/src/main/java/com/cflint/plugins/core

So könnt ihr den Namen der Regel herausfinden:
Datei öffnen, z.B. Regel die prüft ob ein Argument ein Hint Attribut hat:
https://github.com/cflint/CFLint/blob/master/src/main/java/com/cflint/plugins/core/ArgHintChecker.java
Nach setMessageCode() suchen, in diesem Fall: .setMessageCode("ARG_HINT_MISSING")
Regel definieren:

Nur diese Regel aktivieren:
set CMD_LINE_ARGS=%CMD_LINE_ARGS% -includeRule="ARG_HINT_MISSING"

Alle Regeln bis auf diese aktivieren:
set CMD_LINE_ARGS=%CMD_LINE_ARGS% -excludeRule="ARG_HINT_MISSING"

Ausgabe in Sublime:
Kritische Probleme werden mit roten Icons angezeigt, Warnungen in orange
Auch in einem Dropdown und in der Statuszeile