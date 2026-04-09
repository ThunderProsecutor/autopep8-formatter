# Formatter extension for Visual Studio Code using autopep8

A Visual Studio Code extension with support for the autopep8 formatter. The extension ships with `autopep8=2.3.2`.

> Note: The minimum supported version of autopep8 is `2.3.2`. If you have any issues with formatting with autopep8, please report it to [this issue tracker](https://github.com/hhatto/autopep8/issues) as this extension is just a wrapper around autopep8.

This extension supports for all [actively supported versions](https://devguide.python.org/#status-of-python-branches) of the Python language.

For more information on autopep8, see https://pypi.org/project/autopep8/.

## Usage and Features

The autopep8 extension for Visual Studio Code provides formatting support for your Python files. Check out the [Settings section](#settings) for more details on how to customize this extension.

-   **Integrated formatting**: Once this extension is installed in VS Code, autopep8 will be automatically available as a formatter for Python. This is because the extension ships with a autopep8 binary. You can ensure VS Code uses autopep8 by default for all your Python files by setting the following in your User settings (**View** > **Command Palette...** and run **Preferences: Open User Settings (JSON)**):

    ```json
        "[python]": {
          "editor.defaultFormatter": "ThunderProsecutor.autopep8-formatter"
        }
    ```

-   **Format on save**: Automatically format your Python files on save by setting the `editor.formatOnSave` setting to `true` and the `editor.defaultFormatter` setting to `ThunderProsecutor.autopep8-formatter`. You can also enable format on save for Python files only by adding the following to your settings:

    ```json
      "[python]": {
        "editor.defaultFormatter": "ThunderProsecutor.autopep8-formatter",
        "editor.formatOnSave": true
      }
    ```

-   **Customize autopep8**: You can customize the behavior of autopep8 by setting the `autopep8.args` setting.

### Disabling formatting with autopep8

If you want to disable the autopep8 formatter, you can [disable this extension](https://code.visualstudio.com/docs/editor/extension-marketplace#_disable-an-extension) per workspace in Visual Studio Code.

## Settings

There are several settings you can configure to customize the behavior of this extension.

| Settings | Default | Description |
|----------|---------|-------------|
| autopep8.args | `[]` | Arguments passed to autopep8 to format Python files. Each argument should be provided as a separate string in the array. |
| autopep8.cwd | `${workspaceFolder}` | Sets the current working directory used to format Python files with autopep8. |
| autopep8.path | `[]` | Path or command to be used by the extension to format Python files with autopep8. |
| autopep8.interpreter | `[]` | Path to a Python executable or a command that will be used to launch the autopep8 server and any subprocess. |
| autopep8.importStrategy | `useBundled` | Defines which autopep8 formatter binary to be used to format Python files. |
| autopep8.showNotification | `off` | Controls when notifications are shown by this extension. |

## Commands

| Command           | Description                       |
| ----------------- | --------------------------------- |
| autopep8: Restart | Force re-start the format server. |

## Logging

From the Command Palette (**View** > **Command Palette ...**), run the **Developer: Set Log Level...** command. Select **autopep8** from the **Extension logs** group. Then select the log level you want to set.

## Troubleshooting

In this section, you will find some common issues you might encounter and how to resolve them. If you are experiencing any issues that are not covered here, please [file an issue](https://github.com/ThunderProsecutor/autopep8-formatter/issues).

-   If the `autopep8.importStrategy` setting is set to `fromEnvironment` but autopep8 is not found in the selected environment, this extension will fallback to using the autopep8 binary that is shipped with the extension. However, if there are dependencies installed in the environment, those dependencies will be used along with the shipped autopep8 binary. This can lead to problems if the dependencies are not compatible with the shipped autopep8 binary.

    To resolve this issue, you can:

    -   Set the `autopep8.importStrategy` setting to `useBundled` and the `autopep8.path` setting to point to the custom binary of autopep8 you want to use; or
    -   Install autopep8 in the selected environment.
