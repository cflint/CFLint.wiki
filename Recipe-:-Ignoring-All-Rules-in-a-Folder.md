*** Note: deprecated page - this content moves into README with release of CFLint 1.2.0 and will be removed.   
*** Please do NOT edit anymore, see @TheRealAgentK for any content changes


Create a file in the folder called .cflintrc

the includes field is ignored if it is an empty list, so simply add a single item to it for which nothing matches

<pre>
  {
    "code" : "NOTHING"
   }
</pre>

or simply 
<pre>
{}
</pre>

So the following will ignore all rules in the current folder and below.

<pre>
{
  "output" : [ ],
  "rule" : [ ],
  "excludes" : [ ],
  "includes" : [ {}],
  "inheritParent" : false,
  "inheritPlugins" : true
}
</pre>

simplified using the default values of a .cflintrc file:

<pre>
{
  "includes" : [ {}],
  "inheritParent" : false
}
</pre>

