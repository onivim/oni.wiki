### FAQ

#### Why isn't my init.vim loaded?

> _TL;DR_ - Set the `oni.loadInitVim` flag to `true`. 

Oni does not load your `init.vim` by default; this is to minimize conflicts with Oni's out-of-box configuration. However, you can opt-in to loading your `init.vim` by setting the `oni.loadInitVim` configuration value to `true`.

If you find that Oni's defaults conflict with yours, you can also set another configuration value - `oni.useDefaultConfig` to `false`. This will prevent loading Oni's default set of plugins and settings, in order to minimize conflicts with your configuration.

See [Configuration](https://github.com/bryphe/oni/wiki/Configuration) for more details on configuring Oni.