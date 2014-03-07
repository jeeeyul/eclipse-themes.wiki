### Extension Point
* Identifier: net.jeeeyul.eclipse.themes.net.jeeeyul.eclipse.themes.preset
* Since: 2.0.0
* Description: This extension point allows that providing additional presets for "Jeeeyul's Eclipse Themes".

Configuration Markup:

#### Extension Point:
```DTD
<!ELEMENT extension (preset+)>
<!ATTLIST extension
  point CDATA #REQUIRED
  id    CDATA #IMPLIED
  name  CDATA #IMPLIED>
```

#### `preset` Element:
```DTD
<!ELEMENT preset (description)>
<!ATTLIST preset
  id   CDATA #REQUIRED
  name CDATA #REQUIRED
  epf  CDATA #REQUIRED>
```
* id - An unique identifier.
* name - The name of custom theme preset.
* epf - EPF file that contains settings.

`description` Element:
```DTD
<!ELEMENT description (#PCDATA)>
```
Additional Description that will be shown to users.


Examples: Default Preset Example
```xml
<extension point="net.jeeeyul.eclipse.themes.preset">
    <preset
        epf="presets/default.epf"
        id="net.jeeeyul.eclipse.themes.preset.default"
        name="Default">
            <description>
                Default Preset
            </description>
    </preset>
</extension>
```
jeeeyul@gmail.com