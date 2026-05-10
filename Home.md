# ***Inhibit*** <img src="https://raw.githubusercontent.com/urbanware-org/inhibit/master/inhibit.png" alt="Inhibit logo" height="48px" width="48px" align="right"/>

**Table of contents**
*   [Customization](#customization)
*   [Interactive dialogs](#interactive-dialogs)

----

## Customization

The header above the lines to confirm the action can be fully customized and colorized. Details can be found [here](https://github.com/urbanware-org/inhibit/wiki/Header-text-and-color).

[Top](#)

## Interactive dialogs

<img src="https://raw.githubusercontent.com/urbanware-org/inhibit/master/wiki/inhibit_dialog.png" alt="Inhibit confirm dialog" width=320px align="right"/>Since *Inhibit* version 1.4.0, you can use interactive dialogs to confirm the requested action. Those dialogs are being displayed using the tool `dialog`, other tools (e.g. `whiptail`) are not supported.

There is no command-line argument to use dialogs. The feature has to be enabled inside the config file (via the `use_dialogs` option inside `inhibit.conf`), so it is not possible to switch between those modes without editing the config file.

Furthermore, the main dialog does not support any custom headers.
 
[Top](#)
