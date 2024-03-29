# Header text and color

**Table of contents**
*   [General](#general)
*   [Header text](#header-text)
*   [Colorization](#colorization)
*   [Color codes](#color-codes)

----

## General

The header above the lines to confirm the action can be fully customized and colorized.

You can easily do that inside the config file `inhibit.conf` by modifying the `header` variable.

If you leave it completely empty

```bash
header=""
```

the default header will be used.

[Top](#)

## Header text

The header text can consist of letters, numbers or special characters, except for double quotes (`"`).

By default, *Inhibit* uses the following header, which consists of "usual" special characters, which can be found on the keyboard:

```
####  ##    ##  ##    ##  ####  #######   ####  ########  ########  #######
 ##   ###   ##  ##    ##   ##   ##    ##   ##      ##     ##        ##    ##
 ##   ####  ##  ##    ##   ##   ##    ##   ##      ##     ##        ##    ##
 ##   ## ## ##  ########   ##   #######    ##      ##     ######    ##    ##
 ##   ##  ####  ##    ##   ##   ##    ##   ##      ##     ##        ##    ##
 ##   ##   ###  ##    ##   ##   ##    ##   ##      ##     ##        ##    ##
####  ##    ##  ##    ##  ####  #######   ####     ##     ########  #######
```

However, you can also use special Unicode characters. However, you should be aware of the fact, that they may not be displayed correctly on a pure text-based environment.

The following example uses Unicode characters for the letters and the frame around:

```bash
header="
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃    ████ ██    ██ ██    ██ ████ ███████  ████ ████████ ████████ ███████     ┃
┃     ██  ███   ██ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃     ██  ████  ██ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃     ██  ██ ██ ██ ████████  ██  ███████   ██     ██    ██████   ██    ██    ┃
┃     ██  ██  ████ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃     ██  ██   ███ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃    ████ ██    ██ ██    ██ ████ ███████  ████    ██    ████████ ███████     ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```

This custom header should work on a pure text-based environment, but display the line as a double one.

[Top](#)

## Colorization

As this is nothing different than a string processed by the *Bash* shell, there also can be multiple color codes allowing different colors in the same header. The list of the most common colors can be found [here](https://github.com/urbanware-org/inhibit/wiki/Customization#color-codes).

The color codes always start with `\e[`, so the complete color code for red (`91m`) would be `\e[91m`.

For example, to display the whole header in red, start the string with the corresponding color code:

```bash
header="\e[91m
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃    ████ ██    ██ ██    ██ ████ ███████  ████ ████████ ████████ ███████     ┃
┃     ██  ███   ██ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃     ██  ████  ██ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃     ██  ██ ██ ██ ████████  ██  ███████   ██     ██    ██████   ██    ██    ┃
┃     ██  ██  ████ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃     ██  ██   ███ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    ┃
┃    ████ ██    ██ ██    ██ ████ ███████  ████    ██    ████████ ███████     ┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛"
```

If you want to e.g. change the frame color to dark red, modify the variable as follows:

```bash
header="\e[31m
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
┃\e[91m    ████ ██    ██ ██    ██ ████ ███████  ████ ████████ ████████ ███████     \e[31m┃
┃\e[91m     ██  ███   ██ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    \e[31m┃
┃\e[91m     ██  ████  ██ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    \e[31m┃
┃\e[91m     ██  ██ ██ ██ ████████  ██  ███████   ██     ██    ██████   ██    ██    \e[31m┃
┃\e[91m     ██  ██  ████ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    \e[31m┃
┃\e[91m     ██  ██   ███ ██    ██  ██  ██    ██  ██     ██    ██       ██    ██    \e[31m┃
┃\e[91m    ████ ██    ██ ██    ██ ████ ███████  ████    ██    ████████ ███████     \e[31m┃
┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛"
```

[Top](#)

## Color codes

Below is the list of the "typical" and most common shell colors.

As mentioned above, the color codes always start with `\e[`, so the complete color code for red (`91m`) would be `\e[91m`.

You can use `0m` to reset the color to the default one used by the shell.

| Code  | Dark colors         |   | Code  | Light colors |
| ----- | ------------------- | - | ----- | ------------ |
| `30m` | Black               |   | `97m` | White        |
| `33m` | Brown (dark yellow) |   | `93m` | Yellow       |
| `34m` | Dark blue           |   | `94m` | Light blue   |
| `36m` | Dark cyan           |   | `96m` | Light cyan   |
| `90m` | Dark gray           |   | `37m` | Light gray   |
| `32m` | Dark green          |   | `92m` | Light green  |
| `35m` | Dark purple         |   | `95m` | Light purple |
| `31m` | Dark red            |   | `91m` | Light red    |

[Top](#)
