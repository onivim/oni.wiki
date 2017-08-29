> ONI is configurable via a 'config.js' located in $HOME/.oni

Here's an example config.js:
```
module.exports = {
    "oni.useDefaultConfig": true,
    "oni.loadInitVim": true,
    "editor.fontSize": "14px",
    "editor.fontFamily": "Monaco",
    "editor.completions.enabled": true
}
```

### `oni`
- **oni.audio.bellUrl** (default: `None`)  
    Set a custom sound effect for the `bell` (`:help bell`). The value should be an _absolute path_ to a supported audio file, such as a WAV file.

- **oni.useDefaultConfig** (default: `true`)  
    ONI comes with an opinionated default set of plugins for a predictable out-of-box experience. This will be great for newcomes to ONI or Vim, but for Vim/Neovim veterans, this will likely conflict. Set this to `false` to avoid loading the default config, and to load settings from `init.vim` instead (If this is false, it implies `oni.loadInitVim` is true)

- **oni.loadInitVim** (default: `false`)  
    This determines whether the user's `init.vim` is loaded. Use caution when setting this to `true` and setting `oni.useDefaultConfig` to true, as there could be conflicts with the default configuration.

- **oni.exclude** (default: `["**/node_modules/**"]`)  
    Glob pattern of files to exclude from Fuzzy Finder (Ctrl-P).

- **oni.hideMenu** (default: `false`)  
    If true, hide menu bar.  When hidden, menu bar can still be displayed with `Alt`.

### `editor`
- **editor.clipboard.enabled** (default: `true`)  
    Enables / disables system [clipboard integration](#clipboard-integration).

- **editor.fontSize** (default: Windows `11px`, OSX `10px`, Linux `11px`)  
    Font size

- **editor.fontFamily** (default: Windows `Consolas`, OSX `Menlo`, Linux `DejaVu Sans Mono`)  
    Font family

- **editor.fontLigatures** (default: `true`)  
    If true, ligatures are enabled.

- **editor.backgroundImageUrl** (default: `None`)  
    Path to a custom background image

- **editor.backgroundImageSize** (default: `None`)  
    Specifies stretch factor for background image (`initial`, `cover`, `contain`)

- **editor.scrollBar.visible** (default: `true`)  
    Sets whether the buffer scrollbar is visible

- **environment.additionalPaths** (default: `[]` on Windows, `['/usr/bin', '/usr/local/bin']` on OSX and Linux)  
    Sets additional paths for binaries. This may be necessary to configure, if using plugins or a Language Server that is not in the default set of runtime paths. Note that depending on where you launch Oni, there may be a different set of runtime paths sent to it - you can always check by opening the developer tools and running `process.env.PATH` in the console.


#### Clipboard Integration

Oni, by default, integrates with the system clipboard. This is controlled by the `editor.clipboard.enabled` option.

The behavior is as follows:
- All `yanks` or `deletes` will be pushed to the system clipboard.
- Pressing `<C-c>` on Windows/Linux (`<M-c>` on OSX) in _visual mode_ will copy the selected text to the system clipboard.
- Pressing `<C-v>` on Windows/Linux (`<M-v>` on OSX) in _insert mode_ will paste the text from the system clipboard.

If you have custom behavior or functionality bound to `<C-c>`, `<C-v>` (or `<M-c>`, `<M-v>` on OSX), you may wish to disable this behavior by setting `editor.clipboard.enabled` to `false`.

### init.vim

In VimL, the `g:gui_oni` variable will be set to `1`, and can be validated with `if exists("g:gui_oni")` in VimL.