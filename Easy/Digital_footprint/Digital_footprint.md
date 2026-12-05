#  Digital Footprint

> **Platform:** TryHackMe  
> **Difficulty:** Easy  
> **Category:** OSINT / Metadata Analysis / Web Archive  
> **Date Completed:** 2026-05-18  
> **Room Link:** [https://tryhackme.com/room/digitalfootprint](https://tryhackme.com/room/digitalfootprint)

---

##  Table of Contents

1. [Room Overview](#room-overview)
2. [Task 1 — The Leaked Image](#task-1--the-leaked-image)
3. [Task 2 — Archived Company Website](#task-2--archived-company-website)
4. [Task 3 — Mysterious Landmark](#task-3--mysterious-landmark)
5. [Task 4 — Internal Documents](#task-4--internal-documents)
6. [Flags](#flags)
7. [Key Takeaways](#key-takeaways)

---

##  Room Overview

Digital Footprint is a four-task OSINT challenge that simulates a real investigative scenario around a suspicious company called **ACME Jet Solutions**. Each task requires a different OSINT technique — GPS metadata extraction, Wayback Machine archive diving, reverse image search, and document metadata analysis — to uncover hidden information left behind in leaked files and public records.

**Goal:**  
Use open-source intelligence techniques to trace the digital footprint of ACME Jet Solutions and a connected individual, recovering a flag from each task.

**Skills Practiced:**  
ExifTool GPS extraction, Google Maps coordinate lookup, Wayback Machine, Google Dorking, reverse image search (Google Lens), ODT metadata analysis, YouTube OSINT.

---

##  Task 1 — The Leaked Image

**Objective:** Identify the location where the leaked image was taken.

A JPEG image (`leaked.jpg`) is provided. Running ExifTool reveals embedded GPS data:

```bash
exiftool leaked.jpg
```

**Key output:**

```
GPS Latitude    : 26 deg 12' 14.76"
GPS Longitude   : 28 deg 2' 50.28"
GPS Position    : 26 deg 12' 14.76", 28 deg 2' 50.28"
```

Entering the coordinates `26°12'14.76"S, 28°2'50.28"E` into Google Maps pins the location to **Johannesburg, South Africa**.

**Flag: `THM{Johannesburg}`**

---

##  Task 2 — Archived Company Website

**Objective:** Verify the true founding date of ACME Jet Solutions using only public information.

The company's website (`warc-acme.com/jef/`) claims to have been founded in 2025, but a former employee disputes this. Standard approaches — Google dorking and WHOIS lookups — yield nothing useful.

Using the **Wayback Machine** (`web.archive.org`) to search the domain reveals the earliest archived snapshot of the page, which exposes the company's true origin date.

```
https://web.archive.org/web/*/warc-acme.com/jef/
```

The earliest captured snapshot timestamp reveals when the site first went live.

**Flag: `THM{20160210224602}`**

---

##  Task 3 — Mysterious Landmark

**Objective:** Identify a building to the right of an iconic landmark that played a role in a country's fight for independence.

A second image is provided. Running it through **Google Lens** (reverse image search) identifies the landmark as **The Spire of Dublin**, Ireland.

Looking at street-level imagery of the Spire's surroundings, the building immediately to its right is the **General Post Office (GPO)** — the headquarters of the 1916 Easter Rising, which was a pivotal moment in Ireland's fight for independence. External signage on the building confirms the name.

**Flag: `THM{General Post Office}`**

---

##  Task 4 — Internal Documents

**Objective:** Find a leaked internal document and trace the individual responsible for maintaining ACME's systems.

A compressed archive is downloaded and extracted, revealing `final_leak.odt`. Running ExifTool on the document:

```bash
exiftool final_leak.odt
```

**Key output:**

```
Description         : Just remember Robin, don't publish this externally!
Subject             : Key Updates
Title               : Internal Document
User-defined Name   : Internal username
User-defined        : markwilliams7243
Generator           : LibreOffice/25.8.4.2
```

**Username discovered: `markwilliams7243`**

The document description references publishing, hinting at a video or social platform. Searching YouTube for the username `markwilliams7243` finds a matching account with a public community post:

> *"I'll be uploading a video on the key changes made to our internal tracking system. I'll be sure to private the video as well. Hopefully this community post isn't public."*

The flag is found embedded in this public community post — the user accidentally left it visible.

**Flag: `THM{Y0u_f0und_7h3_fin4l_fl4g!}`**

---

##  Flags

| Task | Description | Flag |
|------|-------------|------|
| 1 | GPS location of leaked image | `THM{Johannesburg}` |
| 2 | True company founding date (Wayback Machine) | `THM{20160210224602}` |
| 3 | Building to the right of the landmark | `THM{General Post Office}` |
| 4 | Final flag via YouTube OSINT | `THM{Y0u_f0und_7h3_fin4l_fl4g!}` |

---

##  Key Takeaways

- **Images leak location data silently.** GPS coordinates embedded in EXIF metadata are invisible to the naked eye but instantly reveal exact shooting locations. Always strip metadata before sharing images publicly — tools like `mat2` or online EXIF removers handle this.
- **The Wayback Machine preserves what companies want to erase.** Even if a website is updated or taken down, archive.org may hold snapshots going back years — including founding dates, old pricing, personnel pages, and more.
- **Reverse image search is a powerful geolocation tool.** Google Lens can identify landmarks, buildings, and locations from a single image in seconds.
- **Document metadata tells a story beyond the content.** LibreOffice and Microsoft Office files embed author names, usernames, edit history, and internal comments in their metadata — all invisible in the rendered document but readable via ExifTool or similar tools.
- **"Private" posts on social platforms aren't always private.** The YouTube community post was set to private video but the *post itself* was public — a common misconfiguration. Assume anything posted online can be found.
- **Usernames are pivotal OSINT pivots.** `markwilliams7243` found in document metadata led directly to the YouTube account that exposed the final flag. Consistent usernames across platforms are a major OSINT vulnerability.

---

##  Tools Used

| Tool | Purpose |
|------|---------|
| ExifTool | GPS extraction from `leaked.jpg`; metadata extraction from `final_leak.odt` |
| Google Maps | Coordinate-to-location lookup |
| Wayback Machine (archive.org) | Recovering archived company website with founding date |
| Google Lens | Reverse image search to identify the Dublin landmark |
| YouTube | Username-based OSINT to find the leaked community post |

---

##  References

- [ExifTool Documentation](https://exiftool.org/)
- [Wayback Machine](https://web.archive.org/)
- [Google Lens](https://lens.google.com/)
- [HackTricks — OSINT](https://book.hacktricks.xyz/generic-methodologies-and-resources/osint-search)
- [OSINT Framework](https://osintframework.com/)

---

*Writeup by Avaneesh*
