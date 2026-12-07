# ora-registry

The packages [Ora](https://github.com/Altagen/Ora) installs for Altagen's tools: one
`.repo` file each, in `ora-registry/`.

| Package | What it is |
| --- | --- |
| `ora` | Ora itself |
| `rite` | Rite — a terminal workspace for local shells and SSH |
| `velt` | Velt — technical notes and documentation as plain text |
| `riced` | Riced — theme-as-code for KDE Plasma 6 |
| `tofv` | TOFV — a desktop client wrapping openfortivpn |

## Use it

```sh
ora registry add altagen https://github.com/Altagen/ora-registry.git
ora registry sync
ora install riced
```

Ora clones this repository and reads the files: a change merged into `main` is live at the
next `ora registry sync`. There is nothing to release here.

The repository uses git's SHA-1 object format on purpose: Ora reads registries through
libgit2, whose SHA-256 support is still experimental. What Ora installs is checked against
the SHA-256 sums each release publishes, whatever the format of this repository.

## Add or change a package

1. Write `ora-registry/<name>.repo` — the format is in Ora's
   [`docs/packages`](https://github.com/Altagen/Ora/tree/main/docs/packages).
2. Check it, then install from the file, without touching the registry:

   ```sh
   ora validate ora-registry/<name>.repo
   ora install --repo ora-registry/<name>.repo <name>
   ```

3. Open a pull request. CI validates every file.

A `.repo` lives here and nowhere else — not in the project it packages.

## What a `.repo` may do

- Name the release archive, its checksum file and the binaries to link.
- Declare the system packages the tool needs: Ora shows the exact command and runs it only
  when the person agrees.
- Run a post-install script **with the person's own rights**, shown in full before it runs.
  Never `sudo` in it: a step that needs root is printed for the person to run (see
  `tofv.repo`).
