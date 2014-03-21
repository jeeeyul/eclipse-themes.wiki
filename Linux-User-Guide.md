Eclipse 4 on GTK looks terrible. Main reason is to big widget size. You can fix it by defining gtk 2.0 layout.

Or just paste below code into your terminal.
```bash
$ wget http://eclipse.jeeeyul.net/files/gtkrc-2.0 -O ~/.gtkrc-2.0
```
Then restart eclipse, And you will see eclipse looks like below:
It does not affects GTK3 Applications.

![GTK Compact](images/gtk-compact.png)

I am not good at linux and GTK. If you have better example or explanation. Please update this document.