* [[Linux Huge Toolbar Problem]]
* [[Linux Broken Toolbar Problem]]
* [[Linux Theme Store Problem]]

## Broken Toolbar

Recent GTK3 seems to have many problem with GTK2 compatibility, Eclipse and SWT.
One of problem is that toolbar will be broken with customized runtime configuration for GTK2 and persistence mechanism of Eclipse Workbench Model.

### Fix
Broken Toolbar can be fixed with avoiding workbench model cache.
```bash
$ ./eclipse -clearPersistedState
```

Or you can insert follow lines into your `eclipse.ini`
```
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

## Theme Store Problem
```
$ sudo apt-get install -y libwebkitgtk-1.0-0
```