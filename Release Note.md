## v2.1.9

* [See all fixed issues in this version](https://github.com/jeeeyul/eclipse-themes/issues?q=milestone%3A2.1.9+is%3Aclosed)

### Theme Store was introduced!

Theme store can be accessed by drop down menu.

![Theme Store Menu](images/note-2.1.9/store-menu.png)

You can easily browse shared themes visually, and instantly apply it to your eclipse.
You can also share your preset, favorite, leave some comment in real time.

![Theme Store](images/note-2.1.9/theme-store.png)

### Drag Feedback

[#179](https://github.com/jeeeyul/eclipse-themes/issues/179) Now you can customize drag feedback color.

![Drag Feedbac](images/note-2.1.9/drag-feedback.png)

### Close Button Alignment

[#148](https://github.com/jeeeyul/eclipse-themes/issues/148) Now you can set close button position as text baseline.

![close-button](images/note-2.1.9/close-button.png)

### Busy Part

[#178](https://github.com/jeeeyul/eclipse-themes/issues/178) Now the title of busy parts will be shown as italic.

![Busy Part](images/note-2.1.9/busy.png)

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

### Other Enhancements
* You don't have to open new window or re-start eclipse to apply full effect anymore.
* [#177](https://github.com/jeeeyul/eclipse-themes/issues/177) Linux user should not have to see broken(half clipped) toolbar anymore.
 * Now you can customize color of the status bar and perspective switcher.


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

- - -
See [[Old Release Note]] also.