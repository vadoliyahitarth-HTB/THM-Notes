_“PowerShell is a cross-platform task automation solution made up of a command-line shell, a scripting language, and a configuration management framework.”

PowerShell commands are known as `cmdlets` (pronounced `command-lets`)
## Basic Syntax: Verb-Noun
- `Get-Content`: Retrieves (gets) the content of a file and displays it in the console.
- `Set-Location`: Changes (sets) the current working directory.

---

# Aliases
==an alternate name, shorthand, or nickname for a command==.

Common Built-In Aliases

| Shorthand Alias      | Full PowerShell Cmdlet | What It Does                              |
| -------------------- | ---------------------- | ----------------------------------------- |
| `cd` / `sl`          | `Set-Location`         | Changes the current directory             |
| `ls` / `dir` / `gci` | `Get-ChildItem`        | Lists items in a directory                |
| `cat` / `gc`         | `Get-Content`          | Reads and displays the contents of a file |
| `rm` / `del`         | `Remove-Item`          | Deletes files or folders                  |

---
# Operators
`-eq` (i.e. "**equal to**") is part of a set of **comparison operators** that are shared with other scripting languages (e.g. Bash, Python). To show the potentiality of the PowerShell's filtering, we have selected some of the most useful operators from that list:

- `-ne`: "**not equal**". This operator can be used to exclude objects from the results based on specified criteria.
- `-gt`: "**greater than**". This operator will filter only objects which exceed a specified value. It is important to note that this is a strict comparison, meaning that objects that are equal to the specified value will be excluded from the results.
- `-ge`: "**greater than or equal to**". This is the non-strict version of the previous operator. A combination of `-gt` and `-eq`.
- `-lt`: "**less than**". Like its counterpart, "greater than", this is a strict operator. It will include only objects which are strictly below a certain value.
- `-le`: "**less than or equal to**". Just like its counterpart `-ge`, this is the non-strict version of the previous operator. A combination of `-lt`

example
`PS C:\Users\captain\Documents\captain-cabin> Get-ChildItem | Where-Object -Property "Extension" -eq ".txt" 

Directory: C:\Users\captain\Documents\captain-cabin`

Mode                 LastWriteTime         Length Name`
----                 -------------         ------ ----`
-a----          9/4/2024  12:50 PM              0 captain-boots.txt`
-a----          9/4/2024  12:14 PM            264 captain-hat.txt`
-a----          9/4/2024  12:14 PM            264 captain-hat2.txt`
-a----          9/4/2024  12:37 PM           2116 ship-flag.txt`
        
---
# Parameters


Invoke-Command -FilePath c:\scripts\test.ps1 -ComputerName Server01 
		The FilePath parameter specifies a script that is located on the local computer. The script runs on the remote computer and the results are returned to the local computer. 

invoke-Command -ComputerName Server01 -Credential Domain01\User01 -ScriptBlock { Get-Culture } 
		The ComputerName parameter specifies the name of the remote computer. The Credential parameter is used to run the command in the security context of Domain01\User01, a user who has permission to run commands. The ScriptBlock parameter specifies the command to be run on the remote computer.
-Like
-ComputerName
-FilePath
-ScriptBlock
-Credential
-Path
# Commands

| Command                    | Meaning / Description                                                                                                                 | More / Examples                                                                                                                                                         |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Get-Command**            | Gives list of commands                                                                                                                | `-CommandType "Function"` : displays only function type commands                                                                                                        |
| **Get-Help**               | Provides detailed information about cmdlets, including usage, parameters, and examples                                                |                                                                                                                                                                         |
| **Find-Module**            | To search for modules (collections of cmdlets) in online repositories like the PowerShell Gallery                                     |                                                                                                                                                                         |
| **Get-ChildItem**          | Lists the files and directories in a location                                                                                         | If you don't know, learn the `-Path` parameter                                                                                                                          |
| **Set-Location**           | Changes the current directory, bringing us to the specified path                                                                      | `PS C:\Users\captain> Set-Location -Path ".\Documents"`  <br>`PS C:\Users\captain\Documents>                                                                            |
| **New-Item**               | To create an item                                                                                                                     | _Syntax:_  <br>`New-Item -Path ".\captain-cabin\captain-wardrobe" -ItemType "Directory"`                                                                                |
| **Remove-Item**            | Deletes items/files (Empty in original)                                                                                               |                                                                                                                                                                         |
| **Copy-Item**              | Copies items/files (Empty in original)                                                                                                |                                                                                                                                                                         |
| **Move-Item**              | Moves items/files (Empty in original)                                                                                                 |                                                                                                                                                                         |
| **Get-Content**            | To read and display the contents of a file                                                                                            |                                                                                                                                                                         |
| **Sort-Object**            | Sorts objects (type like length)                                                                                                      | To address a group or find something inside a group                                                                                                                     |
| **Where-Object**           | ==**Filter data in the pipeline** based on specific criteria==.                                                                       | It acts as a gatekeeper, inspecting a collection of objects passed from a previous command and only letting the objects that meet your defined conditions pass through. |
| **Select-Object**          | Used to select specific properties from objects or limit the number of objects returned                                               | It’s useful for refining the output to show only the details one needs.                                                                                                 |
| **Select-String**          | Searches for text patterns within files                                                                                               | Similar to `grep` or `findstr` in Windows Command Prompt                                                                                                                |
| **Get-ComputerInfo**       | Retrieves comprehensive system information                                                                                            |                                                                                                                                                                         |
| **Get-LocalUser**          | Lists all the local user accounts on the system                                                                                       |                                                                                                                                                                         |
| **Get-NetIPAddress**       | Shows details for all IP addresses configured on the system, including those that are not currently active.                           |                                                                                                                                                                         |
| **Get-NetIPConfiguration** | Similar to the traditional `ipconfig` command                                                                                         | Provides detailed information about the network interfaces on the system, including IP addresses, DNS servers                                                           |
| Invoke-Command             | It can also be used to execute payloads or commands on target systems during an engagement by penetration testers—or attackers alike. | enables efficient remote management and—combining it with scripting—automation of tasks across multiple machines                                                        |

