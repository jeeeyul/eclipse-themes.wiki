Eclipse 4 on Linux GTK looks terrible. Main reason is to **Huge widget size**. You can fix it by defining gtk 2.0 layout.

### Huge Toolbar Issue

#### Easy Fix

After installation of **Jeeeyul's Eclipse Themes**, You can find `Launch GTK 2.0 RC Wizard` from toolbar menu.
 
![Linux Menu](images/linux-fix-menu.png)

This menu will shows a wizard that will download GTK 2.0 Runtime Configuration and ask restart eclipse.


#### Slightly Harder Fix

Or paste below code into your terminal.
```bash
$ wget http://eclipse.jeeeyul.net/files/gtkrc-2.0 -O ~/.gtkrc-2.0
```

Then restart your eclipse.


#### Result

![GTK Compact](images/gtk-compact.png)


#### Undoing

What if you want to revert GTK configuration, Just remove `~/gtkrc-2.0` file.
```bash
$ rm ~/.gtkrc-2.0
```

### Feedback

I am not good at linux and GTK. If you have better example or explanation. Please update this document.
What if you defined better [.gtkrc-2.0](https://github.com/jeeeyul/jeeeyul.github.io/tree/master/files) then please make a pull request.