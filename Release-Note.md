## v2.1.9 (beta)
### New Features
* [Theme Store](http://themes.jeeeyul.net) is Introduced!

### Enhanced Features
* You don't have to open new window or re-start eclipse to apply full effect anymore.

### Named Colors
There are several named colors that refers Eclipse Text Editor Preference:
* jtexteditor-background
* jtexteditor-foreground
* jtexteditor-selection-background
* jtexteditor-selection-foreground

Can be used as:
```css
Section StyleText {
   background: jtexteditor-background;
}
```

## v2.1.8
* See [All Fixed Issues](https://github.com/jeeeyul/eclipse-themes/issues?milestone=14&page=1&state=closed).
* When there is not enough space to show all tab items, each tab item will be truncated to show more items as many as possible, looks like:

![Truncate Tab Items](images/note-2.1.8/truncate.png)

* There are new settings for it:

![Truncate Tab Items](images/note-2.1.8/truncate-settings.png)

* Now Mnemonics in tab items are rendered properly. 
* Now importing user preset feature(.EPF) allows importing multiple files at once.
* Built-in presets are categorized.
* Mario's presets are added.
* Drag handle is rendered more properly when it is placed on toolbar that has complex gradient background.
* When customized ruler color setted for text editors, range indicator is looks much better now:

![Ugly Range](images/note-2.1.8/ugly-range.png)

![Pretty Range](images/note-2.1.8/pretty-range.png)

* Now easily can re-write hue of all colors, It's very convenience when you create new preset which based on other one.

![Re-write hue](images/note-2.1.8/rewrite-hue.png)

* GDI Leaks are eleminated.

## v2.1.7
* See [All Fixed Issues](https://github.com/jeeeyul/eclipse-themes/issues?milestone=12&page=1&state=closed).
* [#158](https://github.com/jeeeyul/eclipse-themes/issues/158) New theme chooser icon(![new icon](images/jtheme-icon.png)) on toolbar.
* [#159](https://github.com/jeeeyul/eclipse-themes/issues/159) Now [Edit Box](https://github.com/Nodeclipse/EditBox) plugin is supported. While [Edit Box](https://github.com/Nodeclipse/EditBox) is activated, Underline feature of `Jeeeyul's Eclipse Theme` will be automatically turned off temporarily.

![editbox](images/note-2.1.7/editbox.png)

* [#157](https://github.com/jeeeyul/eclipse-themes/issues/157) Now user can save current settings to existing user preset also not rather than creating new one.

![preset](images/note-2.1.7/preset.png)

* `Color Well` and `Gradient Editor` are visually improved.

![color-well](images/note-2.1.7/color-well.png)

## v2.1.6
* See [All Fixed Issues](https://github.com/jeeeyul/eclipse-themes/issues?milestone=11&page=1&state=closed).
* You can choose other themes from toolbar.
* Active preset or active theme is now marked as checked in toolbar menu.

![active preset](images/note-2.1.6/active-preset.png)

* The preset **Retro** was added. It's a balanced preset between classic eclipse (3.x) and new one.

![Retoro](images/note-2.1.6/retro.png)

* There are 3 more batch tasks in Gradient Editor.

![gradient batch task](images/note-2.1.6/gradient-batch-tasks.png)


* Automatic `Linux/GTK2 Runtime Configuration` Download wizard for Linux users.

![menu](images/note-2.1.6/linux-fix-menu.png)

![wizard](images/note-2.1.6/linux-fix-wizard.png)



## v2.1.5
* See [All Fixed Issues](https://github.com/jeeeyul/eclipse-themes/issues?milestone=10&page=1&state=closed).
* Linux user can see a link to [[Linux User Guide]] in `Part Stacks` > `Layout` settings page.
* Enelegant broken image border of trim stack on Linux was removed.
* High CPU Consument(#136) on OSX was removed.
* Now you can customize background color of Part Stack.

![Part Background](images/note-2.1.5/part-stack-background.png)

## v2.1.4

* See [All Fixed Issues](https://github.com/jeeeyul/eclipse-themes/issues?milestone=9&page=1&state=closed)
* Ruler color of Text editor can be customized with previewing now. It displays a link to [Eclipse Color Theme](http://eclipsecolorthemes.org) preference page link if installation detected.

![config ruler](images/note-2.1.4/ruler-config.png)

* A new preset **Cloud Space** was added.

![Cloud Space](images/note-2.1.4/cloud-space.png)

* Now customized OS themes will be detected by **Jeeeyul's Themes**. It means, part stack header in Linux GTK can be smaller. Read details in [[Linux User Guide]].

![GTK Compact](images/note-2.1.4/gtk-compact.png)


## v2.1.3
* [[User Guide]] link was added in contact menu
* [Bug 213](https://github.com/jeeeyul/eclipse-themes/issues/127) was fixed.

![fix 127](images/note-2.1.3/fix-127.png)

* Now you can import/export user preset.

![import](images/note-2.1.3/preset-export.png)

* Preset icon gets smaller.

![preset-menu](images/note-2.1.3/preset-menu.png)

* Now you can easily rewrite hue values of gradient. You can use this feature through context menu of Gradient Editor.

![rewrite hue](images/note-2.1.3/rewrite-hue.png)

## v2.1.2
* Hiding Tab Border doesn't hide hover and unselected tab item's border anymore.
* Empty Editor Area styles are applied properly now.
* Turning off underlines for text editors will not use unnecessary resources anymore.
* 3rd party preset provider can provide icons for preset.
* Now preset chooser shows tiny preview as an icon for presets that doesn't have icon.

![Preset Chooser](images/note-2.1.2/preset-chooser.png)

* Sash Configuration([#125](https://github.com/jeeeyul/eclipse-themes/issues/125)) is added.

![Sash Configuration](images/note-2.1.2/sash-config.png)

* Contact Menu in Toolbar was added.

![Contact](images/note-2.1.2/contact.png)

* Now Windows user can see beautiful anti-aliased corners without border!

![Windows](images/note-2.1.2/windows.png)

## v2.1.1
* `Show CSS` and `Show EPF` menu items are added.

![Show CSS](images/note-2.1.1/show-css.png)

## v2.1.0
* Eclipse Luna M6 is supported!
* What if you are using linux, You will love this update. Search Field is not ugly anymore, border lines are rendered more beautiful in GTK now.
* [121](https://github.com/jeeeyul/eclipse-themes/issues/121) is fixed.
* Lime, Ocean, Hello Kitty, Adwaita are back.

![GTK](images/note-2.1.0/gtk.png)


## v2.0.1
* There were huge GDI leaks in 2.0.0. I'm sorry.

## v2.0.0

I am very happy to announce wholly new version of **Jeeeyul's Eclipse Themes**. 2.0 is fully re-written to provide better experience.

* Now you can customize complex gradient colors easily.
* Chevron color can be customized.
* Close button line width and color can be customized.
* You can customize tab items for "Selected", "Unselected" and "Hovered" states.
* Various Layout Settings can be customized.
* Editor Stack(Part Stack that contains multiple editor stacks) and Empty Stack can be customized.
* Now you can access presets and settings through ![theme button](images/jtheme-icon.png) on toolbar quickly.
* **Jeeeyul's Eclipse Themes** now provides [extensions point](https://github.com/jeeeyul/eclipse-themes/wiki/Deploy-your-preset) and [CSS properties](https://github.com/jeeeyul/eclipse-themes/wiki/CSS) to third parties. So stylizing your RCP Product or creating themes that are based on **Jeeeyul's Eclipse Themes** is easy now.

And [new CTabFolderRenderer](https://github.com/jeeeyul/eclipse-themes/blob/master/net.jeeeyul.eclipse.themes/src/net/jeeeyul/eclipse/themes/rendering/JeeeyulsTabRenderer.xtend) is not sub class of `CTabRendering` anymore.