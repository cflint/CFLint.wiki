![CFLint](https://github.com/cflint/CFLint/raw/master/src/main/resources/CFLint-logo.jpg)


***


A static code analysis tool for ColdFusion (in the spirit of FindBugs and Lint)

**Can you use it today? Functional? Yes**
**Mature, flawless? No, you can help:**
* **Report an [issue](https://github.com/ryaneberly/CFLint/issues/new)**
* **Join the mailing list on Nabble [CFLint](http://cflint.2337369.n4.nabble.com/)**

To build, it is recommended you read the [build-instructions](https://github.com/cflint/CFLint/blob/master/build-instructions.md).

See the [Jenkins/Hudson](http://jenkins-ci.org/) plugin here.

Someone has created a [SublimeLinter](http://www.sublimelinter.com/)plugin [here](https://github.com/ckaznocha/SublimeLinter-contrib-CFLint).

Ray Camden created a [CFBuilder](http://www.adobe.com/products/coldfusion-builder.html)plugin [here](https://github.com/cfjedimaster/CFLint-Extension)and blogs about CFLint [here](http://www.raymondcamden.com/2014/7/31/Linting-your-ColdFusion-code#more).

## Quick Start



    cflint --folder <somefolder> 
    open cflint-result.html in your browser
## Usage



    cflint --folder c:\source\cfmx
    cflint-ui
    cflint --help