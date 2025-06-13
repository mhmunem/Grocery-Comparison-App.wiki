---
title: How to Use the commitlint Extension in VS Code
---

# Tutorial: How to Use the `commitlint` Extension in VS Code

The `commitlint` extension for Visual Studio Code helps enforce commit message conventions by integrating [commitlint](https://github.com/conventional-changelog/commitlint) directly into your commit workflow. Follow this guide to set up and use the extension effectively.

---

## Step 1: Install the Extension

1. Open Visual Studio Code.
2. Navigate to the Extensions view by clicking on the Extensions icon in the Activity Bar or pressing `Ctrl+Shift+X`.
3. Search for **commitlint** in the Extensions Marketplace.
4. Click **Install** on the extension titled `commitlint` by Josh Bolduc.
   - Alternatively, you can install it directly from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=joshbolduc.commitlint).

---

## Step 2: Write Commit Messages in VS Code

The extension works with both the built-in SCM input and the full editor for commit messages.

**Option A:**

1. Open the Source Control view in VS Code (Ctrl+Shift+G).
2. Write your commit message in the input. 
3. The extension will automatically lint your commit message and highlight any issues.

**Option B:**

1. Open the Source Control view in VS Code (Ctrl+Shift+G).
2. Leave the input blank.
3. VS Code will open a new tab to type your commit message.
4. Save the file and close the tab.
5. The extension will automatically lint your commit message and highlight any issues.