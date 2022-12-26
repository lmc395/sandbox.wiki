# How to Find Your Discord User Token

**WARNING**: If someone has your Discord token, they have complete access to your account— including the ability to bypass and disable 2FA. **Do not share your token with other people or untrustworthy applications. If you think your token may have been compromised, [change your password](https://support.discord.com/hc/en-us/articles/218410947-I-forgot-my-Password-Where-can-I-set-a-new-one-#h_01G0JRRX38XT37BV9MCZYFMVR8) immediately.** Doing so will void all tokens.<sup>[1](#footnote1)</sup>

**Caution**: [Automating user accounts violates Discord's terms of service.](https://support.discord.com/hc/en-us/articles/115002192352-Automated-user-accounts-self-bots-) So far, enforcement of this policy has been restricted to malicious instances. However, using DiscordChatExporter is still technically a bannable offense. Use at your own risk.

This guide provides step-by-step instructions for finding your Discord user token with either the network monitor or storage inspector in the desktop versions of either Chromium or Firefox.

These instructions only apply to the desktop versions of the aforementioned browsers; the necessary tools aren't included in the mobile versions.

Although untested, these instructions may apply to any browser derived from either of the aforementioned browsers (Google Chrome, Opera, Brave, Icecat, LibreWolf, etc).

This guide also provides instructions for enabling Chromium’s web developer tools on Discord’s desktop client. From there, you may continue with either set of instructions for Chromium.

**Index**

 * [Chromium (Network Monitor Method)](#chromium-network-monitor-method)
 * [Chromium (Storage Inspector Method)](#chromium-storage-inspector-method)
 * [Firefox (Network Monitor Method)](#firefox-network-monitor-method)
 * [Firefox (Storage Inspector Method)](#firefox-storage-inspector-method)
 * [Enabling DevTools on the Discord Client](#enabling-devtools-on-the-discord-client)
   * [Via `settings.json`](#via-settingsjson)
   * [Via Settings Menu (BetterDiscord Only)](#via-settings-menu-betterdiscord-only)

## Chromium (Network Monitor Method)

1. <img width="800" align="right" src="https://i.imgur.com/7yNGU4h.png" />Using Chromium, navigate to discord.com and login.

<br clear="right" />
<br />

2. <img width="800" align="right" src="https://i.imgur.com/zdDwIT5.jpg" />Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> (or <kbd>Cmd</kbd>+<kbd>Opt</kbd>+<kbd>I</kbd> on macOS). Chrome's [DevTools](https://developer.chrome.com/docs/devtools/overview) tools will display.

<br clear="right" />
<br />

3. <img width="800" align="right" src="https://i.imgur.com/BDeG0zg.png" />Click the `Network` tab. The [network panel](https://developer.chrome.com/docs/devtools/overview/#network) will open

<br clear="right" />
<br />

4. <img width="800" align="right" src="https://i.imgur.com/0Lgj0vk.png" />Press <kbd>F5</kbd>. The page will reload, and the network log (the lower half of the network panel) will display several entries.

<br clear="right" />
<br />

5. <img width="800" align="right" src="https://i.imgur.com/rnZG8Id.png" />Click the text box labelled `Filter` and type `library`. The entries will filter down to a single entry named `library`.

<br clear="right" />
<br />

6. <img width="800" align="right" src="https://i.imgur.com/29dE3fR.png" />Click the entry named `library`. A panel will open to the right and display details about the entry. Click the `Headers` tab if it isn't already active.

<br clear="right" />
<br />

7. <img width="800" align="right" src="https://i.imgur.com/u7CxXAt.png" />Scroll through the contents of the `Headers` tab until you find an entry beginning with `authorization:`.

<br clear="right" />
<br />

8. <img width="800" align="right" src="https://i.imgur.com/dXcXzma.png" />Right-click the entry and click `copy value`.

<br clear="right" />
<br />

## Chromium (Storage Inspector Method)

1. <img width="800" align="right" src="https://i.imgur.com/7yNGU4h.png" />Using Chromium, navigate to discord.com and login.

<br clear="right" />
<br />

2. <img width="800" align="right" src="https://i.imgur.com/zdDwIT5.jpg" />Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> (or <kbd>Cmd</kbd>+<kbd>Opt</kbd>+<kbd>I</kbd> on macOS). Chrome's [DevTools](https://developer.chrome.com/docs/devtools/overview/) will display.

<br clear="right" />
<br />

3. <img width="800" align="right" src="https://i.imgur.com/biAUIop.png" />Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> (or <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>). Chrome will enter [Device Mode](https://developer.chrome.com/docs/devtools/device-mode/), and the webpage will display as if on a mobile device.

<br clear="right" />
<br />

4. <img width="800" align="right" src="https://i.imgur.com/oUDRZoy.png" />If necessary, click the `>>` at the right end of the tab bar, and click `Application`. The [application panel](https://developer.chrome.com/docs/devtools/overview/#application) will display.

<br clear="right" />
<br />

5. <img width="800" align="right" src="https://i.imgur.com/sydNPia.png" />In the menu to the right, under `Storage`, expand `Local Storage` if necessary, then click `https://discord.com`. The pane to the right will display a list of key-value pairs.

<br clear="right" />
<br />

6. <img width="800" align="right" src="https://i.imgur.com/qKo0ny9.png" />In the text box marked `Filter`, type `token`. The entries will filter down to those containing the string `token`.

<br clear="right" />
<br />

7. <img width="800" align="right" src="https://i.imgur.com/caj3lQq.png" />Click the entry `token`. (Note: if the token doesn't display, try refreshing by pressing <kbd>F5</kbd>.)

<br clear="right" />
<br />

8. <img width="800" align="right" src="https://i.imgur.com/SwWFIH4.png" />Click the text box at the bottom, press <kbd>Ctrl</kbd>+<kbd>A</kbd> (or <kbd>Cmd</kbd>+<kbd>A</kbd> on macOS) then <kbd>Ctrl</kbd>+<kbd>C</kbd> (or <kbd>Cmd</kbd>+<kbd>C</kbd> on macOS) to copy the value to your clipboard.

<br clear="right" />
<br />

## Firefox (Network Monitor Method)

1. <img width="800" align="right" src="https://i.imgur.com/CJjprCW.png" />Using Firefox, navigate to discord.com and login.

<br clear="right" />
<br />

2. <img width="800" align="right" src="https://i.imgur.com/O34nwdG.png" />Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>E</kbd> (or <kbd>Cmd</kbd>+<kbd>Opt</kbd>+<kbd>E</kbd> on macOS). Firefox’s [web developer tools](https://firefox-source-docs.mozilla.org/devtools-user/) will display at the bottom of the window, and the [network monitor](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/) will display.

<br clear="right" />
<br />

3. <img width="800" align="right" src="https://i.imgur.com/j00QzhU.png" />Press <kbd>F5</kbd>. The page will reload, and the [network request list](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/request_list/index.html) will populate with entries.

<br clear="right" />
<br />

4. <img width="800" align="right" src="https://i.imgur.com/efUCfBO.png" />Type `library` into the filter. The network request list will filter out any entries not containing the string `library`.

<br clear="right" />
<br />

5. <img width="800" align="right" src="https://i.imgur.com/cdJZ7Q1.png" />Click `library`. The [network request details pane](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/request_details/index.html) will display. The [headers tab](https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/request_details/index.html#network-monitor-request-details-headers-tab) should be active by default. If it isn’t, click it.

<br clear="right" />
<br />

6. <img width="800" align="right" src="https://i.imgur.com/zBmq1JW.png" />Type `authorization` into the text box labelled `Filter Headers`.

<br clear="right" />
<br />

7. <img width="800" align="right" src="https://i.imgur.com/O3blcIS.png" />Scroll down until you see an entry labeled [authorization](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) under `Request Headers`.

<br clear="right" />
<br />

8. <img width="800" align="right" src="https://i.imgur.com/zHYEYoZ.png" />Right-click the entry labeled `authorization` and select `copy value`.

<br clear="right" />
<br />

## Firefox (Storage Inspector Method)

1. <img width="800" align="right" src="https://i.imgur.com/CJjprCW.png" />Using Firefox, navigate to discord.com and login.

<br clear="right" />
<br />

2. <img width="800" align="right" src="https://i.imgur.com/A8jqpkm.png" />Press <kbd>Shift</kbd>+<kbd>F9</kbd>. Firefox’s [web developer tools](https://firefox-source-docs.mozilla.org/devtools-user/) will display at the bottom of the window, and the [storage](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html) panel will be selected.

<br clear="right" />
<br />

3. <img width="800" align="right" src="https://i.imgur.com/TGcbB7f.png" />Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd> (or <kbd>Cmd</kbd>+<kbd>Opt</kbd>+<kbd>M</kbd> on macOS). Firefox will toggle [responsive design mode](https://firefox-source-docs.mozilla.org/devtools-user/responsive_design_mode/), and the web page will display as if on a mobile device. (Note: Discord may steal focus and respond to the command by toggling mute. If this happens, return focus to Firefox’s web developer tools by clicking somewhere in it, then try the command again.)

<br clear="right" />
<br />

4. <img width="800" align="right" src="https://i.imgur.com/2xWkep9.png" />In the [storage tree](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html#storage-inspector-storage-tree) (the list on the left side of the web developer tools panel), click [Local Storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage). The entry will expand, and the entry `https://discord.com` will display beneath it.

<br clear="right" />
<br />

5. <img width="800" align="right" src="https://i.imgur.com/tGlGuOL.png" />In the storage tree, click `https://discord.com`. The [table widget](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html#storage-inspector-table-widget) to the right of the storage tree will display several key-value pairs.

<br clear="right" />
<br />

6. <img width="800" align="right" src="https://i.imgur.com/hDNsnZ5.png" />In the text box labelled `Filter items` at the top of the table widget, enter `token`. The table will now only display entries containing the string `token`.

<br clear="right" />
<br />

7. <img width="800" align="right" src="https://i.imgur.com/8fKId1W.png" />Click the entry `token`. The [sidebar](https://firefox-source-docs.mozilla.org/devtools-user/storage_inspector/index.html#storage-inspector-sidebar) will display. (Note: If the token doesn’t display, try refreshing by pressing <kbd>F5</kbd>.)

<br clear="right" />
<br />

8. <img width="800" align="right" src="https://i.imgur.com/yD1ZuR9.png" />Right-click the single entry in the sidebar and select `copy`.

<br clear="right" />
<br />

## Enabling DevTools on the Discord Client

Discord’s desktop client is based on Electron, a software framework that uses the Chromium web engine. In other words, it’s essentially a highly specialized Chromium browser. As such, it includes Chromium’s web developer tools. However, these tools are disabled by default. You may enable web developer tools by editing the settings file or, if you have BetterDiscord, through the settings menu. Below are instructions for both methods.

### Via `settings.json`

1. If Discord is running, exit the application by right-clicking the icon and clicking `Quit Discord`.

2. Locate Discord’s settings file. The file’s location depends on your operating system, which version of Discord you’re using, and whether or not you’ve installed BetterDiscord. If you haven’t installed BetterDiscord, see the following table:

    | OS      | Stable                                                | Canary                                                      | Public Test Beta                                         |
    |---------|-------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------------------|
    | Windows | `%APPDATA%\discord\settings.json`                     | `%APPDATA%\discordcanary\settings.json`                     | `%APPDATA%\discordptb\settings.json`                     |
    | macOS   | `~/Library/Application Support/discord/settings.json` | `~/Library/Application Support/discordcanary/settings.json` | `~/Library/Application Support/discordptb/settings.json` |
    | Linux   | `~/.config/discord/settings.json`                     | `~/.config/discordcanary/settings.json`                     | `~/.config/discordptb/settings.json`                     |

    If you *have* installed BetterDiscord, see the following table:

    | OS      | Stable                                                                  | Canary                                                                  | Public Test Beta                                                     |
     |---------|-------------------------------------------------------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------|
    | Windows | `%APPDATA%\BetterDiscord\data\stable\settings.json`                     | `%APPDATA%\BetterDiscord\data\canary\settings.json`                     | `%APPDATA%\BetterDiscord\data\ptb\settings.json`                     |
    | macOS   | `~/Library/Application Support/BetterDiscord/data/stable/settings.json` | `~/Library/Application Support/BetterDiscord/data/canary/settings.json` | `~/Library/Application Support/BetterDiscord/data/ptb/settings.json` |
    | Linux   | `~/.config/BetterDiscord/data/stable/settings.json`                     | `~/.config/BetterDiscord/data/canary/settings.json`                     | `~/.config/BetterDiscord/data/ptb/settings.json`                     |

3. Open the file with your preferred text editor. The file contains a comma-separated list enclosed in curly brackets. Each item in the list is a key-value pair of the following format:
   "key": "value"
4. To enable DevTools, you must assign the value `"true"` to the key `"DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING"`. If the key already exists, assure its corresponding value is `"true"`. If the key does not exist, follow the instructions below:
   1. Insert a blank line somewhere between the two curly brackets.
   2. Enter the following text onto the blank line:
      ```
      "DANGEROUS_ENABLE_DEVTOOLS_ONLY_ENABLE_IF_YOU_KNOW_WHAT_YOURE_DOING": "true"
      ```
   3. If you added the blank line to the end of the list (that is, immediately before the closing curly bracket), add a comma to the end of the previous line ([example](https://i.imgur.com/3QJY5Oh.jpg)). If you added it elsewhere, add a comma to the end of the newly inserted line ([example](https://i.imgur.com/526p7X7.jpg)).
5. Save the file.
6. Launch Discord.
7. Proceed from ste two of either the [storage inspector method](#chromium-storage-inspector-method) or [network monitor method](#chromium-network-monitor-method) for Chromium.

### Via Settings Menu (BetterDiscord Only)

1. <img width="800" align="right" src="https://i.imgur.com/mu1g4OF.png" />Click the User Settings button (the gear icon to the right of your username). Discord’s settings page will open.

<br clear="right" />
<br />

2. <img width="800" align="right" src="https://i.imgur.com/qFrIKON.png" />In the sidebar to the left, click `Settings` under the `BetterDiscord` group. BetterDiscord’s settings page will display.

<br clear="right" />
<br />

3. <img width="800" align="right" src="https://i.imgur.com/48Re5kj.png" />In the main panel to the right, expand the `Developer Settings` group if necessary, and toggle `DevTools` to enabled.

<br clear="right" />
<br />

4. Press <kbd>Esc</kbd>. The settings page will close.

5. Proceed from step two of either the [storage inspector method](#chromium-storage-inspector-method) or [network monitor method](#chromium-network-monitor-method) for Chromium.

<a name="footnote1">1</a>: Enabling 2FA will also void all tokens. To emphasize, *the act of enabling 2FA will void all tokens; simply having 2FA enabled does not passively void tokens.* If you do not have 2FA enabled, you may enable 2FA as an alternative to changing your password. If you already have 2FA enabled, disabling will also void all tokens. However, rather than putting your account at risk (even if only for a few moments), you're encouraged to just change your password.