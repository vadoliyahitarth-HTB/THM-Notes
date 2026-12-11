The Linux `ftp` command ==opens an interactive command-line interface used to connect to a File Transfer Protocol (FTP) server, navigate directories, and transfer files between a local machine and a remote system==. [1]


Example commands defined by the FTP protocol are:

- `USER` is used to input the username
- `PASS` is used to enter the password
- `RETR` (retrieve) is used to download a file from the FTP server to the client.
- `STOR` (store) is used to upload a file from the client to the FTP server.

FTP server listens on TCP port 21 by default; data transfer is conducted via another connection from the client to the server.

In the terminal below we executed the command `ftp 10.49.179.163` to connect to the remote FTP server using the local `ftp` client. Then we went through the following steps:

- We used the username `anonymous` to log in
- We didn’t need to provide any password
- Issuing `ls` returned a list of files available for download
- `type ascii` switched to ASCII mode as this is a text file
- `get coffee.txt` allowed us to retrieve the file we want


## Connecting to an FTP Server

To start a session, pass the server's IP address or hostname directly to the command: [1, 2]

```bash
ftp ://example.com
```

You will be prompted to enter your username and password to complete the login. Never include passwords directly in the execution command to avoid exposing them in your terminal history. [1, 2]

---

## Essential FTP Subcommands

Once connected, the prompt changes to `ftp>`. You can use the following built-in navigation and transfer commands: [1, 3]

|Command|Action|
|---|---|
|`ls` or `dir`|Lists files and folders in the remote directory.|
|`pwd`|Displays the current remote directory path.|
|`cd [dir]`|Changes the remote directory.|
|`lcd [dir]`|Changes the local directory on your machine (where files are saved or read from).|
|`ascii`|Sets file transfer to text mode (useful for `.txt`, `.html`).|
|`binary`|Sets file transfer to binary mode (required for images, zip files, and executables).|
|`get [file]`|Downloads a single file from the remote server to your local machine.|
|`mget [wildcard]`|Downloads multiple files matching a pattern (e.g., `mget *.pdf`).|
|`put [file]`|Uploads a single file from your local machine to the remote server.|
|`mput [wildcard]`|Uploads multiple files simultaneously.|
|`bye` or `quit`|Closes the connection and exits the FTP interface.|

---

## Standard Command-Line Options

When launching the command from your terminal, you can modify its behavior using standard flags: [4]

- `-p` : Enables passive data transfer mode, which helps bypass client-side firewalls. [2, 4]
- `-i` : Turns off interactive confirmation prompts during multi-file transfers (`mget`/`mput`). [3, 4]
- `-n` : Restrains the client from attempting an automatic login upon initial connection. [3, 4]
- `-v` : Verbose mode; displays all server responses and transfer statistics. [3, 4]

_(Note: Standard FTP transmits passwords and data in unencrypted plain text. For secure configurations, consider using SFTP or FTPS.)_ [1]

If you need help setting this up, let me know:

- Are you trying to connect to an external server or set up your own FTP server?
- Do you need assistance with automating a file transfer script?

  

[1] [https://www.linuxfordevices.com](https://www.linuxfordevices.com/tutorials/linux/ftp-command-in-linux)

[2] [https://superuser.com](https://superuser.com/questions/368084/connecting-to-ftp-via-the-linux-command-line)

[3] [https://ibg.colorado.edu](http://ibg.colorado.edu/~lessem/psyc5112/usail/man/linux/ftp.1.html)

[4] [https://www.solarwinds.com](https://www.solarwinds.com/serv-u/tutorials/ftp-commands-for-linux-unix)