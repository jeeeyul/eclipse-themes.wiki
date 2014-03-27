SWT is originated to be provide native experience and native look & feel.
Customizing all widgets conflict with fundamental philosophy of SWT.
**Jeeeyul's Eclipse Themes** only customizes Custom Widgets(Such as Canvas, CTabFolder, StyledText...)
Custom widgets are intended to be seems same no matter what native platform is.

What if native widgets are customized, There will be various side effects. For instance, consider some table based viewer. It displays dangerous items with red color, What if you change background of table to red, Then You can't see dangerous items anymore. And red color is dynamically applied through hard coded routine with intention of plugin author, You can't change it with CSS.

Similar problem occurs every places in Eclipse. (Such as Label Decorators.)

Personally I don't want to break design and intention of plugin authors because that I honor them.

So, I strongly recommend that do not customize inside world of each plugin.
It is almost close to **Disrespectful Hacking**.

Yes, I love dark IDE also likes you when I using sublime or Xcode. However, I don't think that everything should have to be black.

## Example
However, What if you still want to use black theme anyway, And you think that you can handle all side effect, Then You can easily create one through Preference Dialog.
**Jeeeyul's Eclipse Themes** provides full functionalities that are required to create dark themes.
Refer [Deploy Your Preset](Deploy-your-preset) And [[CSS]] document.

To make start quick, download below preset.

* [Black Theme.epf](files/Black Theme.epf)

This preset results seems like:

![Black Example](images/black-example.png)

You can import this preset through `Preference > General > Appearance > Jeeeyul's Themes > Preset`.
You can find <kbd>import...</kbd> button in there.

![import](images/preset-export.png)

You may need [Eclipse Color Theme](http://eclipsecolorthemes.org) to customize syntax color in text based editor easily.

## Alternative Solutions

There are several dark themes that provided by others:
* [Moonrise UI Theme](https://github.com/guari/eclipse-ui-theme)
* Eclipse Luna M6 ships `Dark Theme`.

> If you find other solutions, then please add it.