# 1. macOS 

### 1. Remaps via [Karabiner-Elements](https://karabiner-elements.pqrs.org/):

| Keys | Action | Default shortcut |
|------|---------|------------------|
| **LShift + Z** | Move to left desktop | Ctrl + Left Arrow |
| **LShift + X** | Move to right desktop | Ctrl + Right Arrow |
| **F6** | Play / Pause Media | Media Play/Pause |
| **LAlt + Tab** | Switch between applications | Cmd + Tab |
| **LCtrl + `** | Switch to previous tab | Cmd + Shift + [ |
| **Right Alt** | Toggle Notification Centre | R Alt + . |
| **F5** | Refresh Page | Cmd + R |
| **LCtrl + X** | Cut | Cmd + X |
| **LCtrl + C** | Copy | Cmd + C |
| **LCtrl + V** | Paste | Cmd + V |
| **LCtrl + A** | Select All | Cmd + A |
| **LCtrl + Z** | Undo | Cmd + Z |
| **LCtrl + Shift + Z** | Redo | Cmd + Shift + Z |
| **LCtrl + S** | Save | Cmd + S |
| **LCtrl + T** | Open New Tab | Cmd + T |
| **LCtrl + W** | Close Tab / Window | Cmd + W |
| **LCtrl + F** | Search | Cmd + F |
| **LCtrl + B** | Toggle Bold | Cmd + B |

## Setup
1. Install [Karabiner-Elements](https://karabiner-elements.pqrs.org/).
Or run
   ```
   brew install --cask karbiner-elements
   ```

2. Copy the rule file into Karabiner's config folder:
   ```bash
   cp paras-keyboard-shortcuts-macos.json ~/.config/karabiner/assets/complex_modifications/
   ```
   
4. Restart Karabiner-Elements (or reopen Preferences).
5. Go to **Complex Modifications → Add rule** — the rule set appears by its title. Enable it.

## Undo
**Preferences → Complex Modifications → Rules** → remove the rule, or delete the file:
   ```bash
   rm ~/.config/karabiner/assets/complex_modifications/lshift_arrow_nav.json
   ```

## Uninstalling

<details>
<summary>Method 1: via GUI (Recommended)</summary>

1. Open **Karabiner-Elements**.
2. Go to the **Misc** tab.
3. Click **Launch uninstaller** and follow the prompts.
4. **Restart your Mac** to clear cached background processes.
</details>

<details>
<summary>Method 2: via Terminal (Advanced)</summary>

Run the official uninstaller script and force-remove residual system binaries:

```bash
# Run the official uninstaller script
sudo '/Library/Application Support/org.pqrs/Karabiner-Elements/uninstall.sh'

# Remove locked application bundles and configurations
sudo chflags nouchg,noschg /Applications/Karabiner-*.app
sudo rm -rf /Applications/Karabiner-*.app ~/.config/karabiner /Library/Application\ Support/org.pqrs
```
</details>


## Why Karabiner (instead of native `hidutil`)
`hidutil` only supports 1-key → 1-key remaps. It can't use a modifier+key combo as a trigger, or output a multi-key combo. Karabiner-Elements handles both.

---

### 2. native macOS remaps

##### 1. To make F6 → Media Play/Pause permanent across restarts using hidutil

###### 1. Create the LaunchAgent File

```
mkdir -p ~/Library/LaunchAgents && cat << 'EOF' > ~/Library/LaunchAgents/com.local.KeyRemapping.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://apple.com">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.local.KeyRemapping</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/bin/hidutil</string>
        <string>property</string>
        <string>--set</string>
        <!--
            Mappings inside UserKeyMapping (all must stay in this single string):
            1. F6 (0x70000003F) -> Media Play/Pause (0xC000000CD)
            2. Right Alt/Option (0x7000000E6) -> F13 (0x700000068). Then, go to Settings > Keyboard Shortcuts > Mission Control > Show Notification Centre > Press RAlt, it will enter F13
        -->
        <string>{"UserKeyMapping":[
            {"HIDKeyboardModifierMappingSrc":0x70000003F,"HIDKeyboardModifierMappingDst":0xC000000CD},
            {"HIDKeyboardModifierMappingSrc":0x7000000E6,"HIDKeyboardModifierMappingDst":0x700000068}
        ]}</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
EOF
```
###### 2. Activate It Now and on Every Reboot (first remove current agent with `bootout`, incase of update to the mappings)
```
launchctl bootout gui/$(id -u)/com.local.KeyRemapping
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.local.KeyRemapping.plist
```

###### 3. Undo
`launchctl bootout gui/$(id -u) ~/Library/LaunchAgents/com.local.KeyRemapping.plist`


##### 2. Browser Reload / Refresh (F5)

Go to System Settings > Keyboard > Keyboard Shortcuts > App Shortcuts and add two separate entries:
• Google Chrome: Menu title: `Reload This Page` → Shortcut `F5`
• Microsoft Edge: Menu title: `Refresh this page` → Shortcut `F5`

---

Additional resources: [27 Mac Settings](https://www.youtube.com/watch?v=dxpUMcO04Bo)
