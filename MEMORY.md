# HablaYa — Decisions Log

## 2026-04-28, Tap-to-toggle als enige speak-mode (geen VAD meer)
**What was decided:** Mic werkt via simpele tap-to-toggle (1 tik start, 1 tik stop). Na AI-antwoord pulseert de mic zacht oranje als invitation.
**Why:** VAD (voice activity detection) is fundamenteel onbetrouwbaar in mobiele browsers — iOS Safari suspendt AudioContext na audio-playback, echo-cancellation lekt TTS terug naar mic, threshold-tuning werkt niet voor alle omgevingen.
**What was rejected:** Web Audio API VAD met RMS-threshold + cooldown na resume (geprobeerd, flickerde tussen "Listening" en "Hearing you"); MediaSource streaming voor lagere TTS latency (te complex voor de winst).

## 2026-04-28, OpenAI tts-1 ipv gpt-4o-mini-tts
**What was decided:** TTS draait op `tts-1` model met `nova` voice, gestreamd via `<audio src="/api/tts?text=...">`.
**Why:** gpt-4o-mini-tts gaf 3-5s latency per AI-antwoord. tts-1 is 5-10x sneller, kwaliteit is goed genoeg voor conversatie. Streaming via `<audio>` start playback bij eerste bytes ipv te wachten op volledige Blob.
**What was rejected:** ElevenLabs (extra API key, kosten); expo-speech als primary (single-language, butchert NL woorden).

## 2026-04-28, OpenAI als enige AI-provider
**What was decided:** Whisper voor STT, GPT-4o-mini voor tutor + hint + translate + improve, tts-1 voor TTS. Alles via één `OPENAI_API_KEY`.
**Why:** Eén key, één rekening, één SDK. GPT-4o-mini is goedkoop genoeg (~$0.0001 per turn). Claude was originele plan in de blueprint maar zou een tweede API key + integratie betekenen.
**What was rejected:** Claude Sonnet voor tutoring (brengt geen significante kwaliteitsverbetering voor deze use case); Deepgram voor STT (Whisper werkt prima, één minder API).

## 2026-04-28, Postgres in dezelfde Railway project ipv Supabase
**What was decided:** Postgres service in dezelfde Railway project ("Hablaya Spanish learning") met directe `pg` connection vanuit server.js. JWT-auth via eigen endpoints in auth.js.
**Why:** Minder platformen om te beheren. Postgres + Express + static serve in één container is makkelijker te debuggen. Auth is simpel genoeg om zelf te schrijven (bcrypt + jsonwebtoken).
**What was rejected:** Supabase (extra platform, overkill voor MVP); NextAuth (vereist Next.js); Auth0 (paid, complex).

## 2026-04-28, Invite-code gated signup voor private beta
**What was decided:** Signup vereist `inviteCode` veld, gevalideerd tegen `invite_codes` table. Default code `HABLAYA-TEST` wordt geseed bij eerste DB-migratie (100 uses).
**Why:** Voorkomt dat random bezoekers OpenAI credits eten. Gives Carl control over wie test.
**What was rejected:** Open signup met rate-limiting (te makkelijk te misbruiken); waitlist (extra friction, geen gated invite-codes).

## 2026-04-28, PWA als distributiemodel ipv native iOS app
**What was decided:** App distribueert als PWA via Safari "Add to Home Screen". Geen App Store, geen TestFlight, geen Apple Developer Account.
**Why:** Geen €99/jaar fee, geen review process, updates landen direct bij elke push, code blijft web-only (MediaRecorder + Web Audio API).
**What was rejected:** Expo EAS Build naar iOS native (vereist Apple Developer Account + native audio code rewrite via expo-av); React Native via Expo Go (alleen voor development).

## 2026-04-28, Custom Modal componenten ipv Alert.alert
**What was decided:** Alle multi-button alerts gebruiken `PickerModal` of `ConfirmModal` (eigen components in src/components/).
**Why:** React Native Web's Alert.alert is silent voor multi-button alerts in browsers — knoppen doen niets. Eigen Modals werken consistent op web + native.
**What was rejected:** window.confirm/prompt (lelijk, niet stylable); externe modal library (extra dependency).

## 2026-04-28, GPT-4o-mini system prompt gebruikt Nederlands voor uitleg
**What was decided:** Tutor-conversatie blijft in Spaans, maar elke uitleg/correctie/teaching moment is in het Nederlands. Format: "Je bedoelt: '[Spaanse zin]'! 👇 [Dutch word] = [Spanish word]". Als Whisper een woord met low confidence transcribeert, krijgt de tutor een hint en geeft 🔊 pronunciation tip in NL.
**Why:** Carl is NL native, beginner Spaans. Spaanse uitleg is onbegrijpelijk voor hem. Echte leraar-gedrag = expliciet "Je bedoelt..." zeggen ipv smooth doortranslaten.
**What was rejected:** Engelse uitleg (NL beter voor NL native); alleen Spanish met emoji-codes (te abstract voor beginner).

## 2026-04-28, Cache-busting via no-store + URL timestamp + clear-all knop
**What was decided:** HTML responses sturen `Cache-Control: no-store, no-cache, must-revalidate` + `Pragma: no-cache`. Profile heeft "Force Update Now" (unregisters SW + clears Cache Storage + reload met `?_t=`) en "Clear All Cached Data" (wipe IndexedDB/localStorage/sessionStorage too).
**Why:** iOS Safari PWA caching is brutaal. `no-cache` alleen werd genegeerd, gebruikers bleven op v1.0 hangen. Drie defenses gestapeld werkt eindelijk.
**What was rejected:** Service worker met network-first strategy (te complex voor MVP, kan zelf weer cache-issues maken); query string op asset URLs (assets hebben al hashed filenames, niet de bottleneck).

## 2026-10-18, AI-endpoints alleen voor ingelogde gebruikers + rate limit
**What was decided:** `/api/transcribe`, `/api/tutor`, `/api/hint`, `/api/translate`, `/api/improve` en `/api/tts` (POST én GET) vereisen een geldige HablaYa-JWT (`auth.verifyToken`, dus ook een actieve sessie-rij). Zonder token: 401. Per gebruiker max 60 AI-calls per minuut (in-memory, 429 + `Retry-After: 60`). CORS `*` is weg: alleen `APP_URL` wordt als origin teruggegeven. De client stuurt het token mee via de bestaande `authedFetch` uit `authApi.ts`, ook bij de TTS-GET (die al als Blob werd opgehaald, dus de iOS-audioflow blijft gelijk).
**Why:** Iedereen met de URL kon de OpenAI-key leegtrekken. De app vereist al een login vóór elk gesprek, dus voor echte gebruikers verandert er niets.
**What was rejected:** TTS-token in de querystring (`?token=`) — komt in logs en browsergeschiedenis terecht en is niet nodig omdat de TTS al via `fetch` gaat; een npm-pakket voor rate limiting (niet nodig voor één container); rate limit per IP (gebruikers achter hetzelfde netwerk raken elkaar, en zonder token kom je er toch al niet door); een dag-limiet per gebruiker (nog niet gevraagd, open punt).

## 2026-10-18, Handsfree blijft; microfoon gaat dicht zolang de tutor praat
**What was decided:** De handsfree-modus (automatisch luisteren) blijft. Tijdens het voorlezen van Maria's antwoord wordt de microfoon volledig vrijgegeven (tracks gestopt, AudioContext gesloten) en daarna automatisch opnieuw geopend.
**Why:** Op de iPhone bleef Maria's antwoord stil zolang de microfoon openstond (getest door Carl: bij typen met de microfoon uit klonk het antwoord wel). Let op: dit gaat in tegen het besluit van 2026-04-28 (tap-to-toggle); handsfree werd op 2026-06-09 (commit 1b38d72) al teruggezet zonder dat hier vast te leggen. Carl koos op 2026-10-18 bewust voor handsfree, tot de LiveKit-versie er is.
**What was rejected:** Terug naar tikken-om-te-praten (minder vloeiend; Carl wilde handsfree houden); alleen de AudioContext pauzeren (dat was de bestaande aanpak en bleef stil op iOS).

## 2026-10-18, Gespreksscherm gaat over op de LiveKit-spraakagent
**What was decided:** Het echte gespreksscherm praat via de LiveKit-spraakagent (Python-dienst hablaya-voice-agent) in plaats van de oude route (client-VAD + /api/transcribe + /api/tutor + /api/tts). Getypte berichten gaan naar dezelfde agent. Het eindscherm toont alleen echte gegevens. Statusteksten in het Nederlands.
**Why:** De oude route bleef op de iPhone stil (drie pogingen mislukt, zie ERRORS.md) en was traag (drie losse stappen na elkaar). De proef op /voice-test werkte op de iPhone: Maria hoorbaar, 3,6-4,2 s per beurt nog zonder ElevenLabs.
**What was rejected:** Terugvallen op de oude spraakroute (werkt niet op iPhone); typen via de oude /api/tutor-route (dan zit de getypte zin niet in Maria's geheugen); de vaste uitspraakscore van 78 tonen (misleidend voor testers).

## 2026-10-18, De tutor heet Carlos (mannenstem)
**What was decided:** De tutor heet voortaan Carlos en spreekt met de door Carl gekozen ElevenLabs-mannenstem (stem-ID o0SveC0zgHFuCsEO3vHR). Naam en grammatica aangepast in de lesmodus (server.js en voice-agent/tutor_prompt.py), de lesscenario's ("Soy Carlos, tu profesor" / "Ik ben Carlos, je leraar") en de statusteksten van het gespreksscherm.
**Why:** Carl koos een mannenstem; een vrouwennaam (Maria) met een mannenstem klopt niet.
**What was rejected:** Maria houden met een vrouwenstem (Carl wilde de mannenstem); Maria houden met de mannenstem (inconsistent). Rollen in oefenscenario's (zoals de vriendin Mariana) zijn niet hernoemd: dat zijn personages, niet de tutor.

## 2026-10-18, Spraakherkenning via OpenAI, stem via ElevenLabs (pcm_24000)
**What was decided:** De spraakagent herkent spraak met OpenAI gpt-4o-transcribe (Spaans) en spreekt met de ElevenLabs-mannenstem van Carlos, in het formaat pcm_24000. Vastgelegd als standaard in voice-agent/config.py (VOICE_STT=openai, VOICE_TTS_ELEVENLABS_FORMAAT=pcm_24000).
**Why:** ElevenLabs Scribe gokte bij "auto" Bulgaars, vertaalde met Nederlands als extra taal het Spaans naar het Nederlands, en gaf zonder server-VAD nooit een definitieve zin. OpenAI verstond Carl goed: 1,5-3,2 s per beurt met de ElevenLabs-stem (iPhone-test 2026-10-18). Het plugin-standaardformaat mp3_22050_32 gaf hoorbare kraakjes.
**What was rejected:** ElevenLabs-herkenning (zie boven); Deepgram (beste voor Spaans+Nederlands door elkaar, maar een nieuw account; later te heroverwegen); OpenAI-stem (veel trager: 1,3-2,4 s tot eerste geluid tegen 0,15-0,2 s).

## 2026-10-18, Later te bouwen (gekozen door Carl)
**What was decided:** Op de lijst voor later: correctie-intensiteit die Carlos echt volgt, spreeksnelheid, echte privacy- en voorwaardenpagina's (tekst van Carl of een jurist), en de app-teksten in het Nederlands.
**Why:** Uit de controle van het profielscherm bleek dat deze instellingen nu niets doen; Carl wil ze op termijn werkend hebben.
**What was rejected:** Niets; de overige niet-werkende instellingen bespreekt Carl per stuk.

## 2026-10-18, Tutorkeuze Carlos/María en correctie-intensiteit
**What was decided:** De leerling kiest in het profiel de tutor (Carlos, man, of María, vrouw) en de correctie-intensiteit (alle fouten, alleen belangrijke, flow). Beide keuzes staan op het toestel (AsyncStorage, src/services/preferences.ts) en gaan mee in het token-verzoek en de dispatch-metadata naar de spraakagent. De agent past naam, geslacht (profesor/profesora, encantado/encantada, leraar/lerares), lesmodus-tekst, stem en correctieblok aan. María gebruikt ELEVENLABS_VOICE_ID_MARIA; ontbreekt die, dan de OpenAI-stem "nova" (vrouw), nooit de stem van Carlos. In het profiel zijn de rijen verborgen die niets doen (spreeksnelheid, taal, meldingen, abonnement, help, beoordeling, privacy, voorwaarden) en is "Retake Speaking Assessment" vervangen door "Change Level".
**Why:** Simpelste werkende oplossing voor de beta: geen databasewijziging nodig en de instellingen werken nu echt, in plaats van alleen te bestaan op het scherm.
**What was rejected:** Opslag in de database (voor nu te zwaar; keuzes op het toestel eerst, later eventueel synchroniseren); de nep-gesproken beoordeling (vervangen door een eerlijke niveauwijziging, de beoordelingsschermen zijn niet verwijderd); niet-werkende rijen laten staan (verborgen voor de beta).

## 2026-12-15, Proef: Deepgram nova-3 als spraakherkenning (aan via instelling)
**What was decided:** De spraakagent kan Deepgram nova-3 gebruiken voor het verstaan (`VOICE_STT=deepgram`, taal `VOICE_STT_DEEPGRAM_TAAL`, standaard `multi`: Spaans en Nederlands door elkaar). De code-standaard blijft `openai`; de proef staat alleen aan via de instelling op Railway en is terug te draaien door die weg te halen. Zonder `DEEPGRAM_API_KEY` valt de agent terug op OpenAI. Pakket `livekit-plugins-deepgram==1.8.4` (zelfde versie als de rest).
**Why:** Het verstaan via OpenAI was het traagste deel van een beurt (1,2-1,9 s, oktober). Deepgram verstaat terwijl de leerling praat; Carls telefoonmotor in Jarvis gebruikt nova-3 met goed resultaat. Carl koos de proef (15-12).
**What was rejected:** De Jarvis-telefoonmotor (Vapi) zelf overnemen: gebouwd voor bellen via Carls pc, kost per minuut, en HablaYa gebruikt al hetzelfde principe (snel model aan de lijn). Deepgram meteen als standaard: eerst bewijzen dat het Spaans van een Nederlandse leerling niet als Nederlands wordt opgeschreven (het probleem van ElevenLabs).

## 2026-12-15, Deepgram-proef gestopt; proef met OpenAI gpt-live-transcribe (Spaans, Nederlands, Engels)
**What was decided:** Deepgram `multi` teruggedraaid (`VOICE_STT=openai` op Railway, 08:20). Nieuwe optie: `VOICE_STT_OPENAI_MODEL` (standaard `gpt-4o-transcribe`, ongewijzigd) met `gpt-transcribe` of `gpt-live-transcribe`, die een lijst talen krijgen uit `VOICE_STT_TALEN` (standaard `es,nl,en`). gpt-live-transcribe streamt en gebruikt de al geladen silero-VAD. Aan te zetten met één instelling.
**Why:** Carls test 15-12: Deepgram `multi` verstond slecht en schreef Arabische tekens; verstaan was wel snel (0,3 s) maar de beurt als geheel niet (2,7-3,7 s, waarvan 2,5 s wachten op einde beurt). Carl wil Spaans, Nederlands en Engels verstaan. Deepgram kan talen alleen als voorkeur opgeven (`language_hint`, niet in de plugin 1.8.4), OpenAI's nieuwe modellen nemen een expliciete lijst.
**What was rejected:** Deepgram met alleen `es` (Nederlandse woorden verhaspeld); Deepgram met `language_hint` via een eigen aanpassing van de plugin (alleen een voorkeur, geen grens, en een omweg in andermans code).

## 2026-12-15, gpt-live-transcribe wordt de standaard; wachttijd einde beurt instelbaar
**What was decided:** De spraakagent verstaat standaard met OpenAI `gpt-live-transcribe` en de talen es,nl,en (in code vastgelegd, niet alleen als Railway-instelling). De wachttijd aan het einde van een beurt is instelbaar via `VOICE_BEURT_MIN_SECONDEN` (0,3) en `VOICE_BEURT_MAX_SECONDEN` (2,5); de standaard is ongewijzigd, 1,8 s volgt pas na Carls ja als proef op Railway.
**Why:** Carl 15-12: "werkt echt heel goed nu". Gemeten na de wissel: meeste beurten 1,8-2,8 s (eerder 1,5-3,2 s met gpt-4o-transcribe, 2,7-3,7 s met Deepgram). In 11 van 22 beurten wachtte de agent de volle 2,5 s omdat het beurtmodel twijfelde; dat is nu de grootste vertraging.
**What was rejected:** De standaard alleen in Railway laten staan (valt stil terug als die instelling verdwijnt); de wachttijd meteen verlagen (eerst instelbaar maken, dan meten); de kans van het beurtmodel apart loggen (de bestaande `eou_delay_s` van 2,5 s laat al zien hoe vaak het maximum wordt geraakt).
**Bewust aangepaste testverwachting:** `test_select_stt_openai_default_model_unchanged` verwacht nu gpt-live-transcribe als standaard en test het oude model als keuze.

## 2026-12-15, Wachttijd einde beurt standaard 1,8 s
**What was decided:** `VOICE_BEURT_MAX_SECONDEN` staat in de code standaard op 1,8 s (was 2,5).
**Why:** Proef op Railway 15-12: Carl "werkt sneller", geen meldingen van te vroege onderbrekingen; 10 beurten, mediaan 1,95 s (min 1,8, max 3,1); twijfelbeurten ~1,9-2,2 s in plaats van ~2,6 s.
**What was rejected:** Alleen de Railway-instelling laten staan (valt stil terug op 2,5 als die verdwijnt); lager dan 1,8 (meer kans dat een nadenkende beginner wordt onderbroken; niet getest).
**Bewust aangepaste testverwachting:** `test_endpointing_follows_settings` verwacht nu 1,8 als standaard en test 2,5 via de instelling.

## 2026-12-15, Melding als de tutor niet kan antwoorden
**What was decided:** (A) De spraakagent zegt bij een onherstelbare fout van het taalmodel één vaste Nederlandse regel ("Sorry, ik kan je even niet antwoorden door een storing. Probeer het zo nog eens."), via het sessie-event `error` (`ErrorEvent.error.recoverable == False`), hooguit één keer per 30 s en gelogd. Bij een fout van de stem zelf wordt niets uitgesproken. (B) De client toont de bestaande foutbalk "Carlos/María reageert niet. Tik op de microfoon om opnieuw te beginnen." als de tutor langer dan 12 s in "thinking" blijft; de balk verdwijnt zodra de tutor weer praat.
**Why:** Toen het OpenAI-tegoed op was, gaf elk LLM-verzoek een 429 en hoorden en zagen testers niets; ze dachten dat de app traag was.
**What was rejected:** Een aparte timer in `livekitVoice.ts` (de schermstatus volstaat); een melding bij elke fout (spam); een gesproken melding bij stemstoring (kan niet, daarvoor dient de client-melding).
