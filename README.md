# 🎂 Nidhi's Memory Map

> *"I wish there was a way to know you're in the good old days before you've actually left them."*
> — Andy Bernard, The Office (quoted by Manoj in his memory)

---

## What is this?

This is a handcrafted interactive birthday gift built for **Nidhi** — a map of every place that meant something. Not a generic birthday card. Not a group chat message. A living, clickable record of the people, places, and moments that made her who she is.

Every pin on this map is a real memory, submitted by someone who loves her.

---

## How it was made

**The idea** started with a simple question: what if instead of sending birthday wishes into a group chat, everyone contributed something that would last?

**The process:**
1. A Google Form was shared with friends asking for three things: a location pin, a photo, and a memory written in their own words — no formal tone, no editing.
2. Responses came in from across the country — Ranchi, Bangalore, Patna, Delhi, Jamshedpur, Jharkhand, Ramdiri, and beyond.
3. Everything was assembled into a single interactive HTML file, hand-coded with real coordinates, real photos, and real words.

**The stack:** Pure HTML, CSS, and JavaScript. [Leaflet.js](https://leafletjs.com/) for the map. [CartoDB Voyager](https://carto.com/basemaps/) for the map tiles. Google Drive for photo storage. No frameworks, no backend, no database — just one file.

---

## What's inside

**47 memory pins** across India and beyond, colour-coded by contributor:

| Colour | Who |
|--------|-----|
| 🔴 Red-Orange gradient | Rohan |
| 🟣 Purple-Teal gradient | Friends |
| 🟢 Green-Gold gradient | Family |

### The memories span:

**With Rohan**
- The first day at PES University, Electronic City, Bangalore — July 3, 2017
- The BHU moment — when she first noticed him
- The first WhatsApp text, the first pizza date, the first trip (Varkala, Kerala)
- Two years of college life, long-distance years, and then coming back together
- Rohan's birthday in Hyderabad — the iPhone surprise
- The Tilak ceremony in Ramdiri, Bihar — April 2025
- Their engagement at Buddha Heritage Hotel, Patna — June 6, 2025
- Their wedding at home in Ramdiri — November 24, 2024
- The honeymoon: Chennai airport night → Port Blair → Havelock → Valentine's Day dinner → Neil Island — February 2026

**With friends (Parthi, Wrick, Manoj, Abhilasha, Riya, Ritupma, Nikhil, Suniti)**
- Delhi trip where she chaperoned 10 boys in a "wundar black dress"
- Duska and kachori mornings at Birsa Chowk, Ranchi
- Le Lac field visit days and KGBV consortium meetings
- Pranagan flat life — the mixer, the morning runs, the movie nights, the biryani
- JEPC Office — the day Abhilasha was introduced to Abhinav Sir
- Piramal PSL team meets — Jamshedpur, Manesar
- Nikhil's wedding in Dhanbad — the barati dance
- London Mela, Dhurwa Dam, the lost earring
- Netarhat bike trip — March 2026 (the last one together before she left)
- PES farewell — "We won't be roomies anymore"
- Taj Mahal visit — Pyaar ki Nishani
- School dance on Gazab Bhayo Rama — 2008/2009

**With family (Jitendra, Dugga, Yashi, Twinkle, Shobha)**
- Ramdiri family visits — the Iceland trip, Patratu Dam boating, the park
- Ayodhya Dham family trip — June 15, 2026 (the day before her birthday)
- Puri trip — becoming each other's family

---

## A few favourite lines

*"You probably don't remember this, but I still do. The day the DD from JCERT visited us, everyone was looking around, and you ended up explaining the entire OD session so effortlessly. Humko laga humko bhi nahi aata hai itna samjh me."*
— Parthi

*"Thanks for setting the standard of a flatmate. Now I am not able to settle for anyone less."*
— Ritupma

*"I came into room 303 in Pixel B and I looked through the glass fitted on the door. My first look is at this beautiful girl in white t-shirt. And my jaw just dropped at her beauty. I knew then this is the girl I am gonna spend the rest of my life with."*
— Rohan, on July 3, 2017

*"There are hundreds of memories that we have shared, but this one is forever etched in my heart. It was our only trip together, and unknowingly, it became our last."*
— Manoj, on the Netarhat trip

*"Don't know when we became each other's family, sharing vulnerable as well as happy spaces."*
— Abhilasha

---

## Technical notes

- **Single file** — the entire map, all data, and Shobha's locally-embedded photos live in one `index.html` file (~2.1 MB)
- **Photos** — most photos load from Google Drive via thumbnail URLs; Shobha's Ayodhya Dham photos are base64-embedded directly in the file
- **Pin spreading** — entries with the same or near-identical coordinates (PES Bangalore had 6 pins, Ramdiri had 5, Netarhat had 3) are offset by ~300m so every pin is individually clickable
- **Layout** — 45% map / 55% memory panel side-by-side when a pin is selected; map redraws via `invalidateSize()` after panel transition
- **Colour coding** — three marker gradients distinguish contributor groups; the legend is always visible bottom-left
- **Floating emojis** — 🎂 🎈 🌸 🎉 🕯️ 🎁 🌺 🎊 float upward continuously for birthday atmosphere

---

## Hosted on

[GitHub Pages](https://pages.github.com/) — free, permanent, no login required to view.

---

*Built with love, Claude, and a lot of base64. June 2026.*
