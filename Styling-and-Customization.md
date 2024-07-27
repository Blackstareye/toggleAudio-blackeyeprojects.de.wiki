## Customizable Icons 

There are 4 entries in the [gsettings-schema](https://github.com/Blackstareye/toggleAudio-blackeyeprojects.de/blob/master/schemas/org.gnome.shell.extensions.toggle-audio.gschema.xml):

* headphone-icon: colorful icon for headphone
* headphone-icon-symbolic : symbolic / monochrome icon for headphone
* speaker-icon: colorful icon for speaker
* speaker-icon-symbolic: symbolic / monochrome icon for speaker

you can **change** the icon using [gsetting-cli](https://github.com/Blackstareye/toggleAudio-blackeyeprojects.de/wiki/Changing-hotkeys#using-gsettings) these entries.

example 

change `headphone-icon` to `audio-volume-high`:
```sh
gsettings --schemadir $HOME/.local/share/gnome-shell/extensions/toggleAudio@blackeyeprojects.de/schemas set org.gnome.shell.extensions.toggle-audio headphone-icon "audio-volume-high"
```

## Where can I get those possible icon-names ?

All possible os-icons are possible. 


To see which `icon-names` are possible, you can use `Icon Browser` or the flatpak [Icon Library](https://flathub.org/apps/org.gnome.design.IconLibrary)

![Icon Browser (left)](https://github.com/user-attachments/assets/91074348-2ed2-4217-a5e1-f070b1c6e774)
![Icon Library (right)](https://github.com/user-attachments/assets/5e41c509-81cc-46bb-bbd3-b438bd76eb86)

Icon Browser (left), Icon Library (right)


Ps:
You can add icons using icon packages like this one: https://www.gnome-look.org/p/1256209

## Further Information and useful links

Gsetting-Entries can be found here:

https://github.com/Blackstareye/toggleAudio-blackeyeprojects.de/blob/1e82ae25f24a178a8edc7580637a600389a30786/schemas/org.gnome.shell.extensions.toggle-audio.gschema.xml#L72-L93
```xml
    <!-- Icons -->
    <key name="speaker-icon-symbolic" type="s">
      <default>'audio-card-symbolic'</default>
      <summary>''</summary>
      <description>''</description>
    </key>
    <key name="speaker-icon" type="s">
      <!-- There is no colorful audio card -->
      <default>'audio-card-symbolic'</default>
      <summary>''</summary>
      <description>''</description>
    </key>
    <key name="headphone-icon-symbolic" type="s">
      <default>'audio-headphones-symbolic'</default>
      <summary>''</summary>
      <description>''</description>
    </key>
    <key name="headphone-icon" type="s">
      <default>'audio-headphones'</default>
      <summary>''</summary>
      <description>''</description>
    </key>
```
