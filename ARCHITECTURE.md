# HablaYa — AI Spanish Speaking Tutor

PWA + Node server (`node:http`, no Express) in one Railway container, plus a separate Python voice agent service. Helps Dutch native speakers learn Spanish through real spoken conversations with an AI tutor that catches code-switching ("Je bedoelt: la playa!") and corrects pronunciation.

Live at: **https://hablaya-production.up.railway.app**
Repo: **https://github.com/carlnickhaspels-jpg/hablaya**
Railway project: **Hablaya Spanish learning** (project id `4d0fa1aa-1dbd-4410-98ed-78d28595e9b6`)

---

## Architecture

Two Railway services plus Postgres:

1. **hablaya** (Node, `server.js`): static file server for the Expo Router web build (`/dist`), auth/feedback against Postgres, the text endpoints (`/api/hint`, `/api/translate`, `/api/improve`, `/api/tutor`), and `POST /api/livekit/token` (see `livekitToken.js`), which mints the LiveKit room token and dispatches the voice agent for that room.
2. **hablaya-voice-agent** (Python, `voice-agent/`, LiveKit Agents): joins the LiveKit Cloud room and runs the whole spoken conversation: speech recognition, brain, voice. Tutor behaviour (prompt, level, scenario, tutor choice, correction intensity) is passed from `server.js` in the dispatch metadata.

Frontend is React Native via Expo Router, shipped as a web build (PWA). The conversation screen (`app/conversation/[id].tsx`) talks to LiveKit through `src/services/livekitVoice.ts` (WebRTC). The old MediaRecorder + `/api/transcribe` + `/api/tutor` + `/api/tts` path is no longer used by the conversation screen (it stayed silent on iPhone, see `ERRORS.md`).

```
┌─────────────────────────────────────────┐
│  iPhone Safari (PWA)                    │
│   - Expo Router web bundle              │
│   - livekitVoice.ts (WebRTC mic + audio)│
└─────────────────────────────────────────┘
      │ HTTPS                     │ WebRTC
      ▼                           ▼
┌──────────────────────────┐   ┌───────────────────────┐
│ Railway: hablaya         │   │ LiveKit Cloud         │
│  - /dist static files    │──▶│  (rooms, own project) │
│  - /api/auth/*           │   └───────────────────────┘
│  - POST /api/livekit/    │               │
│    token (+ agent        │               ▼
│    dispatch)             │   ┌───────────────────────────────┐
│  - /api/hint, translate, │   │ Railway: hablaya-voice-agent  │
│    improve, feedback     │   │  STT: OpenAI gpt-live-        │
└──────────────────────────┘   │       transcribe (es,nl,en)   │
      │                        │  Brain: OpenAI gpt-4o-mini    │
      ▼                        │  Voice: ElevenLabs pcm_24000  │
┌──────────────────────────┐   │   (fallback OpenAI "nova")    │
│ Railway: Postgres        │   └───────────────────────────────┘
│  - users, sessions,      │
│    invite_codes, feedback│
└──────────────────────────┘
```

Speech setup (defaults, all set in `voice-agent/src/hablaya_voice_agent/config.py`):
- **Speech recognition:** OpenAI `gpt-live-transcribe` with the languages `es,nl,en` (`VOICE_STT`, `VOICE_STT_OPENAI_MODEL`, `VOICE_STT_TALEN`). Deepgram nova-3 and ElevenLabs Scribe can be selected but were rejected after tests (wrong language, see `ERRORS.md`).
- **Brain:** `gpt-4o-mini`.
- **Voice:** ElevenLabs, format `pcm_24000`, one voice per tutor (`ELEVENLABS_VOICE_ID` = Carlos, `ELEVENLABS_VOICE_ID_MARIA` = María). If the ElevenLabs key or voice id is missing the agent falls back to OpenAI `tts-1` voice "nova".
- **End of turn:** after the last speech the agent waits at least `VOICE_BEURT_MIN_SECONDEN` (0.3) and at most `VOICE_BEURT_MAX_SECONDEN` (1.8) seconds before answering.
- **Tutor choice and correction intensity** are stored on the device (`src/services/preferences.ts`, AsyncStorage) and sent with the token request.
- **Build id for the update banner:** `scripts/write-build-id.js` (run from `nixpacks.toml` before `expo export`) writes `src/constants/buildId.generated.json`; the app bundle and `GET /api/version` share the same id.

---

## Required env vars

### Railway → hablaya service → Variables

| Var | Purpose | Required |
|---|---|---|
| `OPENAI_API_KEY` | `/api/tutor`, `/api/hint`, `/api/translate`, `/api/improve` (GPT-4o-mini) | ✅ Yes |
| `DATABASE_URL` | Postgres connection (set as `${{Postgres.DATABASE_URL}}` reference) | ✅ Yes — without it, signup fails |
| `JWT_SECRET` | Signing user session tokens. 32+ random chars | ✅ Yes |
| `LIVEKIT_URL` | LiveKit Cloud project URL (`wss://...`) | ✅ Yes — without all three LIVEKIT vars `/api/livekit/token` returns 503 |
| `LIVEKIT_API_KEY` | LiveKit API key, used to mint room tokens | ✅ Yes |
| `LIVEKIT_API_SECRET` | LiveKit API secret | ✅ Yes |
| `APP_URL` | Public app URL; used as allowed origin (`server.js`) and in e-mail links (`email.js`) | Optional |
| `RESEND_API_KEY` | Sending password-reset e-mails (`email.js`) | Optional |
| `EMAIL_FROM` | Sender of those e-mails (default `HablaYa <onboarding@resend.dev>`) | Optional |
| `POSTHOG_API_KEY` | Analytics (free tier on posthog.com) | Optional |
| `POSTHOG_HOST` | `https://eu.i.posthog.com` or `.us.` (default EU) | Optional |
| `PORT` | Auto-injected by Railway (default 3000) | Auto |
| `RAILWAY_GIT_COMMIT_SHA` | Build id and `/api/version` | Auto (Railway) |
| `RAILWAY_DEPLOYMENT_CREATED_AT` | `deployedAt` in `/api/version` | Auto (Railway) |

### Railway → hablaya-voice-agent service → Variables

Names only. The LiveKit values must come from the same LiveKit Cloud project as the hablaya service, and that project must be HablaYa's own (see `voice-agent/README.md`). All other variables are read by `voice-agent/src/hablaya_voice_agent/config.py`.

| Var | Purpose | Default | Required |
|---|---|---|---|
| `LIVEKIT_URL` | LiveKit Cloud URL (read by LiveKit itself) | none | ✅ Yes |
| `LIVEKIT_API_KEY` | LiveKit API key (read by LiveKit itself) | none | ✅ Yes |
| `LIVEKIT_API_SECRET` | LiveKit API secret (read by LiveKit itself) | none | ✅ Yes |
| `OPENAI_API_KEY` | Brain, OpenAI speech recognition, OpenAI voice fallback | empty | ✅ Yes |
| `ELEVENLABS_API_KEY` | ElevenLabs voice (and Scribe if selected) | empty | Optional — without it the voice falls back to OpenAI "nova" |
| `ELEVENLABS_VOICE_ID` | ElevenLabs voice of Carlos | empty | Optional — without it the voice falls back to OpenAI "nova" |
| `ELEVENLABS_VOICE_ID_MARIA` | ElevenLabs voice of María | empty | Optional — without it María uses OpenAI "nova" |
| `DEEPGRAM_API_KEY` | Deepgram speech recognition | empty | Only if `VOICE_STT=deepgram` |
| `VOICE_STT` | Speech recognition: `openai` / `elevenlabs` / `deepgram` | `openai` | Optional |
| `VOICE_STT_OPENAI_MODEL` | OpenAI recognition model | `gpt-live-transcribe` | Optional |
| `VOICE_STT_TALEN` | Comma-separated languages for gpt-live-transcribe | `es,nl,en` | Optional |
| `VOICE_STT_TAAL` | Main language for ElevenLabs and non-list OpenAI models (`auto` allowed) | `es` | Optional |
| `VOICE_STT_EXTRA_TALEN` | Extra languages next to the main one (ElevenLabs only) | `nl` | Optional |
| `VOICE_STT_STILTE_SECONDEN` | Seconds of silence before ElevenLabs finalises a sentence | `1.0` | Optional |
| `VOICE_STT_DEEPGRAM_TAAL` | Deepgram language (`multi` or a code) | `multi` | Optional |
| `VOICE_TTS` | Voice: `elevenlabs` / `openai` | `elevenlabs` | Optional |
| `VOICE_TTS_ELEVENLABS_MODEL` | ElevenLabs model | `eleven_v4_turbo` | Optional |
| `VOICE_TTS_ELEVENLABS_FORMAAT` | ElevenLabs audio format | `pcm_24000` | Optional |
| `VOICE_LLM_MODEL` | Brain model | `gpt-4o-mini` | Optional |
| `VOICE_LLM_TEMPERATURE` | Brain temperature | `0.8` | Optional |
| `VOICE_LLM_MAX_TOKENS` | Max tokens per reply | `250` | Optional |
| `VOICE_ONDERBREEK_WOORDEN` | Words the learner must say before the tutor stops talking | `2` | Optional |
| `VOICE_ONDERBREEK_SECONDEN` | Seconds of speech before an interruption counts | `0.8` | Optional |
| `VOICE_ONDERBREEK_HERSTEL_SECONDEN` | Seconds after which the voice resumes after a false interruption | `2.0` | Optional |
| `VOICE_ONDERBREEK_MODUS` | Interruption mode: empty (auto) / `vad` / `adaptive` | empty | Optional |
| `VOICE_BEURT_MIN_SECONDEN` | Minimum wait after last speech before answering | `0.3` | Optional |
| `VOICE_BEURT_MAX_SECONDEN` | Maximum wait when the turn model is unsure | `1.8` | Optional |
| `PORT` | Port of the worker's HTTP server (Railway sets it) | `8081` | Auto |

---

## Key files

### Backend
- `server.js` — HTTP server. Routes table is in the bottom `createServer` callback. New endpoints add their handler above and a route entry inline.
- `db.js` — Postgres pool + auto-migrations. Tables defined in `runMigrations()`. Adds a default invite code `HABLAYA-TEST` (100 uses) on first deploy.
- `auth.js` — All auth endpoints: signup (validates invite code), signin, me, signout, profile update. JWT-based with server-side session table for revocation.

### Client services (`src/services/`)
- `ai.ts` — `generateTutorResponse`, `getSpanishHint`, `translateText`, `improveSentence`, `generatePronunciationFeedback`. All call backend endpoints; falls back to mock data only if API errors.
- `livekitVoice.ts` — The speech path of the conversation screen: fetches a token from `POST /api/livekit/token`, connects to LiveKit (WebRTC) and plays the voice agent's audio. Speech recognition, brain and voice run in `voice-agent/`.
- `preferences.ts` — Tutor choice (Carlos/María) and correction intensity, stored on the device (AsyncStorage) and sent with the token request.
- `speech.ts` — Old speech path (MediaRecorder → `/api/transcribe`, `/api/tts` via `<audio>`, `expo-speech` fallback). No longer the speech path of the conversation screen.
- `authApi.ts` — JWT in AsyncStorage, calls all `/api/auth/*` endpoints, includes `submitFeedback`.
- `analytics.ts` — Lazy PostHog init via `/api/config`. No-op when key missing or on native.

### Client UI
- `app/_layout.tsx` — Root stack + `<PwaInstallBanner />` + analytics page-view tracking
- `app/(auth)/sign-up.tsx` — Email + password + name + **invite code** required
- `app/conversation/[id].tsx` — The hero screen. Spoken conversation with the tutor over LiveKit (hands-free), hint button, translate-on-tap, improve button.
- `src/components/`:
  - `MicButton` — pulses orange in awaiting-reply state
  - `PickerModal` / `ConfirmModal` — used everywhere instead of `Alert.alert` (which is unreliable on web)
  - `FeedbackModal`, `PwaInstallBanner`, `TranslatePopup`, `ImprovePopup`, `HintBar`, `CorrectionCard`

---

## Conversation flow (the core UX)

1. The conversation screen asks `POST /api/livekit/token` for a room token (sends scenario, level, tutor and correction intensity). `server.js` mints the token and dispatches the `hablaya-tutor` agent to that room.
2. The browser connects to LiveKit Cloud over WebRTC and opens the microphone.
3. The voice agent (`voice-agent/`) hears the learner: OpenAI `gpt-live-transcribe` (es, nl, en) streams the text; the turn model decides when the learner has finished (wait 0.3–1.8 s).
4. `gpt-4o-mini` answers using the tutor prompt built by `server.js`:
   - Catch any English/Dutch words → start reply with **"Je bedoelt: ..."**
   - Keep replies short, end with a Spanish question
   - Correction intensity and tutor (Carlos/María) as chosen by the learner
5. ElevenLabs speaks the reply (`pcm_24000`, voice of the chosen tutor; OpenAI "nova" as fallback). The learner can interrupt by speaking real words.
6. Loop. The pronunciation tip based on uncertain Whisper segments of the old route is not part of the agent (see `voice-agent/README.md`, "Bekende beperkingen").

The old route (tap-to-toggle mic → `/api/transcribe` → `/api/tutor` → `/api/tts`) still exists in `server.js` but the conversation screen no longer uses it.

---

## Deployment workflow

```bash
# 1. Make changes
# 2. (The build id is generated automatically by scripts/write-build-id.js during the build)
# 3. Commit + push:
git add -A && git commit -m "..." && git push origin master
```

Railway auto-deploys on push to master (hablaya service). Build steps from `nixpacks.toml`:
1. `npm install`
2. `node scripts/write-build-id.js && npx expo export --platform web` → writes the shared build id, outputs to `/dist`
3. `node server.js` runs the static + API server

The hablaya-voice-agent service is a separate Railway service, built from the Dockerfile in `voice-agent/` and deployed with `railway up voice-agent --path-as-root --service hablaya-voice-agent` (it is not built automatically from a push to master); see `voice-agent/README.md`.

Build time: ~2-3 minutes from push.

### Verify a deploy is live
```bash
curl https://hablaya-production.up.railway.app/api/version
# Compare returned version (commit SHA) with current git HEAD
```

The Profile screen shows live "Up to date" / "Update available" banner using this endpoint.

---

## Common gotchas

### iOS Safari PWA caching is brutal
HTML responses set `Cache-Control: no-store, no-cache, must-revalidate` + `Pragma: no-cache` — but iOS PWAs sometimes still serve stale. The Profile screen has two escape hatches:
- **🔄 Force Update Now** — unregisters service workers, clears Cache Storage, reloads with `?_t=<timestamp>`
- **🗑 Clear All Cached Data** — also wipes localStorage, sessionStorage, IndexedDB

### Web Speech API (SpeechRecognition) doesn't work on iOS
That's why we use MediaRecorder + Whisper instead. Don't add `webkitSpeechRecognition` back — it's broken on iPhone.

### `Alert.alert` doesn't work on web
React Native Web's Alert is silent for multi-button alerts. Always use `PickerModal` or `ConfirmModal` instead.

### JSX text content doesn't process `\u00XX` escapes
`<Text>¡Hola</Text>` renders literally. Wrap in template literal: `<Text>{\`¡Hola\`}</Text>` or use the actual `¡` character.

### TTS model choice matters massively
`gpt-4o-mini-tts` adds 3-5s latency. We use `tts-1` instead — slightly less hi-fi but native enough and 5-10x faster.

### Whisper hallucinates on silence
Returns "Goodbye", "Thank you", "Music", "Subtítulos" etc. when given near-silent audio. Server filters these — see `hallucinations` array in `handleTranscribe`.

### Cost per active user
Not re-measured for the LiveKit setup (LiveKit Cloud, OpenAI gpt-live-transcribe, ElevenLabs, GPT-4o-mini). The figures of the old route (Whisper ~$0.006/min, tts-1 ~$0.015 per 1000 chars) no longer apply to the conversation screen.

---

## Adding a new conversation scenario

Edit `src/constants/scenarios.ts`. Each scenario:
```ts
{
  id: 'theme-name-kebab',  // becomes the URL: /conversation/theme-name-kebab
  title: 'English Title',
  titleEs: 'Título en Español',
  description: 'Brief context shown on the card',
  theme: 'travel' | 'social' | 'daily-life' | 'work',
  difficulty: 1-5,
  estimatedMinutes: 3-8,
  context: 'What the AI tutor needs to know about the scenario (sets the role-play). Include character details, setting, conversational goal.',
  starterPrompt: 'The first thing the AI says in Spanish to start the conversation.',
  tags: ['array', 'of', 'tags'],
}
```

The `context` is injected into the tutor's system prompt for that conversation, so the AI stays in character (waiter, colleague, friend, etc.).

---

## Tester invite codes

Default code seeded on first DB migration: **`HABLAYA-TEST`** (100 uses).

To add a new code via SQL on Railway Postgres:
```sql
INSERT INTO invite_codes (code, label, max_uses) VALUES ('CODE-NAME', 'Description', 50);
```

---

## What was tried and abandoned

- **Voice Activity Detection (VAD)** — RMS-based VAD using Web Audio API. Worked in theory but was unreliable: iOS Safari auto-suspends AudioContext after media playback, echo cancellation isn't perfect (TTS leaks back into mic), threshold tuning was impossible across environments. Replaced with simple tap-to-toggle in v2.
- **Web Speech API (`webkitSpeechRecognition`)** — Doesn't work on iOS. Replaced with MediaRecorder + Whisper.
- **`Alert.alert`** — Silently fails for multi-button on web. Replaced with custom Modal components.
- **`gpt-4o-mini-tts`** — Too slow (3-5s latency). Replaced with `tts-1` (sub-second).
- **`expo-speech` for primary TTS** — Single-language voice only (es-MX), butchers Dutch words. Replaced with OpenAI TTS streamed via `<audio>`. Kept as fallback when /api/tts fails.

---

## Future work (if revived)

- Real iOS native app via Expo EAS Build (requires swapping MediaRecorder/Web Audio for `expo-av`, $99/year Apple Developer Account)
- Conversation history persistence (sessions table exists but isn't populated yet — only auth sessions live there)
- Per-user progress tracking (streaks, fluency score, error trends are currently mocked in UI from `app/(tabs)/progress.tsx` MOCK_RECENT_SESSIONS)
- Stripe subscription (the paywall screen exists at `app/(tabs)/subscription.tsx` but doesn't actually charge)
- Spaced repetition for vocabulary the user struggled with
- Voice cloning so each tutor has a distinct character voice
