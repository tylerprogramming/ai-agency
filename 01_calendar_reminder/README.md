# 🗓️ Google Calendar Assistant

An AI-powered Google Calendar management application with a React frontend and FastAPI backend.

## 🚀 Quick Start with Docker (Recommended)

### Prerequisites
- [Docker Desktop](https://docker.com/products/docker-desktop) installed and running

### Setup (4 Steps)

1. **Create your `.env` file** (from this folder):
   ```bash
   cp env.example .env
   ```
   `docker-compose.yml` loads `.env` with `env_file`, and Compose stops with an error if that file is missing. The file only needs `MODEL` (the model CrewAI uses); keep `gpt-5.4-mini` unless you want another one.

2. **Add Google credentials**: save your OAuth client file as `calendar_credentials/client_secrets.json` (details below).

3. **Start the app**:
   ```bash
   docker compose up -d
   ```

4. **Open your browser** at [http://localhost:3000](http://localhost:3000), then open **Settings** and enter:
   - your [OpenAI API key](https://platform.openai.com/api-keys) (needed for the chatbot and quick-add)
   - (Optional) a Telegram Bot Token and your Telegram User ID for reminders

   The app keeps these in your browser's local storage and sends them with each request. The backend does not read them from `.env`.

### Docker Commands

```bash
# Start the application
docker compose up -d

# View logs
docker compose logs -f

# Stop the application
docker compose down

# Restart services
docker compose restart

# Rebuild after code changes
docker compose build --no-cache
```

## 🔐 Google Calendar Credentials Setup

Before using the application, you need to set up Google Calendar API credentials:

### 1. Create a Google Cloud Project

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Click **"Select a project"** → **"New Project"**
3. Enter a project name (e.g., "Calendar Assistant")
4. Click **"Create"**

### 2. Enable Google Calendar API

1. In your project, go to **APIs & Services** → **Library**
2. Search for **"Google Calendar API"**
3. Click on it and press **"Enable"**

### 3. Create OAuth 2.0 Credentials

1. Go to **APIs & Services** → **Credentials**
2. Click **"+ CREATE CREDENTIALS"** → **"OAuth client ID"**
3. If prompted, configure the OAuth consent screen:
   - Choose **"External"** user type
   - Fill in required fields (App name, User support email, Developer email)
   - Add your email to test users
   - Save and continue through all steps

4. For the OAuth client ID:
   - **Application type**: Select **"Desktop application"**
   - **Name**: Enter a name (e.g., "Calendar Assistant Desktop")
   - Click **"Create"**

### 4. Download and Save Credentials

1. After creating the OAuth client, click the **download button** (⬇️) next to your credential
2. This downloads a JSON file (usually named like `client_secret_xxxxx.json`)
3. **Important**: Rename this file to exactly `client_secrets.json`
4. Place the file in the `calendar_credentials/` folder in your project:
   ```
   01_calendar_reminder/
   ├── calendar_credentials/
   │   └── client_secrets.json  ← Your downloaded credentials file
   ```

### 5. Configure Authorized Redirect URIs

1. Back in Google Cloud Console, click on your OAuth client ID to edit it
2. In the **"Authorized redirect URIs"** section, add:
   ```
   http://localhost:8000/auth/callback
   ```
3. Click **"Save"**

### ✅ Verification

Your `calendar_credentials/client_secrets.json` should look something like this:
```json
{
  "installed": {
    "client_id": "your-client-id.googleusercontent.com",
    "project_id": "your-project-id",
    "auth_uri": "https://accounts.google.com/o/oauth2/auth",
    "token_uri": "https://oauth2.googleapis.com/token",
    "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
    "client_secret": "your-client-secret",
    "redirect_uris": ["http://localhost"]
  }
}
```

> **Note**: Keep this file secure and never commit it to version control!

## 🛠️ Manual Setup (Alternative)

If you prefer not to use Docker, you need Python 3.11-3.13 (CrewAI 1.15 does not support 3.14) and Node.js 18+. Do steps 1 and 2 of the Docker setup first, then:

1. **Backend** (from this folder, port 8000, the same command the Docker image runs):
   ```bash
   pip install -r requirements.txt
   uvicorn backend.main:app --host 0.0.0.0 --port 8000
   ```
2. **Frontend** (second terminal, port 3000):
   ```bash
   cd _frontend
   npm install
   npm run dev
   ```
   `_frontend/vite.config.ts` proxies `/auth`, `/api` and `/calendar` to `http://backend:8000`, the Docker service name. Outside Docker, change those three targets to `http://localhost:8000`, or Google sign-in fails.
3. Open [http://localhost:3000](http://localhost:3000) and enter your keys in **Settings**.

## 📋 Features

- ✅ Google Calendar integration with OAuth
- ✅ AI-powered event creation from natural language
- ✅ Smart chatbot for calendar management
- ✅ Telegram reminders and notifications
- ✅ Modern React UI with calendar visualization
- ✅ Background scheduling for daily reminders

## 🔑 Required API Keys

Enter these in the app's **Settings** panel, not in `.env`:

- **OpenAI API Key**: for the chatbot and natural-language event creation
- **Telegram Bot Token** and **Telegram User ID**: (Optional) for reminder notifications. Get the bot token from @BotFather.

## 🆘 Troubleshooting

### Docker Issues
- Make sure Docker Desktop is running
- Try `docker compose down` then `docker compose up -d`
- Check logs with `docker compose logs -f`

### API Key Issues
- "OpenAI API key is not set": add the key in **Settings** (it is stored per browser, so a new browser or cleared site data needs it again)
- Make sure there are no extra spaces or quotes around the keys
- Check the API key is active and has sufficient credits

### Port Conflicts
- If ports 8000 or 3000 are in use, stop other services or modify the ports in `docker-compose.yml` (and `server.port` in `_frontend/vite.config.ts` for the frontend)

## 📞 Support

For issues or questions, check the logs first:
- Docker: `docker compose logs -f`
- Manual setup: check the output in the backend and frontend terminals