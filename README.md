# Money Tracker Agent

Log expenses from Telegram into Google Sheets.

## The problem
Small, frequent UPI payments are easy to forget, and typing them into an app gets boring.

## What it does
- Reads a typed line or a payment screenshot
- Picks a category and saves the expense in a Google Sheet
- Asks when something is unclear
- Warns when a spending limit is crossed

## Other features
The session build also includes learned rules (such as "Zepto is always Groceries"), confirmation before edits or deletes, a 9 PM reminder, bank email reading and a private dashboard. I have not necessarily tested all of these.

## Example
Send `chai 20, auto 80` to the bot. It logs both expenses and replies with the total.

## How it works
![How it works](screenshots/architecture.png)

Telegram passes the message to Google Apps Script. The script asks an AI model on Groq to read it, saves the result to the Google Sheet and replies on Telegram.

## Tools used
Claude, Telegram Bot, Google Apps Script, Google Sheets, Groq

## See It in Action
From a Telegram message to a saved expense and a spending dashboard.

### 1. Send an expense
![Telegram bot chat](screenshots/telegram_bot_chat.png)

### 2. Share a receipt
![Receipt reading](screenshots/receipt_reading.png)

### 3. Saved in Google Sheets
![Expenses sheet](screenshots/expenses-sheet.png)

### 4. View the dashboard
![Dashboard view 1](screenshots/dashboard_1.png)

![Dashboard view 2](screenshots/dashboard_2.png)


## My work
I built my own working Money Tracker Agent: created the Telegram bot and Groq API key, deployed the Google Apps Script web app, configured the setup and connected everything to Google Sheets. The code is AI-generated and is not included in this repository.

## Limitations
- The AI can misread, so entries need checking
- Free API limits apply
- Setup is manual

## Next ideas
Weekly summary, split expenses, income tracking
