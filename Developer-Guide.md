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

### Signing

1. You need your own Key Store to sign build result.
```bash
$ keytool -keystore keystore -genkey -alias YOUR_KEY_NAME
```
2. Follow keytool's instruction, it's easy. If done, you can see file "keystore" is generated.
3. Replace "keystore" file in build project(net.jeeeyul.eclipse.themes.build) with yours. 
4. Create "keystore.properties" on build project, insert content likes:
```properties
sign-alias=YOUR_KEY_NAME
storepass=YOUR_KEY_STORE_PASSWORD
keypass=YOUR_KEY_PASSWORD
```
5. Right click "release-build.launch" in build project, then select "Debug as / release-build"
6. P2 repository will be created on "build-project/build/repo"