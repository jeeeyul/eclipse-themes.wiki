### Extending Theme
Please read [Extensions Point Description](https://github.com/jeeeyul/eclipse-themes/wiki/Deploy-your-preset) and [CSS Properties Documentation](https://github.com/jeeeyul/eclipse-themes/wiki/CSS) first.

### Build
To build **Jeeeyul's Eclipse Themes**, Some plugins needed:
* Xtend
* PDE-Tools


### How does it works?
[JThemeProcessor](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/internal/JThemeProcessor.java) installs E4 Addon [ActiveThemeTracker](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/internal/ActiveThemeTracker.java)
`ActiveThemeTracker` tracing active theme, and what if **Jeeeyul's Eclipse Theme** is activated then it will re-write css through `RewriteChromeTheme`. `RewriteChromeTheme` uses Xtend template to generate css with JThemePreferenceStore as a input. Generated CSS uses set-tab-rednerer as JeeeyulTabRenderer that renders part stacks.