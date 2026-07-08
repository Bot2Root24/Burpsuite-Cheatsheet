# 🕷️ Burp Suite Cheat Sheet

**By Bot2Root** — follow for more pentesting cheat sheets, walkthroughs, and bug bounty tips.

A practical, one-page reference for penetration testers and bug bounty hunters covering core Burp Suite tools, extensions, keyboard shortcuts, and a suggested testing workflow.

> 🔔 **Found this useful?** Follow **Bot2Root** on Instagram and star this repo on GitHub for more cybersecurity cheat sheets.

> ⚠️ **Scope & Ethics:** Only use these techniques against systems you own or are explicitly authorized to test (e.g. a signed pentest engagement, an in-scope bug bounty program, or your own lab). Unauthorized scanning, fuzzing, or exploitation is illegal in most jurisdictions. This cheat sheet is for educational and authorized-testing use only.

---

## 📚 Table of Contents

1. [Burp Collaborator](#1-burp-collaborator)
2. [Turbo Intruder](#2-turbo-intruder)
3. [Param Miner](#3-param-miner)
4. [Autorize](#4-autorize)
5. [Logger++](#5-logger)
6. [Active Scan++](#6-active-scan)
7. [Content Discovery](#7-content-discovery)
8. [Comparer](#8-comparer)
9. [Decoder](#9-decoder)
10. [Repeater Productivity](#10-repeater-productivity)
11. [Intruder Attack Types](#11-intruder-attack-types)
12. [Match & Replace](#12-match--replace)
13. [Scope Management](#13-scope-management)
14. [Keyboard Shortcuts](#14-keyboard-shortcuts)
15. [Recommended Extensions](#15-recommended-extensions)
16. [Suggested Burp Workflow](#-suggested-burp-workflow)

---

## 1. Burp Collaborator

**Use for:** Blind SSRF · Blind XXE · Blind RCE · Blind OS Command Injection

- ✔ Generate a unique Collaborator payload (subdomain/URL)
- ✔ Inject it into suspect parameters, headers, or file uploads
- ✔ Poll for DNS / HTTP / SMTP interactions to confirm out-of-band (OOB) vulnerabilities
- ✔ Great for vulnerabilities that produce **no visible response**

---

## 2. Turbo Intruder

**Use for:**
- Race conditions
- High-speed fuzzing
- Password spraying (**authorized testing only**)
- HTTP request smuggling research

Best when you need to fire thousands of requests quickly with custom Python-based request logic — far faster than the standard Intruder engine.

---

## 3. Param Miner

Automatically discovers:
- Hidden GET parameters
- Hidden POST parameters
- Hidden cookies
- Hidden HTTP headers

Excellent for surfacing **undocumented functionality** and cache-poisoning-relevant inputs.

---

## 4. Autorize

Perfect for testing:
- IDOR (Insecure Direct Object Reference)
- Broken Access Control
- Horizontal Privilege Escalation
- Vertical Privilege Escalation

**Workflow:** Browse the app as a low-privilege user while Autorize automatically replays each request using a higher-privilege user's session — flagging any request that shouldn't have succeeded.

---

## 5. Logger++

Advanced logging with powerful filters. Track only what matters:
- JWTs
- Authorization headers
- Specific domains
- Interesting status codes
- API endpoints

Makes large, long-running engagements far easier to search and manage.

---

## 6. Active Scan++

Extends Burp's built-in scanner with additional checks and edge-case detections that the default scanner misses — a solid drop-in enhancement for automated scans.

---

## 7. Content Discovery

Use together to enumerate hidden endpoints **before** fuzzing:
- Site Map
- Target Scope
- Proxy History
- Spider / Crawler

---

## 8. Comparer

Compare:
- Full responses
- JWTs
- API responses
- User permission sets

Especially useful during authorization and access-control testing to spot subtle differences.

---

## 9. Decoder

Quickly convert between:
- URL encoding
- Base64
- JWT
- Hex
- HTML entities
- Unicode

Also supports common hashing operations — handy for manual payload crafting.

---

## 10. Repeater Productivity Tips

- ✔ Rename tabs to keep track of test cases
- ✔ Duplicate requests before modifying
- ✔ Use the Inspector panel for quick header/param edits
- ✔ Use Pretty view for readable JSON/XML
- ✔ Search within responses
- ✔ Group requests by feature/endpoint

---

## 11. Intruder Attack Types

| Type | Best For |
|---|---|
| **Sniper** | Testing one parameter at a time with a single payload set |
| **Battering Ram** | Same payload inserted into multiple positions simultaneously |
| **Pitchfork** | Multiple payload sets, one value per position, in parallel (e.g. paired username/password lists) |
| **Cluster Bomb** | Multiple payload sets tested in **every combination** (e.g. brute-forcing two independent fields) |

---

## 12. Match & Replace

Automate repetitive request/response edits:
- Remove security headers
- Add Authorization headers
- Modify cookies
- Change User-Agent
- Replace Host headers

Saves significant manual effort across long testing sessions.

---

## 13. Scope Management

- ✔ Add target(s) to Scope early
- ✔ Hide out-of-scope traffic from the Proxy history
- ✔ Filter Proxy History by scope/status/type
- ✔ Organize findings by folder/feature

Keeps engagements clean and focused, especially on large applications.

---

## 14. Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl/Cmd + R` | Send to Repeater |
| `Ctrl/Cmd + I` | Send to Intruder |
| `Ctrl/Cmd + Shift + C` | Send to Comparer |
| `Ctrl/Cmd + Shift + D` | Send to Decoder |

---

## 15. Recommended Extensions

- Param Miner
- Autorize
- Logger++
- Active Scan++
- JWT Editor
- Collaborator Everywhere
- Retire.js
- Hackvertor
- Turbo Intruder
- Software Vulnerability Scanner

> Install via **Burp Suite → Extensions → BApp Store**.

---

## 🔄 Suggested Burp Workflow

```
Proxy (Intercept Traffic)
        ↓
Target Mapping (Scope + Site Map)
        ↓
Site Map Review
        ↓
Param Miner (Discover Hidden Inputs)
        ↓
Repeater (Manual Testing)
        ↓
Intruder (Fuzzing / Brute Force)
        ↓
Collaborator (Blind / OOB Vulns)
        ↓
Autorize (Access Control Testing)
        ↓
Logger++ (Track Everything)
        ↓
Report
```

---

## 📖 Further Reading

- [BurpSuite-For-Pentester by Ignite Technologies / HackingArticles](https://github.com/Ignitetechnologies/BurpSuite-For-Pentester) — the original in-depth article series this cheat sheet draws structure from
- [PortSwigger Web Security Academy](https://portswigger.net/web-security) — free, hands-on labs for every technique above

---
## 📄 License

This cheat sheet is released under the [MIT License](./LICENSE) — free to share, fork, and adapt with attribution.

---

### 🔔 Follow Bot2Root

If this cheat sheet helped you, follow **Bot2Root** for more cybersecurity content:
- 📸 Instagram: **@bot2root**
- ⭐ Star this repo on GitHub to keep up with future updates


