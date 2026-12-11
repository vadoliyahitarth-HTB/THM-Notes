
Tags: #cybersecurity #cheatsheet #john-the-ripper #password-cracking

## 1. Basic Commands

|Command|Purpose|
|---|---|
|`john`|Check John installation / usage|
|`john --help`|Display help|
|`john --list=formats`|List supported hash formats|
|`john --show hashes.txt`|Display recovered passwords|
|`john --wordlist=wordlist.txt hashes.txt`|Dictionary attack|
|`john --single hashes.txt`|Single Crack Mode|

## 2. Wordlist Mode

**Syntax:**

```
john --wordlist=<wordlist_path> <hash_file>
```

**Example:**

```
john --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
```

## 3. Format-Specific Cracking

**Syntax:**

```
john --format=<format> --wordlist=<wordlist> <hash_file>
```

**Examples:**

```
# MD5
john --format=raw-md5 --wordlist=rockyou.txt hashes.txt

# SHA-1
john --format=raw-sha1 --wordlist=rockyou.txt hashes.txt

# NTLM
john --format=NT --wordlist=rockyou.txt hashes.txt

# SHA-512 Crypt
john --format=sha512crypt --wordlist=rockyou.txt hashes.txt
```

**Find formats:**

```
john --list=formats
john --list=formats | grep -iF "md5"
```

## 4. Single Crack Mode

Uses username-related information and mangling rules to generate password candidates.

**Syntax:**

```
john --single --format=<format> <hash_file>
```

**Example:**

```
john --single --format=raw-sha256 hashes.txt
```

**Required input format:**

```
username:hash
```

Example:

```
mike:1efee03cdcb96d90ad48ccc7b8666033
```

## 5. Custom Rules

Custom rules are defined in:

```
john.conf
```

Common locations:

```
/opt/john/john.conf
/etc/john/john.conf
```

**Rule structure:**

```
[List.Rules:RuleName]
<rule_definition>
```

**Common modifiers:**

|Modifier|Purpose|
|---|---|
|`c`|Capitalize word|
|`Az`|Append characters|
|`A0`|Prepend characters|

**Character sets:**

|Syntax|Meaning|
|---|---|
|`[0-9]`|Numbers|
|`[a-z]`|Lowercase|
|`[A-Z]`|Uppercase|
|`[a]`|Character a|
|`[!$@]`|Listed symbols|

**Use custom rule:**

```
john --wordlist=rockyou.txt --rule=RuleName hashes.txt
```

## 6. Sub-tools

### A. unshadow — Linux Password Files

Combines `/etc/passwd` and `/etc/shadow`.

**Syntax:**

```
unshadow <passwd_file> <shadow_file> > <output_file>
```

**Example:**

```
unshadow local_passwd local_shadow > unshadowed.txt
```

Crack:

```
john --wordlist=rockyou.txt --format=sha512crypt unshadowed.txt
```

### B. zip2john — ZIP Archives

Extracts password-verification data from ZIP archives.

**Syntax:**

```
zip2john <zip_file> > <output_file>
```

**Example:**

```
zip2john secret.zip > zip_hash.txt
```

Crack:

```
john --wordlist=rockyou.txt zip_hash.txt
```

### C. rar2john — RAR Archives

Extracts password-verification data from RAR archives.

**Syntax:**

```
rar2john <rar_file> > <output_file>
```

**Example:**

```
rar2john secret.rar > rar_hash.txt
```

Crack:

```
john --wordlist=rockyou.txt rar_hash.txt
```

### D. ssh2john — SSH Private Keys

Extracts passphrase-verification data from encrypted SSH private keys.

**Syntax:**

```
ssh2john <private_key> > <output_file>
```

**Example:**

```
python3 /opt/john/ssh2john.py id_rsa > id_rsa_hash.txt
```

Crack:

```
john --wordlist=rockyou.txt id_rsa_hash.txt
```

## 7. Wordlist Locations

```
/usr/share/wordlists/rockyou.txt
```

Extract compressed RockYou:

```
sudo gzip -d /usr/share/wordlists/rockyou.txt.gz
```

## 8. Quick Workflow Reference

|Target|Conversion command|John command|
|---|---|---|
|Raw hash|Not required|`john --wordlist=rockyou.txt hashes.txt`|
|Linux shadow|`unshadow passwd shadow > output.txt`|`john --wordlist=rockyou.txt output.txt`|
|ZIP|`zip2john file.zip > output.txt`|`john --wordlist=rockyou.txt output.txt`|
|RAR|`rar2john file.rar > output.txt`|`john --wordlist=rockyou.txt output.txt`|
|SSH key|`ssh2john.py id_rsa > output.txt`|`john --wordlist=rockyou.txt output.txt`|

## 9. Important Syntax Symbols

|Symbol|Meaning|
|---|---|
|`>`|Redirect output to a file (overwrite)|
|`>>`|Append output to a file|
|`|`|Pipe output into another command|
|`--`|Introduces a long option|
|`=`|Assigns a value to an option|
|`[]`|Placeholder in documentation|
|`<>`|Placeholder in syntax examples|

## 10. Remember These

```
# Identify supported formats
john --list=formats

# Dictionary attack
john --wordlist=rockyou.txt hashes.txt

# Specify hash format
john --format=NT --wordlist=rockyou.txt hashes.txt

# Single Crack Mode
john --single --format=raw-md5 hashes.txt

# Custom rule
john --wordlist=rockyou.txt --rule=RuleName hashes.txt

# Display recovered passwords
john --show hashes.txt
```

**Core concept:**

```
Original File / Hash
        ↓
Conversion Tool (if required)
        ↓
John the Ripper
        ↓
Password Recovery Results
```

Use these commands only in authorized labs or on files you own.