---
type: command
environment: Linux / Bash
category: text search
status: practiced-example
tags:
  - command
  - linux
  - logs
---

# Linux - grep

> [!summary] In one sentence
> Finds lines in text that match a pattern. In text file

## When would I use it?

Search a sample log or text file for a word or pattern.

## Syntax

```bash
grep [options] "pattern" filename
```

## Examples

```bash
grep "failed" sample.log
grep -i "failed" sample.log
```

- The first searches for the lowercase text `failed`.
- `-i` makes the match case-insensitive.


### How `grep` Communicates with Bash (Exit Status)

Unlike many commands that output text, `grep`'s primary job in scripts is to return an **exit code**:

- **`0`** = Match found (Evaluates to `true` in an `if` statement).
    
- **`1`** = No match found (Evaluates to `false`).
    
- **`2`** = An error occurred (e.g., file not found or permission denied).

## Expected output

Matching lines from `sample.log`. If there are no matches, grep normally prints no matching lines.

Common `grep` Options

| **Option**       | **What it does**                                                                                                |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| **`-i`**         | **Case-insensitive search.** Matches `Error`, `ERROR`, and `error`.                                             |
| **`-r` or `-R`** | **Recursive search.** Searches all files in a directory and its subdirectories.                                 |
| **`-n`**         | **Show line numbers.** Prints the line number where the match was found alongside the text.                     |
| **`-q`**         | **Quiet / Silent mode.** Prints nothing to the screen. Only returns an exit status (Success = `0`, Fail = `1`). |
| **`-v`**         | **Invert match.** Prints lines that _do not_ match the pattern.                                                 |
| **`-c`**         | **Count matches.** Prints only the total number of matching lines.                                              |
| **`-w`**         | **Match whole word only.** Prevents partial matches (e.g., searching for `cat` won't match `concatenate`).      |


```
#!/bin/bash

# Defining the directory to search our flag
directory="/var/log"

# Defining the flag to search
flag="thm-flag01-script"

echo "Flag search in directory: $directory in progress..."

# Enable nullglob so the loop doesn't fail if no files match
shopt -s nullglob

# Defining for loop to iterate over all the files with .log extension

for file in "$directory"/*.log; do
    
    # Check if the file contains the flag
    
    if grep -q "$flag" "$file"; then
        
        # Print the filename
        echo "Flag found in: $(basename "$file")"
    fi
done