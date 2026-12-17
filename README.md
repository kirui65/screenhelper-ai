# ScreenHelper AI

ScreenHelper captures one frame from the shared browser tab and sends it to a small server. The server calls Groq's OpenAI-compatible vision API; the API key stays on the server and is never sent to the browser.

## Configure Supabase and Lipwa

1. Install dependencies with `npm ci` and authenticate the Supabase CLI with `npx supabase login`.
2. Create or select your Supabase project, then link it with `npx supabase link <project-ref>`. The initial production schema is versioned in [`supabase/migrations`](supabase/migrations); apply it with `npx supabase db push`.
3. Enable email/password sign-up in Supabase Auth. If email confirmation is enabled, new users must confirm before they can sign in.
4. Create a Lipwa API key and select the receiving M-Pesa channel in the Lipwa dashboard.
5. Set the variables listed in `.env.example` in `.env`: the Groq API key, Supabase project URL plus publishable and secret keys, Lipwa API key and channel ID, and app URL. Use `http://localhost:3000` for `PUBLIC_BASE_URL` locally; use your public HTTPS app URL in production. The CLI-created database password is also stored as `SUPABASE_DB_PASSWORD` in the ignored local `.env` file.
6. Install Node.js 20 or newer, run `npm start`, and open `http://localhost:3000` in a recent desktop browser.
7. Create an account or sign in with email/password, connect a browser tab, then ask your question.

Password reset uses an email OTP. In Supabase Auth > Email Templates > Reset Password, use `{{ .Token }}` in the message instead of a confirmation link. Configure the OTP expiry under Auth > Sign In / Providers; one hour or less is recommended. The user enters the code and new password in this app.

For Supabase Auth email (confirmation, password reset, and email changes), use a verified Resend sending domain and configure Resend SMTP in Supabase Auth. Resend's SMTP settings are host `smtp.resend.com`, port `465`, username `resend`, and your Resend API key as the SMTP password. Use a ScreenHelper-branded sender address on a domain you control. Supabase's default sender is only for testing: it only sends to project organization members and is limited to 2 messages per hour.

The Lipwa callback must be reachable at `${PUBLIC_BASE_URL}/api/lipwa/webhook`. On successful callback, the server confirms the checkout directly against Lipwa before applying credits. The database settles each payment once, so duplicate callbacks do not add duplicate answer bundles.

New accounts get unlimited answers during the first two hours after account creation. After that, each successful KSh 25 payment adds 50 answers. Failed AI requests restore a consumed paid answer.

For staff or owner access, set `UNLIMITED_ACCESS_EMAILS` to a comma-separated list of verified account email addresses in the server environment. Those accounts bypass answer credits and do not see the purchase card. Groq's account limits still apply.

The default model is `qwen/qwen3.8-27b`, which supports image inputs on Groq. Set `GROQ_MODEL` in `.env` to another image-capable model offered by Groq. The server reads `.env` directly and has no runtime package dependencies. In production, set `NODE_ENV=production` so authentication cookies use the `Secure` attribute.

The screenshot and prompt are sent to Groq for inference. Groq says inference data is not retained by default, but may be temporarily logged for reliability or abuse monitoring for up to 30 days; see [Groq's data controls](https://console.groq.com/docs/your-data). Do not submit sensitive information.

## Android app (Expo and EAS Build)

The Android client lives in [`mobile`](mobile/) and is built separately from the web app. It supports Supabase email/password, Android's MediaProjection screen sharing consent, resizable split-screen use, answering a captured screen frame through the existing API, and M-Pesa answer bundle checkout. Screen capture runs in a foreground service with a persistent Stop sharing action. It samples frames locally while active and sends a frame only after the user taps Get an answer. Apps that mark their content secure may appear blank in the capture, and Android may offer whole-display capture or single-app capture depending on OS version and device.

1. Copy `mobile/.env.example` to `mobile/.env` and set the API URL, Supabase URL, and publishable key. These are public client settings; never put server secrets in the mobile environment.
2. From `mobile`, install dependencies with `npm install` and start local development with `npm start`.
3. Sign in to Expo with `npx eas-cli login`, link this project with `npx eas-cli init`, and run `npx eas-cli build --platform android --profile preview`.
4. The `preview` EAS profile produces an internally distributable APK that can be installed directly on Android. The `production` profile produces an Android App Bundle for store distribution.

The API accepts Supabase bearer tokens for the native client while retaining cookie sessions for the web client. Set all three `EXPO_PUBLIC_*` values in the EAS project's `preview` and `production` environments before cloud builds.
