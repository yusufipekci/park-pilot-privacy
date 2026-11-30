# Privacy Policy — Parking Club

**Last Updated:** November 29, 2026  
**Effective Date:** November 29, 2026  
**Application Name:** Parking Club (`com.krantzstudios.parkingclub`)  
**Developer / Publisher:** Krantz Studios
**Contact Email:** info@krantzstudios.com  

---

## 1. Overview

Krantz Studios ("we", "our", or "us") respects your privacy and is committed to being transparent about how **Parking Club** handles information. This Privacy Policy explains what data is processed when you play **Parking Club** on Android, mobile web, or desktop browsers, why it is processed, which third-party services are integrated, and what rights and controls you have.

By downloading, installing, or playing Parking Club, you acknowledge the practices described in this Privacy Policy.

---

## 2. Summary of What We Do (and Do Not) Collect

Parking Club is designed to run primarily offline on your device without requiring account registration.

* **We do NOT require or collect** your real name, email address, phone number, password, physical address, contacts, photos, camera feed, microphone audio, SMS messages, or precise GPS location.
* **Android Permissions Used:** Only `INTERNET` (for ads, Google Play Billing, In-App Review, and optional leaderboard sync) and `com.android.vending.BILLING` (for optional in-app purchases).

---

## 3. Information Stored Locally on Your Device

To provide core gameplay functionality offline, Parking Club stores save data locally on your device (via browser / WebView `localStorage` and Service Worker asset caching on web):

* **Gameplay Progress:** Completed stages (300 levels), best completion times, star ratings, clean-drive streaks, ghost telemetry recordings, unlocked vehicles, vehicle upgrades, paint/license plate customizations, achievements, daily quest progress, and daily login rewards.
* **Virtual Currency & Purchase Recovery:** Your **Park Points (PP)** balance and non-sensitive purchase receipt tokens/identifiers saved solely to prevent duplicate rewards or recover unconsumed Google Play purchases if your connection drops.
* **App Preferences:** Sound effects, parking sensor tones, reverse guide trajectory toggle, haptic vibration preference, and selected interface language (`EN` / `TR`).
* **Optional Pilot Profile:** A custom player nickname (3–16 characters), a randomly generated 4-digit tag (e.g., `Pilot#1234`), your platform label (`android`, `web`, `ios`, or `playgama`), and a local profile identifier/session token if online features are active.

Local save data remains solely on your device unless you opt into optional online leaderboard features or interact with third-party services described below.

---

## 4. Optional Online Leaderboard & Ghost Challenges

When online leaderboard synchronization is enabled in a build, submitting scores or challenging players transmits only non-personal gameplay data to our leaderboard API (hosted on Cloudflare Workers / D1):

* Chosen **Pilot Nickname & 4-Digit Tag** (publicly visible on leaderboards; please do not include your real name or personal contact info in your nickname)
* **Hashed Authentication Token** (`token_hash`) used to verify score ownership for that profile
* **Platform Type** (`android`, `web`, `ios`, `playgama`)
* **Gameplay Statistics:** Total stars, Park Points, completed levels count, best clean streak, best stage times, selected vehicle ID, and optional custom in-game license plate text

This data is used strictly to calculate rankings, display global leaderboards, and prevent tampered score submissions.

---

## 5. Third-Party Services & SDKs

Parking Club integrates trusted third-party SDKs to deliver advertising, optional in-app purchases, and app store reviews. Each third party governs its own processing under its respective privacy policy:

### A. Advertising — Google AdMob & Google UMP Consent
* **Purpose:** Displays optional Rewarded Video ads (for continuing after a crash, earning bonus Park Points, or doubling daily rewards) and periodic Interstitial ads.
* **Data Potentially Processed by Google:** Google Advertising ID (AAID), IP address (used for coarse geographic region, fraud detection, and compliance), device model/OS diagnostics, app interaction metrics, and ad performance data.
* **Consent Management (EEA / UK / GDPR):** Parking Club integrates Google's **User Messaging Platform (UMP)** SDK. Where required by law (such as in the EEA and UK), you are presented with a consent notice before personalized ads are served, and you can update or withdraw your consent at any time inside the game via **Settings → Ad Privacy Preferences** (when applicable in your region).
* **More Information:** [Google Privacy Policy](https://policies.google.com/privacy) · [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites)

### B. In-App Purchases — Google Play Billing
* **Purpose:** Enables optional purchases of consumable virtual **Park Points (PP)** packages (`25,000 PP Bundle` and `50,000 PP Mega Bundle`).
* **Data Processed:** All financial transactions, payment instruments, billing addresses, and tax handling are processed exclusively by **Google Play**. Krantz Studios never collects, accesses, or stores your credit card, bank account, or Google Account billing details.
* **What We Receive:** Only Google Play product pricing metadata, purchase status (`PURCHASED` / `PENDING`), and anonymized purchase tokens required to grant and consume your virtual items safely.
* **More Information:** [Google Play Terms of Service](https://play.google.com/about/play-terms/)

### C. Store Ratings — Google Play In-App Review
* **Purpose:** May display Google Play's native in-app rating dialog after gameplay milestones (with built-in cooldown limits).
* **Data Processed:** Handled directly by Google Play Services on your device; Parking Club does not collect or read your Google account or review text through this API.

---

## 6. Children's Privacy

Parking Club is a general-audience driving and parking simulation game and is **not knowingly directed at children under the age of 13** (or the minimum digital consent age applicable in your country, such as 13–16 under GDPR). We do not knowingly collect personally identifiable information from children. If you believe a child has provided personal data through our optional leaderboard nickname or support email, please contact us at **info@krantzstudios.com** so we can delete it promptly.

---

## 7. Data Retention & Your Privacy Rights

Depending on your jurisdiction (including **EEA/UK under GDPR** and **California under CCPA/CPRA**), you may have rights regarding access, correction, portability, objection/opt-out, and deletion of data:

* **Delete Local Game Data:** Uninstalling Parking Club or clearing the app's storage/data in Android Settings permanently erases all local save progress, preferences, and local pilot profile records.
* **Opt Out of Personalized Ads / Reset Advertising ID:**
  * On Android: **Settings → Google → Ads → Delete advertising ID** (or **Reset advertising ID**).
  * In-Game (EEA/UK users): **Settings → Ad Privacy Preferences** (powered by Google UMP).
* **Delete Optional Online Leaderboard Profile:** Email **info@krantzstudios.com** with your Pilot Handle (`Name#1234`) and request removal of your leaderboard profile and stage records.

We do **not** sell your personal information to data brokers or third parties.

---

## 8. Data Security

All network communication with Google services (AdMob, Google Play Billing) and optional leaderboard endpoints uses encrypted **HTTPS / TLS** transport. Optional leaderboard authentication tokens are stored server-side only as cryptographic hashes (`SHA-256`). However, no method of electronic storage or transmission is 100% immune to risk.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect new game features, updated SDKs, or legal requirements. Any updates will be posted on this page with an updated **"Last Updated"** date. Continued use of Parking Club after changes take effect constitutes acceptance of the revised policy.

---

## 10. Contact Us

If you have any questions, privacy inquiries, or data deletion requests regarding **Parking Club**, please contact:

* **Developer / Publisher:** Krantz Studios
* **Email:** info@krantzstudios.com
* **App Package ID:** `com.krantzstudios.parkingclub`
