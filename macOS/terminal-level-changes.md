### Extra changes done via the terminal
---

### 1. Make the dock instantly open/close (credit to snazzy labs)

- 𝗙𝗮𝘀𝘁𝗲𝗿 𝗗𝗼𝗰𝗸 𝗛𝗶𝗱𝗶𝗻𝗴: \
`defaults write com.apple.dock autohide-delay -float 0; defaults write com.apple.dock autohide-time-modifier -int 0; killall Dock`

- 𝗙𝗮𝘀𝘁𝗲𝗿 𝗗𝗼𝗰𝗸 𝗛𝗶𝗱𝗶𝗻𝗴 𝗨𝗻𝗱𝗼: \
`defaults write com.apple.dock autohide-delay -float 0.5; defaults write com.apple.dock autohide-time-modifier -int 0.5 ; killall Dock`
---

### 2. Accent menu on holding an alphabet
   
- Disable: \
`defaults write -g ApplePressAndHoldEnabled -bool false` 
- Enable: \
`defaults write -g ApplePressAndHoldEnabled -bool true` 
---

### 3. native macOS remaps using hidutil

##### 1. F6 → Media Play/Pause 
##### 2. RAlt → Toggle Notification Centre
<details>
<summary>Commands</summary>
   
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
</details>

---

