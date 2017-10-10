> __NOTE:__ This documentation is a WIP. The current API is defined in [Plugins/API/Oni.ts](https://github.com/bryphe/oni/blob/master/browser/src/Plugins/Api/Oni.ts)

- [Introduction](#Introduction)
- [API Methods](#api-methods)
  - [`input`](#input)
    - [`bind`](#bind)
    - [`unbind`](#unbind)
    - [Default Bindings](#default-bindings)
  - [`recorder`](#recorder)
    - [`isRecording`](#isRecording)
    - [`takeScreenshot`](#takeScreenshot)
    - [`startRecording`](#startRecording)
    - [`stopRecording`](#stopRecording)
- [Accessing the API](#accessing-the-api)

## Introduction

Oni provides an extensible javascript API that is accessible via the `activate` method in your `config.js`. The same API surface area that is provided to Oni plugins is accessible via the `config.js` file. This means that it is easy to 'prototype' a plugin in your config, and then refactor it out into a reusable plugin later if necessary.

## API Methods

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

#### isRecording

Returns `true` if a recording is in progress, `false` otherwise.

#### startRecording

Starts a `.webm` recording.

#### stopRecording

Stops a `.webm` recording, and saves the file in `recorder.outputPath`.

#### takeScreenshot

Saves a `.png` screenshot in `recorder.outputPath`.

## Accessing the API

There are a few ways to access the API:
- __Developer:__ Through the developer tools - there is a global `Oni` object exposed.
- __Configuration:__ Through the `activate` method in `config.js`.
- __Plugin:__ Through the `activate` method in a plugin's entry point.