# Cursor profile settings

Backup of Cursor IDE user settings and keybindings (macOS).

## Contents

- **settings.json** — User preferences (sidebar, minimap, auto-save, etc.)
- **keybindings.json** — Custom key bindings (e.g. Cmd+I → Composer/agent)

## Restore on a new machine

1. Clone this repo:
   ```bash
   git clone https://github.com/GrymVision/cursor-settings.git ~/cursor-settings
   ```

2. Copy files into Cursor’s User directory:
   - **macOS:** `~/Library/Application Support/Cursor/User/`
   ```bash
   cp ~/cursor-settings/settings.json ~/Library/Application\ Support/Cursor/User/
   cp ~/cursor-settings/keybindings.json ~/Library/Application\ Support/Cursor/User/
   ```

3. Reload Cursor (Cmd+Shift+P → “Developer: Reload Window”) if needed.

## Updating this backup

After changing settings in Cursor, copy the files back and push:

```bash
cp ~/Library/Application\ Support/Cursor/User/settings.json ~/cursor-settings/
cp ~/Library/Application\ Support/Cursor/User/keybindings.json ~/cursor-settings/
cd ~/cursor-settings && git add -A && git commit -m "Update Cursor settings" && git push
```
