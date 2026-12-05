#  Missing Person

> **Platform:** TryHackMe  
> **Difficulty:** Easy  
> **Category:** OSINT / Image Forensics / Social Media Investigation  
> **Date Completed:** 2026-05-20  
> **Room Link:** [https://tryhackme.com/room/missingperson](https://tryhackme.com/room/missingperson)

---

##  Table of Contents

1. [Room Overview](#room-overview)
2. [Question 1 — Circuit Name](#question-1--circuit-name)
3. [Question 2 — Event Date](#question-2--event-date)
4. [Question 3 — Restaurant Name](#question-3--restaurant-name)
5. [Question 4 — Photo Timestamp](#question-4--photo-timestamp)
6. [Question 5 — After Party Bar Address](#question-5--after-party-bar-address)
7. [Question 6 — DJ Stage Name](#question-6--dj-stage-name)
8. [Question 7 — Cave Destination](#question-7--cave-destination)
9. [Question 8 — DJ Tour Business Phone Number](#question-8--dj-tour-business-phone-number)
10. [Answers Summary](#answers-summary)
11. [Key Takeaways](#key-takeaways)

---

##  Room Overview

Missing Person is an OSINT investigation challenge where a person has gone missing after attending the MotoGP event in Indonesia. Two images are provided as starting evidence — `MotoGP.jpg` and `food.jpg`. Using reverse image search, EXIF metadata, Google dorking, and social media OSINT, the investigation traces the missing person's movements across a MotoGP circuit, a Mexican restaurant, an after-party bar, and finally a cave tour guided by a local DJ — narrowing down their last known location.

**Goal:**  
Reconstruct the missing person's trail by answering 8 questions based on the two provided images and open-source intelligence.

**Skills Practiced:**  
Reverse image search (Google Lens), ExifTool metadata extraction, Google/Instagram/Facebook OSINT, social media profile pivoting, local business investigation, Indonesian phone number formatting.

---

##  Question 1 — Circuit Name

**What is the commercial name of this circuit?**

Running `MotoGP.jpg` through **Google Lens** (reverse image search) identifies the venue as a well-known MotoGP circuit in Indonesia.

**Answer: `Pertamina Mandalika International Street Circuit`**

---

##  Question 2 — Event Date

**When did the event take place? (Format: DD-DD/MM/YYYY)**

Running ExifTool on `MotoGP.jpg` reveals the original capture date:

```bash
exiftool MotoGP.jpg
```

```
Date/Time Original : 2025:10:05 12:33:12
Create Date        : 2025:10:05
```

The photo was taken on October 5, 2025. Cross-referencing with the known MotoGP Mandalika race weekend schedule confirms the event ran across multiple days.

**Answer: `03-05/10/2025`**

---

##  Question 3 — Restaurant Name

**He told me he ate delicious Mexican food. What is the name of the restaurant?**

Running `food.jpg` through **Google Lens** reverse image search identifies the restaurant from the distinctive food and interior styling.

**Answer: `Cantina Mexicana`**

---

##  Question 4 — Photo Timestamp

**At what time was this photo taken? (Format: HH:MM:SS)**

Running ExifTool on `food.jpg` reveals the original capture timestamp:

```bash
exiftool food.jpg
```

```
Date/Time Original : 2025:10:05 19:55:30
```

**Answer: `19:55:30`**

---

##  Question 5 — After Party Bar Address

**What is the full address of the bar's location?**

The missing person's last message mentioned attending a MotoGP after party near Mandalika, Lombok. Cross-referencing known MotoGP after-party venues in the Kuta Lombok area via Google Search and Google Maps identifies the bar.

**Answer: `Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar.`**

---

##  Question 6 — DJ Stage Name

**What is the DJ's stage name?**

The last message references befriending a local DJ who played at the MotoGP after party. Searching Google and Instagram for MotoGP after-party DJs performing in Kuta Lombok around October 2025 leads to the DJ's Instagram profile.

**Answer: `Bong Leleh`**

---

##  Question 7 — Cave Destination

**After digging into the DJ's other online accounts, what cave does he take tourists to?**

Pivoting from the DJ's Instagram to their other social profiles reveals a tour guide business. Caves near the Lombok/Mandalika area are cross-referenced:

- Gua Bangkang Prabu 
- Gua Sumur  (matches the context and the DJ's tour content)

**Answer: `Gua Sumur`**

---

##  Question 8 — DJ Tour Business Phone Number

**What number did the DJ list for his tour business? (Format: Full number, no country code)**

Further pivoting to the DJ's **Facebook account** (`@bongleleh`) reveals a contact number listed for the cave tour business. The number is displayed with the Indonesian country code (`+62`). Replacing `+62` with the domestic trunk prefix `0` gives the local format:

```
+62 85333137345  →  085333137345
```

**Answer: `085333137345`**

---

##  Answers Summary

| # | Question | Answer |
|---|----------|--------|
| 1 | Circuit commercial name | `Pertamina Mandalika International Street Circuit` |
| 2 | Event date | `03-05/10/2025` |
| 3 | Restaurant name | `Cantina Mexicana` |
| 4 | Food photo timestamp | `19:55:30` |
| 5 | After party bar address | `Jl. Raya Kuta, Kuta, Kec. Pujut, Kabupaten Lombok Tengah, Nusa Tenggara Bar.` |
| 6 | DJ stage name | `Bong Leleh` |
| 7 | Cave destination | `Gua Sumur` |
| 8 | DJ tour phone number | `085333137345` |

---

##  Key Takeaways

- **EXIF timestamps reconstruct a timeline.** `MotoGP.jpg` at 12:33 and `food.jpg` at 19:55 on the same date (Oct 5) paint a clear picture of the missing person's day — circuit in the afternoon, dinner in the evening.
- **Reverse image search is the fastest geolocation tool.** Both the circuit and the restaurant were identified in seconds via Google Lens without any other context.
- **Social media profiles are interconnected.** Starting from a DJ name found via Instagram, pivoting to Facebook revealed the business phone number — a classic multi-platform OSINT pivot.
- **Country code formatting matters for phone numbers.** Indonesian numbers use `+62` internationally but `0` as a domestic trunk prefix. Always verify the local format when submitting phone numbers in OSINT challenges.
- **Last known messages narrow the search radius significantly.** "MotoGP after party + local DJ + cave tomorrow" combined with the GPS-approximate location (Mandalika, Lombok) gave enough context to identify the exact venue, person, and planned destination.
- **Public social media is a complete activity trail.** The DJ's Instagram, Facebook, and tour listings collectively revealed their name, business, location, phone number, and the specific cave they guide tourists to — all publicly accessible.

---

##  Tools Used

| Tool | Purpose |
|------|---------|
| Google Lens | Reverse image search for circuit and restaurant identification |
| ExifTool | Timestamp extraction from `MotoGP.jpg` and `food.jpg` |
| Google Search | After-party venue research and DJ identification |
| Instagram | DJ profile discovery and tour content |
| Facebook (`@bongleleh`) | Business phone number retrieval |
| Google Maps | Address verification for bar location |

---

##  References

- [ExifTool](https://exiftool.org/)
- [Google Lens](https://lens.google.com/)
- [OSINT Framework](https://osintframework.com/)
- [HackTricks — OSINT](https://book.hacktricks.xyz/generic-methodologies-and-resources/osint-search)

---

*Writeup by Avaneesh*
