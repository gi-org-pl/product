# Sign-in

> One card for signing in and signing up - Google, or an e-mail and a password - shown on its own page or over whatever action needs an account.

**Decision:** **🟢 GO**

Design: [Figma - sign-in and sign-up](https://www.figma.com/design/DIInW4qrIxsgXmKbSHukNm/mypolitics-app?node-id=6014-52980) (the frames draw provider buttons; the card combines Google with the e-mail and password form, owner 2026-12-05).

## Context
[Accounts](./accounts.md) exist for the people who build: authors of quizzes, reviewers and administrators. Taking a quiz never needs one. This doc decides how a person gets into an account. It follows what the API (`mypolitics-survey-producer-api`) already does on `main`; an earlier plan with Google, Facebook and X and no passwords (product#120) was not built and is replaced by this one.

- **Two ways in, one card** - "Kontynuuj z Google" on top, then an e-mail and a password. The same card signs in and, with one switch, registers.
- **Google needs no form** - the first sign-in with Google makes the account after one short step: the declaration of being 16 or older and the acceptance of the terms. The name comes from Google.
- **E-mail and password** - registration asks for a first name (used only in e-mails to the person, never shown publicly), the address, a password of at least 12 characters and the same two declarations. The account works once the address is confirmed from the e-mail link.
- **One account per address** - a Google sign-in whose address belongs to an e-mail account signs into that account and adds Google to it. The address is the identity, and Google only vouches for addresses it has verified.
- **Recovery** - "Nie pamiętasz hasła?" sends a link to set a new password. Accounts made with Google have no password and use Google.
- **Shown where it is needed** - the card on the sign-in page and as a dialog over any action that needs an account. After an e-mail sign-in the action carries on; after Google, which leaves the page, the person comes back to the page that asked.
- **A captcha on registration only** - Cloudflare Turnstile, invisible for most people, so that scripts cannot create accounts or send our e-mails to strangers.

What the sign-in deliberately does not do: it does not ask for an account before a quiz, a result or a comparison; it does not attach answers to the account (see [privacy and legal](./privacy-and-legal.md)); it does not show a photo (the API keeps none).

## Opportunity
- **Nobody is locked out** - a person without a Google account, or who does not want to use it, can still author.
- **Google stays the fast path** - one window and one short step.
- **One account per person** - linking by the verified address means a person who used both ways finds one account, not two.
- **Consent before processing** - the account exists only after the age declaration and the terms, whichever way was used.
- **One component for every gate** - every feature that needs an account calls the same dialog.

## Risk
- **Password and recovery obligations** - the risk named in [accounts](./accounts.md) is now taken: we keep password hashes, send reset e-mails and answer people who lost access.
- **E-mail as a takeover path** - whoever controls an address can reset the password. The verification link sets the password again, so an address registered by someone else cannot be taken over by them.
- **Google leaves the page** - the API returns to the home page, so the app has to remember where the person was.
- **A captcha can fail** - when Cloudflare cannot be asked, registration with a password stops; Google still works.
- **The first name is personal data** - it is used in e-mails only and needs its place in the privacy policy (mypolitics-app#219).

## Decision
GO, as built in the API on 2026-12-05 and asked for by the owner the same day ("Google lub email/hasło"). Open points, each with a default the owner can override:

- **Public author name** - the API's `name` is private. Quizzes need a public name; until the API has one, the header shows the initials of the private name to the person themself only.
- **Terms version** - the API keeps the current version in its configuration and has no endpoint to read it; the app sends a constant and asks to reload when the API says the version changed.
- **Return after Google** - the API always returns to the home page; the app remembers the page it left.
- **Two-factor sign-in** - the API has it for password accounts; the app asks for the code when the API wants it, and the screen to turn it on belongs to the account settings, later.

The specification is [sign-in](../../spec/platform/sign-in.md).
