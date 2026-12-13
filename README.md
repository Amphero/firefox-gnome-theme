<img src="icon.svg" alt="Firefox GNOME theme" width="128" align="left"/>

# Firefox GNOME theme

[![GitHub](https://img.shields.io/github/license/Amphero/firefox-gnome-theme.svg)](https://github.com/Amphero/firefox-gnome-theme/blob/master/LICENSE)

<br>

**A GNOME theme for Firefox**

This theme follows latest GNOME Adwaita style.

> [!WARNING]
> ### Disclaimer:
> Be aware that this theme might do things that are not supported by upstream Firefox. If you face an issue while using this theme, report it here first or test if it is reproducible in vanilla Firefox.
>
> If you are a software distribution maintainer, please do not ship these changes by default to your users unless you make it extremely clear that they are using a modified version of the Firefox UI.

![Screenshot of the theme](screenshot.png)

## Description

This is a bunch of CSS code to make Firefox look closer to GNOME's native apps.

### Firefox versions support

The `master` branch of this repo supports the current Firefox stable release `162`.

Theme versions compatible with older Firefox releases are preserved as git tags.

# Installation

## Auto install script

The easiest way is to clone the theme and run the auto install script. It looks for Firefox profiles in the usual places (package, Flatpak, Snap, also LibreWolf, Floorp and Waterfox) and installs the theme into every profile it finds.

```sh
git clone https://github.com/Amphero/firefox-gnome-theme.git
cd firefox-gnome-theme
./scripts/auto-install.sh
```

Restart Firefox afterwards.

To install the version made for an older Firefox, check out its tag before running the script, for example `git checkout v150`.

### Install into a single Firefox folder or profile

`scripts/install.sh` does the same for one Firefox folder, by default `~/.config/mozilla/firefox/`.

```sh
./scripts/install.sh # Default folder, all profiles
./scripts/install.sh -p pc8577yz.default-release # Only the profile pc8577yz.default-release
./scripts/install.sh -f ~/.var/app/org.mozilla.firefox/config/mozilla/firefox # Flatpak
./scripts/install.sh -f ~/snap/firefox/common/.mozilla/firefox # Snap
```

- `-f <firefox_folder_path>` sets the Firefox folder, for example `~/.mozilla/firefox/` or `~/.mozilla/icecat/`.
- `-p <profile_name>` installs into this profile only, by default all profiles in the folder are used.

## Manual installation

1. Go to `about:support` in Firefox, then Application Basics > Profile Directory > Open Directory, and open that folder in a terminal.

2. Create a `chrome` folder if it doesn't exist and clone the theme into it:

    ```sh
    mkdir -p chrome
    cd chrome
    git clone https://github.com/Amphero/firefox-gnome-theme.git
    ```

3. Create the user CSS files if they are missing or empty (`sed` needs at least one line):

    ```sh
    [[ -s userChrome.css ]] || echo >> userChrome.css
    [[ -s userContent.css ]] || echo >> userContent.css
    ```

4. Import the theme at the beginning of both files (all `@import`s must come before any `@namespace`):

    ```sh
    sed -i '1s/^/@import "firefox-gnome-theme\/userChrome.css";\n/' userChrome.css
    sed -i '1s/^/@import "firefox-gnome-theme\/userContent.css";\n/' userContent.css
    ```

5. Add the preferences. If the profile has no `user.js` yet, link the one of the theme:

    ```sh
    cd .. # Back to the profile folder
    ln -fs chrome/firefox-gnome-theme/configuration/user.js user.js
    ```

    If there already is a `user.js`, copy the lines from `configuration/user.js` into it instead.

6. Restart Firefox.

7. Open the toolbar customization and move the new tab button to the headerbar.

## Use the theme icon for Firefox

The theme comes with its own icon in the Adwaita style (`icon.svg`). To show it for Firefox in the dash and the overview, install the icon and give your Firefox launcher a copy that points to it.

```sh
mkdir -p ~/.local/share/icons/hicolor/scalable/apps ~/.local/share/applications
cp icon.svg ~/.local/share/icons/hicolor/scalable/apps/firefox-gnome-theme.svg

# Flatpak
cp ~/.local/share/flatpak/exports/share/applications/org.mozilla.firefox.desktop ~/.local/share/applications/ 2>/dev/null \
  || cp /var/lib/flatpak/exports/share/applications/org.mozilla.firefox.desktop ~/.local/share/applications/
sed -i 's/^Icon=.*/Icon=firefox-gnome-theme/' ~/.local/share/applications/org.mozilla.firefox.desktop

# Package (use this instead of the Flatpak lines)
cp /usr/share/applications/firefox.desktop ~/.local/share/applications/
sed -i 's/^Icon=.*/Icon=firefox-gnome-theme/' ~/.local/share/applications/firefox.desktop
```

Log out and back in if the old icon is still shown. To go back, delete the copied `.desktop` file and the icon from `~/.local/share`.

## Required Firefox preferences
The theme ships a `configuration/user.js` that enables the preferences it needs. The install scripts add it for you, but in any case these must be enabled in `about:config`:

- `toolkit.legacyUserProfileCustomizations.stylesheets`

	Loads the custom CSS, without it the theme doesn't work at all.

- `svg.context-properties.content.enabled`

	Recolors the icons, without it you get black icons everywhere.

> For the other, non essential preferences see `configuration/user.js`.

## Updating

Pull the latest version in your clone (`git pull`) and run the install script again. With a manual installation, run `git pull` inside `chrome/firefox-gnome-theme`.

## Uninstalling
1. Open your profile folder (`about:support` > Application Basics > Profile Directory > Open Directory).
2. Remove the `chrome` folder.
3. Remove the theme preferences from `user.js` in the profile folder, they are the ones listed in `configuration/user.js`.

## Enabling optional features
Optional features can be enabled by creating new `boolean` preferences in `about:config`.

1. Go to the `about:config` page
2. Type the key of the feature you want to enable
3. Set it as a `boolean` and click on the add button
4. Restart Firefox

### Features

- **Hide single tab** `gnomeTheme.hideSingleTab`

	Hide the tab bar when only one tab is open.

	> **Note:** You should move the new tab button out of the tabbar or it will be hidden when there is only one tab. You can rearrange the toolbars doing a right-click on any toolbar and selecting "Customize Toolbar…".

- **Normal width tabs** `gnomeTheme.normalWidthTabs`

	Use normal width tabs as default Firefox.

- **Swap tab close button position** `gnomeTheme.swapTabClose`

	By default the tab close buttons follows the position of the window controls, this preference reverts that behavior.

- **Bookmarks toolbar under tabs** `gnomeTheme.bookmarksToolbarUnderTabs`

	Move Bookmarks toolbar under tabs.

- **Active tab contrast** `gnomeTheme.activeTabContrast`

	Add more contrast to the active tab.

- **Close only selected tabs** `gnomeTheme.closeOnlySelectedTabs`

	Show the close button on the selected tab only.

- **System icons** `gnomeTheme.systemIcons`

	Use system theme icons instead of Adwaita icons included by theme.

	> **Note:** This feature has a [known color bug](#icons-color-broken-with-system-icons).


- **No themed Icons** `gnomeTheme.noThemedIcons`

	Use default Firefox icons instead of the included icons.


- **Symbolic tab icons** `gnomeTheme.symbolicTabIcons`

	Make all tab icons look kinda like symbolic icons.

- **Hide WebRTC indicator** `gnomeTheme.hideWebrtcIndicator`

	Hide redundant WebRTC indicator since GNOME provides their own privacy icons in the top right.

- **Hide unified extensions button** `gnomeTheme.hideUnifiedExtensions`

	Hide unified extensions button from the navbar.

- **Drag window from headerbar buttons** `gnomeTheme.dragWindowHeaderbarButtons`

	Allow dragging the window from headerbar buttons.

	> **Note:** This feature is BUGGED. It can activate the button with unpleasant behavior.

- **Tabs as headerbar** `gnomeTheme.tabsAsHeaderbar`

	Place the tabs on the top of the window, and use the tabs bar to hold the window controls, like Firefox's standard tab bar.
	
	> **Note:** Enabling with `gnomeTheme.hideSingleTab` will replace the single tab with a title bar.

- **OLED black theme** `gnomeTheme.oledBlack`

	Change the dark theme into the black variant.
	
- **Show "List All Tabs" button on overflow** `gnomeTheme.allTabsButtonOnOverflow`

	Show the `List All Tabs` button when the tabs bar is overflowing (when you have too many tabs that the width of the tabs no longer shrinks when new tabs are added).

- **Show "List All Tabs" button** `gnomeTheme.allTabsButton`

	Show the `List All Tabs` button all the time, like stock Firefox.
    
- **Align tab title and icon to left** `gnomeTheme.tabAlignLeft`

	Align the tab title and favicon to left of tab in place of center.
	
- **Bookmarks bar in fullscreen** `gnomeTheme.bookmarksOnFullscreen`

	 Show the bookmarks bar while in fullscreen.

### Extensions support

We also have optional features to enable support for some Firefox extensions.

> [!WARNING]
> Note that extension support is maintained by the community, so requests to support new extensions are not allowed, and the included extensions may be broken until someone shows up to fix them.

- **Adaptive Tab Bar Colour support** `gnomeTheme.extensions.adaptiveTabBarColour`

	> **Note:** Adaptive Tab Bar Colour presently hard-codes the colours for the home page (both normal as well as private windows). When navigating from the home page to any other page, the colour of the UI might momentarily switch to the original firefox home page colour before switching back to the expected colour (this is especially noticeable in private windows). This only happens when navigating from the homepage to another page, subsequent navigations should be unaffected.
	
## Known bugs

### CSD have sharp corners
See upstream [bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1408360).

#### Wayland fix:
1. Go to the `about:config` page
2. Search for the `layers.acceleration.force-enabled` preference and set it to true.
3. Now restart Firefox, and it should look good!

#### X11 fix:
1. Go to the `about:config` page
2. Type `mozilla.widget.use-argb-visuals`
3. Set it as a `boolean` and click on the add button
4. Now restart Firefox, and it should look good!

### Icons color broken with System icons
Icons might appear black where they should be white on some systems. I have no idea why, but you can adjust them directly in the `system-icons.css` file, look for `--gnome-icons-hack-filter` & `--gnome-window-icons-hack-filter` vars and play with css filters.

## Development

If you wanna mess around the styles and change something, you might find these
things useful.

To use the Inspector to debug the UI, open the developer tools (F12) on any
page, go to options, check both of those:

- Enable browser chrome and add-on debugging toolboxes
- Enable remote debugging

Now you can close those tools and press Ctrl+Alt+Shift+I to Inspect the browser
UI.

Also you can inspect any GTK3 application, for example type this into a terminal
and it will run Epiphany with the GTK Inspector, so you can check the CSS styles
of its elements too.

```sh
GTK_DEBUG=interactive epiphany
```

Feel free to use any parts of my code to develop your own themes, I don't force
any specific license on your code.

## Credits
Developed by **[Rafael Mardojai CM](https://github.com/rafaelmardojai)** and [contributors](https://github.com/rafaelmardojai/firefox-gnome-theme/graphs/contributors). Based on **[Luna Kurame](https://github.com/lunakurame/firefox-gnome-theme)**'s original work.

## Donate
If you want to support development, consider donating via [PayPal](https://paypal.me/RafaelMardojaiCM). Also consider donating upstream, [Firefox](https://donate.mozilla.org/) & [GNOME](https://www.gnome.org/donate/).
