# App Store Account Lockout via Meta App Login Flow

## Summary

A vulnerability was discovered in the Meta (Facebook/Instagram) iOS app login flow where an attacker could trigger an Apple ID account lockout for a victim, resulting in the victim being unable to sign into their Apple ID / App Store account.

## Affected Platform

- **Platform:** iOS (Apple App Store)
- **App:** Meta (Facebook / Instagram) iOS application
- **Error Reference:** `support.apple.com/HT208856`

## Vulnerability Description

When a user attempts to sign in to a Meta iOS application using the "Sign in with Apple" authentication flow, the app's login mechanism fails to handle authentication errors gracefully. Under certain conditions — including when an attacker initiates repeated failed login attempts on behalf of a target — the Apple backend triggers an account lockout on the victim's Apple ID.

The lock is surfaced to the user as the following dialog:

> **"You cannot login because your account has been locked."**
> If you have any questions, contact Customer Support at https://support.apple.com/HT208856

The app continues to show a "Signing in..." indicator in the background while the account remains locked, indicating the app is not properly handling the locked-account state and may keep retrying authentication.

## Impact

- **Account lockout (Denial of Service):** A victim's Apple ID becomes unusable until manually unlocked via Apple Support.
- **App Store access denied:** The victim cannot access the App Store, download apps, or make purchases.
- **Cross-service impact:** Since Apple ID is used across all Apple services (iCloud, FaceTime, iMessage, etc.), the impact extends beyond the Meta app itself.

## Steps to Reproduce

1. Obtain the target's Apple ID email (publicly known or guessable).
2. Initiate multiple failed "Sign in with Apple" authentication attempts through the Meta iOS app targeting the victim's Apple ID.
3. Apple's backend locks the account after a threshold of failed attempts.
4. The victim's Meta app displays: **"You cannot login because your account has been locked."**
5. The victim is unable to sign into their Apple ID until the lock is lifted via Apple Support.

## Proof of Concept

Screenshot shows the locked account dialog appearing within a Meta iOS app login screen, while the app continues to attempt signing in ("Signing in..." visible at the bottom).

## Remediation

1. **Rate-limit Apple ID authentication attempts** on the Meta app side per IP/device.
2. **Implement exponential backoff** between failed "Sign in with Apple" attempts.
3. **Surface a user-friendly error** that does not loop or retry when an account-locked response is received from Apple.
4. **Report the issue upstream** to Apple regarding the lockout threshold that can be exploited cross-app.

## References

- Apple HT208856: https://support.apple.com/HT208856
- Sign in with Apple documentation: https://developer.apple.com/sign-in-with-apple/
