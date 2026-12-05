#  Sakura Room

> **Platform:** TryHackMe  
> **Difficulty:** Easy  
> **Category:** OSINT  
> **Date Completed:** 2026-05-19  
> **Room Link:** [https://tryhackme.com/room/sakura](https://tryhackme.com/room/sakura)

---

##  Table of Contents

1. [Room Overview](#room-overview)
2. [Task 2 — The Leaked Image](#task-2--the-leaked-image)
3. [Task 3 — Unveil](#task-3--unveil)
4. [Task 4 — Crypto](#task-4--crypto)
5. [Task 5 — Taunt](#task-5--taunt)
6. [Task 6 — Homebound](#task-6--homebound)
7. [Answers Summary](#answers-summary)
8. [Key Takeaways](#key-takeaways)

---

##  Room Overview

Sakura Room is a purely OSINT-driven challenge that simulates tracking a cybercriminal named **Aiko Abe** (alias: SakuraSnowAngelAiko) across their digital footprint. Starting from a single SVG image, the investigation expands through GitHub, PGP keys, cryptocurrency wallets, dark web paste sites, Twitter, and geolocated photographs — all using publicly available tools and information.

**Goal:**  
Trace the attacker's identity, online accounts, crypto activity, social media presence, WiFi details, and travel route using only open-source intelligence.

**Skills Practiced:**  
ExifTool metadata extraction, Sherlock username enumeration, PGP key decoding, GitHub commit history analysis, Etherscan blockchain lookup, Tor/DeepPaste dark web OSINT, WiGLE BSSID lookup, Google Lens reverse image search, geolocated social media analysis.

---

##  Task 2 — The Leaked Image

**Objective:** Identify the attacker's username from a leaked SVG image.

The challenge links to an SVG image hosted on GitHub. Downloading it and running ExifTool reveals embedded document metadata:

```bash
exiftool sakura.svg
```

**Key output:**

```
Export-filename : /home/SakuraSnowAngelAiko/Desktop/pwnedletter.png
Docname         : pwnedletter.svg
```

The export path leaks the attacker's Linux home directory username.

**Answer: `SakuraSnowAngelAiko`**

---

##  Task 3 — Unveil

**Objective:** Find the attacker's email address and real name.

### Sherlock — Username Enumeration

```bash
python3 sherlock SakuraSnowAngelAiko
```

**Results:**

```
[+] GitHub:   https://www.github.com/SakuraSnowAngelAiko
[+] Linktree: https://linktr.ee/SakuraSnowAngelAiko
[+] Telegram: https://t.me/SakuraSnowAngelAiko
```

The GitHub profile is the most valuable hit.

### PGP Key — Email Extraction

Browsing the GitHub account reveals a PGP public key stored in a repository. Importing it with GPG decodes the embedded identity:

```bash
gpg --import pgp.asc
```

**Output:**

```
gpg: key ECDD0FD294110450: public key "SakuraSnowAngel83@protonmail.com" imported
```

### Real Name

Searching across OSINT databases and social profiles for the username and email yields the attacker's full real name.

**Answers:**
- Email: `SakuraSnowAngel83@protonmail.com`
- Real Name: `Aiko Abe`

---

##  Task 4 — Crypto

**Objective:** Find the attacker's cryptocurrency wallet, mining pool, and transaction history.

### GitHub Commit History

The attacker began deleting content from their GitHub repos. Checking the commit history of the `ETH` repository reveals a deleted line:

```
stratum://0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef.Aiko:pswd@eu1.ethermine.org:4444
```

This single line contains the wallet address (`0xa102...`), the attacker's alias (`Aiko`), and the mining pool URL (`eu1.ethermine.org`).

### Etherscan Lookup

Searching the wallet address on **Etherscan** (`etherscan.io`) reveals the full transaction history, confirming:
- The wallet is for **Ethereum**
- Payment from **Ethermine** mining pool on January 23, 2021
- Transactions involving **Tether (USDT)** — a second cryptocurrency

**Answers:**
- Cryptocurrency: `Ethereum`
- Wallet address: `0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef`
- Mining pool (Jan 23, 2021): `Ethermine`
- Other cryptocurrency used: `Tether`

---

##  Task 5 — Taunt

**Objective:** Find the attacker's Twitter handle, a URL containing saved WiFi SSIDs/passwords, and the BSSID of their home WiFi.

### Twitter Handle

Searching for the attacker's alias across Twitter reveals a second handle used to taunt investigators.

**Twitter handle: `SakuraLoverAiko`**

### Dark Web Paste — WiFi Credentials

The Twitter account links to a **DeepPaste** `.onion` site (accessed via Tor Browser) containing a list of WiFi network names (SSIDs) and passwords that the attacker carelessly saved and shared.

### WiGLE — BSSID Lookup

With the home WiFi SSID identified from the paste, searching **WiGLE.net** (a global WiFi geolocation database) using the advanced search returns the corresponding BSSID (the router's MAC address).

**BSSID: `84:AF:EC:34:FC:F8`**

---

##  Task 6 — Homebound

**Objective:** Trace the attacker's travel route home through geolocated social media posts.

### Photo 1 — Pre-Flight Location

The attacker posted a photo before their flight. Google Lens identifies the landmark as the **Washington Monument** in Washington D.C., USA. The closest commercial airport is:

**Ronald Reagan Washington National Airport → `DCA`**

### Photo 2 — Layover Lounge

A photo from a first-class airport lounge is identified via Google Lens as the **Japan Airlines Sakura Lounge at Haneda Airport**, Tokyo.

**Last layover airport: `HND`**

### Photo 3 — In-Flight Map

The attacker shared a map photo during their final flight. The lake visible in the map is identified via geographic cross-reference:

**Lake visible: `Lake Inawashiro`**

### Home City — WiFi SSID

Revisiting the WiFi list from the DeepPaste dump, one entry reads `HIROSAKI_Free_Wi-Fi` — a public city WiFi network in **Hirosaki**, Japan.

**Home city: `Hirosaki`**

---

##  Answers Summary

| Task | Question | Answer |
|------|----------|--------|
| 2 | Attacker's username | `SakuraSnowAngelAiko` |
| 3 | Full email address | `SakuraSnowAngel83@protonmail.com` |
| 3 | Attacker's real name | `Aiko Abe` |
| 4 | Cryptocurrency wallet | `0xa102397dbeeBeFD8cD2F73A89122fCdB53abB6ef` |
| 4 | Cryptocurrency | `Ethereum` |
| 4 | Mining pool (Jan 23, 2021) | `Ethermine` |
| 4 | Other cryptocurrency | `Tether` |
| 5 | Twitter handle | `SakuraLoverAiko` |
| 5 | Home WiFi BSSID | `84:AF:EC:34:FC:F8` |
| 6 | Closest airport (pre-flight photo) | `DCA` |
| 6 | Last layover airport | `HND` |
| 6 | Lake in flight map | `Lake Inawashiro` |
| 6 | Home city | `Hirosaki` |

---

##  Key Takeaways

- **File metadata leaks identity.** The SVG export path `/home/SakuraSnowAngelAiko/Desktop/...` revealed the username without any hacking — just ExifTool on a publicly shared image. Always sanitise metadata before sharing files.
- **PGP keys contain personally identifying information.** A public key is designed to be shared, but the embedded identity field (name + email) is often overlooked as an OSINT source. Importing with `gpg --import` decodes it instantly.
- **Git commit history never truly deletes.** Even after a file is removed, the deletion is recorded as a commit — and the original content remains visible in the diff. Sensitive data accidentally pushed to a public repo should be considered permanently compromised.
- **Crypto wallets are fully traceable on public blockchains.** Etherscan provides a complete, permanent, publicly readable record of every Ethereum transaction. "Anonymous" cryptocurrency is not anonymous.
- **WiFi SSIDs cross-referenced with WiGLE reveal physical location.** A carelessly shared list of saved WiFi networks can be mapped to specific geographic coordinates — pinpointing where the attacker has been.
- **Social media photos geolocate people.** Three images — a monument, an airport lounge, and an in-flight map — combined to fully reconstruct an international travel route without any hacking.

---

##  Tools Used

| Tool | Purpose |
|------|---------|
| ExifTool | Username extraction from SVG metadata |
| Sherlock | Cross-platform username enumeration |
| GPG (`--import`) | PGP key decoding to extract email |
| GitHub (commit history) | Recovering deleted cryptocurrency credentials |
| Etherscan | Blockchain transaction lookup |
| Tor Browser + DeepPaste | Dark web WiFi credential dump |
| WiGLE.net | SSID-to-BSSID geolocation lookup |
| Google Lens | Reverse image search for landmark and lounge identification |
| Twitter / social media | Travel route reconstruction from posted photos |

---

##  References

- [ExifTool](https://exiftool.org/)
- [Sherlock Project](https://github.com/sherlock-project/sherlock)
- [Etherscan](https://etherscan.io/)
- [WiGLE — Wireless Network Mapping](https://wigle.net/)
- [OSINT Framework](https://osintframework.com/)
- [HackTricks — OSINT](https://book.hacktricks.xyz/generic-methodologies-and-resources/osint-search)

---

*Writeup by Avaneesh*
