Oni utilizes the [Language Server Protocol (LSP)](https://github.com/Microsoft/language-server-protocol) to provide common IDE functionality for any arbitrary programming language.  This enables features like code completion, go-to definition, and method signature help.

- [JavaScript and TypeScript](#javascript-and-typescript)
- [C#](#c)
- [Go](#go)
- [Python](#python)
- [Reason and OCaml](#reason-and-ocaml)

## JavaScript and TypeScript

_Configuration_

JavaScript and TypeScript support is enabled out-of-the-box using the [TypeScript Standalone Server](https://github.com/Microsoft/TypeScript/wiki/Standalone-Server-(tsserver)). No setup and configuration is necessary, however, you will get better results if you use a `tsconfig.json` or a `jsconfig.json` to structure your project.

_Supported Language features_

| Completion | Goto Definition | Formatting | Enhanced Syntax Highlighting | Quick Info | Signature Help | Live Evaluation | Debugging |
| --- | --- | --- | --- | --- | --- |--- | --- |
| __+__ | __+__ | __+__ | __+__ | __+__ | __+__ | __+__ | - |

## C#

_Configuration_

C# language support requires the [oni-language-csharp](https://github.com/extr0py/oni-language-csharp) plugin, which provides langauge capabilities for both .NET and Mono.

Follow the [installation instructions](https://github.com/extr0py/oni-language-csharp#usage) to get started.

_Supported Language features_

| Completion | Goto Definition | Formatting | Enhanced Syntax Highlighting | Quick Info | Signature Help | Live Evaluation | Debugging |
| --- | --- | --- | --- | --- | --- |--- | --- |
| __+__ | __+__ | - | - | __+__ | - | - | - |

## Go

_Configuration_

Go language support depends on the [go-langserver](https://github.com/sourcegraph/go-langserver) by [SourceGraph](https://sourcegraph.com), which provides language support for Go. Follow their installation instructions as this language server is not bundled out-of-the-box with Oni.

> `go-langserver` must be available in your PATH. You can override this by setting the `golang.langServerCommand` configuration value.

_Supported Language features_

| Completion | Goto Definition | Formatting | Enhanced Syntax Highlighting | Quick Info | Signature Help | Live Evaluation | Debugging |
| --- | --- | --- | --- | --- | --- |--- | --- |
| - | __+__ | - | - | __+__ | - | - | - |

_Known Issues_

- There is no Windows support at the moment - this is being tracked by [sourcegraph/go-langserver#113](https://github.com/sourcegraph/go-langserver/issues/113).

## Python

_Configuration_

Python language support depends on [pyls](https://github.com/palantir/python-language-server) by [Palantir](https://www.palantir.com/), which provides language support for Python. Follow their installation instructions as this language server is not bundled out-of-the-box with Oni.

> `pyls` must be available in your PATH. You can override this by setting the `python.langServerCommand` configuration value.

_Supported Language features_

| Completion | Goto Definition | Formatting | Enhanced Syntax Highlighting | Quick Info | Signature Help | Live Evaluation | Debugging |
| --- | --- | --- | --- | --- | --- |--- | --- |
| __+__ | __+__ | - | - | __+__ | - | - | - |

_Known Issues_

- Windows support is blocked by this issue: [palantir/python-language-server#53](https://github.com/palantir/python-language-server/issues/53).

## Reason and OCaml

_Configuration_

Reason and OCaml support depends on [ocaml-language-server](https://github.com/freebroccolo/ocaml-language-server) by @freebroccolo.

You will need to build the language server locally, as the currently published NPM package is out-of-date:
1. Install [requirements](https://github.com/freebroccolo/ocaml-language-server#requirements)
2. `git clone https://github.com/freebroccolo/ocaml-language-server.git`
3. `cd ocaml-language-server`
4. `yarn install`
5. `yarn run compile`
6. `npm link`

> __NOTE:__ Once the NPM package is updated with a fix for [#22](https://github.com/freebroccolo/ocaml-language-server/issues/22), steps 2-6 can be replaced with `npm install -g ocaml-language-server`.

_Supported Language features_

| Completion | Goto Definition | Formatting | Enhanced Syntax Highlighting | Quick Info | Signature Help | Live Evaluation | Debugging |
| --- | --- | --- | --- | --- | --- |--- | --- |
| __+__ | __+__ | - | __+__ | __+__ | - | - | - |
