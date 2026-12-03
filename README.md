# Communication Help

A travel phrasebook for English speakers. Live app: https://dtc14-227e8.web.app

## Overview

Communication Help lets travellers read, hear and save the phrases they need, in the language locals speak. Instead of translating free text, it offers ready-made phrases for common travel situations, each with a recorded native voice.

Developed by team DTC14 for COMP 1800 at BCIT.

### Connection to the "Older and Wiser" theme

Every trip is a chance to learn. Communication Help helps travellers of any age learn the words they need, prepare before they go, and make calmer decisions when something goes wrong. Three features show this:

- **Native-voice audio:** travellers hear each phrase spoken naturally, so they can learn how to say it, not just read it.
- **Saved phrases:** travellers choose the phrases they will need before the trip and review them in one place.
- **Situation-based categories, including Emergency:** urgent phrases such as "I need an ambulance" come first, so travellers know what to say when it matters most.

## Features

- Sign up, log in, and choose a destination language: French, Punjabi, Mandarin, Urdu or Spanish
- Browse 24 phrases in four categories: Accommodation, Restaurants, Greetings and Emergency
- Read each phrase in English with its translation underneath; Urdu displays right to left
- Play and stop recorded audio, with the browser's own voice as a backup
- Search within a category and bookmark phrases to the Saved page
- Change the destination language and display name on the Profile page
- Light and dark mode on desktop and mobile

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript (ES modules)
- **Build tool:** Vite
- **Backend:** Firebase Authentication and Cloud Firestore
- **Hosting:** Firebase Hosting
- **Audio:** Microsoft Azure AI Speech (clips recorded ahead of time) and the browser's Web Speech API as a fallback
- **Testing:** Node.js built-in test runner

## Setup and Run

You need Node.js 20.19+ or 22.12+.

1. Clone the repository and run `npm install`.
2. Copy `.env_template` to `.env` and add your Firebase settings.
3. Run `npm run dev` and open the address shown (usually http://localhost:5173).

| Task | Command |
|---|---|
| Run tests | `node --test tests/*.test.cjs` |
| Build the site into `dist/` | `npm run build` |
| Preview the build | `npm run preview` |
| Deploy to Firebase Hosting | `firebase deploy --only hosting` (after `npm run build`) |
| Record audio clips | `npm run audio` (needs Azure keys; see [docs/phrase-audio.md](docs/phrase-audio.md)) |

To deploy, install the Firebase CLI once with `npm install -g firebase-tools` and sign in with `firebase login`.

The phrases are already stored in the team's Firestore project. A new Firebase project needs them loaded once with `seedTravelPhrases()` from `src/seedTravelPhrases.js`.

## Folder Structure

```
├── *.html                 # the six pages: index, login, main, eachCategory, savedPhrases, profile
├── src/
│   ├── firebaseConfig.js  # Firebase setup
│   ├── authentication.js  # sign up, log in, log out
│   ├── session.js         # sends signed-out users to the login page
│   ├── userProfiles.js    # reads and saves the user's profile
│   ├── phraseStore.js     # reads phrases and saves bookmarks in Firestore
│   ├── phraseCards.js     # the phrase card used on every page
│   ├── phraseSpeech.js    # audio playback
│   ├── layout.js          # header, navigation and icons
│   ├── theme.js           # light and dark mode
│   └── travelPhrasesData.js  # phrase text in all languages
├── styles/style.css       # all styles
├── images/                # category photos
├── public/                # favicon and recorded audio (public/audio/<language>/)
├── scripts/               # generateAudio.js records the clips
├── tests/                 # automated tests
├── docs/                  # project notes
├── vite.config.js         # tells Vite to build all six pages
├── firebase.json          # Firebase Hosting serves dist/
└── .firebaserc            # links the folder to the Firebase project
```

## Contributors

- **Sijin Yan** - BCIT CST Student with a background in philosophy and is passionate about building user-friendly applications. Fun fact: Favorite city to live in: Vancouver; favorite city to travel to: Seoul.
- **Zamin Hussain** - BCIT CST Student with a passion for outdoor adventures and user-friendly applications. Fun fact: Loves solving Rubik's Cubes in under a minute.
- **Surkhab Singh** - BCIT CST Student, Frontend enthusiast with a knack for creative design. Fun fact: Has a collection of over 50 houseplants.

## References

**Images**
- Category images in `images/` (accommodation, restaurants, greetings, emergency): generated with ChatGPT, OpenAI (2026). https://chatgpt.com
- Favicon (`public/favicon.svg`): drawn for this project
- Interface icons (`src/layout.js`): inline SVG icons adapted from Feather Icons (MIT License, https://feathericons.com) and Lucide (ISC License, https://lucide.dev)

**APIs and services**
- Firebase Authentication, Cloud Firestore and Firebase Hosting: https://firebase.google.com/docs
- Microsoft Azure AI Speech, text to speech: https://learn.microsoft.com/azure/ai-services/speech-service/
- Web Speech API (`speechSynthesis`): https://developer.mozilla.org/docs/Web/API/Web_Speech_API

**Libraries and tools**
- Firebase JavaScript SDK: https://github.com/firebase/firebase-js-sdk
- Vite: https://vitejs.dev/

**Starter code and guides**
- COMP 1800 starter code (BCIT): `src/firebaseConfig.js`, `src/authentication.js` and `.env_template`
- Nielsen, J. (1994). 10 usability heuristics for user interface design. Nielsen Norman Group: https://www.nngroup.com/articles/ten-usability-heuristics/

## Limitations and Future Work

**Limitations**
- The app offers a fixed set of phrases and does not translate free text.
- Phrases load from Firestore, so the app needs an internet connection.
- Search works within one category at a time.
- There is no "Forgot password?" option yet.
- Audio uses the masculine form of gendered phrases.
- Transportation phrases are translated and recorded but not shown in the app yet.

**Future work**
- Add password reset, and move Log out from Home to the Profile page.
- Add a pop-up that opens when a phrase is tapped, so the other person can read it easily.
- Enable users to add their own phrases with transliteration.
- Display user-created phrases alongside the default phrases.
- Add delete buttons to user-created phrase cards.
- Let users delete their personal phrases while keeping the default phrases protected.

<img src="docs/future-work-board.png" alt="Team task board with the &quot;If We Have More Time&quot; column" width="500">
