
# Challenge 01 – [Picture Perfect]

## 1. Challenge Information

- Event: COEP CyberCell Mini-CTF
- Challenge Name: Picture Perfect
- Category:
- Difficulty:
- Points:
- Status:

## 2. Problem Statement

Every digital photo carries invisible luggage known as metadata.
> Our evidence collection squad recovered this high-res image artifact from a digital forensic drive. Looking at the pixels alone won't reveal anything unusual — the secret is embedded inside the container headers of the file itself.

## 3. Provided Resources

Forensic File: photo.jpg

```
$ exiftool photo.jpg
$ strings photo.jpg | grep COEP
```
> Tip: If you do not have command line tools installed, web-based metadata extractors like jimpl.com or Jeffrey's Image Metadata Viewer can also read standard EXIF attributes.

## 4. Tools Used

| Tool | Purpose |
|------|---------|
| jimpl.com | Online EXIF data viewer to uncover hidden metadata from your photos. |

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
