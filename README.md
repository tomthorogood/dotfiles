# dotfiles

## Copilot output formatter

On macOS with Apple Intelligence enabled, copy `macos/output-formatter.json` to
`~/.copilot/hooks/` (create the directory if needed). The hook expects this
checkout at `~/code/dotfiles` and evaluates replies on-device. It can request
one rewrite per turn; it does not hide replies already displayed.