gi# AI Tutor — Frontend (Class 1–5)

Plain HTML / CSS / JS — no build step, no npm required. Opens straight in
VS Code.

## How to run

1. Unzip the folder and open it in VS Code (`File > Open Folder`).
2. Install the **Live Server** extension (by Ritwick Dey) from the VS Code
   Extensions panel, if you don't have it already.
3. Right-click `index.html` → **Open with Live Server**.
4. The site opens in your browser and hot-reloads as you edit.

(You can also just double-click `index.html` to open it directly in a
browser — everything works without a server, except for a couple of
`fetch`-style calls you'll add later for the real backend.)

## Pages

| File            | Purpose                                                        |
|-----------------|------------------------------------------------------------------|
| `index.html`    | Splash / launcher screen with mascot                            |
| `home.html`     | Marketing landing page — subjects, features, self-mentor blurb  |
| `login.html`    | Login & signup, with Student / Teacher role tabs                |
| `student.html`  | Student home — pick class + subject, quick links                |
| `teacher.html`  | Teacher panel — notes, assignments, quiz builder, YouTube links, student tracking |
| `dashboard.html`| AI Tutor chat interface + streak/recommendation widgets         |
| `progress.html` | Progress bars per subject, badges, quiz history                 |
| `quiz.html`     | Daily quiz with instant feedback + confetti                     |

## Shared files

- `css/style.css` — the whole design system (colors, fonts, buttons, cards, animations). Edit tokens at the top (`:root`) to retheme everything at once.
- `js/app.js` — small helper library (`AITutor`) that currently uses `localStorage` as a stand-in "session" so pages can talk to each other (selected class/subject, streak, XP, quiz history). **Replace this with real API calls once the Flask backend is ready** — the function names (`getSession`, `saveSession`, `logQuizResult`) are written so you can swap the internals without touching the HTML.
- `js/quiz-data.js` — placeholder quiz questions. Replace `getQuizSet(subject)` with a `fetch('/api/quiz?...')` call.

## Where to plug in the real backend / AI (for Om, Rachita, Prince)

- **AI Tutor chat** (`dashboard.html`): search for `replyFor()` — that's the
  placeholder reply generator. Swap it for a `fetch()` call to your Gemini
  endpoint, e.g. `POST /api/ai-tutor` with `{ class, subject, message }`.
- **Text-to-Speech** is already wired up using the browser's built-in
  `SpeechSynthesis` API (`speak()` function in `dashboard.html`) — free,
  no API key needed. Swap it out only if you want a nicer AI-generated voice.
- **Auth** (`login.html`): the form currently just saves to `localStorage`
  and redirects. Replace the `submit` handler with a real `fetch('/api/login')`
  call.
- **Quiz** (`quiz.html` + `js/quiz-data.js`): replace `getQuizSet(subject)`
  with a real API call once quiz APIs are ready.
- **Notes / Assignments / YouTube links** (`teacher.html`): each `<form>`
  is unwired — hook the submit handlers up to your Flask endpoints.

## Design notes

- Fonts: **Baloo 2** (headings/buttons — also supports Devanagari for Hindi
  labels) + **Nunito** (body text), loaded from Google Fonts.
- Color per subject is consistent everywhere: Maths = coral, Science = green,
  English = blue, Hindi = purple — helps young students recognize subjects
  by color, not just text.
- All animations respect `prefers-reduced-motion`.
- Confetti, wobbly "blob" buttons, and the floating star mascot ("Tara")
  are the playful signature — reused across every page for consistency.

## A safety note on the Self Mentor feature

The `home.html` self-mentor section and `teacher.html` "Verified Mentor"
badge are placeholders that assume mentors go through an **admin approval
step** before they can contact students, and that all mentor–student chat
is logged (not private/unmonitored). Please keep that assumption when the
real mentor-matching UI gets built — it matters given the app's users are
children.
