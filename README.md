<img src="icon.svg" alt="Firefox GNOME theme" width="128" align="left"/>

# Firefox GNOME theme

[![GitHub](https://img.shields.io/github/license/Amphero/firefox-gnome-theme.svg)](https://github.com/Amphero/firefox-gnome-theme/blob/master/LICENSE)

CSS that makes Firefox look like a GNOME app in the current Adwaita style.

<br>

![Screenshot of the theme](screenshot.png)

`master` supports Firefox **162**. Versions for older Firefox releases are kept as git tags (for example `v150`).

> [!WARNING]
> The theme changes the Firefox UI in ways Mozilla doesn't support. Report problems here first, or check whether they also happen without the theme. Distributions should not ship it by default without making clear that the UI is modified.

## Install

```sh
git clone https://github.com/Amphero/firefox-gnome-theme.git
cd firefox-gnome-theme
./scripts/auto-install.sh
```

The script installs into every profile it finds (package, Flatpak, Snap, LibreWolf, Floorp, Waterfox). Restart Firefox afterwards. For an older Firefox, run `git checkout <tag>` first.

For a single Firefox folder or profile use `scripts/install.sh`:

```sh
./scripts/install.sh                                                    # ~/.config/mozilla/firefox, all profiles
./scripts/install.sh -p pc8577yz.default-release                        # one profile
./scripts/install.sh -f ~/.var/app/org.mozilla.firefox/config/mozilla/firefox  # Flatpak
./scripts/install.sh -f ~/snap/firefox/common/.mozilla/firefox          # Snap
```

<details>
<summary>Manual installation</summary>

Open the profile folder (`about:support` > Profile Directory > Open Directory) in a terminal:

```sh
mkdir -p chrome && cd chrome
git clone https://github.com/Amphero/firefox-gnome-theme.git

# Import the theme at the top of both files (before any @namespace)
[[ -s userChrome.css ]] || echo >> userChrome.css
[[ -s userContent.css ]] || echo >> userContent.css
sed -i '1s/^/@import "firefox-gnome-theme\/userChrome.css";\n/' userChrome.css
sed -i '1s/^/@import "firefox-gnome-theme\/userContent.css";\n/' userContent.css

# Preferences: link the theme's user.js if the profile has none,
# otherwise copy the lines of configuration/user.js into yours
cd .. && ln -fs chrome/firefox-gnome-theme/configuration/user.js user.js
```

Restart Firefox and move the new tab button to the headerbar (right-click a toolbar > Customize Toolbar…).

Without `toolkit.legacyUserProfileCustomizations.stylesheets` the theme isn't loaded at all, without `svg.context-properties.content.enabled` the icons are black.

</details>

## Update

`git pull` in your clone, then run the install script again. With a manual installation, `git pull` in `chrome/firefox-gnome-theme` is enough.

## Theme icon

To show the Adwaita-style `icon.svg` for Firefox in the dash and the overview:

```sh
mkdir -p ~/.local/share/icons/hicolor/scalable/apps ~/.local/share/applications
cp icon.svg ~/.local/share/icons/hicolor/scalable/apps/firefox-gnome-theme.svg

# Flatpak
cp ~/.local/share/flatpak/exports/share/applications/org.mozilla.firefox.desktop ~/.local/share/applications/ 2>/dev/null \
  || cp /var/lib/flatpak/exports/share/applications/org.mozilla.firefox.desktop ~/.local/share/applications/
sed -i 's/^Icon=.*/Icon=firefox-gnome-theme/' ~/.local/share/applications/org.mozilla.firefox.desktop

# Package (instead of the Flatpak lines)
cp /usr/share/applications/firefox.desktop ~/.local/share/applications/
sed -i 's/^Icon=.*/Icon=firefox-gnome-theme/' ~/.local/share/applications/firefox.desktop
```

**Restore the original icon:**

```sh
rm ~/.local/share/icons/hicolor/scalable/apps/firefox-gnome-theme.svg
rm ~/.local/share/applications/org.mozilla.firefox.desktop  # Flatpak
rm ~/.local/share/applications/firefox.desktop              # Package
```

Log out and back in if GNOME still shows the old icon.

## Uninstall

Close Firefox and open the profile folder in a terminal:

```sh
rm -rf chrome/firefox-gnome-theme
sed -i '/@import "firefox-gnome-theme/d' chrome/userChrome.css chrome/userContent.css
```

Then remove the theme's lines from `user.js` (or `rm user.js` if it's the link from the manual installation). Firefox keeps those values anyway, so reset them in `about:config`: `toolkit.legacyUserProfileCustomizations.stylesheets`, `browser.uidensity`, `svg.context-properties.content.enabled`, `browser.theme.dark-private-windows`, `widget.gtk.rounded-bottom-corners.enabled`, and any `gnomeTheme.*` you added. Restore the icon if you changed it (see above).

## Options

Create the preference in `about:config` as a boolean set to `true`, then restart Firefox.

| Preference | Effect |
| --- | --- |
| `gnomeTheme.hideSingleTab` | Hide the tab bar with only one tab open. Move the new tab button out of the tab bar first. |
| `gnomeTheme.normalWidthTabs` | Tabs as wide as in standard Firefox. |
| `gnomeTheme.tabAlignLeft` | Tab title and icon aligned left instead of centered. |
| `gnomeTheme.swapTabClose` | Tab close button on the other side than the window controls. |
| `gnomeTheme.closeOnlySelectedTabs` | Close button only on the selected tab. |
| `gnomeTheme.activeTabContrast` | More contrast for the active tab. |
| `gnomeTheme.symbolicTabIcons` | Tab icons in a symbolic look. |
| `gnomeTheme.tabsAsHeaderbar` | Tabs at the top holding the window controls. With `hideSingleTab`, a single tab becomes a title bar. |
| `gnomeTheme.allTabsButton` | Always show the "List All Tabs" button. |
| `gnomeTheme.allTabsButtonOnOverflow` | Show it only when the tabs overflow. |
| `gnomeTheme.bookmarksToolbarUnderTabs` | Bookmarks toolbar below the tabs. |
| `gnomeTheme.bookmarksOnFullscreen` | Bookmarks toolbar in fullscreen. |
| `gnomeTheme.hideUnifiedExtensions` | Hide the extensions button. |
| `gnomeTheme.hideWebrtcIndicator` | Hide the WebRTC indicator (GNOME shows its own). |
| `gnomeTheme.systemIcons` | System icon theme instead of the bundled Adwaita icons. See known issues. |
| `gnomeTheme.noThemedIcons` | Standard Firefox icons. |
| `gnomeTheme.oledBlack` | Black instead of dark grey in dark mode. |
| `gnomeTheme.dragWindowHeaderbarButtons` | Drag the window from headerbar buttons. Buggy, can trigger the button. |

**Extensions** (community maintained, may break, no requests for new ones):

| Preference | Effect |
| --- | --- |
| `gnomeTheme.extensions.adaptiveTabBarColour` | Support for Adaptive Tab Bar Colour. Leaving the home page, the colour can briefly flash the Firefox default. |

## Known issues

- **Sharp window corners** ([bug 1408360](https://bugzilla.mozilla.org/show_bug.cgi?id=1408360)): on Wayland set `layers.acceleration.force-enabled` to `true`, on X11 create `mozilla.widget.use-argb-visuals` as boolean `true`. Restart Firefox.
- **Wrong icon colours with `systemIcons`**: adjust `--gnome-icons-hack-filter` and `--gnome-window-icons-hack-filter` in `theme/system-icons.css`.

## Development

Inspect the browser UI with Ctrl+Alt+Shift+I after enabling "browser chrome and add-on debugging toolboxes" and "remote debugging" in the developer tools settings (F12). `GTK_DEBUG=interactive epiphany` opens a GTK app with the GTK Inspector for comparison. Feel free to reuse any part of the code.

## Credits

By **[Rafael Mardojai CM](https://github.com/rafaelmardojai)** and [contributors](https://github.com/rafaelmardojai/firefox-gnome-theme/graphs/contributors), based on **[Luna Kurame](https://github.com/lunakurame/firefox-gnome-theme)**'s original work. Support the original author via [PayPal](https://paypal.me/RafaelMardojaiCM), and [Firefox](https://donate.mozilla.org/) & [GNOME](https://www.gnome.org/donate/).
