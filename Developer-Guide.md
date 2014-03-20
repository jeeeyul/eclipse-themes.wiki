### Extending Theme
Please read [Extensions Point Description](https://github.com/jeeeyul/eclipse-themes/wiki/Deploy-your-preset) and [CSS Properties Documentation](https://github.com/jeeeyul/eclipse-themes/wiki/CSS) first.

### Build
To build **Jeeeyul's Eclipse Themes**, Some tools and dependency plugins are needed:

Tools:
* [Xtend](http://www.eclipse.org/xtend/) (2.5.3)
* [PDE-Tools](https://github.com/jeeeyul/pde-tools)

Dependencies:
* [SWTend](https://github.com/jeeeyul/swtend) (Xtend libraries for SWT, It provides abstraction of graphics and creating UI)


### How does it works?
1. [JThemeProcessor](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/internal/JThemeProcessor.java) installs E4 Addon [ActiveThemeTracker](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/internal/ActiveThemeTracker.java).

2. It traces active theme chaining, and what if **Jeeeyul's Eclipse Theme** is activated then it will re-write css through [RewriteCustomTheme](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/css/RewriteCustomTheme.java). 

3. It  uses [Xtend template](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/css/CustomThemeGenerator.xtend) to generate css with [JThemePreferenceStore](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/preference/JThemePreferenceStore.java) as a input. 

4. Generated CSS uses `set-tab-rednerer` as [JeeeyulTabRenderer](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/rendering/JeeeyulsTabRenderer.xtend) that renders part stacks.