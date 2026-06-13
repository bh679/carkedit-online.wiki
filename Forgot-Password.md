[Home](Home) > Forgot Password

# Forgot Password

A "Forgot password?" link on both email sign-in forms lets a player reset a forgotten password by email.

## Overview

Email/password accounts had no recovery path — a player who forgot their password was locked out, which matters because hosting an online game [requires an account](Require-Signup-to-Host). A **Forgot password?** affordance now sits on both email sign-in forms; clicking it sends a Firebase password-reset email and shows an in-place confirmation.

## How It Works

The link appears in **Sign In** mode only — it is hidden in Create Account / Sign Up, where there is no existing password. There are two places to sign in with email, and both carry the link:

1. **Login modal** — opened from the **Sign In** button in the header.
2. **Inline lobby form** — **Start Game → Email**, then toggle to **Sign In**.

To reset a password:

1. Enter your account email.
2. Click **Forgot password?**.
3. A reset email is sent and the form shows **"Reset email sent — check your inbox"**.
4. Open the email, set a new password, and sign in with it.

If the email field is empty, the form shows **"Please enter your email address"** and sends nothing. Invalid-email and rate-limit errors surface in the same in-place error area, reusing the existing friendly-error messages.

The inline lobby form keeps the email you typed after the confirmation appears; the login modal clears its fields on refresh (matching its existing behaviour).

## Screenshots

![Login modal in Sign In mode showing the Forgot password? link below the password field](images/forgot-password-login-modal-2026-06.png)

![Inline lobby Sign In form showing the Forgot password? link](images/forgot-password-lobby-form-2026-06.png)

## Technical Notes

- **Reset call:** `sendPasswordReset(email)` in `js/managers/auth-manager.js` calls Firebase's `sendPasswordResetEmail(auth, email)` (modular SDK v12.11.0, already loaded). It reuses the existing `friendlyError(code)` map for errors and sets a new `loginNotice` state field for the success message.
- **State:** `loginNotice` (in `js/state.js`) holds the success message. It is cleared whenever `loginError` is cleared — mode toggles, modal open/close, and each new auth attempt — so a stale "sent" notice never lingers.
- **Handlers:** `window.game.lobbyForgotPassword()` and `window.game.modalForgotPassword()` in `js/router.js` read the email from the form, validate it is present, call `sendPasswordReset`, then refresh the form in place (`refreshCreateSection` for the lobby form, `renderLoginModalOverlay` for the modal).
- **Rendering:** the link and notice are added to `renderEmailAuthInner` (`js/screens/online-lobby.js`) and `renderLoginModal` (`js/components/auth-button.js`), gated on sign-in mode; styling mirrors each form's existing error block.
- **Privacy:** with Firebase email-enumeration protection on, the success notice appears even for an address that has no account — Firebase does not reveal whether an account exists. Completing a reset also verifies a previously-unverified email.
- **Provider dependency:** like email sign-up, a reset email is only delivered where the Firebase **Email/Password** provider is enabled for that environment — see the provider note on [Require Signup to Host](Require-Signup-to-Host).

Shipped in carkedit-online v1.09.0002 ([carkedit-online#273](https://github.com/bh679/carkedit-online/pull/273)). Client-only — no API change.

## Related

- [Require Signup to Host](Require-Signup-to-Host) — the account requirement these sign-in forms serve, plus the Firebase Email/Password provider note.
- [Roles & Permissions](Roles-and-Permissions) — the account and role model.
