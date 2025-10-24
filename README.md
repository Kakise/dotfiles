# dotstrap-config

My personal macOS dotfiles and bootstrap configuration for [`dotstrap`](../dotstrap).
`dotstrap` renders the templates in this repo, installs the listed Homebrew
packages, and wires up any secrets so that a fresh machine ends up with the
same setup I use every day.

## What This Config Does

- Installs the tooling I rely on with Homebrew: formulae such as `neovim`, `uv`,
  `fastfetch`, `zsh-completions`, `eza`, `bat`, and friends, plus casks for
  `codex` and JetBrains Mono Nerd Font.
- Configures the non-interactive shell via `.zshenv`: sets French UTF-8 locale,
  points `EDITOR`/`VISUAL` to Neovim, wires Docker/Colima env vars, loads `uv`
  if present, installs Rustup on the fly, and initializes the Homebrew shell env.
- Shapes the interactive Zsh experience through `.zshrc`: loads aliases and
  functions, enables Homebrew completions, installs `zsh-snap`, pulls in
  autocomplete/autosuggestions/syntax highlighting, runs `fastfetch`, and
  launches the themed Starship prompt defined in `templates/starship.hbs`.
- Ships reusable helpers with `.aliases` and `.functions` for navigation,
  Git workflows (`gs`, `gcp`), Docker/Colima management, archive extraction, and
  Python virtual environments.
- Templates Git for both personal and work directories, sourcing names/emails
  from secrets files and pointing to the correct SSH keys per context.

## Layout

```
manifest.yaml
values.yaml
brew/packages.yaml
secrets/secrets.yaml
templates/
```

- `manifest.yaml` — maps template files under `templates/` to their destinations
  in `$HOME`.
- `values.yaml` — host-specific but non-sensitive values (hostname, git config,
  feature toggles, etc.).
- `secrets/secrets.yaml` — indirections to runtime secrets that stay out of git.
- `brew/packages.yaml` — taps, formulae, and casks that should be present.
- `templates/` — actual dotfiles, written as Handlebars templates.

## Managing Secrets

Git identities stay out of version control by pointing at local secret files:

```yaml
# secrets/secrets.yaml
name:
  from: file
  key: name
  path: ./secrets/name.secret
email:
  from: file
  key: email
  path: ./secrets/email.secret
name_work:
  from: file
  key: name_work
  path: ./secrets/name_work.secret
email_work:
  from: file
  key: email_work
  path: ./secrets/email_work.secret
```

Populate those files with the appropriate JSON or YAML keys before running
`dotstrap`; the loader exposes them under `{{secrets.*}}` when rendering
templates. The bundled `.gitignore` keeps any generated files in `secrets/`
out of git history.

## Setting up a fresh machine

1. Install `dotstrap` (from the sibling repo or crates.io, depending on your setup).
   ```bash
   cargo install dotstrap
   ```
2. Create the secret files referenced in `secrets/secrets.yaml`, e.g.:
   ```bash
   echo 'John Doe' > secrets/name.secret
   ```
   Repeat for `name_work.secret` and `email_work.secret` with their corresponding keys.
3. Run `dotstrap` against this repo to materialize the dotfiles into `$HOME`.
   ```bash
   dotstrap .
   ```

Add `--dry-run` to preview changes or `--home <path>` to stage the setup in an
alternate directory.
