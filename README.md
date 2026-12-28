# appwontopen

<!-- downloads:start -->
## ⬇️ التحميل | Download

- [appwontopen-0.1.0-py3-none-any.whl](https://github.com/owlsfiles-ai/appwontopen/releases/download/v0.1.0/appwontopen-0.1.0-py3-none-any.whl)
- [appwontopen-0.1.0.pyz](https://github.com/owlsfiles-ai/appwontopen/releases/download/v0.1.0/appwontopen-0.1.0.pyz)
- [appwontopen-0.1.0.tar.gz](https://github.com/owlsfiles-ai/appwontopen/releases/download/v0.1.0/appwontopen-0.1.0.tar.gz)
- [صفحة الإصدارات | All releases](https://github.com/owlsfiles-ai/appwontopen/releases)
<!-- downloads:end -->


**One app, why won't it launch? Read-only, shareable triage for the person helping you.**

AI-generated, human-reviewed. Alpha (0.1.0). GPL-3.0-or-later.

Linux-first, for the most common silent desktop failure: a menu/autostart
entry whose program is gone, hidden, shadowed by a broken user copy, or
pointed at by a stale file-association default. It never executes an
`Exec=` line, never writes, never needs sudo.

## Use

```bash
python3 appwontopen.py            # all entries + autostart
python3 appwontopen.py firefox    # only matching entries
python3 appwontopen.py --share    # redact home/user, safe to paste in a forum
python3 appwontopen.py --json
python3 appwontopen.py --lang ar
```

Exit code: `1` if any error-severity finding, else `0`.

## What it checks

- `Exec=` program missing / not executable / unquoted path with spaces /
  unbalanced quotes / shell `-c` wrapper (warned, never run)
- `TryExec=` missing (the desktop silently hides the entry)
- A broken user entry **shadowing** a working system entry (same desktop id)
- `mimeapps.list` defaults pointing at uninstalled apps, or handlers that
  don't declare the MIME type
- Broken autostart entries, `OnlyShowIn`/`NotShowIn` vs your desktop,
  `Hidden`/`NoDisplay`, missing `Path=`/`Icon=`, broken symlinks

## What it does not do

- It does not launch the app, so it cannot see runtime crashes, missing
  libraries, sandbox/portal denials, or a corrupt app profile. A clean
  report means "the launcher chain looks intact", not "the app works".
  Next step then: run the program from a terminal and read its error.
- Only the highest-precedence `mimeapps.list` is read.
- Icon *theme* lookup is not checked (only absolute icon paths).
- No fixes are applied. Hints are printed for you to run yourself.

## Prior art, honestly

`desktop-file-validate` validates one file's syntax; `gio`/`xdg-mime`
inspect associations; general "doctor" tools scan the whole machine.
appwontopen is the narrow middle: the whole launcher chain
(entry → shadowing → association → autostart) in one plain report a
beginner can paste when asking for help (`--share`).

## Tests

```bash
python3 -m unittest -v   # 33 tests, incl. malicious Exec never executed
```
