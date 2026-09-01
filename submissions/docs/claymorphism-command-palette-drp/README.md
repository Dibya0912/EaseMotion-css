# Claymorphism Command Palette Search

A responsive command-palette search surface documented with keyboard behavior and theme tokens.

## Usage

```html
<label for="command-search">Search commands</label>
<input id="command-search" class="command-palette__input" type="search" aria-controls="command-results" aria-expanded="true">
<ul id="command-results" class="command-palette__results" role="listbox"></ul>
```

Use `--palette-surface`, `--palette-shadow`, and `--palette-accent` to adapt the clay theme. At 640px and below, the panel uses the full available width. Keep results keyboard navigable with Arrow keys, Enter, and Escape.
