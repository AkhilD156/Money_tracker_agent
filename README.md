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

<!-- Add screenshots here after uploading them, then remove these comment marks.
## Screenshots
![Bot chat](screenshots/bot-chat.png)
![Receipt reading](screenshots/receipt-reading.png)
![Expenses sheet](screenshots/expenses-sheet.png)
![Dashboard](screenshots/dashboard.png)
-->

## My part
I set up and connected my own copy: created the Telegram bot and Groq API key, deployed the web app, completed the setup form and paired my Telegram account.

## How it was built
Built during a guided live session, with code written by Claude. The code is not included in this repository.

## Limitations
- The AI can misread, so entries need checking
- Free API limits apply
- Setup is manual

## Next ideas
Weekly summary, split expenses, income tracking
