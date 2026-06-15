# PowerToys Installer (0.100.0 x64) — split archive

This repo hosts the Microsoft PowerToys user-setup installer
(`PowerToysUserSetup-0.100.0-x64.exe`).

The installer is **284 MB**, which exceeds GitHub's 100 MB per-file limit, so it
is committed as three split binary parts. The `.exe` is already compressed, so
the parts are not further compressible — splitting is only to satisfy the size
limit.

## Parts

| file | size |
|------|------|
| `powertoys-setup.exe.part-aa` | ~95 MB |
| `powertoys-setup.exe.part-ab` | ~95 MB |
| `powertoys-setup.exe.part-ac` | ~82 MB |

## Reassemble

**macOS / Linux:**

```sh
cat powertoys-setup.exe.part-* > PowerToysUserSetup-0.100.0-x64.exe
```

**Windows (cmd):**

```bat
copy /b powertoys-setup.exe.part-aa + powertoys-setup.exe.part-ab + powertoys-setup.exe.part-ac PowerToysUserSetup-0.100.0-x64.exe
```

## Verify

The reassembled file must match this SHA-256:

```
a5eb64b8ceef096aafbfc18e73312b45e9d48fc60fb16676429688468c9a08d6
```

```sh
shasum -a 256 PowerToysUserSetup-0.100.0-x64.exe   # macOS/Linux
certutil -hashfile PowerToysUserSetup-0.100.0-x64.exe SHA256   # Windows
```

## Source / license

PowerToys is published by Microsoft under the MIT License.
Official source and releases: https://github.com/microsoft/PowerToys
