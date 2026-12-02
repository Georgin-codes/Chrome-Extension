# Chrome Extension – Browser Workspace Manager

A Chrome extension that helps users organize browser tabs into workspaces, save important tabs, and restore browsing sessions whenever needed.

## Features

- **Save Tabs:** Save currently opened browser tabs for later use.
- **Organize Workspaces:** Group saved tabs into named workspaces.
- **Manage Tabs:** Select, view, and delete saved tabs.
- **Restore Workspaces:** Reopen all tabs belonging to a saved workspace in a new browser window.
- **Delete Workspaces:** Remove saved workspaces when they are no longer needed.
- **Local Storage:** Store tabs and workspace information using Chrome's local storage API.

## Technologies Used

- JavaScript
- HTML5
- CSS3
- Chrome Extensions API (Manifest V3)
- Chrome Tabs API
- Chrome Storage API

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/Georgin-codes/Chrome-Extension.git
   ```

2. Open Google Chrome and navigate to:

   ```text
   chrome://extensions/
   ```

3. Enable **Developer mode** in the top-right corner.

4. Click **Load unpacked**.

5. Select the cloned project folder.

6. The extension will appear in your Chrome toolbar.

## How to Use

1. Open the tabs you want to save.
2. Open the extension from the Chrome toolbar.
3. Select the tabs you want to organize.
4. Create a workspace and give it a name.
5. Save the selected tabs to that workspace.
6. Select a saved workspace whenever you want to reopen its tabs.
7. Delete individual tabs or entire workspaces when no longer needed.

## Project Structure

```text
Chrome-Extension/
│
├── manifest.json
├── popup.html
├── popup.js
├── style.css
└── background.js
```

*Note: Update the project structure above if your repository uses different filenames or folders.*

## What I Learned

- Building Chrome extensions using Manifest V3.
- Working with browser tabs through the Chrome Tabs API.
- Managing persistent data using Chrome Storage API.
- Handling asynchronous browser API operations.
- Debugging and troubleshooting extension functionality.
- Organizing application data into reusable workspaces.

## Future Improvements

- Add workspace search and filtering.
- Support workspace editing and renaming.
- Add automatic tab grouping.
- Improve workspace management and user interface.

## Author

**Georgin George**

[GitHub](https://github.com/Georgin-codes)
