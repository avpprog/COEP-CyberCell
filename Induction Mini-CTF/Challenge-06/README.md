
# Challenge 01 – [Not What It Seems]

## 1. Challenge Information

- Event: COEP CyberCell Mini-CTF
- Challenge Name: Not What It Seems
- Category: MAGIC BYTES & FILE SIGNATURES
- Status: Solved

## 2. Problem Statement

Operating systems trust file extensions, but true cyber analysts trust the file signature.
```
A suspect left behind a file named mystery.jpg. Standard image previewers fail to open it with errors like
"Corrupt file format" or "Invalid image".

In computing, file extensions (like .jpg, .png, .pdf) are merely conventions. The actual format of any file
is governed by its first few bytes — known as the Magic Bytes or file header signature.
```

## 3. Provided Resources

Suspicious Artifact: mystery.jpg

- Download and inspect the file signature to uncover its true identity.
```
$ file mystery.jpg
$ xxd mystery.jpg | head -n 2

Notice the first 4 bytes: 50 4B 03 04 (ASCII: PK..). Which popular archive format starts with this signature?
Extract the contents to read the enclosed flag.txt!
```
<!--
## 4. Tools Used

| Tool | Purpose |
|------|---------|
| Tool Name | Description |

<!--
## 5. Initial Observations

Describe the information identified during the
initial examination of the challenge.

## 6. Solution Methodology

### Step 1 – Initial Analysis

Explain how the challenge was analyzed.

### Step 2 – Identification

Explain the important clue, vulnerability or
underlying concept identified.

### Step 3 – Implementation

Explain the techniques, commands or scripts used
to solve the challenge.

### Step 4 – Result Analysis

Explain how the obtained results were interpreted.

### Step 5 – Flag Retrieval and Verification

Explain how the flag was obtained and verified.

## 7. Challenges Faced

Describe unsuccessful approaches, errors and
how they were resolved.

## 8. Final Result

- Challenge Status:
- Flag: [Redacted unless publication is permitted]

## 9. Security Implications

Explain the real-world significance of the
identified security concept or vulnerability.

## 10. Mitigation

Describe preventive measures, if applicable.

## 11. Key Learnings

- Concept learned
- Technique learned
- Tool learned

## 12. References

Mention relevant documentation and resources.
-->
