This documents provides description of css properties that are provided by **Jeeeyul's eclipse themes**. 
You may need to read [CSS/SWT Mapping](https://wiki.eclipse.org/E4/CSS/SWT_Mapping) document first.

All API Contracts in this document are valid at version 2.x.x.

### CTabFolder Layout
At first of all, to use `JeeeyulTabRenderer`, you have to specify `swt-tab-renderer`:
```css
.MPartStack {
  swt-tab-renderer:
    url('bundleclass://net.jeeeyul.eclipse.themes/net.jeeeyul.eclipse.themes.rendering.JeeeyulsTabRenderer');
}
```
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  
  <tbody>
    <tr>
      <td>swt-tab-height</td>
      <td>Pixel</td>
      <td>Height of tab header</td>
      <td>22px</td>
    </tr>
    <tr>
      <td>jtab-border-radius</td>
      <td>Pixel</td>
      <td>Radius for border of Tab and Tab Items</td>
      <td>4px</td>
    </tr>
    <tr>
      <td>jtab-spacing</td>
      <td>Pixel</td>
      <td>Gap between each tab items</td>
      <td>2px</td>
    </tr>
    <tr>
      <td>jtab-item-padding</td>
      <td><a href="#wiki-bounds">Bounds</a></td>
      <td>Padding for inside area of Tab Item</td>
      <td>0px 5px 0px 5px</td>
    </tr>  
    <tr>
      <td>jtab-padding</td>
      <td><a href="#wiki-bounds">Bounds</a></td>
      <td>Padding for tab body content</td>
      <td>2px 2px 2px 2px</td>
    </tr>  
    <tr>
      <td>jtab-margin</td>
      <td><a href="#wiki-bounds">Bounds</a></td>
      <td>Margin for the tab body</td>
      <td>0px 4px 4px 4px</td>
    </tr>  
    <tr>
      <td>jtab-shadow-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for the shadow of tab body</td>
      <td>gray</td>
    </tr>  
    <tr>
      <td>jtab-shadow-position</td>
      <td><a href="#wiki-point">Point</a></td>
      <td>Shadow offset for shadow of the tab body</td>
      <td>2px 2px</td>
    </tr>  
    <tr>
      <td>jtab-shadow-radius</td>
      <td>Pixel</td>
      <td>Radius for the shadow of tab body</td>
      <td>4px</td>
    </tr>  

  </tbody>
</table>

### Tab Header & Tab Body
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  
  <tbody>
    <tr>
      <td>jtab-header-background</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for the background of tab header</td>
      <td>red yellow #fff 50% 100%</td>
    </tr>  
    <tr>
      <td>jtab-border-color</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for the border of tab body</td>
      <td>blue red 100%</td>
    </tr> 
    <tr>
      <td>background</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for the content wrapping area of tab body</td>
      <td>white</td>
    </tr>
    <tr>
      <td>jtab-truncate-tab-items</td>
      <td>Boolean</td>
      <td>Truncates Tab Items to show more Tab Items.</td>
      <td>true</td>
    </tr>
    <tr>
      <td>jtab-use-ellipses</td>
      <td>Boolean</td>
      <td>Whether shows ellipses for truncated tab item text</td>
      <td>true</td>
    </tr>
    <tr>
      <td>jtab-minimum-characters</td>
      <td>Int (1 ~ 4)</td>
      <td>Minimum character count to truncate.</td>
      <td>true</td>
    </tr>
  </tbody>
</table>

Limitations:
* `jtab-margin` ignores top margin due to CTabFolder implementation.
* `jtab-item-padding` ignores top and bottom margin due to `swt-tab-height`.

### Selected Tab Item
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  
  <tbody>
    <tr>
      <td>jtab-selected-tab-background</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for selected tab item</td>
      <td>blue orange white 20% 100%</td>
    </tr>
    <tr>
      <td>jtab-selected-border-color</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for the border of selected tab item</td>
      <td>#000 #999 100%</td>
    </tr>
    <tr>
      <td>jtab-selected-text-shadow-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for the shadow of selected tab item text</td>
      <td>white</td>
    </tr>
    <tr>
      <td>jtab-selected-text-shadow-position</td>
      <td><a href="#wiki-point">Point</a></td>
      <td>Offset for the shadow of selected tab item text</td>
      <td>1px 1px</td>
    </tr>
  </tbody>
</table>

#### sets text color of selected tab item
```css
.MPartStack > CTabItem:selected {
	color : black;
}
```
Limitations:
* `jtab-selected-tab-background` could not be "none".

### Unselected Tab Item
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  
  <tbody>
    <tr>
      <td>jtab-unselected-tabs-background</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for unselected tab item</td>
      <td>blue orange white 20% 100%</td>
    </tr>
    <tr>
      <td>jtab-unselected-border-color</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for the border of unselected tab item</td>
      <td>#000 #999 100%</td>
    </tr>
    <tr>
      <td>jtab-unselected-text-shadow-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for the shadow of unselected tab item text</td>
      <td>white</td>
    </tr>
    <tr>
      <td>jtab-unselected-text-shadow-position</td>
      <td><a href="#wiki-point">Point</a></td>
      <td>Offset for the shadow of unselected tab item text</td>
      <td>1px 1px</td>
    </tr>
  </tbody>
</table>

#### sets text color of unselected tab item
```css
.MPartStack > CTabItem {
	color : black;
}
```

### Hovered Tab Item
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  
  <tbody>
    <tr>
      <td>jtab-hover-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for the text of hovered tab item</td>
      <td>red</td>
    </tr>
    <tr>
      <td>jtab-hover-tabs-background</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for hover tab item</td>
      <td>blue orange white 20% 100%</td>
    </tr>
    <tr>
      <td>jtab-hover-border-color</td>
      <td><a href="#wiki-gradient">Gradient</a></td>
      <td>Gradient for the border of hover tab item</td>
      <td>#000 #999 100%</td>
    </tr>
    <tr>
      <td>jtab-hover-text-shadow-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for the shadow of hover tab item text</td>
      <td>white</td>
    </tr>
    <tr>
      <td>jtab-hover-text-shadow-position</td>
      <td><a href="#wiki-point">Point</a></td>
      <td>Offset for the shadow of hover tab item text</td>
      <td>1px 1px</td>
    </tr>
  </tbody>
</table>


### Other CTabFolder Properties
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  
  <tbody>
    <tr>
      <td>jtab-close-button-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for close button</td>
      <td>red</td>
    </tr>
    <tr>
      <td>jtab-close-button-hot-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Hover color for close button</td>
      <td>red</td>
    </tr>
    <tr>
      <td>jtab-close-button-active-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Active color for close button</td>
      <td>red</td>
    </tr>
    <tr>
      <td>jtab-close-button-line-width</td>
      <td>Pixel</td>
      <td>Line width of the close button</td>
      <td>2px</td>
    </tr>
    <tr>
      <td>jtab-chevron-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Chevron color</td>
      <td>red</td>
    </tr>
  </tbody>
</table>

### Empty CTabFolder
What if you are set a renderer as `net.jeeeyul.eclipse.themes.rendering.JeeeyulsTabRenderer`, Then "empty" class will be available when `CTabFolder` has no `CTabItem`

```css
.MPartStack.empty{
    swt-unselected-tabs-color: black black 100%;
    jtab-border-color: none;
}
```


### Text Editor Lining
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  <tbody>
    <tr>
      <td>jeditor-line-style</td>
      <td>String</td>
      <td>One of "none", "solid", "dashed", "dotted"</td>
      <td>"solid"</td>
    </tr>
    <tr>
      <td>jeditor-line-color</td>
      <td><a href="#wiki-color">Color</a></td>
      <td>Color for the underlines in text editors.</td>
      <td>red</td>
    </tr>
</table>
example:
```css
.MPart.Editor StyledText{
	jeditor-line-style: dashed;
	jeditor-line-color: red;
}
```

### Window
<table>
  <thead>
    <th>Property</th>
    <th>Type</th>
    <th>Description</th>
    <th>Example</th>
  </thead>
  <tbody>
    <tr>
      <td>jsash-width</td>
      <td>Pixel</td>
      <td>Gap between each parts</td>
      <td>4px</td>
    </tr>
</table>

example:
```css
.MPartSashContainer{
	jsash-width: 5px;
}
```


### Types
#### Bounds
Bounds Type composed with top right bottom left.
You can skip some values:
```css
jtab-margin : 4px;
/* is equals to */
jtab-margin : 4px 4px 4px 4px;
```

```css
jtab-margin : 4px 10px;
/* is equals to */
jtab-margin : 4px 10px 4px 10px;
```

#### Color
HTML valid color expression. You can specify "none" to draw nothing.
```css
jtab-selected-text-shadow-color: olive;
jtab-selected-text-shadow-color: #000;
jtab-selected-text-shadow-color: none;
```

#### Gradient
Gradient type has 3 types of expression:
```css
jtab-selected-border-color: red;			/* solid color */
jtab-selected-border-color: red white 100%; /* gradient */
jtab-selected-border-color: none;			/* Don't draw */
```

#### Point
Point type composed with 2 pixel values:

```css
jtab-shadow-position: 4px 4px;
```