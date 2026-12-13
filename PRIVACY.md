# Privacy Policy — Debt Tracker

**Effective Date:** December 13, 2026  
**Developer:** hemza kribes  
**Contact:** h.kribes@gmail.com

Debt Tracker ("the App") respects your privacy. This Privacy Policy explains what information the App accesses, how it is used, and how you control your data.

---

## 1. Data Storage & Ownership

- **Local Storage:** All client records, balances, transactions, notes, settings, and attached images are stored **locally on your device** in an SQLite database and app-private storage.
- **No Developer Servers:** We do **not** operate any backend servers that collect, store, or transmit your financial records to us or any third party.
- **No Ads or Tracking:** The App contains no advertising SDKs, analytics trackers, or data-selling mechanisms.

---

## 2. Google Sign-In & Google Drive Backup

If you choose to sign in with Google, the App requests only the minimum required scopes:

- `email` and `profile` — to display your signed-in account name and email inside the App's Settings screen.
- `https://www.googleapis.com/auth/drive.appdata` — to save, sync, and restore your encrypted/compressed backup archive (`debts.db` and attached photos) inside your **own private Google Drive App Data folder**.

The App **cannot** read, modify, or delete any other files in your Google Drive.

Debt Tracker's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

---

## 3. Device Permissions

The App may request optional Android permissions strictly to provide user-initiated features:

- **Contacts (`READ_CONTACTS`):** Used only when you choose to import a client's name and phone number from your address book. Contacts are not uploaded anywhere except as clients you explicitly add.
- **Camera (`CAMERA`):** Used only when you choose to capture a photo to attach to a transaction.
- **Notifications (`POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`, `SCHEDULE_EXACT_ALARM`):** Used to display scheduled local debt reminder notifications on your device, even when the App is closed.
- **SMS (`SEND_SMS`):** Used **only** if you explicitly enable the *Automatic SMS* toggle in Settings and tap the SMS reminder button inside the App. Messages are sent directly through your device's SIM card.

---

## 4. Data Deletion & Revoking Access

You have full control over your data:

- **Delete Records:** You can delete individual transactions or clients directly inside the App.
- **Sign Out:** You can sign out from Google at any time in **Settings → Sign Out**, which removes your local OAuth token.
- **Revoke Google Access:** You can revoke the App's access to your Google account at any time via [Google Account Permissions](https://myaccount.google.com/permissions).
- **Delete App Data:** Uninstalling the App removes all local data from your device. You can also remove the hidden App Data backup from Google Drive under **Drive Settings → Manage apps → Debt Tracker → Delete hidden app data**.

---

## 5. Changes to This Policy

We may update this Privacy Policy from time to time. Any changes will be posted on this page with an updated effective date.

---

## 6. Contact

If you have any questions about this Privacy Policy, please contact:

- **hemza kribes**
- **Email:** h.kribes@gmail.com
