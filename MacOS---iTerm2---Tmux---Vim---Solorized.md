I am adding this page because it seems to be a very specific setup arrangment between all of these. It is also one that I have to re-research again each time I set this up. Hopefully next time I have to do this I will have more notes to save me a little time.

## Specific iTerm2 configurations

### iTerm Tmux Integration

Make sure you have iTerm's > Preferences > General > "tmux Integration" set to "Open tmux windows as native windows" set

### iTerm Theme

iTerm > Preferences > Appearance > Theme: "Dark"

iTerm > Preferences > Appearance > Screen: check off "Auto-hide menu bar in non-native fullscreen

### iTerm Profile

Profile > General > Command > Login shell > "Send text at start:" set to `tmux attach -t Home`

Profile > Colors > You will have to tweak them and take note next time

Profile > Window > Transparency

## Powerline Font

Profile > Text > Change Font > "12pt Menlo Regular for Powerline"

You will need this downloaded first

Check off all boxes under "Text Rendering"