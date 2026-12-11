The `nano` command in Linux launches GNU nano, ==a simple, lightweight, and modeless command-line text editor==. Unlike more complex editors like Vim or Emacs, `nano` does not require switching between different modes; you can start typing and editing text immediately. It is widely used by beginners and system administrators for making quick edits to configuration files or writing simple scripts directly in the terminal. [1, 2, 3, 4]

## 🚀 Basic Usage

To open or create a file, type `nano` followed by the file name: [3]

```bash
nano filename.txt
```

_If the file already exists, nano will open it; if it doesn't exist, nano will create a new buffer with that name._ [1]

- Editing System Files: If you are modifying files outside of your home directory (e.g., in `/etc/`), you must prepend `sudo` to gain write privileges: [2, 5]
    
    ```bash
    sudo nano /etc/hosts
    ```
    

---

## ⌨️ Essential Keyboard Shortcuts

All primary shortcuts are displayed at the bottom of the terminal screen. The caret symbol (`^`) represents the Ctrl key, and `M-` represents the Meta key (usually Alt on Windows/Linux or Esc on macOS). [1, 2, 3, 6]

|Action|Shortcut|Description|
|---|---|---|
|Save File|`Ctrl + O`|"WriteOut"—Saves the current file changes without closing.|
|Exit|`Ctrl + X`|Closes the editor. It will prompt you to save if there are pending changes.|
|Search Text|`Ctrl + W`|"Where Is"—Opens a prompt to look up a specific word or phrase.|
|Replace Text|`Ctrl + \`|Opens search-and-replace mode.|
|Cut Line|`Ctrl + K`|Deletes (cuts) the entire line the cursor is currently on.|
|Paste Line|`Ctrl + U`|Uncuts (pastes) the text stored in the cut buffer.|
|Go to Line|`Ctrl + _`|Prompts for a specific line number to jump to.|
|Get Help|`Ctrl + G`|Opens the built-in documentation viewer.|

---

## 🛠️ Advanced Startup Flags

You can customize how `nano` opens a file by passing flags directly into the command line:

- Open at a specific line: Great for debugging code errors.
    
    ```bash
    nano +50 script.py
    ```
    
- View-only mode: Opens the file in read-only mode to prevent accidental modifications. [7, 8]
    
    ```bash
    nano -v config.conf
    ```
    

## ⚙️ Permanent Customization

You can permanently change settings—such as enabling line numbers, adjusting tab spaces, or turning on syntax highlighting—by editing your user-specific configuration file: [1, 9]

```bash
nano ~/.nanorc
```

For example, adding `set linenumbers` inside this file will force `nano` to display line numbers every time it launches. [9, 10]
