OneMore is an add-in for Microsoft OneNote 2019/2021 that adds powerful yet simple and effective features.

* Integrated with the OneNote ribbon, [context menus](#ctxmenus), and [keyboard shortcuts](#keys) for easy access
* [Customize the Text context menu](Settings) to add OneMore commands or a a custom search engine
* Apply [colorized syntax highlighting](Edit-Commands) to snippets of source code
* Create/edit/apply [custom styles](Custom-Styles-and-Favorites) with advanced options
* Manage menu of [Favorites](Custom-Styles-and-Favorites#Favorites) for one-click link to your most referenced pages
* Add [formulas](Table-Commands) to table cell using Excel-like expressions

*Want more from OneMore? OneMore has more...* Click the pages on the right to discover all the gritty details ---->

## Screenshots

| Some of the OneMore menus | The OneMore Calendar |
|---|---|
| ![screenshot](images/Screenshot.png) | ![Calendar](images/Calendar.png) |
_Click an image to enlarge_

### Minimum Prerequisites
* Developed for Windows 10
* Microsoft Visual Studio 2019, C# 7
* Microsoft Visual Studio 2019 Installer Projects extension
* .NET Framework 4.8
* Microsoft OneNote 2016 32-bit or 64-bit (should also work with OneNote 2013)

Tested recently with Windows 10 2004 (19041.450), VS2019, and OneNote 2019/O365

### How to Install
Complete installation instructions are available on [the OneMore home page](https://github.com/stevencohn/OneMore#install).

If you have issues, see the quick [trouble shooting guide](Troubleshooting). If that doesn't solve your issue then please [submit a new ticket](https://github.com/stevencohn/OneMore/issues/new/choose).

## Accelerator Keys
Once installed, OneMore appears as a set of large buttons on the Home tab of the OneNote fluent ribbon. These buttons
are accessible via standard Office accelerator keys as shown here

<img src="images/AccKeys.png" width="200" />

Keys are as follows:
* Alt+H + ST -- to access the Custom Styles drop down
* Alt+H + SF -- to access the Favorites drop down
* Alt+H + SS -- to access the Snippets drop down
* Alt+H + SM -- to access the OneMore main menu

<a name="pallett"></a>
## Command Pallett
OneMore has its own command pallett from which you can quickly access (almost) all of its commands by name. To open the command pallet,
press Ctrl+Shift+P. (This will be customizable in Settings in a later release.)

<img src="images/CommandPallett.png" width="400" />

<a name="ctxmenus"></a>
## Extended Context Menus
OneNote presents different context menus when you right-click on different parts of its UI. OneMore extends some of these default context menus to add its own commands.

* The default Text context menu [can be customized](Settings) to add a number of editing commands
* Right-click a picture to add a caption, crop, or resize the image
* Right-click a notebook to add or remove numbering to all notebooks, sort sections in a notebook
* Right-click the notebook panel background to sort all notebooks
* Right-click a section to sort pages within a section
* Right-click a page in the page navigation panel to export, split, or merge pages, or to sort child pages
* Right-click the page navigation panel background to add or remove numbering to pages or sort pages in the section
* Right-click a section or notebook to archive all pages in that context

<a name="keys"></a>
## Key Shortcut Bindings
While all commands can be accessed from the OneMore ribbon group menus, some
commands also have their own key bindings. These default bindings can be customized in the Settings dialog.

See also OneNote's 
[built-in keyboard shortcuts here](https://support.microsoft.com/en-us/office/keyboard-shortcuts-in-onenote-44b8b3f4-c274-4bcc-a089-e80fdcc87950)

| Category | Command | Key Binding |
| -------- | ------- | ----------- |
|  | Replay Last Command | Shift + Alt + R |
|  | Open Command Pallett | Ctrl + Shift + P |
| [Editing](../wiki/Edit-Commands) | Decrease Font Size | Ctrl + Alt + OemMinus |
|  | Disable Spell Check | F4 |
|  | Increase Font Size<sup>1</sup> | Ctrl + Alt + Oemplus |
|  | Paste and Keep Text Only | Ctrl + Shift + V |
|  | Paste Rich Text | Ctrl + Alt + V |
|  | Rotating Highlighter | Ctrl + Shift + H |
|  | To lowercase | Ctrl + Shift + U |
|  | To UPPERCASE | Ctrl + Shift + Alt + U |
| [Extras](../wiki/Extra-Commands) | Add or Update Reminders | F8 |
|  | Insert Timer | F2 |
|  | Start Timer | Alt + F2 |
| [References](../wiki/Reference-Commands) | Add Footnote | Ctrl + Alt + F |
|  | Copy Link to Page |  |
|  | Copy Link to Paragraph |  |
|  | Remove Footnote | Ctrl + Shift + F |
| [Search](../wiki/Search-Commands) | Find Tagged Pages | Ctrl + Alt + T |
|  | Search and Copy/Move |  |
|  | Search and Replace | Ctrl + H |
|  | Tag Page | Alt + T |
| [Snippets](../wiki/Snippets-Commands) | Code block | F6 |
|  | Double Horizontal Line | Shift + Alt + F12 |
|  | Expand Snippet From Name | Alt + F3 |
|  | Horizontal Line | Shift + Alt + F11 |
|  | Sortable Date | Ctrl + Shift + D |
|  | Sortable Date with Time | Ctrl + Shift + Alt + D |
|  | Text Box |  |
| [Styles](../wiki/Custom-Styles-and-Favorites) | Apply Style 1 | Ctrl + Shift + Alt + D1 |
|  | Apply Style 2 | Ctrl + Shift + Alt + D2 |
|  | Apply Style 3 | Ctrl + Shift + Alt + D3 |
|  | Apply Style 4 | Ctrl + Shift + Alt + D4 |
|  | Apply Style 5 | Ctrl + Shift + Alt + D5 |
|  | Apply Style 6 | Ctrl + Shift + Alt + D6 |
|  | Apply Style 7 | Ctrl + Shift + Alt + D7 |
|  | Apply Style 8 | Ctrl + Shift + Alt + D8 |
|  | Apply Style 9 | Ctrl + Shift + Alt + D9 |
| [Tables](../wiki/Table-Commands) | Add Formula | F5 |
|  | Fill Down | Ctrl + D |
|  | Recalculate Formula | Shift + F5 |
| [Tools](../wiki/File-Commands-and-Tools) | Calendar |  |
|  | Choose Favorite | Alt + F |
|  | Clear Log File | Ctrl + F8 |
|  | Dump Diagnostics to Log | Shift + F8 |
|  | Show XML | Ctrl + Shift + Alt + X |

<sup>1</sup>Disabled for FIGS and UK input keyboards