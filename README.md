# known-names

A model that once misspells a name in a path keeps copying the mistake, and every call after it fails. known-names stops those misspellings for [chi](https://github.com/dm1try/samagotchi): it compares names in a command or path with the ones it knows (your home folder, login, git name and email local part, repository name, and any you add) and answers with the right spelling.

```sh
chi bundle install known-names
```

Configure it under `bundles: known-names:` in `config.yml`:

```yaml
bundles:
  known-names:
    names: [exampleuser]       # additional protected names
    mode: reject               # reject | correct | ask
    derive: [home, user, git, repo]
    ignore: [exampleusr]       # names not to protect
    min_length: 6
    max_distance: 2
```

| Setting | Default | Meaning |
|---|---|---|
| `names` | none | Additional names to protect |
| `mode` | `reject` | Deny, correct, or ask before the call runs |
| `derive` | all | Which names to derive from the environment |
| `ignore` | none | Names that must not be protected |
| `min_length` | `6` | Skip shorter names and tokens |
| `max_distance` | 1 under 10 characters, otherwise 2 | Allowed edits for a near miss |

CamelCase forms and separator-only variants such as `coffee-assistant` for `coffee_assistant` are accepted; removing a separator (`coffeeassistant`) is still a near miss. A known name followed by a backslash and its suffix is accepted, and corrections keep a glued `-r` option. The folder name of a git worktree that is there is never a near miss of another's; in a worktree the main checkout's name is protected too.

## Development

```sh
chi bundle check .   # the manifest and its checksums (--fix updates them)
chi bundle test .    # the specs
```

A release is a new `version:` in `manifest.yml` and a tag `v` + that version. chi ships a copy of a tagged version.

MIT license.
