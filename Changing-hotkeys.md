## Using Gsettings 

get the hotkeys with:

```sh
gsettings --schemadir $HOME/.local/share/gnome-shell/extensions/toggleAudio@blackeyeprojects.de/schemas \
list-recursively org.gnome.shell.extensions.toggle-audio | grep key | grep -v enable
```

set a custom hotkey with:



```sh
 gsettings --schemadir $HOME/.local/share/gnome-shell/extensions/toggleAudio@blackeyeprojects.de/schemas set org.gnome.shell.extensions.toggle-audio <key> <hotkeykombination>
```
e.g.
```sh
gsettings --schemadir $HOME/.local/share/gnome-shell/extensions/toggleAudio@blackeyeprojects.de/schemas set org.gnome.shell.extensions.toggle-audio select-headphone-key "['<Ctrl><Super>R']"  
```


## Using Dconf-editor

It's also possible to use `dconf-editor`. But until now there is a [bug](https://github.com/paperwm/PaperWM/issues/887) in `dconf-editor` which causes dconf to crash without the workaround.

Thanks to [jtaala](https://github.com/jtaala) there is a workaround:

```sh
GSETTINGS_SCHEMA_DIR=::/home/blackeye/.local/share/gnome-shell/extensions/toggleAudio@blackeyeprojects.de/schemas dconf-editor
```

then you can edit the hotkeys:

click on setting:

![grafik](https://github.com/Blackstareye/toggleAudio-blackeyeprojects.de/assets/33430997/2863733c-f3b0-4afe-97d5-9d578ee9b6c0)

edit hotkey:

![grafik](https://github.com/Blackstareye/toggleAudio-blackeyeprojects.de/assets/33430997/ead28f81-a6c9-4648-9035-3b5410da1057)



## HotkeyKombination

syntax: `"['<Ctrl><Super>R']"`

metakeys with `<` and `>`


Thx to '@Jacob Vlijm' on [askubuntu](https://askubuntu.com/questions/597395/how-to-set-custom-keyboard-shortcuts-from-terminal)

Common Keys:
```
Super key:                 <Super>
Control key:               <Primary> or <Control>
Alt key:                   <Alt>
Shift key:                 <Shift>
numbers:                   1 (just the number)
Spacebar:                  space
Slash key:                 slash
Asterisk key:              asterisk (so it would need `<Shift>` as well)
Ampersand key:             ampersand (so it would need <Shift> as well)

a few numpad keys:
Numpad divide key (`/`):   KP_Divide
Numpad multiply (Asterisk):KP_Multiply
Numpad number key(s):      KP_1
Numpad `-`:                KP_Subtract
```