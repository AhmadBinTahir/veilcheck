# Security policy

## Reporting a vulnerability

Use **Report a vulnerability** on the repository's Security tab. Please do not open a public issue.
Only the latest release is supported.

In scope, for example:

- text with hidden characters that the hook lets through, or that `scan` does not report
- a file or file name that makes `scan` print escape sequences or hang
- the hook blocking ordinary text (please include the text, written with escapes)

Detection bugs usually belong in [termveil](https://github.com/AhmadBinTahir/termveil); report them
there if you can.

## Design notes

- The hook reads the tool call from standard input and never runs, opens or fetches anything named
  in it.
- If the hook cannot read its input, it exits with a non-blocking error instead of guessing.
