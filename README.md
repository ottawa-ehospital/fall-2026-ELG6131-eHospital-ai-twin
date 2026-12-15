# fall-2026-ELG6131-eHospital-ai-twin
Sugan Subramanian,
Sree Sahithya Talapula Rama Rao,
Duke Dang

---

## MaxAssist — WhatsApp-First Multilingual Clinical AI Messaging & Voice Assistant

**Course:** ELG6131 / BMG5111 — e-Health, m-Health & Telemedicine (Fall 2026, University of Ottawa)  
**Group:** Group 9  
**Source Branch Submitted:** `flutter-whatsapp-ai-integration` (`51d6d1b`)

**MaxAssist** is a cross-platform Flutter (Android, iOS TestFlight, Web PWA) and FastAPI clinical communication assistant integrated with **Meta WhatsApp Cloud API v20.0**, **OpenAI (`gpt-4o-mini`, `whisper-1`, `tts-1`)**, and **AWS App Runner** permanent cloud storage.

### Live Production Links
- **Live Web App & FastAPI Backend (Render):** https://bmg5111-ehealth-fall-2026-1.onrender.com
- **Live AWS Saved Records Viewer:** https://bmg5111-ehealth-fall-2026-1.onrender.com/aws-saved
- **API Documentation (Swagger UI):** https://bmg5111-ehealth-fall-2026-1.onrender.com/docs
- **Latest Android Release APK:** https://github.com/sugangandhi/BMG5111-eHealth-Fall-2026/releases/download/android-latest/app-release.apk

---

### Key Features
- **WhatsApp-Style 4-Tab Navigation:** `Chats`, `Calendar` (scheduled messages), `Contacts` (native Android/iOS contact & photo picker), and `Settings`.
- **MaxAssist AI Agent (`gpt-4o-mini`):** Structured JSON planner with 10-turn conversational memory, nickname/pronoun resolution, natural 2nd-person rewriting, AI TTS `.ogg` voice notes, and Ontario-time (`America/Toronto`) scheduling.
- **Playable Voice Notes & Multilingual Support:** Normal 1-on-1 chat sends and plays real WhatsApp audio voice notes (Android `MediaPlayer`, iOS `AVPlayer`, Web HTML5 Audio) with on-demand Whisper transcription when archived to AWS; supports **English, French, and Arabic (RTL)** with automatic language preservation.
- **Selective AWS Cloud Archiving & Live Receipts:** Per-message 1-tap Save / Undo bookmark to AWS App Runner (`message_doctor_to_pat`, `message_pat_to_doctor`, `chatbot_conversation`, `doctor_tasks`) and real Meta `sent` / `delivered` / `read` ticks.
- **24/7 Scheduled Messaging & Native Alerts:** AWS-backed scheduled tasks triggered by GitHub Actions 5-minute cron (`scheduler-cron.yml`) with native Android/iOS local notifications (`flutter_local_notifications`).
- **Fast Live Sync & Chat Isolation:** Sub-5 ms SQLite-only live polling (`?fast=1`), strict E.164 phone-number isolation, recent-message chat sorting, and live green unread count badges.

---

### Repository Structure
```text
├── flutter_smart_health/
│   ├── src/
│   │   ├── app/          # Flutter cross-platform client (Android, iOS, Web)
│   │   └── backend/      # FastAPI backend, SQLite cache, AWS store, Meta & OpenAI integrations
│   └── web_dist/         # Pre-built Flutter Web release bundle served by FastAPI
├── .github/workflows/    # CI/CD: android-apk.yml, ios-testflight.yml, scheduler-cron.yml
├── render.yaml           # Render.com deployment blueprint
└── PRIVACY_POLICY.md     # Meta Developer / Business Verification privacy policy
```

---

### How to Run the Program Locally

#### Prerequisites
- **Python 3.10+**
- **Flutter SDK 3.9+** (with Android Studio / Xcode / Chrome for your target platform)
- API keys for **OpenAI** and **Meta WhatsApp Cloud API** (see `.env.example`)

#### 1. Configure Environment Variables
Create a `.env` file inside `flutter_smart_health/` (refer to `flutter_smart_health/.env.example`):
```env
OPENAI_API_KEY=your_openai_api_key
WHATSAPP_TOKEN=your_meta_whatsapp_cloud_api_token
WHATSAPP_PHONE_NUMBER_ID=your_meta_phone_number_id
WHATSAPP_VERIFY_TOKEN=your_webhook_verify_token
EHOSPITAL_BASE_URL=https://aetab8pjmb.us-east-1.awsapprunner.com
ENABLE_WHATSAPP_AUTO_REPLY=false
```

#### 2. Run the FastAPI Backend
```bash
cd flutter_smart_health
python -m venv .venv

# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
uvicorn src.backend.main:app --host 0.0.0.0 --port 8000 --reload
```
Once running, open **http://localhost:8000** (serves the Flutter Web app) or **http://localhost:8000/docs** (FastAPI Swagger UI).

#### 3. Run the Flutter App (Android, iOS, or Web)
```bash
cd flutter_smart_health/src/app
flutter pub get

# Run on Chrome (Web):
flutter run -d chrome

# Run on a connected Android or iOS device:
flutter run

# Build Release Android APK:
flutter build apk --release
```
*(By default, native mobile builds connect to the live Render backend `https://bmg5111-ehealth-fall-2026-1.onrender.com`; you can override this with `--dart-define=BACKEND_BASE_URL=http://<YOUR_LAN_IP>:8000` for local backend testing.)*

#### 4. Run Automated Tests
```bash
cd flutter_smart_health/src/app
flutter test test/login_form_test.dart test/api_config_test.dart test/app_update_service_test.dart
```
