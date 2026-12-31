# Sequoia

A macOS Sequoia-inspired theme for [Omarchy](https://omarchy.org/) (dark mode).

![Sequoia dark desktop](screenshots/dark.png)

## What It Is

A dark desktop theme for Omarchy styled after macOS Sequoia, using Apple's system dark palette (`#1E1E1E` background, `#EBEBF5` text, `#0A84FF` system blue accent), translucent shell surfaces, hairline window borders, and a curated collection of dark macOS wallpapers.

A matching light variant is available at [omarchy-sequoia-light](https://github.com/adhilroshan/omarchy-sequoia-light).

## Current Status

Usable theme with 10 bundled wallpapers, lock/unlock screen imagery, and Apple HIG-aligned shell styling (13pt base font, accent-colored active states, and translucent floating layers).

## Install

```bash
omarchy theme install https://github.com/adhilroshan/omarchy-sequoia
```

### Companion Light Theme

```bash
omarchy theme install https://github.com/adhilroshan/omarchy-sequoia-light
```

## What's Included

- **Palette (`colors.toml`):** macOS Sequoia dark system colors with `#0A84FF` blue accent, `#1A3A5C` selection, and hairline Hyprland borders (`rgba(ffffff26)` active, `rgba(ffffff10)` inactive).
- **Shell Styling (`shell.toml`):** Frosted translucent surfaces for bar, popups, tooltip, notifications, launcher, menu, polkit, lock screen, and image picker, with a `13`pt base font and `0.95` spacing scale.
- **Window Manager (`hyprland.lua`):** Hyprland theme configuration.
- **Icons (`icons.theme`):** Uses the `Yaru` icon theme.
- **Lock/Unlock Screen:** Custom macOS Sequoia-style `unlock.png` and `preview-unlock.png`.
- **Wallpapers (`backgrounds/`):** 10 WebP wallpapers spanning Sequoia (Dark, Sunrise, Dark 6K), Sonoma (Horizon, Dark), Ventura Dark, Big Sur Night, Monterey Dark, and Tahoe (Dark, Beach Dusk).

## Project Structure

```text
.
├── backgrounds/        # 10 macOS dark-mode wallpapers (.webp)
├── screenshots/
│   └── dark.png        # Desktop preview screenshot
├── colors.toml         # Omarchy color palette definition
├── hyprland.lua        # Hyprland compositor theme config
├── icons.theme         # Icon theme selection (Yaru)
├── shell.toml          # Omarchy shell surface & control styling
├── unlock.png          # Lock/unlock screen image
├── preview-unlock.png  # Lock/unlock screen preview
├── LICENSE             # MIT License
└── README.md
```

## License

MIT
