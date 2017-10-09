- [init.vim](#initvim) support
- [config.js](#configjs) format
- [Options](#Options)
   - [`oni`](#oni)
   - [`editor`](#editor)
   - [`statusbar`](#statusbar)
   - [`tabs`](#tabs)
   - [`environment`](#environment)
   - [Clipboard Integration](#clipboard-integration)
- [API](#api)
   - [`input`](#input)
      - [`bind`](#bind)
      - [`unbind`](#unbind)
      - [`Default Bindings`](#default-bindings)
   - [`recorder`](#recorder)
      - [`takeScreenshot`](#takeScreenshot)
      - [`startRecording`](#startRecording)
      - [`stopRecording`](#stopRecording)
     
## init.vim

In VimL, the `g:gui_oni` variable will be set to `1`, and can be validated with `if exists("g:gui_oni")` in VimL.

## config.js

> ONI is configurable via a 'config.js' located in $HOME/.oni

Here's an example config.js:
```
const activate = (oni) => {
   // access the Oni plugin API here
   
   // for example, unbind the default `<c-p>` action:
   oni.input.unbind("<c-p>")

   // or bind a new action:
   oni.input.bind("<c-enter>", () => alert("Pressed control enter"));
};

module.exports = {
    activate,
    // change configuration values here:
    "oni.useDefaultConfig": true,
    "oni.loadInitVim": true,
    "editor.fontSize": "14px",
    "editor.fontFamily": "Monaco",
    "editor.completions.enabled": true
}
```

## Options

Config options are organized by namespaces.


### `oni`
- **oni.audio.bellUrl** (default: `null`)  
    Set a custom sound effect for the `bell` (`:help bell`). The value should be an _absolute path_ to a supported audio file, such as a WAV file.

- **oni.useDefaultConfig** (default: `true`)  
    ONI comes with an opinionated default set of plugins for a predictable out-of-box experience. This will be great for newcomes to ONI or Vim, but for Vim/Neovim veterans, this will likely conflict. Set this to `false` to avoid loading the default config, and to load settings from `init.vim` instead (If this is false, it implies `oni.loadInitVim` is true)

- **oni.loadInitVim** (default: `false`)  
    This determines whether the user's `init.vim` is loaded. Use caution when setting this to `true` and setting `oni.useDefaultConfig` to true, as there could be conflicts with the default configuration.

- **oni.exclude** (default: `["**/node_modules/**"]`)  
    Glob pattern of files to exclude from Fuzzy Finder (Ctrl-P).

- **oni.bookmarks** (default: `[]`)  
    Array of files to show in fuzzy finder if Oni is launched via application icon (no working directory).

- **oni.hideMenu** (default: `false`)  
    If true, hide menu bar.  When hidden, menu bar can still be displayed with `Alt`.

- **oni.useExternalPopupMenu** (default: `true`)  
    Sets the `popupmenu_external` option in Neovim.  This will override the default UI to show a consistent popupmenu, whether using Oni's completion mechanisms or VIM's.  
    Use caution when changing the `menuopt` parameters if using a custom init.vim, as that may cause problematic behavior


### `editor`
- **editor.clipboard.enabled** (default: `true`)  
    Enables / disables system [Clipboard Integration](#clipboard-integration).

- **editor.quickInfo.enabled** (default: `true`)  
    Enables / disables QuickInfo popup when hovering over known method or variable in a supported file type.

- **editor.quickInfo.delay** (default: `500`)  
    Delay (in ms) for showing QuickInfo when the cursor is on a term.

- **editor.completions.enabled** (default: `true`)  
    Enables / disables code completion popup when typing in a supported file type.

- **editor.errors.slideOnFocus** (default: `true`)  
    Enables / disables showing details when cursor is over an error.

- **editor.formatting.formatOnSwitchToNormalMode** (default: `false`)  
    Perform language-specific "formatting" operation when returning to Normal mode

- **editor.fontSize** (default: Windows `11px`, OSX `10px`, Linux `11px`)  
    Font size

- **editor.fontFamily** (default: Windows `Consolas`, OSX `Menlo`, Linux `DejaVu Sans Mono`)  
    Font family

- **editor.fontLigatures** (default: `true`)  
    If true, ligatures are enabled.

- **editor.fullScreenOnStart** (default: `false`)  
    If `true`, launch Oni in fullscreen mode by default.

- **editor.linePadding** (default: `2`)  
    Padding between lines, in pixels.

- **editor.maximizeScreenOnStart** (default: `false`)  
    If `true`, maximize Oni on launch. 

> _NOTE:_ If both `editor.fullScreenOnStart` and `editor.maximizeScreenOnStart` are specified, `editor.fullScreenOnStart` will take precedence.

- **editor.backgroundImageUrl** (default: `null`)  
    Path to a custom background image

- **editor.backgroundImageSize** (default: `initial`)  
    Specifies stretch factor for background image (`initial`, `cover`, `contain`)

- **editor.backgroundOpacity** (default: `1.0`)  
    Opacity of background image.

- **editor.scrollBar.visible** (default: `true`)  
    Sets whether the buffer scrollbar is visible

- **editor.quickOpen.execCommand** (default: `null`)  
    If specified, executes a custom command to populate the fuzzy finder.  For example, `fzf` or `ls`.  Value should contain a placeholder `${search}` which will be replaced with user's input to fuzzy finder.

- **editor.cursorLine** (default: `true`)  
    Enables / disables cursor line highlight.

- **editor.cursorLineOpacity** (default: `0.1`)  
    Defines opacity of cursor line highlight.  Only valid when `editor.cursorLine: true`.

- **editor.cursorColumn** (default: `false`)  
    Enables / disables cursor column highlight.

- **editor.cursorColumnOpacity** (default: `0.1`)  
    Defines opacity of cursor column highlight.  Only valid when `editor.cursorColumn: true`.

### `statusbar`

- **statusbar.enabled** (default: `true`)  
    Enable / disable Oni's status bar to replace Neovim's.

- **statusbar.fontSize** (default: Windows `11px`, OSX `11px`, Linux `11px`)  
    Font size for Oni's status bar.  Only valid when `statusbar.enabled: true`.

### `tabs`

- **tabs.enabled** (default: `true`)  
    Enables / disables display of Oni tabs.  Note that _tabs_ are different than _buffers_ in Neovim.

- **tabs.showVimTabs** (default: `false`)  
    Enables / disables display of Vim-style neovim tabs. If you use tabs as part of your Vim workflow, you'll likely want to set this to true. See #602 and #657 for discussion around

> __NOTE:__ `tabs.showVimTabs` requires Neovim version `0.2.1` to function correctly.

### `environment`
- **environment.additionalPaths** (default: `[]` on Windows, `['/usr/bin', '/usr/local/bin']` on OSX and Linux)  
    Sets additional paths for binaries. This may be necessary to configure, if using plugins or a Language Server that is not in the default set of runtime paths. Note that depending on where you launch Oni, there may be a different set of runtime paths sent to it - you can always check by opening the developer tools and running `process.env.PATH` in the console.


#### Clipboard Integration

Oni, by default, integrates with the system clipboard. This is controlled by the `editor.clipboard.enabled` option.

The behavior is as follows:
- All `yanks` or `deletes` will be pushed to the system clipboard.
- Pressing `<C-c>` on Windows/Linux (`<M-c>` on OSX) in _visual mode_ will copy the selected text to the system clipboard.
- Pressing `<C-v>` on Windows/Linux (`<M-v>` on OSX) in _insert mode_ will paste the text from the system clipboard.

If you have custom behavior or functionality bound to `<C-c>`, `<C-v>` (or `<M-c>`, `<M-v>` on OSX), you may wish to disable this behavior by setting `editor.clipboard.enabled` to `false`.

## API

Oni provides an extensible javascript API that is accessible via the `activate` method in your `config.js`. The same API surface area that is provided to Oni plugins is accessible via the `config.js` file. This means that it is easy to 'prototype' a plugin in your config, and then refactor it out into a reusable plugin later if necessary.

### Input
> __NOTE:__ Requires Oni 0.2.9+

The `input` API is available via `oni.input`, and keyboarding bindings are customizable via this API.

This API supports multiple methods:

#### Bind

The `bind` function binds a key to an action. This could take the following forms:

##### Bind a key to a command

> `oni.input.bind("<C-enter>", "quickOpen.show")`

##### Bind a key to a function

- `oni.input.bind("<C-enter>", () => alert("hello world"))`

> __TIP:__ You can also pass an array to bind multiple keys, for example: `oni.input.bind(["<down>", "<up>"], () => alert("don't use arrow keys!"))`

##### Filtering

Often, you want a key binding to be available in certain modes, but not other modes. Vim handles this by exposing several variations of its `map` command (like `nmap`, `imap`, `vmap`, `noremap`, etc). 

In Oni, you can pass an optional third argument as a _filter function_. If it returns `true`, the input binding is enabled. This is helpful, for example, to enable certain key bindings in certain modes.

Here's an example of enabling a command only in normal mode:

```
const isNormalMode = () => editors.activeEditor.mode === "normal";
const isVisualMode = () => editors.activeEditor.mode === "visual";

oni.input.bind("<esc>", () => alert("Escape pressed in normal mode!"), isNormalMode);
oni.input.bind("<esc>", () => alert("Escape pressed in visual mode!"), isVisualMode);
```

In this case, the `isNormalMode` and `isVisualMode` are filters - they return `true` when they are in normal or visual mode, respectively. This means the input bindings are only enabled in those specific cases, and pressing `Esc` in insert mode would have no effect.

For more examples, and to see the set of default bindings, check out [KeyBindings.ts](https://github.com/extr0py/oni/tree/master/browser/src/Input/KeyBindings.ts).

#### Unbind

`unbind` removes any keybindings present on a key.

`unbind` is useful for removing the default functionality. When your config is loaded, the default keybindings are applied, but you can opt-out in order to restore default functionality.

For example, if I would prefer to use the [CtrlP](https://github.com/ctrlpvim/ctrlp.vim) plugin, you could [install that plugin](https://github.com/extr0py/oni/wiki/Plugins#installing-a-vim-plugin), and then use `oni.input.unbind("<c-p>")` to prevent Oni from opening the bundled file opener. When there are no keybindings present, the input sequence is passed through to Neovim to handle.

#### Default Bindings

Oni currently supports the following binding destinations:
```
commands.show
completion.complete
completion.next
completion.previous
editor.clipboard.paste
editor.clipboard.yank
language.formatter.formatDocument
menu.close
menu.next
menu.previous
oni.config.openConfigJs
oni.config.openInitVim
oni.debug.openDevTools
oni.debug.reload
oni.editor.findAllReferences
oni.editor.gotoDefinition
oni.editor.maximize
oni.editor.showLogs
oni.openFolder
oni.process.cycleNext
oni.process.cyclePrevious
quickOpen.openFile
quickOpen.openFileNewTab
quickOpen.openFileHorizontal
quickOpen.openFileVertical
quickOpen.show
quickOpen.showBufferLines
```

### recorder

The `recorder` API enables the taking a screenshot or recording a video. The output defaults to the temporary directory `os.tmpdir()`, but can be overridden via the `recorder.outputPath` option.

