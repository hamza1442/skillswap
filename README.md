# SkillSwap – Learn Together, Grow Together

A student-to-student skill exchange marketplace. Students teach what they know and learn what they want, with no money involved.

**Stack:** React 18, Tailwind CSS 3, Lucide React icons, Vite. Data is stored in the browser (LocalStorage). No backend, no API keys.

## Run
```
npm install
npm run dev
```
Open the URL shown in the terminal (usually http://localhost:5173).

Build for production: `npm run build`. Run logic tests: `npm test`.

## Features
- **Dashboard:** welcome message, live stats, top matches and an activity feed
- **Explore Skills:** search by name or skill, filter by category, view profiles, request an exchange
- **Recommended Matches:** smart matching with a "Perfect Match" label for reciprocal matches
- **My Requests:** send, accept, reject, cancel pending, mark accepted as completed, with status badges
- **My Profile:** name, bio, avatar (pick a style or upload), skills to teach and learn, categories, with validation
- **Reset Demo Data** restores the 10 preloaded students and sample requests

## How matching works (`src/data.js`)
For two students A and B:
- `learn` = skills B teaches that A wants
- `teach` = skills A teaches that B wants
- If both lists are non-empty, it is a **Perfect Match** (reciprocal) and gets the highest rank. One-way matches are shown as partial matches.

Example: A teaches Graphic Design and wants Python. B teaches Python and wants Graphic Design. Both appear in each other's Recommended Matches.

## Rules enforced
No requests to yourself, no duplicate active requests between the same two students, and only valid status changes (pending → accepted/rejected/cancelled, accepted → completed).

## AI usage
Built with the help of AI tools (Claude), as allowed by the competition rules.
