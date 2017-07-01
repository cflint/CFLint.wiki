1. [Install CFLint](https://github.com/cflint/CFLint/wiki/How-Do-I-Install-This-Tool%3F) or [download the all.jar](http://search.maven.org/#search%7Cga%7C1%7Ccflint)
2. Install Sublime package [SublimeText-CFML](https://github.com/jcberquist/sublimetext-cfml)
3. Install Sublime package [SublimeLinter](http://sublimelinter.readthedocs.io/en/latest/installation.html)
4. Install Sublime package [SublimeLinter-contrib-CFLint](https://github.com/ckaznocha/SublimeLinter-contrib-CFLint)
5. Take note of the path to the CFLint JAR (e.g. `C:\Program Files\CFLint\CFLint-1.1.0-all.jar`)
6. Open SublimeLinter user settings and under `user/paths` add the directory path in which the JAR is installed to the array for your operating system (e.g. `"windows": ["C:\\Program Files\\CFLint"]`)
7. Create a script file in the directory with the JAR.  
  [Windows] Name file `cflint.bat` and place the following text in it (using example location):  
  `java -jar "C:\Program Files\CFLint\CFLint-1.1.0-all.jar" %*`  
  [Unix] Name file `cflint` and place the following text in it (using example location):  
     `#!/bin/sh`  
     `java -jar /home/username/.cflint/CFLint-1.1.0-all.jar`