## Huge Toolbar

Eclipse 4 on Linux GTK looks terrible. Main reason is to **Huge widget size**. You can fix it by defining gtk 2.0 layout.

### Easy Fix

After installation of **Jeeeyul's Eclipse Themes**, You can find `Launch GTK 2.0 RC Wizard` from toolbar menu.
 
![Linux Menu](images/linux-fix-menu.png)

This menu will shows a wizard that will download GTK 2.0 Runtime Configuration and ask restart eclipse.


### Slightly Harder Fix

Or paste below code into your terminal.
```bash
$ wget http://eclipse.jeeeyul.net/files/gtkrc-2.0 -O ~/.gtkrc-2.0
```

Then restart your eclipse.


### Result

![GTK Compact](images/gtk-compact.png)


### Undoing

What if you want to revert GTK configuration, Just remove `~/gtkrc-2.0` file.
```bash
$ rm ~/.gtkrc-2.0
```

### Feedback

I am not good at linux and GTK. If you have better example or explanation. Please update this document.
What if you defined better [.gtkrc-2.0](https://github.com/jeeeyul/jeeeyul.github.io/tree/master/files) then please make a pull request.

## Broken Toolbar

Recent GTK3 seems to have many problem with GTK2 compatibility, Eclipse and SWT.
One of problem is that toolbar will be broken with customized runtime configuration for GTK2 and persistence mechanism of Eclipse Workbench Model.

### Fix
Broken Toolbar can be fixed with avoiding workbench model cache.
```bash
$ ./eclipse -clearPersistedState
```

Or you can insert follow lines into your `eclipse.ini"
```ini
-clearPersistedState
true
```

### Ubuntu Menu Problem

However, What if you are using Ubuntu, You will notice that entire menu of eclipse is not working.

So you have to create script `start.sh` like this:
```bash
#!/bin/bash
export SWT_GTK3=0
export UBUNTU_MENUPROXY=0
./eclipse -showlocation -clearPersistedState
```
then make it executable:
```bash
$ chomd 700 start.sh
```
Then in Nautilus, Choose menu `Edit` > `Preference`. 
In Executable Text Files section in `Behavior` tab,
choose `Run executable text file...`

Now you can double click `start.sh` to execute eclipse.