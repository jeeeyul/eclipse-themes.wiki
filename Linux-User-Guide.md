Eclipse 4 on Linux GTK looks terrible. Main reason is to **Huge widget size**. You can fix it by defining gtk 2.0 layout.

Or just paste below code into your terminal.
```bash
$ wget http://eclipse.jeeeyul.net/files/gtkrc-2.0 -O ~/.gtkrc-2.0
```
Then restart eclipse, and reset **Jeeeyul's Themes Settings** or choose other preset then you will see eclipse looks like below:

![GTK Compact](images/gtk-compact.png)

I am not good at linux and GTK. If you have better example or explanation. Please update this document.
What if you defined better [.gtkrc-2.0](https://github.com/jeeeyul/jeeeyul.github.io/tree/master/files) then please make a pull request.