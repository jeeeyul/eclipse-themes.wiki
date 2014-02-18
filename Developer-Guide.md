## Warning
This plugin contains some API contract violations. The reasons are:
* Limited SWT CSS Support.
* High cohesiveness on SWT widgets and their look.
* Absent of officially published APIs

## Inspect Points
* [CSS Generation with Xtend](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/css/ChromeCSSGenerator.xtend)
* [Rewrite CSS](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/css/RewriteChormeCSS.java)
* [Tracing widget assignment on UI Model with E4 Event Broker](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/e4/WidgetTracker.java)
* [Installing E4 Model Addon](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/e4/ChromeProcessor.java)
* [Using xtend to define UI with high readability](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/preference/PartPage.xtend)
* [Custom CSS Property Handler](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/css/ChromeCSSPropertyHandler.java)
* [Defining Custom UI Element](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/e4/StyledTextElement.java) and [Providing Custom UI Element](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/e4/StyledTextElementProvider.java).

## How to Build

### Tools

You needs https://github.com/jeeeyul/pde-tools to generate some codes automaticall(for instance: SharedImages.java)