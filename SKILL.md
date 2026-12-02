---
name: scam-message-check
description: Use when someone suspects a text, chat message, email or DM is a scam (smishing, phishing, voice phishing, impersonation). They paste the message; Claude flags the red flags, gives a verdict, and explains what to do next.
---

# Scam message check

## Why this matters
Impersonation and smishing are among the most direct harms of digital life. Messages pretending to be a delivery company, a family member, a bank, a government agency or an online shop keep getting more convincing. One click or one transfer can cost people a lot, especially when they are busy or less used to technology. This skill builds a simple habit: when something feels off, check before acting.

## Steps

### 1. Get the message
Ask for the full message text, the sender's number or address, and where it arrived (SMS, chat app, email, social media DM). If it is a screenshot, read it and summarize the content.

### 2. Safety rules (always follow)
- Never open links from the message, and never fetch them with WebFetch. Do not open attachments or app-install links.
- Never suggest calling the number in the message.
- Tell the user to verify only through the official app, the official website (typed in by hand), or the number on the back of their card or on the official site.

### 3. Check for red flags
Point out only the ones that apply, briefly:
- Pressure or urgency ("today only", "account suspended", "legal action")
- Asking to click a link, install an app, or install a remote-control app
- Asking for money, gift cards or crypto, or for verification codes, passwords or ID photos
- Pretending to be family or a friend ("Mom, my phone broke, this is my new number")
- Claiming to be a government agency, bank, delivery company or shop, but not through an official channel
- Misspelled domains, shortened URLs, messages from an international number
- Offers that are too good to be true (easy side income, prizes, refunds)

If useful, use WebSearch to see whether the wording or scheme is already known, without opening the link itself. Mention sources for anything found.

### 4. Verdict
Give one of: **High risk / Caution / Looks normal**. If unsure, say so plainly. Even when it looks normal, suggest confirming once more through an official channel.

### 5. What to do next
Only what fits the situation:
- **Nothing done yet:**
