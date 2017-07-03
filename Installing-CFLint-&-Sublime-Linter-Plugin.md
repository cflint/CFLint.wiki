## Installation and setup
1. [Install CFLint](https://github.com/cflint/CFLint/wiki/How-Do-I-Install-This-Tool%3F) or [download the latest all.jar](http://search.maven.org/#search%7Cga%7C1%7Ccflint)
2. Install Sublime package [SublimeText-CFML](https://github.com/jcberquist/sublimetext-cfml)
3. Install Sublime package [SublimeLinter](http://sublimelinter.readthedocs.io/en/latest/installation.html)
4. Install Sublime package [SublimeLinter-contrib-CFLint](https://github.com/ckaznocha/SublimeLinter-contrib-CFLint)
5. Create a script file as described below replacing the example JAR path with your actual path:  
  [Windows] Name file `cflint.bat` and place the following text in it:  
  `java -jar "C:\Program Files\CFLint\CFLint-1.1.0-all.jar" %*`  
  [Unix] Name file `cflint` and place the following text in it:  
    `#!/bin/sh`  
    `java -jar /home/username/.cflint/CFLint-1.1.0-all.jar`
6. Open SublimeLinter user settings and under `user/paths` add the directory path in which the above script is located to the array for your operating system (e.g. `"windows": ["C:\\Program Files\\CFLint"]`)

## Rule criteria
The **SublimeLinter-contrib-CFLint** package includes a `cflintrc.xml` that can be modified for custom rule criteria. More about that file can be found at [Include Exclude Rules Using External XML File](https://github.com/cflint/CFLint/wiki/Include-Exclude-Rules-Using-External-XML-File). A list of rules can be found at [Rule Groups](https://github.com/cflint/CFLint/wiki/Rule-Groups).  

**SublimeLinter**'s default functionality will be to look for that file in the directory of the file being linted, and all parent directories up to the root using the first one it encounters. If you would like to have a fallback config file, you must edit the `linter.py` file included with the **SublimeLinter-contrib-CFLint** package -- see [Packages documentation](http://docs.sublimetext.info/en/latest/extensibility/packages.html) if you need help with this. You may add additional tuples with auxiliary directories to the `config_file` attribute (e.g. `config_file = ('-configfile', 'cflintrc.xml', '~\\AppData\\Roaming\\Sublime Text 3\\Packages\\SublimeLinter-contrib-CFLint')`).

## Additional options
You can include additional [command-line options](https://github.com/cflint/CFLint/wiki/How-Do-I-Use-This-Tool%3F#command-line-options) in the SublimeLinter user settings under `user/linters/cflint/args`.

## See also
* [Sublime Text 3 Documentation](http://www.sublimetext.com/docs/3/)
* [SublimeLinter 3 Documentation](http://www.sublimelinter.com/en/latest/)