# RecallGate

**Build a small moment of intention before opening Instagram or YouTube Shorts.** RecallGate places an active-recall checkpoint between you and selected social-media feeds: answer three flashcard questions correctly, and the site is unlocked for 15 minutes.

> **Current project status:** RecallGate is a Manifest V3 Chrome extension intended for local installation. It is not currently described as a published Chrome Web Store extension.

## What it does

RecallGate helps make opening distracting feeds a deliberate choice rather than an automatic habit.

- **Instagram gate:** redirects Instagram page navigations to a short recall quiz while the extension is locked.
- **YouTube Shorts gate:** blocks direct Shorts navigation and also checks YouTube's single-page navigation, so opening a Short from within YouTube is covered.
- **Active-recall checkpoint:** requires three correct answers before access is granted.
- **Your own flashcards:** add question-and-answer pairs from the extension popup.
- **15-minute unlock:** after three correct answers, the requested destination opens and remains unlocked for 15 minutes.
- **Live status:** the popup displays whether the extension is locked or unlocked and shows the remaining unlock time.
- **Lock immediately:** end an active unlock window from the popup at any time.
- **Automatic re-lock:** the extension re-enables its blocking rules when the 15-minute window expires, including after the background service worker restarts.

## How the quiz works

1. Open Instagram or a YouTube Shorts URL while RecallGate is locked.
2. RecallGate displays its quiz page.
3. Answer the questions one at a time. An incorrect answer can be tried again.
4. Answer all three correctly to unlock the requested site for 15 minutes.
5. When the timer expires, the gate becomes active again.

Answers are checked without regard to capitalization or spaces at the beginning or end. They otherwise need to match the saved answer.

### Flashcard selection

Open the RecallGate toolbar popup and add a question with its answer. The extension stores your cards in Chrome's local extension storage.

The quiz uses the first three valid custom cards in the order they were saved. If fewer than three valid custom cards are available, built-in questions fill the remaining places. If no custom cards have been saved, the built-in questions are used. The popup currently supports adding cards; it does not provide controls to edit or delete individual cards.

## Installation

You can install RecallGate locally in Chrome. No Node.js, npm packages, build command, or external service is required to run the extension.

### 1. Download the project

1. Open this GitHub repository.
2. Click **Code** → **Download ZIP**.
3. Extract the ZIP file to a folder on your computer.

Alternatively, clone the repository:

```bash
git clone https://github.com/A1shwAryA123/RecallGate.git
```

### 2. Generate the extension icons

The manifest references three PNG files in an `icons/` directory. The repository includes a browser-based icon generator so you can create them without installing any packages.

1. In the extracted project folder, open `generate-icons-inline.html` in Chrome (double-clicking the file should open it in your browser).
2. Click **Download All Icons**.
3. Create a folder named `icons` in the project root, if it does not already exist.
4. Move the three downloaded PNG files into that folder.
5. Check that the filenames are exactly:

```text
icons/
├── icon16.png
├── icon48.png
└── icon128.png
```

Keep these files inside the `icons` folder. Chrome expects the paths declared in `manifest.json` to exist when loading the extension.

### 3. Load RecallGate in Chrome

1. Open Google Chrome.
2. Visit `chrome://extensions`.
3. Turn on **Developer mode** using the toggle near the top-right corner.
4. Click **Load unpacked**.
5. Select the project folder that contains `manifest.json` (the `RecallGate` folder itself, not its parent folder and not the `icons` folder).
6. RecallGate should now appear in your extensions list.
7. Optionally, click the puzzle-piece **Extensions** button in Chrome and pin RecallGate to the toolbar for quick access.

### 4. Start using it

1. Click the RecallGate icon in the Chrome toolbar.
2. Add your own question-and-answer flashcards in the popup. For the most personalized quiz, save at least three cards.
3. Visit Instagram or open a YouTube Shorts link.
4. Answer the three questions to continue.

## Project structure

After generating the icons, the project should look like this:

```text
RecallGate/
├── icons/
│   ├── icon16.png
│   ├── icon48.png
│   └── icon128.png
├── background.js
├── content.js
├── gate.html
├── gate.js
├── generate-icons-inline.html
├── generate-icons.js
├── manifest.json
├── popup.html
├── popup.js
├── rules.json
└── README.md
```

## Permissions

RecallGate uses the following Chrome extension permissions, declared in `manifest.json`:

| Permission | Why it is used |
|---|---|
| `declarativeNetRequest` | Redirects matching page navigations to the RecallGate quiz page. |
| `declarativeNetRequestWithHostAccess` | Supports applying the request rules to the permitted website hosts. |
| `storage` | Saves custom flashcards and the unlock-expiration timestamp locally in the browser. |
| `alarms` | Schedules the end of the 15-minute unlock window so the blocking rules can be restored. |
| Instagram and YouTube host access | Allows the extension to apply its rules to Instagram and YouTube pages. |

The extension's host permissions are limited in the manifest to `instagram.com` and `youtube.com` subdomains. The content script is registered for YouTube pages to handle Shorts navigation inside YouTube's single-page app.

## Privacy

The supplied source code stores the flashcards and unlock state using `chrome.storage.local`. The supplied implementation does not include an account system, analytics integration, or a remote server for sending flashcard content. Your saved cards are intended to remain in the browser's extension storage.

As with any browser extension, review the source code and permissions before installing it. Removing the extension or clearing its local extension data may remove your saved flashcards and unlock state.

## Troubleshooting

**Chrome says the manifest or an icon file is missing**

- Make sure you selected the folder containing `manifest.json`.
- Confirm that the `icons` folder exists in that same folder.
- Confirm that `icon16.png`, `icon48.png`, and `icon128.png` are inside `icons/` and spelled exactly as shown.

**The extension does not appear to block a page**

- Confirm RecallGate is enabled at `chrome://extensions`.
- Reload the extension from the Extensions page after changing project files.
- Make sure you are testing Instagram or a YouTube Shorts URL. Regular YouTube videos are not targeted by the current rules.

**I changed the code but Chrome still shows the old behavior**

- Open `chrome://extensions` and click the reload icon on the RecallGate card.
- Refresh the website tab and test again.

**I want to end the unlock early**

- Open the RecallGate popup and click **Lock Immediately**.

## Development notes

- Built with plain JavaScript, HTML, and CSS.
- Uses Chrome Extension Manifest V3.
- The `generate-icons.js` file is a small documentation/helper stub; use `generate-icons-inline.html` to generate the PNG icons in a browser.
- No runtime package installation is needed.

## Contributing

Suggestions, bug reports, and pull requests are welcome. If you find an issue, please include the Chrome version, steps to reproduce it, and any relevant error shown on `chrome://extensions`.

## Disclaimer

RecallGate is a personal productivity aid, not a guaranteed way to limit screen time. It currently targets Instagram page navigations and YouTube Shorts; it does not claim to block every route, app, browser, or way of accessing those services.
