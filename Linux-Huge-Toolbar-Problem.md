Eclipse 4 on Linux GTK can look terrible. Main reason is to **Huge widget size**. The solution below depends on the GTK version you are using. Eclipse Mars uses [GTK 3](#gtk-3) by default when installed in your system, previous versions use [GTK 2](#gtk-2-asy-fix). Also if you are using Linux Mint, you will see horrible background of Toolbars.

## GTK 2 - Easy Fix

You can fix it by defining gtk 2.0 layout.

After installation of **Jeeeyul's Eclipse Themes**, You can find `Launch GTK 2.0 RC Wizard` from toolbar menu.
 
![Linux Menu](images/linux-fix-menu.png)

This menu will shows a wizard that will download GTK 2.0 Runtime Configuration and ask restart eclipse. Then choose a preset that you want to re-compute minimum tab height.

### Result

![GTK Compact](images/gtk-compact.png)

### Undoing

What if you want to revert GTK configuration, Just remove `~/gtkrc-2.0` file.
```bash
$ rm ~/.gtkrc-2.0
```
## GTK 3
You'll need to add the bit below to your GTK3 theme files. They can usually be found under `/usr/share/themes` or `~/.themes`. The actual file depends on your theme, but most of them have a `gtk-3.0/gtk-widgets.css`.

The [minimum Tab height is calculated](https://github.com/jeeeyul/swtend/blob/6b1c2e56a98be4ecdcb8c358f44aeefac7b83f07/net.jeeeyul.swtend/src/net/jeeeyul/swtend/SWTExtensions.java#L1300) based on this SWT component, so you can tweak it's CSS selector below to adjust it. For most of the themes just removing the padding should do the trick:
```
GtkToolbar#swt-toolbar-flat {
    padding: 0px;
}
```
## Feedback

I am not good at linux and GTK. If you have better example or explanation. Please update this document.
What if you defined better [.gtkrc-2.0](https://github.com/jeeeyul/jeeeyul.github.io/tree/master/files) then please make a pull request.