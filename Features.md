- [Code Completion](#code-completion)
- [Fuzzy Finder](#fuzzy-finder)
- [Command Palette](#command-palette)
- [Embedded Browser](#embedded-browser)
- [Quick Info](#quick-info)
- [Snippets](#snippets)
- [Status Bar](#status-bar)
- [Tabs](#tabs)
- [TextMate Highlighting](#textmate-highlighting)
- [Syntax / Compilation Errors](#syntax--compilation-errors)
- [Interactive Tutorial](#interactive-tutorial)

## Code Completion

![completion-demo](http://i.imgur.com/exdasXs.gif)

Code completion is a commonly requested add-on to Vim, and the most common solutions are to use a plugin like [YouCompleteMe](https://github.com/Valloric/YouCompleteMe), [deoplete](https://github.com/Shougo/deoplete.nvim), or [AutoComplPop](https://github.com/vim-scripts/AutoComplPop).

These are all great plugins - but they all have the same fundamental issue that they are bounded by the limitations of the Vim terminal UI, and as such, can never be quite up-to-par with new editors that do not have such limitations. In addition, some require an involved installation process. The goal of code completion in ONI is to be able to break free of these restrictions, and provide the same richness that modern editors like Atom or VSCode provide for completion.

### Entry point

If a [language support](https://github.com/onivim/oni/wiki/Language-Support) is available for a language, then that language service will be queried as you type, and if there are completions available, those will be presented automatically.

> Out of the box, the supported languages for rich completion are JavaScript & TypeScript. There is no special setup required for JavaScript & TypeScript language completion, but you will get best results by having a `jsconfig.json` or `tsconfig.json` at the root of your project.. You can use an empty JSON file with `{}` to get the rich completion.

### Commands

- `<Ctrl-n>` - navigate to next entry in the completion menu
- `<Ctrl-p>` - navigate to previous entry in the completion menu
- `<Enter>` - selected completion item
- `<Esc>` - close the completion menu

### Options

- `oni.useExternalPopupMenu` - if set to _true_, will render the Vim popupmenu in the same UI as the language extension menu, so that it has a consistent look and feel. If set to _false_, will fallback to allow Neovim to render the menu.


## Fuzzy Finder

![fuzzy-finder-demo](http://i.imgur.com/wYnvcT6.gif)

Fuzzy Finder is a quick and easy way to switch between files. It's similar in goal to the Ctrl-P plugin, and the built-in functionality editors like VSCode and Atom provide.

### Entry point
- `<Ctrl-p>` - show the Fuzzy Finder menu (`<⌘-p>` on mac)

### Commands
- `<Ctrl-n>` - navigate to next entry in the Fuzzy Finder menu
- `<Ctrl-p>` - navigate to previous entry in the Fuzzy Finder menu
- `<Enter>` - select a Fuzzy Finder item
- `<Esc>` - close the Fuzzy Finder menu

By default, Fuzzy Finder uses `git ls-files` to get the available files in the directory, but if Git is not present, it will fallback to a non-Git strategy.

The Fuzzy Finder strategy can be configured by the `editor.quickOpen.execCommand`, and must be a shell command that returns a list of files, separated by newlines.

## Command Palette

The Command Palette offers another command-line based interface to Oni. 

### Entry point 
 - `<Ctrl-Shift-P>` (`<⌘-Shift-P>` on mac)

### Commands
- `<Ctrl-n>` - navigate to next entry in the Command Palette menu
- `<Ctrl-p>` - navigate to previous entry in the Command Palette menu
- `<Enter>` - select a Command Palette item
- `<Esc>` - close the Command Palette menu

Currently, the Command Palette includes items from:
  - Lots of built in Oni commands, such as the browser, config editing, snippet editing and more.
  - a few commonly used menu items
  - NPM package.json `scripts`
  - Plugin commands
  - Launch parameters from the `.oni` folder

## Embedded Browser

![embedded-browser](https://user-images.githubusercontent.com/13532591/38274487-c4b28120-3743-11e8-9a54-7cfd4126f054.gif)

The embedded browser lets you browse and navigate websites from within Oni, acting like another type of Vim buffer.

> __NOTE:__ The embedded browser is still an _alpha quality_ feature. Please do not use it for security-critical work.

### Entry point

Open the [Command Palette](#command-palette) and use the `Browser: Open Vertical` or `Browser: Open Horizontal` commands.

### Navigating

The browser works great with "Sneak Mode" (accessible by `Ctrl-g`) in order to navigate the UI without needing the mouse.

## Quick Info

![quick-info-demo](http://i.imgur.com/0vJ8KgU.gif)

Quick Info gives a quick summary of an identifier when the cursor is held on it. JavaScript and TypeScript is supported out of the box.

### Entry point

Leave the cursor hovering over an identifier.

### Options

- `oni.quickInfo.enabled` - If set to `true`, the Quick Info feature is enabled. (Default: `true`)
- `oni.quickInfo.delay` - Delay in milliseconds for the Quick Info window to show. (Default: `500`)


## Snippets

![snippet-demo](https://user-images.githubusercontent.com/13532591/37305825-06a55790-25f3-11e8-96aa-00dde7f695a9.gif)

### Inserting a Snippet

Snippets can be inserted via the _completion menu_ or [programmatically](https://github.com/onivim/oni/wiki/API-Examples#bind-a-key-to-insert-a-snippet). Snippets in the completion menu come from both language server providers (that support snippet completions), as well as from per-user and per-workspace configuration.

### Creating snippets

You can quickly edit snippets for the current file type using the command palette:
![image](https://user-images.githubusercontent.com/13532591/37305963-6ac18da2-25f3-11e8-8a35-56cc576e6af5.png)

Per-user snippets are stored in the user's configuration directory, in a `snippets` folder. Each language has an associated file, for example, the `typescript` snippets would be stored in `snippets/typescript.json`.

The snippet format is the same as VSCode's [snippet format](https://code.visualstudio.com/docs/editor/userdefinedsnippets), and we support the same set of snippet variables. Because of this, a lot of the time
adding snippets can be as easy as copying them from an existing VSCode extension.

One thing to look out for is that the snippets are of the format outlined below, otherwise they will not load
correctly. This may not be the case if the VSCode extension processes the snippets somewhat before loading 
them fully.

```
{
    "name": {
        "prefix": "The trigger of the snippet",
        "body": [
          "Contents of the snippet",
          "Where each element is each line of the snippet",
          "Input parameters are added with ${1:id}",
          "Where the id can be used to duplicate text"
          "Elements are 1 indexed",
        ],
        "description": "A given description"
    },
    "For_Loop": {
        "prefix": "for",
        "body": [
          "for (const ${2:element} of ${1:array}) {",
          "\t$0",
          "}"
        ],
        "description": "For Loop"
    }
}
```

## Status Bar

![status-bar-demo](http://i.imgur.com/2grzeN1.gif)

Oni features a rich status bar, designed as a replacement for vim-powerline and vim-airline.

### API

Oni provides a `StatusBar` API for adding new items to the status bar.

### Options

- `statusbar.enabled` - If set to `true`, the status bar feature is enabled. (Default: `true`)

> Users that are coming from Neovim and have highly customized status bars may want to set `statusbar.enabled` to false, along with setting the `oni.loadInitVim` to `true` and `oni.useDefaultConfig` to `false`.


## Tabs

Oni features a buffer tab bar, like many common IDEs. VIM has its own definition of a "Tab", which is really a set of windows and buffers. By default, the tabs in Oni correspond to vim-defined tabs. You can override this, and show open files (buffers), by setting the `tabs.mode` setting to `buffers`

### Commands
- With `tabs.mode` set to `tabs`, you can use `gt` and `gT` to cycle through tabs
- With `tabs.mode` set to `buffers`, `[b` and `]b` will cycle through buffers, which has the effect of moving through tabs.

### Options

- `tabs.mode` - If set to `tabs`, shows vim tabs. If set to `buffers`, shows open buffers. If set to `native` show the native vim tab bar. Finally, if set to `hidden`, show no tab bar at all. (Default: `tabs`. Requires Neovim 0.2.1+)

## TextMate Highlighting

Oni features enhanced syntax highlighting based on [TextMate Grammars](https://manual.macromates.com/en/language_grammars). These offer additional 'smarts' about language keywords, versus what Vim syntax regions can provide.

Oni comes included with several TextMate Grammars, but you can also supply your own. See the [configuration](https://github.com/onivim/oni/wiki/Configuration#textmate-highlighting)

## Syntax / Compilation Errors

![syntax-error-demo](http://i.imgur.com/GUBhRhG.gif)

### Entry point

This feature is automatically enabled when Oni detects a file type supported by one of its [Language Server](https://github.com/onivim/oni/wiki/Language-Support) plugins.

### Options

- `editor.errors.slideOnFocus` (default: `true`)  
Enables / disables showing details when cursor is over an error.

## Interactive Tutorial

![tutorial-update](https://user-images.githubusercontent.com/13532591/38274659-41fa1aa8-3744-11e8-953d-4d763e64606b.gif)

### Entry point

The tutorials are available via the sidebar - the 'Trophy' icon.
