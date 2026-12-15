# Mac Config Files & Commands

Commands, My Zsh config, and other rc(runcom) config files

### Install Homebrew

```zsh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Import terminal

- BetterTerminal.terminal

### Install Apps

```zsh
brew install microsoft-word microsoft-powerpoint microsoft-excel helium-browser zed@preview hex-fiend
```

### Install Utilities

```zsh
brew install middleclick artginzburg/tap/sudo-touchid
```

### Install Command Line Tools

```zsh
brew install zoxide jq oven-sh/bun/bun smartmontools mariadb node
```

### Configure Node

```zsh
npm config set node-options=--no-experimental-webstorage
```

### Show hidden files by default

```zsh
defaults write com.apple.finder AppleShowAllFiles -boolean true; killall Finder
```

### Key repeat

```zsh
defaults write -g ApplePressAndHoldEnabled -bool false
```

### Reduce Menu Bar spacing

```zsh
defaults -currentHost write -globalDomain NSStatusItemSpacing -int 12
```

### Hide System & App Protection Override

```zsh
defaults write com.apple.liveactivitiesd AppAuthorizationRecords -dict-add com.apple.accessibility.AXVisualSupportAgent -int 0
defaults -currentHost write com.apple.accessibility.AXVisualSupportAgent "NSStatusItem VisibleCC Item-0" -bool false
```

### `~/`

- .zshrc
- .vimrc
- .gitconfig
- toggle-globalprotect-background
- reconnect-globalprotect

### `~/library/LaunchAgents/`

```zsh
mapping=$(plutil -extract ProgramArguments.3 raw -o - "~/Library/LaunchAgents/com.local.KeyRemapping.plist") && hidutil property --set "$mapping"
```

Generated with: https://better-hidutil-generator.netlify.app/

- com.local.KeyRemapping.plist

### `~/.config/zed/`

- settings.json

### `~/.config/powershell/` or `~/Documents/PowerShell`

- profile.ps1
