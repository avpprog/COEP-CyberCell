
# Challenge 01 – [Polite Robots]

## 1. Challenge Information

- Event: COEP CyberCell Mini-CTF
- Challenge Name: Polite Robots
- Category: SEARCH ENGINE DIRECTIVES
- Status: Solved

## 2. Problem Statement

Automated crawlers indexing the web are polite enough to follow house rules.

> When search engine bots like Googlebot or Bingbot spider a website, how do webmasters instruct them which directories to avoid indexing?

> There exists a standard text file located at the root of web applications that sets crawler boundaries. Ironically, developers frequently list sensitive administration panels and private vaults in this file so bots won't index them!

## 3. Provided Resources

RFC 9309 Protocol: Robots Exclusion Standard

Every standard website host provides a file called robots.txt at its root to dictate crawler rules.

> Two-Step Reconnaissance Workflow:
```
Inspect the file: View robots.txt at the web root (e.g., /robots.txt or click below).
Locate the hidden path: Look for the Disallow: line that points to a restricted directory.
Breach the vault: The flag is NOT inside robots.txt!
You must navigate to the disallowed URL path in your browser to access the secret chamber.
```

<!--
## 4. Tools Used

| Tool | Purpose |
|------|---------|
| Tool Name | Description |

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
