# Telegram-event-tracker-service
Just a small service to send notifications to my Telegram.

## telegramEventTracker.ts

This file provides a simple TypeScript class for tracking and sending event notifications to a Telegram chat using a bot.

### Features
- Sends event notifications to a specified Telegram chat.
- Supports custom event data.
- Singleton pattern for easy usage.

### Usage
1. Install dependencies:
	```bash
	npm install node-telegram-bot-api
	```
2. Set environment variables:
	- `TELEGRAM_BOT_TOKEN`: Your Telegram bot token
	- `TELEGRAM_CHAT_ID`: The chat ID to send notifications to
3. Example usage:
	```typescript
	import { eventTracker } from "./telegramEventTracker";

	eventTracker.trackEvent("UserSignedUp", {
	  username: "john_doe",
	  email: "john@example.com",
	  age: 30,
	});
	```

### Note
- Event tracking is currently only sent to Telegram; database integration is a TODO.
