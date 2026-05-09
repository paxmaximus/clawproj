# clawproj - OpenClaw + Google Messenger + Claude Integration

A Node.js application that integrates OpenClaw with Google Messenger and Claude AI.

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure environment:**
   ```bash
   copy .env.example .env
   notepad .env
   ```

3. **Add your credentials:**
   - `GOOGLE_PROJECT_ID=chat-frame-493122`
   - `GOOGLE_MESSENGER_API_KEY=your_token`
   - `CLAUDE_API_KEY=your_key`
   - `WEBHOOK_VERIFY_TOKEN=random_string`

4. **Start the server:**
   ```bash
   npm run dev
   ```

5. **Test it:**
   ```bash
   curl http://localhost:3000/health
   ```

## Architecture

```
Google Messenger → Webhook → Claude AI → Response → Google Messenger
```

- **Webhook**: Receives messages from Google Messenger
- **Claude AI**: Processes and responds to messages
- **Response Handler**: Sends replies back to users

## Configuration

See `SETUP_GUIDE.md` for detailed Windows 11 setup instructions.

## API Endpoints

- `GET /health` - Health check
- `GET /webhook` - Webhook verification (Google Messenger)
- `POST /webhook` - Receive messages from Google Messenger

## Requirements

- Node.js 18+
- Windows 11 (or any OS)
- Google Cloud Project
- Claude AI API key
- Google Messenger API access

## License

ISC
