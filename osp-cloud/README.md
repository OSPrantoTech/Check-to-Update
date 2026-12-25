# OSP Cloud

Personal Android cloud-storage app using your own Telegram account (Saved Messages).

- **Latest version:** v1.4.0 (versionCode `5`)
- **Direct download:** [OSP-Cloud-v1.4.0.apk](https://github.com/OSPrantoTech/Check-to-Update/releases/download/osp-cloud-v1.4.0/OSP-Cloud-v1.4.0.apk)
- **Release page:** [OSP Cloud 1.4.0](https://github.com/OSPrantoTech/Check-to-Update/releases/tag/osp-cloud-v1.4.0)
- **SHA-256:** `3abe74c552b84fe77abda3b7f10931a292003b10f9f33482f59561f710cab720`

## What's new
### Added
- **Sharing** (Settings → Sharing): add a second Telegram account that receives a copy of your files — an extra backup. It signs in separately (own session), must be a different account than the main one, and uses the same API ID/Hash.
  - *Copy new files automatically*: everything uploaded after the account was added is copied in the background (foreground notification, Wi-Fi only by default).
  - *Also copy previous files*: optional; copies what was already in the cloud before (asks for confirmation).
  - Files are copied with their original bytes, original name and original caption, and files the other account already has (same name + size) are skipped. Progress, "Copy now", and "Remove account" are in the same section.
  - Because the copies are ordinary files in that account's Saved Messages, signing in to OSP Cloud with it later (log out of the main account, then sign in with the other number) shows everything normally in Home and Files.
- Changing the Telegram API credentials is now blocked while either account is signed in.

---
Developer: Obaida Siddque Pranto, OSPranto Tech · [www.OSPranto.Pro.bd](https://www.OSPranto.Pro.bd) · Hello@OSPranto.Pro.bd
