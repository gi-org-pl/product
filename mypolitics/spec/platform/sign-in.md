# Sign-in

> Technical specification of signing in and signing up with Google or with an e-mail and a password - the card and its states, the step that completes a first Google sign-in, registration, address confirmation, password reset, the two-factor code, the dialog that asks for an account before an action, the header, and the API the app talks to.

Docs: [Sign-in](../../docs/platform/sign-in.md). | Design: [Figma](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6014-52980) | Tasks: gi-org-pl/mypolitics-app#570

## Kind
Front-end

## Scope
- **Front-end** - the sign-in card (Google, then e-mail and password), registration, "Prawie gotowe" after a first Google sign-in, the pages `/sign-in`, `/account/verify` and `/password-reset`, the two-factor code, the auth dialog, the header, the terms that changed.
- **Back-end** - already built in `mypolitics-survey-producer-api` (`main`, v4.52.0). This spec names what the app relies on; the API's OpenAPI document (`https://api.mypolitics.pl/api-json`) is the contract.

Not covered: account settings (name, language, address change, password change, two-factor enrolment, sign-out everywhere), roles, the legal texts (mypolitics-app#219).

## Data

### The account (from `GET /api/v1/account/me`)
| Field | Meaning |
|---|---|
| `id` | The account |
| `email` | The sign-in address, lower case |
| `name` | First name, private: used only in e-mails |
| `language` | `pl` or `en`, the language of e-mails |
| `emailVerifiedAt` | The day the address was confirmed, or null |
| `signedInWith` | `password` or `google` - how this session started |
| `termsVersion`, `termsUpToDate` | The accepted version, and whether it is the current one |
| `mfaEnabled` | Whether signing in with a password needs a code |
| `roles` | `CREATOR`, `REVIEWER`, `ADMIN` |

No photo and no public display name. The header draws the initials of `name`.

### The session
An `HttpOnly` cookie of the API (`__Host-mp_session`, `Secure`, `SameSite=Lax`, 30 days; 12 hours for admin and reviewer roles from Google). The app never reads it and holds no token. `mypolitics.pl` and `api.mypolitics.pl` are one site, so every account request is sent with credentials; the survey and result requests are sent without, so the API cannot join an account to answers.

### Rules of the fields
| Field | Rule |
|---|---|
| E-mail | A valid address, at most 254 characters, trimmed |
| Password | 12-128 characters |
| First name | 1-64 characters, no control characters, trimmed |
| Age | "Mam ukończone 16 lat." must be ticked |
| Terms | "Akceptuję Regulamin i Politykę prywatności." must be ticked; the current terms version is sent |

## Interface
What the app needs from the API (paths under `/api/v1`, all with credentials).

| Direction | Name | Shape | Notes |
|---|---|---|---|
| reads | `GET /account/me` | the account | 401 or 404: signed out |
| sends | `POST /session` | `{ email, password }` | 204 cookie; 202 `{ mfaRequired, challenge }` |
| sends | `POST /session/mfa` | `{ challenge, code }` or `{ challenge, recoveryCode }` | 204 cookie |
| opens | `GET /session/google` | `language`, `termsVersion?`, `isAtLeast16?` | a navigation, never a fetch |
| sends | `DELETE /session` | - | 204, cookie cleared |
| sends | `POST /account` | `{ name, email, password, language, termsVersion, isAtLeast16, captchaToken? }` | 202 always when accepted |
| sends | `POST /account/verification/resend` | `{ email }` | 202 always |
| sends | `POST /account/verification` | `{ token, password }` | 204, not signed in |
| sends | `POST /password-reset` | `{ email }` | 202 always |
| sends | `POST /password-reset/confirm` | `{ token, password }` | 204, not signed in |
| sends | `PUT /account/me/terms` | `{ termsVersion }` | 422 when not current |

Errors are `{ statusCode, error, message, context? }`; validation errors carry `violations` by field; 429 carries `Retry-After`.

## Behaviour

### The sign-in card
- Heading and line of the page or of the action, then "Kontynuuj z Google", a divider "lub", "E-mail", "Hasło" (show and hide), "Zaloguj się", "Nie pamiętasz hasła?", "Nie masz konta? Załóż konto", the links to the terms and the privacy policy.
- **Google** leaves the page for the API (`GET /api/v1/session/google?language=<pl|en>`), which sends the person to Google and back: to the home page signed in, or to `/sign-in#error=<code>`. Before leaving, the app keeps the page to return to in the tab for 15 minutes and goes there after landing signed in.
- **E-mail and password** (`POST /api/v1/session`):

| Answer | The card |
|---|---|
| 204 | Signed in: the page goes to `next`, the dialog runs its action |
| 202 `mfaRequired` | The two-factor code step |
| 401 | "Nieprawidłowy e-mail lub hasło." (an account made with Google lands here too) |
| 403 `email_not_verified` | "Potwierdź adres e-mail. Link wysłaliśmy w wiadomości." with "Wyślij link ponownie" |
| 403 `account_suspended` | "To konto jest zawieszone." with the contact address |
| 429 | "Za dużo prób. Spróbuj ponownie za N min." (from `Retry-After`) |
| other | "Coś poszło nie tak. Spróbuj ponownie." |

- **Errors of Google** (`/sign-in#error=`), the hash cleared once read:

| Code | Message |
|---|---|
| `google_cancelled` | Logowanie przez Google zostało przerwane. |
| `google_state`, `google_failed`, `google_groups`, unknown | Nie udało się zalogować przez Google. |
| `google_unverified`, `google_unsupported_email` | Google nie potwierdził adresu tego konta - zaloguj się e-mailem i hasłem. |
| `google_account_mismatch` | Ten adres jest już połączony z innym kontem Google. |
| `account_suspended` | To konto jest zawieszone. |
| `mfa_enabled` | To konto ma logowanie dwuetapowe - zaloguj się e-mailem i hasłem. |
| `terms_required` | "Prawie gotowe" |

### "Prawie gotowe" (first Google sign-in)
The API makes an account for an unknown Google identity only when the start carried the current terms version and the age declaration. The step shows the two boxes, the privacy line, "Gotowe" and "Anuluj". "Gotowe" starts Google again with `termsVersion` and `isAtLeast16=true`; "Anuluj" returns to the card. Nothing is stored before "Gotowe". There is no name field: the API takes the name from Google.

### Registration
"Załóż konto" turns the card into "Imię" (line: used only in e-mails), "E-mail", "Hasło", the two boxes, the captcha, "Załóż konto", "Masz już konto? Zaloguj się". `POST /api/v1/account` answers 202 for every accepted address, also one that has an account (its owner gets an e-mail), so the card never tells whether an account exists. After 202: "Sprawdź skrzynkę" with the address, "Wyślij link ponownie" and "Wróć do logowania". 400 shows the API's messages at their fields; 422 "Regulamin się zmienił - odśwież stronę."; 403 `captcha_failed` and 503 as below.

### Captcha
Cloudflare Turnstile on registration only. The site key comes from the build (`VITE_TURNSTILE_SITE_KEY`); without it there is no widget and no token, and the form still works against an API that does not check one. With it, the token is sent as `captchaToken`, and the widget is reset after every answer other than 202 (a token is spent by any check). 403 `captcha_failed`: "Nie udało się potwierdzić, że nie jesteś botem. Spróbuj ponownie." 503: "Rejestracja jest chwilowo niedostępna. Spróbuj za chwilę albo zaloguj się przez Google." The script loads only with the registration form; it is a security measure, not gated by the consent banner, and the privacy policy names Cloudflare.

### Confirming the address (`/account/verify#token=`)
The page reads the token and clears the hash, then asks for the password (the API sets it again from the link, so an address registered by someone else cannot be taken over by them). 204: "Adres potwierdzony" and "Zaloguj się" - the API does not sign in here. 400: "Link wygasł albo został już użyty." with a field to send a new one.

### Password reset (`/password-reset`)
Without a token: the address and "Wyślij link"; the API answers 202 always, so the page says "Jeśli konto z tym adresem istnieje, wysłaliśmy link". With `#token=`: "Nowe hasło" and "Zapisz hasło"; 204: "Hasło zmienione" and "Zaloguj się"; 400: the expired-link message. Accounts made with Google have no password; the page says so.

### Two-factor code
After 202 the card asks for the 6-digit code (`autocomplete="one-time-code"`) or a recovery code (`xxxxx-xxxxx`), within 5 minutes (`POST /api/v1/session/mfa` with the challenge). 401 "Code is invalid." -> "Nieprawidłowy kod."; 401 "Sign-in has expired" -> back to the card.

### The auth dialog
Unchanged from the earlier plan: `requireAuth("<action>", action)` runs the action at once when signed in, otherwise opens the card in a dialog with the action's line; an e-mail sign-in runs the action; closing runs nothing. A Google sign-in leaves the page and comes back to the page that asked, where the person repeats the action.

### Pages and addresses
`/sign-in` is the page (the API and its e-mails use it); `/login?next=` redirects to `/sign-in?next=`. `next` is a path inside the app, checked against the app's origin, else home. None of the account pages is indexed.

### The header
Signed out: "Zaloguj się". Signed in: the initials of the name, a menu with the address and "Wyloguj się" (`DELETE /api/v1/session`; when it fails the person stays signed in and is told).

### Changed terms
When `/me` says `termsUpToDate: false`, pages that need an account show "Zmieniliśmy Regulamin" with "Akceptuję" (`PUT /api/v1/account/me/terms`) and "Wyloguj się". Quiz and result pages never show it.

## States and lifecycle
| State | Condition | What is possible in it |
|---|---|---|
| Session unknown | The first `/me` has not answered | Nothing account-related is drawn |
| Signed out | No session, or the API cannot be reached | The card, registration, recovery |
| Waiting | A request of the card is on its way | Nothing; the fields are read-only |
| Signed in | `/me` answered with an account | The account menu, actions that need an account |
| Registered, not confirmed | 202 from registration | Resend the link; signing in answers `email_not_verified` |
| Two-factor | 202 from the password, under 5 minutes | Enter a code, or go back |

## Rules and constraints
- Every account request with credentials; no other request with them.
- Analytics (only with consent): `sign_in_complete` with the method, `sign_up_submitted`, `email_verified`, `password_reset_completed`; never an address, a name or an id.
- Rate limits of the API per IP and per address (sign-in 5 per address in 15 minutes; registration, resending and reset 3 per address per hour) answer 429 with `Retry-After`.
- Facebook and X are not offered: the API has neither.

## Invalid and edge input
| Input | Behaviour |
|---|---|
| A field outside its rule | Shown at the field before sending; the request is not sent |
| `next` to another site, `//host`, a scheme | Ignored: home |
| An e-mail link without a token, or with a used one | The expired-link view with a way to get a new link |
| A Google sign-in with the address of an e-mail account | The API signs into that account and adds Google to it |
| A password sign-in of an account made with Google | "Nieprawidłowy e-mail lub hasło." - the API does not say why |
| Registration with an address that has an account | "Sprawdź skrzynkę", as for a new one |

## Privacy and data handling
The account holds the address, the first name, the language, the terms version and, for Google, the Google identifier; it is never joined to answers, results, demographics or the respondent code. Tokens from e-mail links are read from the hash and removed from the address at once; passwords, tokens and captcha tokens never reach logs or analytics. Turnstile sends data about the browser to Cloudflare, only on the registration form.

## Non-functional
- Every field has a label, errors are announced (`role="alert"`), focus goes to the first invalid field, Enter submits.
- The card works from 320 px; the dialog is a modal on a computer and a bottom sheet on a phone.
- The Turnstile script and the stand-in client are loaded only where they are used.

## Failure modes
| Failure | Behaviour |
|---|---|
| The API cannot be reached on start | Treated as signed out |
| Network failure, timeout, 5xx, an answer that does not parse | "Coś poszło nie tak. Spróbuj ponownie." |
| Accounts switched off in the API (404) | Treated as signed out; the card's requests fail with the generic message |
| Development on a port the API's CORS does not allow | The stand-in client (`VITE_AUTH_MOCK=true`, development only) |

## Dependencies
- `mypolitics-survey-producer-api`: accounts (on), Google sign-in (on), Turnstile on registration (its issue #502).
- mypolitics-app#219: the terms and the privacy policy for accounts, Cloudflare and the first name.
- The open points of the [doc](../../docs/platform/sign-in.md#decision): public author name, terms version endpoint, return address after Google.
