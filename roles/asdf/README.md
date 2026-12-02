# asdf

This role installs [asdf](https://asdf-vm.com) and adds the plugins for the tools in regular use. It does not install or pin any tool versions.

## How to use `asdf`

After the role runs, plugins exist but no versions are installed.

1. Find a version: `asdf list all golang`
2. Install it: `asdf install golang 1.27.3`
3. Pin it for the current directory: `asdf set golang 1.27.3` (writes `./.tool-versions`)
4. Or pin it globally: `asdf set -u golang 1.27.3` (writes `~/.tool-versions`)
5. Run the tool: `go version`

If no version is set, asdf exits with `No version is set for command <tool>`.

## Posture

The role is tolerant: it makes asdf ready to use and leaves version choices to each project.

- **Plugins only.** Each entry in `asdf_plugins` is added with `asdf plugin add` if it is not already present. Existing plugins are left alone.
- **No versions.** The role does not run `asdf install` and does not write `~/.tool-versions`. Projects choose their own versions with a `.tool-versions` file, and a global default can be set by hand when wanted.
- **Legacy version files are honored.** `~/.asdfrc` sets `legacy_version_file = yes`, so asdf also reads `.nvmrc`, `.python-version`, `.go-version`, and `.terraform-version`.

## Plugins

| Plugin      | Source                                      |
|-------------|---------------------------------------------|
| `godot`     | https://github.com/mkungla/asdf-godot.git   |
| `golang`    | asdf plugin registry                        |
| `hugo`      | asdf plugin registry                        |
| `nodejs`    | asdf plugin registry                        |
| `python`    | asdf plugin registry                        |
| `terraform` | asdf plugin registry                        |
| `uv`        | asdf plugin registry                        |

Plugins outside the registry set an optional `url` in `vars/main.yml`:

```yaml
asdf_plugins:
  - name: godot
    url: https://github.com/mkungla/asdf-godot.git
  - name: golang
```

## Platforms

- **macOS:** asdf is installed with Homebrew.
- **Debian:** the asdf release binary is installed to `~/.local/bin`, along with the build packages that `python` needs to compile CPython.

## Upgrading

Upgrade tasks are tagged `upgrade` and `never`, so they run only on request:

```
ansible-playbook <playbook> --tags upgrade
```

This upgrades asdf through Homebrew on macOS and runs `asdf plugin update --all`. It refreshes the plugins, so newer tool versions become available to install. It does not install them. A tagged run does not add new plugins, so run the role without the tag first after adding one.
