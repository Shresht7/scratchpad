# `scratchpad`

A temporary terminal `scratchpad` for quick edits in the terminal and in-shell pipelines. Think of it as a tiny interactive stdin filter with memory.

There are times when you need to write something in the terminal but still want the power and convenience of your editor. There are also times when you want to make quick, one-off edits to the output of one command before passing it onto the next. `scratchpad` wraps your editor in a few shell commands to make that easy.

Using the editor directly *can* work (~~mostly~~), but it doesn't preserve history. If you make a small mistake while constructing your YAML or JSON, you may have to start over and rewrite the whole damn thing again. `scratchpad` keeps track so you can pick up where you left off.

Editors are good at editing files. Command-line programs are good at transforming text. `scratchpad` exists to make it easy to pause a pipeline, make adjustments, selections or edits, and continue.

![Showcase scratchpad usage with JSON](./demo/demo.gif)

<div align="center">

***Born out of the frustration of writing inline JSON for `curl`'s body.***

</div>

## Design Principles

1. **Scratchpads are disposable**. They are meant for temporary edits and text manipulation. Not intended to be used as a notes app.
2. **STDIN replaces existing content**. When `stdin` is provided, scratchpad contents are replaced before opening the editor. Intended for use in shell pipelines.
3. **Always emit to STDOUT**. Every invocation prints the final contents out to `stdout`.

This keeps `scratchpad` composable and feel at home in the terminal.

---

## Requirements

- An editor that can be invoked from the terminal
- *(optional)* `fzf`: enables the interactive picker when showing a scratchpad without a name.
- *(optional)* `bat`: used for colored previews when available.

> [!IMPORTANT]
> Resolves the editor command from environment variables.
> - **bash**: `$SCRATCHPAD_EDITOR` > `$EDITOR` > `$VISUAL`
> - **powershell**: `$Env:SCRATCHPAD_EDITOR` > `$Env:EDITOR` > `$Env:VISUAL`
> Ensure that at least one of these is set to the editor of your choice.

> [!NOTE]
> For Visual Studio Code, set the editor command to `code --wait` so Scratchpad waits for you to finish editing before continuing.

---

## Usage

Common behavior across Bash and PowerShell:

- Without a name, `scratchpad` uses the persistent `scratchpad` file.
- After editing, Scratchpad emits the saved contents (stdout in Bash, pipeline output in PowerShell).
- Scratchpad names must be filenames, not paths or options.

> [!CAUTION]
> **Piped input replaces the selected scratchpad's contents.**

Scratchpad files are plain-text files saved locally in a cache directory (`~/.cache/scratchpad`).

### Create or Edit a Scratchpad

```bash
scratchpad payload.json
```

Opens the scratchpad named `payload.json` in your `$EDITOR` and prints the final contents out to `stdout`.

### Read and Modify Content from `STDIN`

```bash
git log --oneline | scratchpad git-log
```

The incoming `stdin` contents are written (not appended) to the scratchpad named `git-log`, ready for editing in your `$EDITOR`

After editing, once you close the `$EDITOR`, the edited contents are written out to `stdout` so that they can be printed to the screen or forwarded down the pipeline.

### Example Usage with `curl`

```bash
curl http://localhost:8000/api -H 'Content-Type: application/json' -d "$(scratchpad payload.json)"
```
Construct the JSON payload to send with curl with the ease and power of your $EDITOR. Never count escaped quotes in an inline JSON string ever again.

Subsequent runs of this will open `payload.json` exactly as you left it, so that you can easily make edits and correct your mistakes.

### Modify Clipboard Content

```pwsh
Get-Clipboard | scratchpad | Set-Clipboard
```
Modify the contents of the clipboard

### Bash

#### Install

Make the script executable and link it into a directory on your `PATH`:

```sh
chmod +x /path/to/scratchpad.sh
```

```sh
ln -s /path/to/scratchpad.sh ~/.local/bin/scratchpad
```

#### Commands

```sh
scratchpad [name]
scratchpad --list [ls options]
scratchpad --show [name]
scratchpad --clear [name]
scratchpad --remove <name>
scratchpad --dir
scratchpad --path [name]
scratchpad --examples
scratchpad --version
scratchpad --help
```

> [!NOTE]
> - `scratchpad --show` opens an interactive `fzf` picker when no name is given (requires `fzf`).
> - `scratchpad --list` forwards additional arguments to `ls`.

> [!TIP]
> Alias `scratchpad` to something like `scp` if you like.

#### Completions

Bash completions are provided in `scratchpad-completions.sh`.

Source it from your shell startup, for example in `~/.bashrc`:

```sh
source /path/to/scratchpad-completions.sh
```

Or copy/install it into your bash-completion directory so it loads automatically, for example:

```sh
~/.local/share/bash-completion/completions/scratchpad
```

### PowerShell

#### Install

For the current session, import the manifest from the repository:

```powershell
Import-Module ./scratchpad.psd1
```

To enable module auto-loading, copy `scratchpad.psd1` and `scratchpad.psm1` into a directory named `scratchpad` under a writable path listed in `$env:PSModulePath`.

Common user module directories are:

- Windows: `$HOME\Documents\PowerShell\Modules\scratchpad`
- Linux/macOS: `$HOME/.local/share/powershell/Modules/scratchpad`

Set your editor command in the current session or your PowerShell profile. For Visual Studio Code:

```powershell
$Env:EDITOR = 'code --wait'
```

#### Commands

The module exposes native PowerShell commands and a `scratchpad` alias for the Bash-style dispatcher:

```powershell
Open-Scratchpad [-Name <name>]
Get-Scratchpad [-Name <name>]
Show-Scratchpad [-Name <name>]
Clear-Scratchpad [-Name <name>]
Remove-Scratchpad -Name <name>
Get-ScratchpadDirectory
```

The dispatcher supports:

```powershell
scratchpad [name]
scratchpad --list
scratchpad --show [name]
scratchpad --clear [name]
scratchpad --remove <name>
scratchpad --dir
scratchpad --path [name]
scratchpad --version
scratchpad --help
```

> [!NOTE]
> - `Show-Scratchpad` uses an interactive `fzf` picker when no name is provided (requires `fzf`).
> - PowerShell pipelines pass objects, so the module converts incoming objects to text lines; it is intended for text, not binary data.

For example:

```powershell
git diff | scratchpad review | Set-Content review.txt
```

---

## License

The project is licensed under [MIT License](LICENSE). See [LICENSE](LICENSE) file for details.
