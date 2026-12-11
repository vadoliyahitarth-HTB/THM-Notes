The `echo` command in Linux is ==a built-in shell utility used to display lines of text, print environment variables, and write data to files==. It is one of the most fundamental commands used in daily terminal operations and bash scripting. [1, 2, 3]

## 🛠️ Basic Syntax

```bash
echo [options] [string]
```

---

## 💡 Common Use Cases & Examples

## 1. Displaying a Line of Text

By default, `echo` prints the text you provide followed by a new line. [4, 5]

```bash
echo "Hello, World!"
# Output: Hello, World!
```

## 2. Printing Variables

You can display the value of environment variables or custom shell variables by prefixing the variable name with a `$`. [2, 6]
(calling a variable)
```bash
echo "My current user is: $USER"
echo "My home directory is: $HOME"
```

> ⚠️ Double vs. Single Quotes: Double quotes (`"`) allow variables to expand. Single quotes (`'`) treat everything as a literal string.
> 
> - `echo "$USER"` outputs `username`.
> - `echo '$USER'` outputs `$USER`.
> 
> [7]

## 3. Writing and Appending to Files (Redirection)

You can combine `echo` with redirection operators to manage file contents: [3, 8]

- Overwrite (`>`): Creates a new file or overwrites an existing file's contents. [1, 3]
    
    ```bash
    echo "This is line 1" > output.txt
    ```
    
- Append (`>>`): Adds text to the bottom of an existing file without deleting its current contents. [1, 3]
    
    ```bash
    echo "This is line 2" >> output.txt
    ```
    

## 4. Displaying the Output of Other Commands

You can embed other Linux commands inside `echo` using `$()`. [9]

```bash
echo "Today's date is: $(date)"
```

## 5. Listing Files (Wildcard Expansion)

Using a wildcard `*` with `echo` acts similarly to a basic `ls` command by listing all files in the current working directory. [1, 10]

```bash
echo *
```

---

## ⚙️ Command Options

|Option|Description|Example|
|---|---|---|
|`-n`|Omit the trailing newline. The cursor stays on the same line.|`echo -n "Hello "`|
|`-e`|Enable interpretation of backslash escapes (needed for special characters like `\n` or `\t`).|`echo -e "Line1\nLine2"`|
|`-E`|Disable backslash escapes (default behavior).|`echo -E "Line1\nLine2"`|

## 🔑 Useful Escapes (Requires `-e`)

When using `echo -e`, you can format your text with the following escape characters: [4, 11]

- `\n` – Inserts a new line.
- `\t` – Inserts a horizontal tab.
- `\b` – Inserts a backspace (removes the previous character).
- `\c` – Suppresses further output (stops printing anything past this point). [1, 4, 10]

```bash
echo -e "Default\tTabbed\nNext Line"
```

I can help you build a bash script using `echo` or show you how to add color to terminal text. What are you looking to create?

  

[1] [https://www.geeksforgeeks.org](https://www.geeksforgeeks.org/linux-unix/echo-command-in-linux-with-examples/)

[2] [https://www.hostinger.com](https://www.hostinger.com/au/tutorials/echo-command-linux/)

[3] [https://gitbybit.com](https://gitbybit.com/gitopedia/command-line/echo)

[4] [https://man7.org](https://man7.org/linux/man-pages/man1/echo.1.html)

[5] [https://www.youtube.com](https://www.youtube.com/watch?v=CpNQwXvzDTk&t=6)

[6] [https://www.youtube.com](https://www.youtube.com/watch?v=S_ySzMHxMjw)

[7] [https://www.geeksforgeeks.org](https://www.geeksforgeeks.org/linux-unix/shell-script-to-show-the-difference-between-echo-shell-and-echo-shell/)

[8] [https://www.youtube.com](https://www.youtube.com/shorts/7vxOidPANXc)

[9] [https://bash.cyberciti.biz](https://bash.cyberciti.biz/guide/Echo_Command)

[10] [https://www.tecmint.com](https://www.tecmint.com/echo-command-in-linux/)

[11] [https://www.w3schools.com](https://www.w3schools.com/bash/bash_echo.php)