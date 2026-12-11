# Types of shell in Linux

Like the Command Prompt and PowerShell in Windows OS, Linux has different types of shells available, each with its own features and characteristics.

Multiple shells are installed in different Linux distributions. To see which shell you are using, type the following command:

Current Shell

```shell-session
user@tryhackme:~$ echo $SHELL
/bin/bash
```

You can also list down the available shells in your Linux OS. The file `/etc/shells` contains all the installed shells on a Linux system. You can list down the available shells in your Linux OS by typing `cat /etc/shells` in the terminal:

Available Shells

```shell-session
user@tryhackme:~$ cat /etc/shells
# /etc/shells: valid login shells
/bin/sh
/bin/bash
/usr/bin/bash
/bin/rbash
/usr/bin/rbash
/bin/dash
/usr/bin/dash
/usr/bin/tmux
/usr/bin/screen
/bin/zsh
/usr/bin/zsh
```

To switch between these shells, you can type the shell name that is present on your OS, and it will open for you, as can be seen below:

Switch Shell

```shell-session
user@tryhackme:~$ zsh
tryhackme% 
```

If you want to permanently change your default shell, you can use the command: `chsh -s /usr/bin/zsh`. This will make this shell as the default shell for your terminal.

There are many types of Linux shells.

| Feature                 | Bash                                                                                                                           | Fish                                                                                     | Zsh                                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Full Name**           | The full form of Bash is Bourne Again Shell.                                                                                   | The full form of Fish is Friendly Interactive Shell.                                     | The full form of Zsh is Z Shell.                                                                                          |
| **Scripting**           | It offers widely compatible scripting with extensive documentation available.                                                  | It has limited scripting features as compared to the other two shells.                   | It offers an excellent level of scripting, combining the traditional capabilities of Bash shell with some extra features. |
| **Tab completion**      | It has a basic tab completion feature.                                                                                         | It offers advanced tab completion by giving suggestions based on your previous commands. | Its tab completion capability can be extended heavily by using plugins.                                                   |
| **Customization**       | Basic level of customization.                                                                                                  | It offers some good customization through interactive tools.                             | Advanced customization through oh-my-zsh framework.                                                                       |
| **User friendliness**   | It is less user-friendly, but being a traditional and widely used shell, its users are quite familiar and comfortable with it. | It is the most user-friendly shell.                                                      | It can be highly user-friendly with proper customization.                                                                 |
| **Syntax highlighting** | The syntax highlighting feature is not available in this shell.                                                                | The syntax highlighting is built-in to this shell.                                       | The syntax highlighting can be used with this she                                                                         |
# Commands


| Command                                    | Meaning                                                                                                                                                      | More                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| pwd                                        | print working directory                                                                                                                                      |                                                                            |
| [[SSH]]                                    | to connect diff machine                                                                                                                                      |                                                                            |
| cd                                         | change directory                                                                                                                                             |                                                                            |
| ls                                         | listing things on that directory                                                                                                                             |                                                                            |
| [[cat]]                                    | read/write a text file                                                                                                                                       |                                                                            |
| [[grep]]                                   | search for any word or pattern inside a file                                                                                                                 |                                                                            |
| [[Echo]]                                   | used to display lines of text, print environment variables, and write data to files                                                                          | like printf function in c                                                  |
| chsh                                       | to change shell permenetly                                                                                                                                   | chsh -s /path/to/shell [username]<br>                                      |
| history                                    | see previous commands                                                                                                                                        |                                                                            |
| nano                                       | text editor                                                                                                                                                  | [[Nano-texteditor]]                                                        |
| read                                       | input                                                                                                                                                        | like scanf func in c                                                       |
| #                                          | comment                                                                                                                                                      |                                                                            |
| for while                                  | looping                                                                                                                                                      |                                                                            |
| ifconfig                                   | used to view and manage TCP/IP network settings in Windows                                                                                                   |                                                                            |
| nslookup                                   |                                                                                                                                                              |                                                                            |
| ftp                                        | [[FTP-transfering files]]                                                                                                                                    |                                                                            |
|                                            | SMTP-an email client sends its messages by relying on SMTP<br>POP3-retrieves them using POP3<br>IMAP-allows synchronizing read, moved, and deleted messages. | [[SMTP POP3 IMAP]]<br>there are commads to use these protocols in terminal |
| [[tcpdump]]                                |                                                                                                                                                              |                                                                            |
| [[Nmap]]                                   |                                                                                                                                                              |                                                                            |
| [[Hashing Basics Tools\|Hashcat and John]] |                                                                                                                                                              |                                                                            |
| john                                       | [[John the Ripper]]                                                                                                                                          |                                                                            |
| unshadow                                   | [[4. Unshadow]]                                                                                                                                              |                                                                            |
| rar2john                                   | [[11. John Sub-tool — rar2john]]                                                                                                                             |                                                                            |
| zip2john                                   | [[10. John Sub-tool — zip2john]]                                                                                                                             |                                                                            |
| ssh2john                                   | [[12. John Sub-tool — ssh2john]]                                                                                                                             |                                                                            |
| hashid                                     | hashid ''                                                                                                                                                    |                                                                            |
