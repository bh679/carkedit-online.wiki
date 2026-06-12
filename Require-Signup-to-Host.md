[Home](Home) > Require Signup to Host

# Require Signup to Host

Hosting an online game requires a free account; joining a game does not.

## Overview

Online play has two roles: the **host** who creates the room and controls settings, and **joiners** who enter with a room code. Hosting now requires a signed-up account (Firebase sign-in, at least the **Host** role); joining stays guest-friendly with no account needed. This enforces the "Host a game session" row of the [Roles & Permissions](Roles-and-Permissions) matrix at the point a room is created.

## How It Works

### Hosting (account required)

1. From the menu, **Start Game** opens the online lobby directly (the Online / Shared-Device chooser is retired for now — online only).
2. **Your Details** — enter a name and optional birthday ("recommended but optional"; the birthday drives in-game effects).
3. Signed out, the **Create Account** section offers two methods side by side — **Google** or **Email**:
   - **Google** launches Google sign-in directly.
   - **Email** opens an in-page Create Account / Sign In form (no popup) with a mode toggle and inline errors.
4. Once signed in, the section becomes **Create a Room** with the **Create Private Room** button.
5. On create, the client sends a fresh Firebase ID token. The server (`GameRoom.onCreate`) verifies it and confirms the user holds at least the Host role before the room is created. A failed or missing token is rejected with a sign-in prompt.

The lobby header carries the same profile button as the main menu — **Sign In** when signed out, or an avatar with **Manage Account / Log Out** when signed in.

### Joining (no account)

The Join Game screen is unchanged: enter a name and a room code and join. No sign-in, no token — guests join freely.

### Nameless new accounts

A brand-new email account starts with a blank name (no more "User" default). The lobby name field is empty until the player types a name when creating a room, which is then saved to their profile. Google sign-in keeps the Google display name.

## Screenshots

![Online lobby details step, signed out, with Google and Email account buttons and the profile Sign In button in the header](images/require-signup-to-host-details-2026-06.png)

![In-page Create Account form reached via the Email button](images/require-signup-to-host-create-account-2026-06.png)

![Signed-in lobby showing the avatar profile menu and the Create Private Room button](images/require-signup-to-host-signed-in-2026-06.png)

![Join Game screen, unchanged — no account required to join](images/require-signup-to-host-join-2026-06.png)

## Technical Notes

- **Enforcement point:** `carkedit-api/src/rooms/GameRoom.ts` `onCreate` calls `verifyHostAuthorization()` (`src/rooms/hostAuth.ts`) before any room state or DB record is created. Room creation is a Colyseus WebSocket call, so the gate lives in the room, not in Express middleware.
- **Host identity is server-derived:** the host's `userId` comes from the verified token, not from client-supplied options.
- **Reused building blocks:** `isFirebaseAvailable()` and the role check `hasRole(user, 'Host')` from `src/auth/roles.ts`; `upsertUserFromFirebase()` from `src/db/users.ts`. The token is verified against Firebase and never logged.
- **Client flow:** `js/screens/online-lobby.js` (two-step lobby + inline account form), `js/router.js` (`createRoom` token fetch via `getAuthToken()`), `js/network/client.js` (`authToken` passed into `client.create('game', …)`).
- **Nameless accounts:** `upsertUserFromFirebase` inserts an empty `display_name`; `createUser` uses `COALESCE(NULLIF(?, ''), display_name)` so a blank never overwrites an existing name; `POST /users` no longer rejects an empty name.

Shipped in carkedit-online v1.08.0009 / carkedit-api v0.02.0019 ([carkedit-online#269](https://github.com/bh679/carkedit-online/pull/269), [carkedit-api#135](https://github.com/bh679/carkedit-api/pull/135)).

## Deployment Notes

- **Deploy order:** the client must go live **before or with** the API — never the API first. Old clients do not send a token, so a live API gate would reject their host attempts.
- **Firebase Email/Password provider:** email sign-up only works where the Email/Password provider is enabled in the Firebase console. Enable it per environment (prod / staging) before shipping, or email hosting fails there (Google sign-in is unaffected).
- **Environment variables (local development only — never set on prod/staging):**

| Variable | Required | Description | Example |
|---|---|---|---|
| `ALLOW_GUEST_HOSTING` | No | When `1`, skips the host sign-in gate so automated tests and local guest-hosting work. | `1` |
| `FIREBASE_PROJECT_ID` | No | When no service-account file is present, initializes Firebase Admin with just a project id (ID-token verification only) so a local API can verify dev-project tokens. | `carkeditdev` |

## Related

- [Roles & Permissions](Roles-and-Permissions) — the 4-tier model; hosting requires the Host tier.
- [Online Rejoin On Reload](Online-Rejoin-On-Reload) — reconnecting to an online game after a reload.
