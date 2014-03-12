### Extending Theme
Please read [Extensions Point Description](https://github.com/jeeeyul/eclipse-themes/wiki/Deploy-your-preset) and [CSS Properties Documentation](https://github.com/jeeeyul/eclipse-themes/wiki/CSS) first.

### Build
To build **Jeeeyul's Eclipse Themes**, Some plugins needed:
* Xtend
* PDE-Tools


### How does it works?
`JThemeProcessor` installs E4 Addon `ActiveThemeTracker`
`ActiveThemeTracker` tracing active theme, and what if **Jeeeyul's Eclipse Theme** is activated then it will re-write css through `RewriteChromeTheme`.

`RewriteChromeTheme` uses Xtend template to generate css with Preference Store as a input.