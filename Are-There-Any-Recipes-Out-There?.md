*** Note: deprecated page - this content moves into README with release of CFLint 1.2.0 and will be removed.   
*** Please do NOT edit anymore, see @TheRealAgentK for any content changes


<p><h2>Recipes</h2></p>
<ol>
<li><h4>Filtering out specific message codes in specific folders</h4></li>
<p>
To filter out the GLOBAL_VAR messages in the 'some\package\location\' folder, add the following to cflintexclude.json</p>
<b>Windows</b>
<pre>
<code>
[
<i>other exclude rules...</i>,
<b>{"file":".*some\\\\package\\\\location\\\\.*","code":"GLOBAL_VAR"}</b>
]
</code>
</pre>
<p style="font-size:80%"> Note: The back slashes must be escaped twice, once for JSON, once for regular expressions</p>

<b>*NIX</b>
<pre>
<code>
[
<i>other exclude rules...</i>,
<b>{"file":".*some/package/location/.*","code":"GLOBAL_VAR"}</b>
]
</code>
</pre>

</ol>

___

### Jenkins Recipes

Coming Soon...