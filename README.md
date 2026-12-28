# JARVIS 2.1 — Cross-platform PWA

## What's new
- Supabase email/password authentication
- Per-user cloud sync for tasks, expenses, notes and study logs
- Realtime subscription for updates from another signed-in device
- Local browser copy remains available
- Browser voice commands (when Web Speech Recognition is supported)
- Spoken dashboard responses through Speech Synthesis
- ChatGPT launch button (opens ChatGPT separately; user starts Voice Mode there)
- Export/import JSON backup retained
- PWA install + offline app shell

## Free plan and cost
Supabase Free is $0/month within its quotas. Current published limits include 500 MB database and 5 GB uncached + 5 GB cached egress; Free projects may pause after one week of inactivity. Check https://supabase.com/pricing before relying on it. No OpenAI API is used, so no API charges are triggered. Existing ChatGPT subscription is used separately.

## Configure Supabase
1. Create a free project at https://supabase.com/dashboard.
2. Open SQL Editor → New query.
3. Paste and run `supabase-setup.sql`.
4. Open Project Settings / API Keys (or Connect) and copy the Project URL and **publishable** key (`sb_publishable_...`).
5. Deploy this app over HTTPS.
6. Open JARVIS → Settings → Cloud Sync. Paste URL and publishable key → Save connection.
7. Enter an email and password (minimum 8 characters) → Create account.
8. If email confirmation is enabled, confirm the email, then sign in.
9. On the other device, open the same app URL, paste the same project URL and publishable key, and sign in with the same account.
10. First device uploads existing local data if no cloud row exists. A device joining an existing account downloads the cloud snapshot.

## Security
- The browser contains only the Supabase publishable key. This key is designed for public clients; security depends on Auth + Row Level Security.
- NEVER place a Supabase secret/service_role key in this app.
- The SQL creates RLS policies so each signed-in user can access only their own row.
- Use a unique strong password. Do not reuse your email password.
- This app stores local copies in browser localStorage. Shared devices should be protected with OS account locks.
- Supabase Free is not a guaranteed backup service. Keep exporting JSON backups.

## Voice behaviour
- The microphone button uses Web Speech API recognition where the browser supports it and microphone permission is granted. Commands supported: `add task ...`, `remember ...`, `log expense 250 food`, `open tasks`, `open expenses`, `open study`, `open notes`, `open ChatGPT`, `read dashboard`.
- Speech recognition support differs by browser and OS. If unsupported on iPhone Safari, use the iOS keyboard Dictation microphone in the quick-capture field or launch ChatGPT Voice.
- Speech synthesis reads supported status responses aloud.
- ChatGPT Voice is not embedded into the PWA. The ChatGPT button opens ChatGPT; tap its Voice icon to begin a conversation. The PWA cannot access a user's ChatGPT Go session or control its voice engine.
- No OpenAI API key is required or used.

## Siri + Action Button
1. Publish the app and copy its HTTPS URL.
2. In iPhone Shortcuts, create a shortcut named `JARVIS 2.1`.
3. Add the `Open URLs` action and paste the exact deployed app URL.
4. Save.
5. Settings → Action Button → Shortcut → select `JARVIS 2.1`.
6. Say `Siri, run JARVIS 2.1` to launch it by voice.
Siri launches the PWA URL; it does not expose a custom native Siri intent or execute every in-app command hands-free.

## Deploy/update with GitHub Pages
- Upload all files/folders in this package to the repository root, replacing old JARVIS 2.0 files.
- Keep `index.html`, `manifest.webmanifest`, `sw.js`, `supabase-setup.sql`, and `icons/` at repository root.
- GitHub repository → Settings → Pages → Deploy from branch → main / root.
- Wait for the HTTPS deployment. Reopen the app on each device; if stale, close the PWA and reopen it after a refresh.
JARVIS 2.1 — GitHub Pages deployment trigger
## Important sync limitation
This build stores the complete app state in one JSON row per account. It syncs after changes and receives realtime updates. If both devices edit different records at exactly the same time, the most recent whole-state upload can overwrite the other device's simultaneous edit (last-write-wins). For normal one-person sequential use this is usually acceptable; for conflict-free multi-device editing, the next version should sync each record independently.
