# 🎮 steam-ai-filter - Hide AI Content on Steam

[![Download steam-ai-filter](https://img.shields.io/badge/Download-steam--ai--filter-brightgreen?style=for-the-badge&logo=github)](https://github.com/Ahmedhamdy796/steam-ai-filter/releases)
[![Made for Chrome](https://img.shields.io/badge/Made%20for-Chrome-orange?style=for-the-badge&logo=googlechrome)](https://github.com/Ahmedhamdy796/steam-ai-filter/releases)
[![License MIT](https://img.shields.io/badge/License-MIT-blueviolet?style=for-the-badge)](https://github.com/Ahmedhamdy796/steam-ai-filter/releases)

steam-ai-filter is a free browser extension for Chrome that helps you take back control of the Steam Store. More and more games now tell you up front that they use AI-generated content, but that little disclosure note is easy to miss while you are scrolling through the store. This extension finds those disclosures for you, then hides the games, marks them with a clear label, or lets them through — whichever you prefer.

It runs quietly in the background on your own computer. There is no account to create, no sign-up form, and nothing to configure before you start. Install it once, open Steam in Chrome, and the store looks cleaner straight away.

## ✨ What This Extension Does

The Steam Store shows a short AI disclosure on store pages for games that use AI-generated content. The problem is that you have to open every single game page to see it. steam-ai-filter reads those notes automatically and applies your chosen rule to every game it finds.

You get four ways to handle a game with an AI disclosure:

- **Hide it completely.** The game tile disappears from browsing pages, search results, and recommendation lists, so you never see it in the first place.
- **Mark it with a label.** The game stays visible but gets a clear, easy-to-read badge so you know what you are looking at before you click.
- **Fade it out.** A softer option: the tile stays in place but is visually dimmed so it no longer grabs your attention.
- **Let it through.** Add the game to your exception list and the extension will leave it completely alone, forever.

Everything is decided by you. The extension never blocks a game you have explicitly allowed.

## 🎯 Why People Use It

Some players simply do not want AI-generated art, writing, or voice work in the games they buy. Others are fine with it but want to know before they spend money. Either way, the information is there on Steam — it is just buried. This extension pulls it into view so you can make a quick, informed decision without opening dozens of tabs.

It is also handy for parents and gift-buyers who want a clear, at-a-glance signal while browsing the store.

## 🚀 Getting Started

This is the only step you need to follow.

**Visit this link to download the application:** https://github.com/Ahmedhamdy796/steam-ai-filter/releases

[![Download steam-ai-filter](https://img.shields.io/badge/Get%20It%20Now-steam--ai--filter-red?style=for-the-badge&logo=github)](https://github.com/Ahmedhamdy796/steam-ai-filter/releases)

When the page opens, you will see a list of available releases. The newest one is at the top. Click the download link next to the latest release and save the file to a folder you can find again, such as your Downloads folder.

You do not need to install Python, Node, or any developer tools. You do not need a command prompt.

## 🧩 Adding It to Chrome

Once the files are on your computer, you need to load the extension into Chrome. This takes about a minute and only has to be done once.

1. Open Google Chrome.
2. Type `chrome://extensions` into the address bar and press Enter.
3. Turn on **Developer mode** using the switch in the top-right corner of the page.
4. Click the **Load unpacked** button that appears.
5. Select the folder you extracted or downloaded from the releases page.
6. The steam-ai-filter card should now appear in your list of extensions with a toggle switch turned on.

If the card does not appear, make sure you selected the correct folder — the one that contains the extension's main files — and not a folder sitting one level above it.

## 🧭 How to Use It Day to Day

After installation, there is nothing to launch. The extension activates on its own whenever you visit the Steam Store in Chrome.

Open a Steam store page and browse as you normally would. Games with an AI disclosure will be handled according to your current setting. The default setting hides them, which is the safest starting point if you are unsure. You can change this at any time.

To change your preference, click the steam-ai-filter icon in your Chrome toolbar. A small panel opens with the main controls. Pick the mode you want and the change applies immediately — refresh the Steam tab if you want to see the difference right away.

## ⚙️ Settings and Options

The control panel is deliberately simple. Here is what each part does:

- **Mode selector.** Choose between hiding, labelling, fading, or off. Setting it to off keeps the extension installed but pauses all filtering, which is useful if you want a normal browsing session.
- **Exception list.** Add the name or store address of any game you want the extension to ignore permanently. This is perfect for a game you already own and enjoy, or one you have decided is fine.
- **Remove from exception list.** Pick any entry and click the remove button to bring the game back under normal filtering rules.
- **Clear local cache.** The extension remembers what it has already checked so it does not have to re-read the same pages again. Clearing the cache forces a fresh check of everything.
- **Count display.** See how many games have been hidden or marked since you started using it.

Settings are saved automatically. Closing the panel or the browser will not reset them.

## 🗂 Local Storage and Your Privacy

Everything steam-ai-filter knows stays inside your own Chrome browser. Your settings, your exception list, and the small cache of previously checked games are all stored on your computer.

There is no server, no analytics, no tracking pixel, and no account. The extension does not collect your browsing history, and it does not send anything anywhere. If you uninstall it, that stored data goes with it.

## 🛠 Troubleshooting

**The extension is installed but nothing changes on the Steam page.** Refresh the page first. If that does not help, open the extension panel and confirm the mode is not set to off.

**A game I want is being hidden.** Add it to your exception list. The change takes effect on the next page load.

**The extension disappeared after a Chrome update.** Chrome sometimes asks you to re-confirm extensions in Developer mode. Open `chrome://extensions`, find the card, and switch it back on.

**Games I know use AI are not being marked.** Steam occasionally changes how disclosures are written. Use the clear cache option, then refresh. If it persists, check the releases page for a newer version.

**I want to start completely fresh.** Remove the extension, then re-add it using the steps above. This wipes all settings and the cache.

## ❓ Frequently Asked Questions

**Is it free?** Yes. It is open source under the MIT License.

**Does it work on the Steam desktop app?** It is built for Chrome and Chrome-based browsers, so it works on the Steam website in your browser.

**Will it slow down browsing?** No. It does a very small amount of work per page and remembers what it has already seen.

**Do I need to keep Chrome open for it to work?** It only runs inside the browser, which is exactly where the Steam Store pages open.

**Can I use it on a Mac or Linux computer?** Yes, anywhere you can install the Chrome browser.

## 📄 License

Released under the MIT License. You are free to use, copy, modify, and share it.

Keywords: ai-disclosure, ai-generated-content, browser-extension, chrome-extension, content-filter, game-filter, manifest-v3, mit-license, steam, steam-ai-filter, steam-store, typescript