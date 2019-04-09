Visual Studio Code is a completely free, open source, powerful and extensible text editor. Best of all, it's cross-platform and available on Windows, macOS, and Linux. Here are some basic tips on using Visual Studio Code to edit your Home Assistant configuration and Lovelace files.

### Download Visual Studio Code
To begin, download and install Visual Studio Code from [Microsoft's website](https://code.visualstudio.com/).

### Optional: Install VS Code Extensions
Although you don't need to do the following, it will make your experience smoother.

#### Install Home Assistant Config Helper extension
The [Home Assistant Config Helper extension](https://marketplace.visualstudio.com/items?itemName=keesschollaart.vscode-home-assistant) by Kees Schollaart connects Visual Studio Code to your Home Assistant instance, and then provides auto completion of your entity_id's. Spend more time coding your automations and less time looking up entity_id's on the States page. Nice!

![image](https://raw.githubusercontent.com/keesschollaart81/vscode-home-assistant/master/assets/screenshot.gif)

#### Install YAML extension
In the sidebar of Visual Studio Code, select the "Extensions" button at the bottom (looks like a cube) and then type "YAML" in the search field. Or just click this [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) link and press the Install button. Once installed it will validate your files and detect any errors.

#### Install Material Design Icons extension
This [Material Design Icons Intellisense](https://marketplace.visualstudio.com/items?itemName=lukas-tr.materialdesignicons-intellisense) by lukas-tr will let you auto-suggest Material Design Icon names whenever you type `mdi:`. Here's a quick demo gif:

![image](https://raw.githubusercontent.com/lukas-tr/vscode-materialdesignicons-intellisense/master/doc/usage-6.gif)

### Set default file language to YAML
If you're going to be using Visual Studio Code primarily to edit Home Assistant configuration files, you'll probably want to change the default file type to YAML. Here's how to do that.
1) Go to Preferences -> Settings
2) Find Text Editor -> Files
3) Find "Default Language" and in the field type "yaml"

From now on, any new files created will default to yaml rather than plain text.

### More Tips
These are just a few basic tips to get you up to speed with using VSCode, not an extensive tutorial.

**Indenting** - Highlight the portion you want ot indent and then press the <kbd>tab</kbd> and it will be indented two spaces. To un-indent, do the same but <kbd>tab</kbd> + <kbd>shift</kbd> together.

**Commenting Out Code** - In order to comment out blocks of code, use the keyboard shortcut <kbd>command</kbd> + <kbd>/</kbd>. Once commented out the text will be green.

