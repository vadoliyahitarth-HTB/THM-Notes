In Bash, wildcards—also known as **globbing patterns**—are ==special characters used to match files, directories, or strings based on pattern rules==

|Wildcard|What It Matches|Example Pattern|Example Matches|
|---|---|---|---|
|`*`|**Zero or more** characters of any kind|`*.png`|`cat.png`, `logo.png`, `.png`|
|`?`|**Exactly one** character of any kind|`file?.txt`|`file1.txt`, `fileA.txt`|
|`[...]`|**Any single character** listed inside the brackets|`file[13].txt`|`file1.txt`, `file3.txt`|
|`[a-z]`|**Any single character** within the specified alphanumeric range|`doc[1-5].pdf`|`doc1.pdf`, `doc3.pdf`, `doc5.pdf`|
|`[!...]` or `[^...]`|**Any single character NOT** listed inside the brackets|`file[!0-9].txt`|`fileA.txt`, `file-.txt`|