*** Note: deprecated page - this content moves into README with release of CFLint 1.2.0 and will be removed.
*** Please do NOT edit anymore, see @TheRealAgentK for any content changes    
  


  package com.cflint.plugins.core;

    import net.htmlparser.jericho.Element;
    import cfml.parsing.cfscript.script.CFFuncDeclStatement;
    import cfml.parsing.cfscript.script.CFFunctionParameter;
    import cfml.parsing.cfscript.script.CFScriptStatement;

    import com.cflint.BugList;
    import com.cflint.plugins.CFLintScannerAdapter;
    import com.cflint.plugins.Context;
    import com.cflint.tools.CFTool;

    public class ArgDefChecker extends CFLintScannerAdapter {

	@Override
	public void expression(final CFScriptStatement expression, final Context context, final BugList bugs) {
		if (expression instanceof CFFuncDeclStatement) {
			final CFFuncDeclStatement function = (CFFuncDeclStatement) expression;
			for (final CFFunctionParameter argument : function.getFormals()) {
				// handler.addArgument(param.getName());
				final String name = argument.getName();
				if (!argument.toString().contains("required") && !argument.toString().contains("=")) {
					function.getLine();
					function.getColumn();
					context.addMessage("ARG_DEFAULT_MISSING", name);
				}
			}
		}
	}

	@Override
	public void element(final Element element, final Context context, final BugList bugs) {
		if (element.getName().equals("cfargument")) {
			final String name = element.getAttributeValue("name");
			final boolean required = CFTool.toBoolean(element.getAttributeValue("required"));
			final String defaultExpr = element.getAttributeValue("default");
			if (!required && defaultExpr == null) {
				element.getSource().getRow(element.getBegin());
				element.getSource().getColumn(element.getBegin());
				context.addMessage("ARG_DEFAULT_MISSING", name);
			}
		}
	}

    }

Looking at the function `element`, the arguments are:
* element - the current CFML tag
* context - the current file being checked
* bugs - the appending object of violations

Where do I save my file?
`plugins\core\`