# How to Change the Language

Wenti has two interface languages:

- **Chinese**
- **English**

The language setting controls both the **interface** and the **news language**. It does not automatically follow the operating system language, and it is not tied to an account.

<p>
  <img src="assets/settings-en.png" width="300" alt="Settings screen with Language options">
</p>

## Quick answer

1. Open the top navigation.
2. Select **Settings**.
3. Find the **Language** section.
4. Select **English** or **Chinese**.
5. Wait a moment while the news feed refreshes.

The app saves the choice on the current device. The next time you open it, the same language is used.

## Step by step

### 1. Open Settings

Use the third tab in the top navigation:

```text
Learn    Quiz    Settings
```

The current language does not change the position of this tab.

### 2. Find the Language section

The section is labeled **Language** and shows **Interface language** on the right.

You will see two buttons:

- **Chinese** — Chinese interface and Chinese news
- **English** — English interface and English news

### 3. Select a language

Tap or click **English** or **Chinese**.

The selected language is highlighted. The app then:

- changes interface labels;
- changes the document language attribute;
- clears the current feed state;
- loads news sources for the selected language;
- shows a short confirmation message.

### 4. Wait for the news to refresh

Switching language triggers a new feed request. The previous feed is not reused because the source set is different.

If the connection is slow, the interface changes first and the news list shows a loading state.

## What changes

### Interface

Navigation, buttons, section titles, reading hints, quiz labels, errors and settings are translated.

### News sources

| Language | Sources |
|---|---|
| Chinese | China News Service channels and UN News Chinese |
| English | UN News, NPR World, CGTN China and CGTN World |

The English feed currently keeps the last seven days. The Chinese mode also supports the archive / older-news entry.

### Default region

When switching to English, the region switches to **World**. You can change it back to **China** at any time.

### Course

If you are using the Chinese PEP course when you switch to English, the app automatically selects **A-Level**. This avoids a mixed state of English interface + English news + Chinese PEP concepts.

You can change the course afterward:

- A-Level
- AP
- IB
- PEP

If you switch back to PEP while the interface is English, grade filtering becomes available again. The textbook content will still be shown in its original Chinese.

### Quiz

The quiz resets when the language changes. New questions use the current language and course. A quiz in progress is not preserved across a language switch.

### Search and cache

Search results and feed caches are language-specific. Switching languages does not mix Chinese and English results.

## What does not change

### Textbook content

Textbook passages, curriculum points and textbook locations are **not machine-translated**.

In English mode, international course concepts are already in English. If you choose PEP in English mode, the textbook content remains Chinese.

### Party history

The Party-history timeline and its historical summaries remain in their original Chinese. They are source material, not interface copy.

### Study notes

Saved notes remain in the browser. The notes screen interface changes language, but the saved passages themselves are not translated or rewritten.

Notes are stored only on the current browser/device and are not uploaded.

## Switch back to Chinese

Repeat the same steps:

1. **Settings**
2. **Language**
3. **Chinese**

The app reloads the Chinese feed. If the course is currently A-Level, AP or IB, it stays on that course; choose **PEP** manually if you want the Chinese textbook and grade filter.

## Android and iOS

The Android and iOS apps use the same web interface, so the language switch is in the same place:

1. Open the app.
2. Go to **Settings**.
3. Select **Language**.
4. Choose **English** or **Chinese**.

The setting is stored in the WebView's local storage for that app installation. It is separate from the server address setting.

### Android

- The server address is changed under the Android-specific settings item.
- Clearing the app's data or reinstalling resets both the server address and the language.
- Changing the phone's system language does not change Wenti's language.

### iOS

- The server address is changed under the App server address item.
- Deleting the app and reinstalling resets the language.
- Changing the iPhone or iPad system language does not change Wenti's language.

### PWA

A home-screen PWA may have its own storage container, separate from the Safari tab. If the language looks different between the two, set it once in each surface.

## Persistence and reset

The choice is saved in browser local storage under this key:

```text
wenshi-news-lang-v1
```

Values are stored as `"zh"` or `"en"`.

The setting is local to:

- the current browser profile; or
- the current WebView app installation.

It is not synced to another device or another browser.

The language resets to Chinese when:

- site data / app data is cleared;
- the browser profile is removed;
- the app is uninstalled and reinstalled;
- private browsing storage is discarded.

## Troubleshooting

### The interface changed, but the news did not

Wait for the feed request to finish, then refresh. The English source set can be slower than the Chinese source set.

Check the source status in **Settings** and confirm that the device can reach the news sources.

### The news is still in Chinese after choosing English

- Confirm that **English** is highlighted under **Language**.
- Refresh the page.
- Check whether the feed is showing an old cached result.
- On mobile, confirm that you changed the language inside Wenti, not only the system language.

### The textbook is still in Chinese after choosing English

This is expected. The interface and news change language; textbook and history content remain in the original language. Choose an international course (A-Level, AP or IB) for English course concepts.

### The course changed to A-Level automatically

This is intentional when switching from PEP to English. Select AP, IB or PEP again under **Curriculum** if needed.

### The language resets after restarting

The browser or WebView may be clearing local storage. Check:

- private / incognito mode;
- "clear data on exit" browser settings;
- iOS or Android app data cleanup;
- a different browser profile.

### Two tabs show different languages

Both tabs share local storage, but an already-open tab may still display its previous rendered state. Refresh the tab or switch tabs after changing the setting.

## For developers

The language switch is implemented in the front end:

- `web/app.js`
  - `state.lang`
  - `setLanguage('zh' | 'en')`
  - `applyLanguage()`
  - `LANG_KEY = 'wenshi-news-lang-v1'`
- The Settings buttons dispatch:

```html
<button data-action="set-lang" data-lang="en">English</button>
<button data-action="set-lang" data-lang="zh">Chinese</button>
```

- `EN_UI` contains the English translations for interface strings.
- News requests send `lang=en` or `lang=zh` to `/api/news`.
- Feed caches are separated by language.
- To add a new interface language, add the translation table, a language button, the language value handling in `setLanguage`, and a matching news source set in the server.

All interface changes should respect the current `state.lang`; do not hard-code Chinese strings in new UI code.
