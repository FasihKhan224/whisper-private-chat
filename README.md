<div align="center">

# ✨ Whisper — Spatial Liquid Glass E2EE Messenger

**Private, zero-knowledge, end-to-end encrypted messaging — engineered with no phone number required, zero cloud media bloat, and hardware-locked browser keys.**

[![Live App](https://img.shields.io/badge/Launch_Live_App-whisper--private--chat.web.app-4f46e5?style=for-the-badge&logo=googlechrome&logoColor=white)](https://whisper-private-chat.web.app)
[![Encryption](https://img.shields.io/badge/E2EE-X25519_%2B_Ed25519_%2B_AES--256--GCM-0891b2?style=for-the-badge)](https://whisper-private-chat.web.app)
[![Platforms](https://img.shields.io/badge/Installable_PWA-iOS_Safari_%26_Android-7c3aed?style=for-the-badge)](#how-to-access--install)
[![Phone Number](https://img.shields.io/badge/SIM_%2F_Phone_Number-Not_Required-10b981?style=for-the-badge)](#why-whisper-beats-whatsapp--untrusted-authorities)

<br />

### 🌐 **[Open Whisper Live → https://whisper-private-chat.web.app](https://whisper-private-chat.web.app)**

</div>

---

## What is Whisper?

**Whisper** is a mobile-first, installable Progressive Web App (PWA) designed from the ground up for people who want effortless real-time messaging without handing over their phone number, address book, or unencrypted message history to Big Tech or untrusted third parties.

Instead of mimicking legacy green chat apps, Whisper combines **spatial iOS Liquid Glass surfaces**, **living ambient aurora lighting**, **authentic pill-thumb toggle controls**, and **hardware-grade Web Cryptography (`window.crypto.subtle`)** inside a fast, offline-first experience that runs natively from your iPhone Home Screen, Android launcher, or desktop browser.

### Standout Features
- **True Client-Side End-to-End Encryption:** Every text message, chat-list preview, photo, and video is encrypted on your device *before* a single byte ever leaves your phone.
- **Non-Extractable Device Key Vault:** Your **X25519** (key exchange) and **Ed25519** (identity signing) private keys are generated directly inside your browser and locked inside local **IndexedDB** as non-extractable `CryptoKey` objects—meaning even a script cannot export your raw private keys.
- **Zero-Bloat Store-and-Forward Media:** Photos (client-compressed to 1080p WebP/JPEG) and videos are encrypted with a **fresh one-time AES-256-GCM key** per file, saved straight into the recipient's local IndexedDB upon delivery, and **immediately deleted from the cloud** the moment receipt is confirmed.
- **Server-Calibrated Arrival Ordering (`HH:MM:SS`):** Even if two phones have skewed system clocks, Whisper calibrates against server arrival timestamps so rapid back-and-forth replies interleave in exact chronological order—with toggleable second-by-second (`HH:MM:SS`) precision.
- **Interactive Liquid Glass UX:** Sliding glass segmented tabs, floating frosted composer & header docks, living aurora mesh backdrop, tap-to-react emoji bars (`❤️ 😂 🔥 🥹 👍 ✨`), and native iPhone **"Save to Photos"** Camera Roll export.

---

## How to Access & Install (No App Store Required)

Because Whisper is a **Progressive Web App (PWA)** served over HTTPS, anyone can open and install it in under 15 seconds with zero App Store or Play Store gatekeeping:

### 1. Launch the App
Visit **[https://whisper-private-chat.web.app](https://whisper-private-chat.web.app)** on any phone or computer.

### 2. Install on Your Device (Recommended for Full-Screen & Push Alerts)
- **iPhone / iPad (iOS 16.4+ Safari):**
  1. Open **[whisper-private-chat.web.app](https://whisper-private-chat.web.app)** in **Safari**.
  2. Tap the **Share** icon at the bottom → tap **Add to Home Screen** → tap **Add**.
  3. Launch **Whisper** from your Home Screen for full-screen standalone mode and iOS Web Push notifications.
- **Android (Chrome):**
  1. Open **[whisper-private-chat.web.app](https://whisper-private-chat.web.app)** in **Chrome**.
  2. Tap **⋮ Menu → Install app** (or **Add to Home screen**).
- **Desktop (Chrome / Edge / Brave):**
  - Click the **Install** icon in the browser address bar to run Whisper as a standalone desktop window.

### 3. Start an Encrypted Chat
1. Tap **Continue with Google** to publish your public X25519 & Ed25519 keys (your private keys stay strictly on your device).
2. Tap the glowing **`+` New Chat** button and enter a friend's **Google email** or **User ID** (found inside the New Chat card).
3. Tap the contact's name or **Shield** icon in any chat header to verify your shared **60-digit Safety Number** face-to-face.

---

## Why Whisper Beats WhatsApp & Untrusted Authorities

| Privacy & Trust Pillar | ✨ **Whisper** | **WhatsApp (Meta)** | **Standard Cloud / Untrusted Messengers** |
| :--- | :--- | :--- | :--- |
| **Phone Number / SIM Linkage** | **None.** No phone number or carrier SIM identity ever collected. | **Mandatory.** Ties every account directly to your real SIM/phone number. | Often requires phone number or government-linked ID. |
| **Contact Book Harvesting** | **Zero access.** Never reads, uploads, or maps your phone contacts. | **Syncs your entire address book** to Meta servers for social-graph mapping. | Frequently scrapes device contacts for discovery & profiling. |
| **Private Key Custody** | **Device-only non-extractable `CryptoKey`s** stored locally in IndexedDB. | Closed-source proprietary binary; cloud backups historically weak/opt-in. | Server-managed keys or plaintext server access on untrusted backends. |
| **Cloud Media Retention** | **Self-destructs from cloud on delivery** (+ 14-day uncollected safety purge). | Re-hosted on Meta CDN servers & persists across unencrypted backups. | Stored indefinitely on remote servers for inspection or retention. |
| **Cloud Message Lifespan** | **Automatic 6-month cloud purge** while your device keeps local history offline. | Indefinite cloud backup retention if cloud backup is enabled. | Permanent server-side chat logs vulnerable to subpoenas or breaches. |
| **Tracking, Ads & Telemetry** | **Zero ad-network SDKs, zero cross-app profiling.** | Shares metadata, device identifiers & usage graph across Meta ecosystem. | Monetizes user activity, IP metadata, and behavioral analytics. |
| **App Store Censorship** | **Open Web PWA**—direct HTTPS access, instant updates, no store lock-in. | Subject to App Store / Play Store regional takedowns and updates. | Easily delisted or geo-blocked by store gatekeepers. |

### Zero-Knowledge Threat Model (How Untrusted Authorities Are Defeated)
Even if an untrusted authority, network observer, or hosting operator inspects the database or storage layer:
1. **Blind Relay Only:** The cloud database never sees plaintext messages, captions, link previews, or media bytes—it stores only authenticated **AES-256-GCM ciphertext**, random **12-byte nonces (IVs)**, and **Ed25519 signatures**.
2. **Per-File Ephemeral Media Keys:** Every photo and video uses a **unique random 256-bit key** sent exclusively *inside* the already-encrypted chat message, and the encrypted media chunks are deleted from the cloud immediately once delivered.
3. **Out-of-Band Key Verification (MITM Defense):** Public X25519 keys are signed by the sender's Ed25519 identity key, and both users can compare their deterministic **60-digit Safety Number** out-of-band. Any attempt by an untrusted authority to silently swap keys instantly changes the 60-digit fingerprint.

---

## Cryptographic & Store-and-Forward Architecture

```mermaid
flowchart LR
    A["Sender Device<br/>(Web Crypto API)"] -->|"1. X25519 ECDH + HKDF-SHA256<br/>→ AES-256-GCM (12-byte IV)"| B["Encrypted Payload<br/>+ Ed25519 Signature"]
    A -->|"2. Compress (1080p WebP/MP4)<br/>+ Random 1-Time AES-256-GCM Key"| C["Encrypted Media Chunks<br/>(Temporary Cloud Relay)"]
    B -->|"Blind Firestore Transport<br/>(Auto-purged after 6 months)"| D["Recipient Device<br/>(Non-Extractable IndexedDB Keys)"]
    C -->|"Auto-download & Decrypt<br/>→ Save to Local IndexedDB"| D
    D -->|"3. Receipt Confirmed<br/>→ Instant Batch Delete"| C
```

---

## Interactive Controls & UX Highlights

- **iOS Control-Center Popover:** Toggle **Precision Seconds (`HH:MM:SS`)**, **Dark Liquid Glass**, **Living Aurora Mesh**, and **Compact Bubbles** live from inside any chat using tactile pill-thumb switches.
- **Zero-Jitter Scrolling:** In-memory decryption caching and non-blocking read receipts keep scrolling locked smoothly without viewport jumps; when reading older history, new arrivals trigger a floating **`↓ New message`** glass pill.
- **Offline-First Vault:** Cached conversations, decrypted text, and downloaded photos/videos remain instantly accessible offline inside your device's IndexedDB.

---

> **Repository Note:** This repository is a **public product showcase, access guide, and security architecture overview** for Whisper (`https://whisper-private-chat.web.app`). Application source code is kept private in a separate workspace.
