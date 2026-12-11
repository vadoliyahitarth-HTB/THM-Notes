
---
tags:
  - cybersecurity
  - tryhackme
  - cryptography
  - hashing
aliases:
  - Hashing Basics
  - Hashing Revision
---

# Hashing Concepts

> [!info] Related note
> [[01 - Hashing Tools]]

## 1. What Is a Hash Function?

A hash function takes input data of any size and produces a fixed-size output called a **hash value** or **digest**.

```text
Input → Hash Function → Digest
```

Example:

```text
TryHackMe → SHA-256 → 256-bit digest
```

SHA-256 produces:
- 256 bits
- 64 hexadecimal characters
- Each hexadecimal character represents 4 bits

### Properties of a Good Hash Function

- **Deterministic:** Same input always produces the same hash.
- **Fixed-length:** Output length is fixed for a given algorithm.
- **Efficient:** Relatively fast to calculate.
- **Preimage resistant:** Difficult to recover the original input from its hash.
- **Collision resistant:** Difficult to find two different inputs with the same hash.
- **Avalanche effect:** A small input change causes a large output change.

## 2. Hashing vs Encryption vs Encoding

| Feature | Hashing | Encryption | Encoding |
|---|---|---|---|
| Purpose | Verification / integrity | Confidentiality | Representation |
| Reversible? | Practically one-way | Yes, with key | Yes |
| Key required? | No | Yes | No |
| Example | SHA-256 | AES | Base64 |

### Memory Trick

- Hashing = fingerprint
- Encryption = locked box
- Encoding = different representation

> [!important]
> Hashes are not decrypted. Password hashes are cracked by testing candidate inputs and comparing their hashes.

## 3. Why Hashing Is Important

Main uses covered in this room:

1. Password verification
2. File integrity checking

Other uses include digital signatures and message authentication.

### Password Verification

A website should not store the actual password.

Instead, it stores a password hash.

When a user logs in:

1. User submits a password.
2. Server applies the password-hashing algorithm.
3. Server compares the result with the stored hash.
4. If they match, authentication succeeds.

The server does not need to know the original password.

## 4. Hash Collision

A collision occurs when two different inputs produce the same hash.

```text
Input A → Hash X
Input B → Hash X
```

### Pigeonhole Principle

A hash function has a finite number of outputs but can accept unlimited inputs.

For a 4-bit hash:

```text
2^4 = 16 possible outputs
```

If there are more than 16 different inputs, at least two must share an output.

Therefore, collisions are inevitable.

### Birthday Paradox

For an ideal n-bit hash, generic collision search becomes likely after approximately:

```text
2^(n/2) inputs
```

For a 256-bit hash, the generic collision complexity is approximately:

```text
2^128
```

### MD5 and SHA-1

| Algorithm | Status |
|---|---|
| MD5 | Practical collision attacks exist |
| SHA-1 | Practical collision attacks exist |
| SHA-256 | Currently considered secure for general cryptographic hashing |

Do not use MD5 or SHA-1 for modern security-sensitive collision resistance.

## 5. Insecure Password Storage

### Plaintext

Passwords are stored directly.

If the database leaks, passwords are immediately exposed.

### Weak or Deprecated Encryption

Encryption is reversible with the key.

If the key is compromised, stored passwords can be recovered.

### Weak Hashing

Using weak algorithms such as MD5 or SHA-1, especially without salts, makes password recovery easier.

The room discusses the LinkedIn breach as an example of weak password hashing without salts.

## 6. Rainbow Tables

A rainbow table is a precomputed lookup structure used to recover passwords from hashes.

Conceptually:

| Hash | Password |
|---|---|
| Hash A | `123456` |
| Hash B | `password` |
| Hash C | `qwerty` |

Rainbow tables trade time for storage space.

They are especially useful against unsalted hashes because the same password always produces the same hash.

### Why Unsalted Hashes Are Weak

Without salt:

```text
User A: password → Hash X
User B: password → Hash X
```

A precomputed table can be reused to look up the same hash.

## 7. Salt

A **salt** is a randomly generated value added to a password before hashing.

```text
Password + Salt → Password Hash
```

### Why Salt Matters

Without salt, identical passwords produce identical hashes.

With unique salts:

```text
User A: Password + Salt A → Hash A
User B: Password + Salt B → Hash B
```

The resulting hashes are different.

### Important Salt Facts

- Unique for each password.
- Does not need to be secret.
- Stored alongside the password hash.
- Prevents identical passwords from having identical stored hashes.
- Makes precomputed rainbow-table attacks impractical to reuse.

> [!warning]
> Salt does not make a weak password strong and does not stop all password cracking. It forces attackers to do the work separately for each salted password.

## 8. Secure Password Hashing

Use algorithms specifically designed for password storage.

| Algorithm | Feature |
|---|---|
| Argon2 | Modern, memory-hard password hashing |
| bcrypt | Adaptive and deliberately expensive |
| scrypt | Memory-hard |
| PBKDF2 | Repeated iterations |

These algorithms generally handle salts automatically.

### Why Not SHA-256 for Passwords?

SHA-256 is designed to be fast.

Fast hashing is useful for file integrity, but bad for password storage because attackers can test many guesses quickly.

Password hashing should be deliberately slow and, where possible, memory-intensive.

## 9. Password Cracking

You cannot decrypt a hash.

Password cracking works by testing candidate passwords.

```text
Candidate password
        ↓
Hash using correct algorithm
        ↓
Compare with target hash
        ↓
Match → Candidate is the password
```

Common tools:

- Hashcat
- John the Ripper

### Wordlist Attack

A wordlist attack tries candidate passwords from a file such as `rockyou.txt`.

It is effective when passwords are common or appear in known password lists.

### GPU vs CPU

GPUs can perform many suitable calculations in parallel and are useful for cracking certain fast hashes.

However:
- Some password-hashing algorithms reduce GPU advantages.
- VMs often lack direct access to the host GPU.
- Virtualization can reduce CPU performance.
- John the Ripper commonly works on CPUs and is convenient in lab VMs.

## 10. File Integrity

Hashing can verify whether a file has changed.

```text
Original file → SHA-256 → Hash A
Downloaded file → SHA-256 → Hash B
```

If:

```text
Hash A = Hash B
```

The files are very likely identical.

### Uses

- Verify downloaded ISO files.
- Detect file modification.
- Detect corruption during transfer.
- Identify duplicate files.

> [!important]
> A matching hash does not prove who created the file. Use a trusted checksum source or digital signature to establish authenticity.

## 11. HMAC

HMAC = **Hash-based Message Authentication Code**

It combines:
- A cryptographic hash function
- A secret key
- A message

HMAC provides:

1. Integrity — the message has not been modified.
2. Authenticity — the sender possesses the shared secret key.

### HMAC Process

1. Adjust the secret key to the hash function's block size.
2. Combine the key with the inner pad (ipad).
3. Hash the inner-key material and message.
4. Combine the key with the outer pad (opad).
5. Hash the outer-key material and inner result.
6. Produce the final HMAC.

### Formula

```text
HMAC(K,M) =
H((K ⊕ opad) || H((K ⊕ ipad) || M))
```

| Symbol | Meaning |
|---|---|
| K | Secret key |
| M | Message |
| H | Hash function |
| XOR | Exclusive OR |
| || | Concatenation |
| ipad | Byte 0x36 repeated |
| opad | Byte 0x5C repeated |

> [!important]
> ipad and opad are fixed public constants. The secret is the key.

HMAC is not encryption. It does not hide the message; it verifies integrity and authenticity.

## 12. Final Comparison

| Concept | Key point |
|---|---|
| Hash | One-way digest |
| Digest | Output of a hash function |
| Collision | Different inputs, same hash |
| Avalanche effect | Small input change, large hash change |
| Rainbow table | Precomputed hash-to-password lookup |
| Salt | Unique random value added to password |
| Password hashing | Slow, salted hashing for authentication |
| Integrity | Detects whether data changed |
| HMAC | Hash + secret key for integrity and authenticity |
| Base64 | Reversible encoding |
| Encryption | Reversible with key |
| MD5 / SHA-1 | Insecure for collision-sensitive security use |
| SHA-256 | General-purpose cryptographic hash |
| Argon2 / bcrypt / scrypt | Password hashing algorithms |

## 13. 60-Second Revision

> [!abstract] Remember these
> - Hashing is one-way; encryption is reversible with a key.
> - Base64 is encoding, not security.
> - Hash output length is fixed for a given algorithm.
> - Different inputs can produce the same hash: collision.
> - MD5 and SHA-1 have practical collision attacks.
> - Never store passwords in plaintext.
> - Use Argon2, bcrypt, scrypt or PBKDF2 for password storage.
> - Salt is unique per password and does not need to be secret.
> - Hashcat and John test password candidates.
> - Matching hashes help verify file integrity.
> - HMAC uses a secret key for integrity and authenticity.

## References

- [[01 - Hashing Tools]]
- [TryHackMe - Hashing Basics](https://tryhackme.com/room/hashingbasics)
- [Hashcat documentation](https://hashcat.net/wiki/)
- [John the Ripper](https://www.openwall.com/john/)