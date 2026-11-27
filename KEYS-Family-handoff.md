# Keys Family: design and requirements handoff

Last updated: 27 November 2026. Written by Claude (Claude Code) for Dorcas Adeboye, to continue the work in a Claude Project (chat or Cowork).

**How to use this file:** add it to the project knowledge of a Claude Project called "Keys Family", and turn on the Figma and Google Drive / Google Docs connectors in that project. Start each new piece of work as a new chat in the project.

---

## 1. How we work

- **Dorcas** is the product and design owner. She often dictates by voice, so expect run-on sentences and typos, and read for intent.
- **Plain English.** Explain things simply and avoid internal jargon in anything members will see. For example, "Record" was flagged as confusing.
- **Don't update documentation until a decision is agreed.** Propose first, give a recommendation, ask, and only then edit the PRD.
- **Design bar: senior designer.**
  - Use the real Keys library components.
  - Leave generous space and avoid cramped boxes.
  - Show every state: default, empty, loading, error, offline.
  - Organise every page so someone can understand it at a glance (see §4).
- When something is done, say what changed and where, with node IDs and PRD IDs.

---

## 2. Documents (Google Drive)

All the approved PRDs are in the Drive folder `1vcqTrp9QWMi5nmve-SkYMS2f-NpyE1Aa` ("02").

| PRD | Prefix | Google Doc ID | Latest version |
|---|---|---|---|
| Resident Onboarding | ONB | `1WuLUgLFFQnCU2wpKyXd-SaSW7WqsZVmwPTYw7-UBxXc` | 1.0.2 |
| Profile and Settings | PRF | `1kS8ZLpHts-QCTaDVIeVzfHfBQwExh142tlbl45xrx6U` | 1.0.2 |
| Home (feed) | HOM | `1FPJ6rIQGil780d8b0PERvjwn4AbjBCq4klFYnPEEdMU` | 1.0.1 |
| Calendar | CAL | `1xa8Pl3A32BUKDKZLtMmfWTun92HhEWcBHtPh3tqNTi0` | 1.0.2 |
| Family Tree | FTR | `1YJ0IQ9TJop8la51K81UIA0gNWrABR2pSWrFaCUgfcPk` | 1.0.2 |

The Member Exit and Admin Panel PRDs are **not** in the folder yet.

### PRD conventions

- **ID formats:**
  - `XXX-BR-###` business rules.
  - `XXX-SCR-###` screens.
  - `XXX-FL-##` flows.
  - `XXX-API-###` APIs.
  - `XXX-ERR-###` errors.
  - `XXX-NTF-###` notifications.
  - `XXX-US-###-AC#` acceptance criteria.
  - `XXX-OQ-##` open questions.
  - `XXX-DCN-##` decisions.
- **Never delete or renumber an ID.** Mark it "Removed (XXX-DCN-nn)" and clear the cells it no longer needs. For example, FTR-SCR-002 and FTR-API-002 were removed by FTR-DCN-46.
- **Every agreed decision gets a row in the decision log** (section 11.2): ID, Decision, Resolves, Decided by (Dorcas Adeboye), Date.
- **Every editing session gets a change log row** (near the top): Version, Date, Author ("Claude, for Dorcas Adeboye"), Change, IDs affected.
- When one PRD forces changes in others, add a dependency row and a change log row to each affected PRD.
- **Screen index (§5.1)** has a Figma column, written like: "Designed. Family Tree page, section 03, node 217:3375 and 4 more state frames".

### Practical tips for editing the Docs

- The Family Tree PRD is very large, so reading it can time out. Retry, or edit by matching text instead of positions.
- Prefer find-and-replace edits, and lock each edit to the document version you just read, so a change made in between isn't overwritten.
- Rows added under a table header sometimes come out bold. Check and un-bold them.

---

## 3. Figma file

- **File:** "Keys family app". File key `rYen0CElXwF8ZtcOgGGVIu`.
  - URL: https://www.figma.com/design/rYen0CElXwF8ZtcOgGGVIu/Keys-family-app
- **Library:** "Keys - Design System V2". Always use its components (keys in §5).

### Pages

| Page | What's on it |
|---|---|
| Page 1 | File cover (Keys logo). Don't put work here. |
| Onboarding | ONB screens in numbered sections 01–14, with an overview board (node 71:8251). Section 14 "Is this you?" holds ONB-SCR-041, which is also FTR-SCR-015 (frames 167:130901 default, 167:130998 loading, 167:131057 already linked). |
| Home | HOM screens. Built in another chat; it uses SectionMarker instances and named sections. |
| Family Tree | FTR screens, v2 redesign (see §6). |
| ONB blueprint (Keys Family) v1.0 | Onboarding flow diagrams (FL-01 to FL-04) using copies of the screens, drawn arrows, captions and a legend. |
| FTR blueprint (Keys Family) v1.0 | Family Tree flow diagrams: FL-01, FL-02, FL-05, FL-06, FL-07/08, FL-09, plus "Section 7 · Other designed states". Updated to v2 screens; captions carry v2 node IDs. |
| Assets · Family Tree photos | Frame 178:113 with the generated portraits used in mock-ups. Keep assets off design pages. |

---

## 4. Page structure (the standard for every feature page)

This copies the Onboarding page.

1. **Overview board** at the top left (white, large rounded corners). It holds:
   - The title, e.g. "Family Tree · Keys Family".
   - A short paragraph naming the source PRD and explaining how to read the page.
   - One row per flow: a yellow flow pill, then teal section pills joined by arrows.
2. **Flow lanes:** a "Lane banner" (Section Markers, Content type = Task flow, key `3c0d05493982a5b1b2b7a6e93212acaa3e7ea468`) spanning the flow's sections. Label it like "FLOW 1 · LOOK AT THE TREE: …".
3. **Section banner** above each section (Section Markers, Content type = Others, key `76522edc8bca214e5e006183fe7334247969e48b`). Label it like "01 · Tree views".
4. **Sections:** a Figma section with a dark fill (0.157 grey).
   - Phone frames are 393 wide, starting 80 px in from the section's top and left edges, 80 px apart.
   - The default screen comes first, then the states in the order a person meets them.
5. **Design note** under each section: a white box with "Design note · <section>" and bullet points citing the BR, ERR and DCN IDs.
6. **Frame names** start with the PRD screen ID: `FTR-SCR-005 PersonRecord / in memory`.
7. **Layout spacing:**
   - 240 px between sections.
   - Section banner 480 px below the lane.
   - Section 381 px below the section banner.
   - About 400 px between flows.

---

## 5. Keys library: component keys and quirks

| Component | Key | Notes |
|---|---|---|
| Page Header (set) | `dd31509885705d00246484f7ca3d935b14d13f5c` | Title property "Title#79:2". See the layouts below. |
| Tabs - Main (set) | `095b5502946495564b10c9bcf161f9ff787333c8` | "Tabs=2/3, Active Tab=Tab N". Label text nodes are named "Label". |
| Floating Nav bar (set) | `7a1a490b087036569b05ac9a28f635f26326d7e5` | Clone the instance on the Home page (it has the "Family Tree" label) and set Section=Clubs to make Family Tree the active tab. |
| FAB Button | — | Can't be imported. Clone it from Home frame 104:23447. |
| Avatar - Compounded (set) | `8b8b3d8eb5a5b6db9806c46f67686890148ec0fc` | "User type=Resident" is a woman (used for Amara); "Committee" is a man. Scale proportionally; don't stretch. |
| Button (set) | `0c12d65c427a9ab7d632a5206463c35f24323eb2` | See the button notes below. |
| Input field (set) | `07a9249bf7e82d5acf61f8a129fffff40ed70553` | See the input notes below. |
| Sheet header (set) | `e7ff96446465f258c4355308146fb84a0c7321de` | See the sheet header notes below. |
| Radio (set) | `987846bec71a19398497ae57cec03251c6940028` | "Selected=Yes/No, Active=Active". |
| Tag (set) | `8e0447ba932f0d8316846012afa364fced555393` | Label "Label#539:0". Variants like "Color style=Yellow/Green/Grey/Red, Hierarchy=Secondary, Size=Small" and "Color style=Black, Hierarchy=Primary, Size=Xsmall". |
| Modal (set) | `4b4de8859081b9fab5ed4c77b2ebb3cc3f5c63f5` | "Content=delete chat, Device=Mobile" has 3 buttons. |
| Snackbar | — | Clone the "Snackbar…" child of frame 85:7752 and place it at y = -6. |

**Page Header layouts**
- **Tab roots** (Family Tree, Events, etc.): "Layout=Events, Leading function=None" gives an avatar, a centred title and search. Override the "Events" text with the screen's title.
- **Sub-screens:** "Title only" + Back, "Search" + Back, or "+ Icon button" + Back.
  - Hide its built-in title and swap the hexagon icon for DotsThreeVertical.
  - Use this on light hero bands. The "Transparent" layout has white text, which can't be read on light colours.
- **Image viewer:** used on the photo viewer.

**Button**
- Properties:
  - "Label#511:0".
  - "Icon leading#511:1" and "Icon trailing#511:2" (on/off).
  - "Leading icon#511:3" (which icon).
- Variants:
  - Size Small or Medium.
  - Hierachy (spelled that way in the library) Primary, Secondary, Tertiary or Outline.
  - State Active, Inactive or Loading.
  - Layout Labelled or Icon only.

**Input field**
- Variants:
  - Layout: Field, Area, Drop down or Underlined.
  - Size: Small, Medium or Large.
  - State: Default, Active, Typing, Filled, "Errror" (spelled that way in the library), Success, Read only or Disabled.
- Text nodes are "Text" (label), "Placeholder" and "Hint". The Area counter lives in "Character counter".
- On drop-downs, hide the "Input element/Heading" layer.
- Switching an Area to Filled resets its text to sample text. Set the text again afterwards.

**Sheet header**
- Properties: Title#607:21, Close button#1256:0, Leading button#1255:12, Trailing button#1255:7, Progress bar#607:18, Show Subtitle#1258:9, Show Title#5569:0, Show Description#607:17.
- The description property doesn't render. Add a text line in the sheet body instead.

**Icons**

| Icon | Key |
|---|---|
| MagnifyingGlass | `1539d64c4a51736646a68fcb94e57419a0b90bd2` |
| Plus | `54c47fd5ec5bb5d9d6b727fc6c7ccca61414810b` |
| Camera | `57cc874e90e45961b950149dcea453aab17cbc53` |
| User | `c25f267abecf3c6010826382563f86ca8ab8f0ed` |
| DotsThreeVertical | `98fff99bd6d45db14d75f671b7de35e8aa1d3746` |
| Cake | `7d03eacaeec3b00a1b43bac2430b948ab4ee1b40` |
| CaretRight | `477b0f6dd9889461d9324d9605bb058e439b8411` |

**Fonts:** Inter (Regular, Medium, Semi Bold, Bold). Onboarding headings use Geist SemiBold.

**Figma scripting gotchas**
- Switch page before working on it, or new frames land on Page 1. This happened once.
- After swapping an instance's component, look its children up again; the old references stop working.
- Each script runs all-or-nothing: on an error, nothing is applied.
- Load fonts before editing text.

---

## 6. Family Tree v2: what's built

**Visual language** (approved by Dorcas: "okay its better")
- **Tree:** a cream canvas with no boxes around people.
- **People:** photo circles.
  - 64 px with a white 3 px ring and a soft shadow.
  - **You:** 88 px with a yellow ring (1, .82, .17).
  - **Not on Keys yet:** a dashed grey ring and their initial.
  - **"Family member" placeholder:** a silhouette or "?".
- **Labels:** name 14 Semi Bold, relationship 12 grey.
- **Links:** soft rounded lines, 2 px, warm grey (.84, .82, .78).
- **Bottom of the tree screen:** a floating white "focus card" for the person in the middle, the yellow + button (FAB) above it, then the Home nav with Family Tree active.
- **Person record:**
  - A warm yellow hero band with a 120 px photo, the name in 26 Bold, the relationship, and chips (birthday with a cake icon, plus On Keys, Not on Keys yet, or In memory).
  - Main actions.
  - White cards (20 px corners, light border) for About, Family, Photos and Stories.
  - A centred "Last changed by" line at the bottom.
- **Sheets:** a 40% black overlay, a white sheet with 24 px top corners, the Sheet header component, and full-width buttons.

**Family Tree page:** overview node 239:2, 6 flows, 17 sections, 50 screens. The default frame of each screen:

| Section | Screens (default frame node) |
|---|---|
| FLOW 1 · Look at the tree | |
| 01 Tree views | 001 FamilyTreeFocus 215:127366 (+5 states), 003 Everyone 226:996 |
| 02 Search | 004 228:4622 (+2) |
| 03 Person record | 005 217:3375 (+4: non-member, in memory, your own record, empty sections), 014 Family member sheet 244:8657 |
| FLOW 2 · Build the tree | |
| 04 Add a relative | 006 230:3886 (+1), 009 duplicate dialog 230:4684 |
| 05 Person form | 007 229:5032 (+3: edit, errors, member locked) |
| 06 Link details | 008 230:4182 (+2, incl. ERR-004) |
| FLOW 3 · Memories | |
| 07 Photos | 010 234:2909 (+2: limit ERR-008, viewer) |
| 08 Stories | 011 234:3139 (+2: add, empty) |
| 09 Recently added | 012 234:3326 (+1) |
| FLOW 4 · Claim your record | |
| 10 Find yourself | 016 236:3487 (+1 ERR-010) |
| 11 Keep or change birthday | 017 236:3645 (+1) |
| FLOW 5 · Remove and leave | |
| 12 Remove a person | 013 236:3218 (+1 no committee) |
| 13 Leaving the family | 022 237:4511 (+1) |
| FLOW 6 · Committee | |
| 14 Change history | 019 237:3671 (+1) |
| 15 Recently removed | 020 237:3824 (+1) |
| 16 Reports | 023 237:3948 (+1) |
| 17 Editing rights | 021 237:4109 (+1) |

The sample family in the mock-ups:
- **You:** Amara Adeyemi.
- **Parents:** Tunde (father, on Keys) and Ngozi (mother, not on Keys).
- **Sister:** Kemi.
- **Husband:** Emeka Obi.
- **Children:** Tobi, Ada and Sade (Sade not on Keys).
- **Grandparents:** Chukwu (died) and Ifeoma.
- **Aunt:** Bisi.
- **Cousin who edits a lot:** Chidi.

---

## 7. Family Tree in plain words

- **The tree:** one shared tree per family community. It opens with **you in the middle**, and relationships are worded for whoever is looking ("Your aunt").
- **Two views:** **Around you** (default) and **Everyone** (zoomed out, with Find me). There is no separate ancestors view (FTR-DCN-46).
- **Kinds of people:**
  - **Members:** on Keys; their name and photo come from their profile.
  - **Not on Keys yet:** added by hand.
  - **Family member placeholder:** keeps a branch joined after someone's details are removed.
- **Links:** parent and child (birth, adoptive, step or guardian), partner (current or former, with an optional anniversary), and sibling. At most two birth parents.
- **Adding people:**
  - Tap +, choose the relation, then someone already in the tree or a new person.
  - The app warns about possible duplicates.
  - Changes show straight away, with no approval step.
- **Person details:**
  - Name and gender (required).
  - Photo, birthday (day and month only, never the year) and a short note (optional).
  - Living or died (required).
- **Photos:**
  - Up to 10 per person; the first is the main photo.
  - A member manages their own photos.
  - Any member can add photos for people not on Keys.
- **Stories:** short memories. Any member can add one to anyone (see the open item below).
- **Claiming a record:**
  - A personal invite link shows "Is this you?". A community-code joiner uses "Find yourself".
  - The links, photos and stories stay, and the person is asked whether to keep or change the birthday.
- **Removing people:**
  - Only a member can remove themselves.
  - People not on Keys can be removed by the person who added them or by the committee, with a reason.
  - Restore is possible for 14 days.
  - People with links leave a "Family member" placeholder.
- **Committee:** change history with revert, recently removed with restore, reports, and stopping or restoring a member's editing.

---

## 8. Recent decisions (already in the PRDs)

| Decision | What was decided |
|---|---|
| Onboarding splash tagline | Kept as "Your family, all in one place". |
| FTR-DCN-45 | Birthday is not asked in onboarding; members are invited to add it later in the tree. |
| FTR-OQ-01 | Closed 2026-11-24: all screens designed. |
| FTR-OQ-16 | Cross-PRD changes are done for PRF, ONB, HOM and CAL; still open for Member Exit and Admin Panel. |
| FTR-DCN-46 | Ancestors view removed; two tabs only. Supersedes DCN-21. |
| Family Tree visuals | Rebuilt as v2 (version 1.0.2). The old v1 page was deleted. |

---

## 9. Open items: waiting on Dorcas

| # | Item | Recommendation |
|---|---|---|
| 1 | Stories about living members | Anyone can add stories for people not on Keys and people who have died. For living members, others can add stories, but the member is notified and can remove any story on their own record. The stricter alternative is approval before showing. |
| 2 | Photo rule | Keep as is: members control their own photos; anyone can add photos for people not on Keys. Max 10. |
| 3 | General family photo album | Not in Family Tree version 1. Later idea: tag people in Feed photos so the photos also show on their tree record. Check whether another Keys PRD already plans an album. |
| 4 | "Record ›" label on the tree's focus card (node 215:127486) | Rename to **"View ›"**. Avoid "Profile", which means the Keys profile. Update the tree screens, the blueprint and the PRD wording. |

**Other outstanding work**
- Member Exit and Admin Panel PRDs: add them to the folder, then apply FTR-OQ-16 changes to them.
- Home blueprint: when the Home work is ready.
- Profile: the "Continue" behaviour and whether a photo is required (question still open).
- The ONB-SCR-041 code screen number pad and the Urdu close button were skipped on purpose; revisit if needed.
