Oni by default overrides some configurations to provide an IDE-like experience, here follows a method to strip Oni to make it behave more like vim:

```js
// .oni/config.js

const activate = (oni) => {
  oni.input.unbind("<c-g>") // make C-g work as expected in vim
  oni.input.bind("<s-c-g>", () => oni.commands.executeCommand("sneak.show")) // You can rebind Oni's behaviour to a new keybinding
};

module.exports = {
  activate,
  "oni.hideMenu": true, // Hide default menu, can be opened with <alt>
  "oni.loadInitVim": true, // Load user's init.vim
  "oni.useDefaultConfig": false, // Do not load Oni's init.vim
  "tabs.mode": "tabs", // tabs behave like vim
  "autoClosingPairs.enabled": false, // disable autoclosing pairs
  "editor.quickOpen.filterStrategy": "regex", // A strategy for the fuzzy finder closer to CtrlP
  'commandline.mode': false, // Do not override commandline UI
  'wildmenu.mode': false // Do not override wildmenu UI
}
```

Since we're not loading Oni's `init.vim` defaults, prepend and adjust these lines to your `init.vim`:

```viml
" init.vim

set nocompatible              " be iMproved, required
filetype off                  " required

set number
set noswapfile
set smartcase

" Turn off statusbar, because it is externalized
set noshowmode
set noruler
set laststatus=0
set noshowcmd

" Enable GUI mouse behavior
set mouse=a

set list
set listchars=trail:·
```