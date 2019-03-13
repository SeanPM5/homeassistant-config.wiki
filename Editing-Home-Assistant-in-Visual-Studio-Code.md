Here are some tips on using Visual Studio Code with Home Assistant.

### Download Visual Studio Code
To begin, download Visual Studio Code from [Microsoft's website](https://code.visualstudio.com/). Not only is it super powerful, but it's completely free, open source, and cross-platform (Windows, macOS, Linux).

### Install YAML extension
In the sidebar of Visual Studio Code, select the "Extensions" button at the bottom (looks like a cube) and then type "YAML" in the search field. Or just click this [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) link and press the Install button. Once installed it will validate your files and detect any errors.

### Install Material Design Icons extension
This [Material Design Icons Intellisense](https://marketplace.visualstudio.com/items?itemName=lukas-tr.materialdesignicons-intellisense) by lukas-tr will let you auto-suggest Material Design Icon names whenever you type `mdi:`. Here's a quick demo gif:

![image](https://raw.githubusercontent.com/lukas-tr/vscode-materialdesignicons-intellisense/master/doc/usage-6.gif)

### Set default file language to YAML
If you're going to be using Visual Studio Code primarily to edit Home Assistant configuration files, you'll probably want to change the default file type to YAML. Here's how to do that.
1) Go to Preferences -> Settings
2) Find Text Editor -> Files
3) Find "Default Language" and in the field type "yaml"

From now on, any new files created will default to yaml rather than plain text.

### More Tips
to be written....