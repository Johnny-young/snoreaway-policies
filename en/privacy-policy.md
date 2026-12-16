# Privacy Policy

**Last updated: December 15, 2026**

This policy explains how yangzongzhi ("we", "us"), the independent developer of SnoreAway, handles personal data when you use the SnoreAway app. You can contact us at the email address below.

## What we process and why

- **Account and profile.** We use your account ID, login email, and the identifier plus any email or name you choose to share through Sign in with Apple (your shared name is used only to prefill an empty display name on first sign-in) to sign you in and manage your account. Your display name is optional. Your age is stored on our servers as your birth year. Signed-in accounts can update or clear display name, sex, age, height, and weight anytime in Profile → Edit Profile.
- **Assessment and care plans.** Sex, birth year, goals, and questionnaire answers help us match lifestyle suggestions. Height and weight are optional and help us calculate BMI and tailor suggestions. Your assessments, results, active and archived care plans are saved to your account, including a guest account created when you complete an assessment. The usual bedtime you enter during the assessment stays on your device and is not uploaded to our servers.
- **Night tracking, progress, and cycle feedback.** When you start tracking, the app uses your microphone with on-device iOS sound analysis to measure snoring intensity in device memory in real time. Raw audio is never recorded, saved to a file, or uploaded. Numeric results such as the date, start and end times, duration, snoring duration, score, and minute-level intensity sync to your account. Before each 30-day review cycle, you may optionally submit structured feedback (perceived snoring change, hardest habit, main barrier, and optional current weight; entering weight automatically updates your profile weight). Core service requests include your device timezone and app language so records follow your local calendar date and responses match your language. We use these records to display your history, track trends, adjust routines, and generate recurring 30-day reviews.
- **Subscription.** We use app user identifiers, purchase history, plan changes, offer codes, and subscription status to verify, manage, and restore access. Apple processes payments and billing; we do not receive your payment card details.
- **Support and diagnostics.** We use feedback you send, any optional contact email you provide, and basic device and app metadata (app version, OS and OS version, locale, and timezone) to provide support and investigate issues. Crash and app session diagnostics help us investigate errors and improve stability. We disable Sentry’s default collection of personal information and scrub error events and diagnostic breadcrumbs.

When you register a new account, your current guest assessment and plan can carry over. When you sign in to an existing account, that account’s records and active plan take precedence.

## On-device storage and permissions

- **Microphone access.** Used only when you start night tracking for real-time on-device sound analysis. You can turn off microphone access anytime in iOS Settings.
- **Notifications.** Used only to schedule optional on-device reminders (daily care reminders for Pro members and a reminder before a 7-day trial ends). The app does not use remote push notifications and does not upload push tokens or notification content to our servers. You can turn off notifications anytime in the app or iOS Settings.
- **Local app data.** Preferences such as theme, language, text size, units, usual bedtime, and reminder time are stored on your device. During overnight tracking, numeric progress drafts are saved locally for crash or interruption recovery, and finished numeric summaries are queued locally if you are offline until your connection returns (no raw audio is ever stored).

## Service providers and no ad tracking

| Provider | Data and purpose |
|---|---|
| Supabase | Hosts account, assessment, care plan, tracking, check-in, review, and feedback data and provides authentication. |
| Apple | Provides Sign in with Apple and handles App Store purchases, subscriptions, and refunds. |
| RevenueCat | Processes app user identifiers and purchase and subscription status to verify, manage, and restore access. |
| Sentry | Processes scrubbed crash and app session diagnostics for troubleshooting and stability monitoring (not linked to your identity). |
| DeepSeek | Processes the de-identified summaries described below with your consent when you submit an assessment or request a 30-day review to generate written insights. |

We limit the data we send to what each provider needs for the relevant function and require data protection as applicable by law. We **do not sell personal data**, **do not show third-party ads**, and **do not track you** across other companies’ apps or websites.

## Third-party AI written insights

When you submit an assessment or request a recurring 30-day review, SnoreAway sends DeepSeek your rule-based pattern and scores, severity, risk and lifestyle tags, selected goal, optional body metrics (including BMI), and matched daily core routine information to generate written insights; when a signed-in user retakes an assessment, it also includes prior-phase context (previous rule-based pattern and scores, plan duration, completed review cycles, latest review summary and structured cycle feedback, and routine changes). A 30-day review uses your pattern context, cycle and date window, aggregated statistics (days elapsed, active check-in days, consistency rate, top and low-adherence habits, tracked nights, and first-half vs. second-half snoring averages), any optional structured cycle feedback you provide (perceived snoring change, hardest habit, main barrier, and optional current weight), and (from cycle 2 onward) the previous cycle’s summary. We exclude your name, email, user ID, raw questionnaire answers, free-text notes, and raw audio.

You can stop future transfers for report retries and 30-day reviews anytime in Profile → Withdraw AI Insights Consent. Existing insights, your care plan, and other features you already have access to remain available. Submitting a new assessment (as noted on the submission screen) or requesting/retrying a review or report later (via an in-app confirmation prompt) re-enables consent.

DeepSeek is based in China. Under the [DeepSeek Privacy Policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html) and its [Open Platform Terms of Service](https://cdn.deepseek.com/policies/en-US/deepseek-open-platform-terms-of-service.html), processed API inputs and outputs may be used for model training and service improvement unless a separate written agreement provides otherwise.

## Retention, deletion, and your rights

We keep the data needed to provide the service while your account exists. Signed-in accounts can export a JSON copy of their personal data (the temporary cache file is removed automatically after sharing) or delete their account in Profile; guests can clear guest data in Profile. In-app exports have a cooldown (once per hour), and anyone can also request a copy at the email address below.

Deleting a registered account requires recent authentication (Sign in with Apple re-verification or password confirmation). When deletion succeeds, your account and all linked records in the active database (profile, membership status, assessments, analyses, care plans, check-ins, snoring records, reviews, and feedback) are removed via cascading deletion, and local session data is cleared. If you signed in with Apple, we attempt to revoke your Apple ID authorization automatically; if automatic revocation is unavailable, the app guides you to stop using Sign in with Apple in iOS Settings. For registered accounts, we separately request removal of the subscriber record from RevenueCat. Non-identifying webhook deduplication logs, scrubbed diagnostics, system backups, and records that must be kept by law follow their applicable retention rules. Apple manages its own transaction records, and deleting your account does not cancel an Apple subscription.

Contact us to exercise applicable rights to access, correct, export, delete, restrict, or object to processing of your personal data. You may also lodge a complaint with the relevant supervisory authority where applicable.

## Security and international transfers

The app transmits data over HTTPS, stores iOS sign-in credentials in Keychain, and isolates database records by account using row-level security. Service providers may process data outside your country or region. Where regulated international transfers occur, applicable data protection safeguards apply. Contact us to ask about processing locations and applicable safeguards.

## Legal bases and age

Where applicable, we process data for account, core features, and subscription services as necessary to perform our contract, for security and diagnostics based on legitimate interests, and for third-party AI written insights based on your consent. The handling of health-related information is also subject to the specific rules for sensitive data in applicable jurisdictions.

SnoreAway is designed for adults aged 18 and above; please contact us if you believe a minor has provided personal data so we can delete it. We will update this policy and notify you of material changes, and ask for your consent where applicable law requires it.

## Contact

Developer / Data Controller: yangzongzhi · Privacy contact: [johnny97young@gmail.com](mailto:johnny97young@gmail.com)
