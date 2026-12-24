# macos

## tools

- [MultiTouch](https://multitouch.app/)
- [HazeOver](https://hazeover.com/)
- [Maccy](https://maccy.app/)
- [Ice](https://github.com/jordanbaird/Ice) or [Bartender](https://www.macbartender.com/)

### window managers

- [yabai](https://github.com/asmvik/yabai) + [skhd](https://github.com/asmvik/skhd)
- [AeroSpace](https://github.com/nikitabobko/AeroSpace)

## tmux-256color

MacOS has ncurses version 5.7 which does not ship the terminfo description for tmux. Compile the latest [ncurses terminal descriptions for tmux-256color](https://gist.github.com/bbqtd/a4ac060d6f6b9ea6fe3aabe735aa9d95).

## gpg

Configure GPG to use [pinentry when signing commits](https://gist.github.com/troyfontaine/18c9146295168ee9ca2b30c00bd1b41e).

## finder

Show hidden files in finder
```
defaults write -g AppleShowAllFiles -boolean true; killall Finder
```

Disable text replacements in `Settings > Keyboard > Text Replacements`.

## lock screen

`System Settings > Keyboard > Keyboard Shortcuts... > App Shortcuts > All Applications` and manually enter `Lock Screen` as the menu title.

## install SF Mono font

1. Open Finder, click `Go > Go To Folder` and enter `/Applications/Utilities/Terminal.app/Contents/Resources/Fonts/`
2. Select all fonts and press `Command-O`
3. Click `Install Fonts`

## multitouch

Disable the default `Minimize` keyboard shortcut (cmd-m) in settings.

| Trackpad Gesture | Application | Action |
| --- | --- |
| 3 finger click | | middle click |
| 3 finger tap | | middle click |
| 3 finger swipe up | browser | tabs left |
| 3 finger swipe down | browser | tabs right |
| 3 finger swipe left | kitty | `option-a_p` |
| 3 finger swipe right | kitty | `option-a_n` |
| 4 finger swipe up | browser | reopen tab |
| 4 finger swipe down | browser | close tab |
| 4 finger swipe down | slack | `command-.` |
| 4 finger swipe left | | `ctrl-option-shift-]` |
| 4 finger swipe right | | `ctrl-option-shift-[` |
| 3 force touch | browser | browser reload page |

| Keyboard Shortcut | Action |
| --- | --- |
| hyper-m | `osascript ~/dotfiles/macos/multitouch/toggle-appearance.scpt` |
| meh-delete | Spotlight |

Four finger swiping up and down was also scrolling the page. I fixed this by:
1. setting `Mission Control` and `App Expose` to four finger swipe in settings
2. setting both options to three finger swipe
3. setting both options to off

Similarly, I prevented four finger swiping left and right from dragging the screen by setting `Swipe between full-screen applications` to four finger swipe.

## less distracting wallpaper

Install [wallpapper](https://github.com/mczachurski/wallpapper) to create .heic files.

```wallpapper.json
[
  {
    "fileName": "sepia.png",
    "isPrimary": true,
    "isForLight": true
  },
  {
    "fileName": "gray.png",
    "isForDark": true
  }
]
```

## skhd

To improve skhd perfomance, run `skhd --install-service` and add the following
to the plist
```
<key>EnvironmentVariables</key>
<dict>
  ...
  <key>SHELL</key>
  <string>/bin/dash</string>
</dict>
```
