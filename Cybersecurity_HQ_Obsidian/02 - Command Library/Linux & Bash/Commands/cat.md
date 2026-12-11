The `cat` (short for concatenate) command in Linux is one of the most frequently used terminal utilities. Its primary purposes are to ==view file contents, combine multiple files, and create new files directly from the command line without opening a text editor==. [1, 2, 3]

## 1. Basic Usage

- View a single file: Prints the entire contents of a file to your terminal screen. [4, 5]
    
    ```bash
    cat filename.txt
    ```
    
- View multiple files: Displays the contents of multiple files sequentially in the order they are listed. [1, 3]
    
    ```bash
    cat file1.txt file2.txt
    ```
    

## 2. Creating and Modifying Files

- Create a new file: This allows you to type text directly into the terminal. Press `Enter` and then `Ctrl + D` on a new line to save and exit. Note that this will overwrite the file if it already exists. [1, 3]
    
    ```bash
    cat > newfile.txt
    ```
    
- Append text to an existing file: Adds new lines to the end of a file without destroying the current content. [1, 3]
    
    ```bash
    cat >> existingfile.txt
    ```
    

## 3. Concatenating (Merging) Files

- Merge into a new file: Combines the contents of `file1.txt` and `file2.txt` into a brand new third file. [1, 3]
    
    ```bash
    cat file1.txt file2.txt > combined.txt
    ```
    
- Append one file to another: Copies everything from `file1.txt` and appends it to the very bottom of `file2.txt`. [1]
    
    ```bash
    cat file1.txt >> file2.txt
    ```
    

## 4. Common Options (Flags)

|Flag|Description|Example|
|---|---|---|
|`-n`|Numbers all output lines.|`cat -n file.txt`|
|`-b`|Numbers only non-empty lines.|`cat -b file.txt`|
|`-s`|Squeezes multiple consecutive blank lines into a single blank line.|`cat -s file.txt`|
|`-T`|Displays TAB characters as `^I`.|`cat -T file.txt`|
|`-v`|Shows hidden/non-printing characters (useful for identifying Windows `^M` line endings).|`cat -v file.txt`|
|`-A`|Shows all hidden formatting (equivalent to `-vET`).|`cat -A file.txt`|

## 💡 Pro-Tip: When _not_ to use `cat`

- Large Files: Because `cat` dumps an entire file onto the terminal at once, it is inefficient for large logs or documents. Use interactive pagers like `less` or `more` instead to scroll comfortably. [3, 5]
- Reverse Order: If you want to see a file backwards (bottom line first), use the companion command `tac`. [1, 3]

If you are looking to do something specific with your files, let me know:

- Are you trying to filter or search for specific text inside a file?
- Do you need to stream or pipe this data into another Linux command?

I can give you the exact command syntax you need!

  

[1] [https://www.geeksforgeeks.org](https://www.geeksforgeeks.org/linux-unix/cat-command-in-linux-with-examples/)

[2] [https://kodekloud.com](https://kodekloud.com/blog/linux-cat-command/)

[3] [https://linuxize.com](https://linuxize.com/post/linux-cat-command/)

[4] [https://www.youtube.com](https://www.youtube.com/shorts/Bp-FCYLario)

[5] [https://contabo.com](https://contabo.com/blog/linux-cat-command/)