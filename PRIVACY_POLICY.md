# Privacy Policy for Ludo Offline

**Effective Date:** December 31, 2026  
**Developer:** LahariGames  
**App Name:** Ludo Offline  
**Package Name:** `com.laharigames.ludooffline`  
**Contact Email:** princeharish113@gmail.com

---

## 1. Overview

**Ludo Offline** is an offline-first local board game. Core gameplay works **100% offline** with **zero forced ads**, **zero banner ads**, and **zero popups**.

## 2. Information We Collect

**LahariGames does not collect, store on external servers, or sell your personal information.**

- **Offline Gameplay:** All player profile names, match settings, preferred theme/language, Gems balance, unlocked items, and your single saved match are stored locally on your device (`SharedPreferences`). Uninstalling the app or clearing app storage deletes this local data.
- **Opt-In Rewarded Ads Only (Google AdMob):** The Google Mobile Ads SDK (`play-services-ads`) is **never initialized** on app launch or during gameplay (and is disabled in v1.0.0 while all themes and pawn styles are unlocked free). When enabled in future updates, it initializes only if you explicitly tap a **"Watch Ad"** button to earn Gems or unlock optional items. If you choose to watch a rewarded ad while online, Google AdMob may collect standard advertising/device identifiers (such as the Android Advertising ID) and diagnostic data in accordance with [Google's Privacy Policy](https://policies.google.com/privacy).
- **Optional In-App Purchases (Google Play Billing):** The Google Play Billing library (`billing-ktx`) is included for optional future Gem packs (disabled in v1.0.0). When enabled, all payment processing is handled strictly by Google Play—LahariGames never receives or stores payment card or banking details.
- **No Accounts or Sign-In:** You do not need to register, sign in, or provide an email address, phone number, or location.

## 3. Permissions Used

- **`VIBRATE`:** Used for optional haptic feedback during dice rolls and pawn clashes.
- **`INTERNET` & `ACCESS_NETWORK_STATE`:** Used solely for optional rewarded ads or optional Google Play Billing when enabled and explicitly initiated by the user. Core Ludo gameplay requires no internet connection.

## 4. Children's Privacy

Because Ludo Offline does not collect any information from anyone, it does not knowingly collect personal data from children under 13 (or the applicable age in your jurisdiction).

## 5. Changes to This Policy

If a future update ever changes how Ludo Offline handles data or permissions, this Privacy Policy will be updated here before the new version is released.

## 6. Contact Us

If you have any questions about this Privacy Policy, please contact:

**Email:** princeharish113@gmail.com
