# known-names

Catches a near-miss of a protected name in a tool call and rejects it with the right spelling. It protects the home folder name, login, git name and email, repository name, and names from configuration. It scans commands, working directories and paths, not file contents.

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

## Development

```sh
chi bundle check .   # the manifest and its checksums (--fix updates them)
chi bundle test .    # the specs
```

A release is a new `version:` in `manifest.yml` and a tag `v` + that version.
