## v1.7.7
* Dependency problems are removed. It's more easy to install now.
* You can choose colors from history.
* Some GDI leaks are gone.
* All my eclipse contributions are unified with one Eclipse Update Site now.
* Now Chrome Theme uses [SWTend](https://github.com/jeeeyul/swtend).

## v1.7.6
* Luna is supported!
* Bugs in [Close Tab Button](https://github.com/jeeeyul/eclipse-themes/pull/92) was fixed.

## v1.7.5
* [Close Tab Button](https://github.com/jeeeyul/eclipse-themes/pull/92)
* [Named Colors](https://github.com/jeeeyul/eclipse-themes/pull/101)
* [Text Editor Line supports for Pydev](https://github.com/jeeeyul/eclipse-themes/pull/104)

## v1.7.4
* Abnormal CPU Usage for OSX was fixed.

## v1.7.3
* Kepler RC is supported now.
* Got smaller size. Since xtend and xbase is accessible from eclipse repository, included libraries are gone.

## v1.7.2
* Kepler M3 is supported now.

## v1.7.1
* Text Editor Lining Feature is back!
It is now much more **faster** than before. However, Some plugins which animates Scroll bar such as [Crazy Outline](https://github.com/jeeeyul/pde-tools#crazy-outline) of [PDE-Tools](https://github.com/jeeeyul/pde-tools) will be slightly not smooth when you use lining feature.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/editor-line.png)

## v1.7
### General
* GDI leak was reduced.
* Chrome CSS Properties (chrome-*) are supported by CSS Spy for hackers.
* Can customize visibility of text in Perspective Switcher (default: false)
* Preview for drag handle is provided in "Toolbar" tab.
* Status bar configuration moved to "Others" tab.
* Now user can insert custom CSS content.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/release-note/1.7/custom-css.png)

* Preference pages are refactored to use space more efficient.
* Some leaks are removed from styling status bar.

### Juno SR1
* Even toolbar, window and status bar have difference background color, Trim Stack Border and Drag handle on them will be rendered with appropriate colors.
* Drag Handle and Frame of trim stack uses blended color with background. (If you changed background color, It requires opening new workbench window or restart to apply)
* Inelegant image stretching in drag handle on Linux was removed. (Tested on Debian)

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/release-note/1.7/debian.png)

* Perspective Spacer now have underline. 

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/release-note/1.7/perspective-spacer.png)

## v1.6.2
* Juno SR1 is supported.
* Ugly drag handler for perspective switcher was removed.
This initial support is emergency support. So it may not stable and beautiful as we want :(

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/release-note/1.6.2/sr1.png)

## v1.6.1
* Editor Lining feature was deprecated because of it's poor performance.
* Now user can save their own presets, and it will be shared in instances of workbench.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/user-preset.png)

## v1.6
* Better supports for Linux, It's testing on Debian GNOME(Clearlooks)
* Now you can turn off image border for trim stack.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/gtk-screenshot.png)

## v1.5.1
* You can adjust colors globally now.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/global-adjustment.png)

## v1.5
* You can stylize status bar now!
* Corner Radius of Part Stack can be customized.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/corner-radius.png)

## v1.4
* <strike>Text Editor can show line separator, see below picture.</strike> (deprecated at 1.6.1)
* Default font for MAC was changed to "Lucida Grande 12px"
* You can choose MRU Visibility.
* STS(Spring Tool suite) is supported now.
* "Ocean" preset was added.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/editor-line.png)

## v1.3
* "Ocean" preset was added.
* Improved Color Picker
* Can customize selected tab fill and it's padding.
* Choosing color can be done by pipette tool.
* Some pre-defined presets are provided.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/color-picker.png)

## v1.2
* CSS Generation strategy was accepted.
* Part title text can have shiny shadow.
* Part title text font can be customized.
* More beautiful close button.
* Small pixel bugs are gone.
* Part Outline color can be customized.
* Main Toolbar gradient can be customized.
* Can customize perspective switcher and window background color
* Choosing Color is more easy now.

![screenshot](https://raw.github.com/jeeeyul/eclipse-themes/master/net.jeeeyul.eclipse.themes.resource/customize-1.png)

## v1.1
* Now User can customize active part stack colors in Runtime
* Now User can customize sash width and part shadow.

## v.1.0
* Performance improved.
* xtend/xtext dependencies are gone.