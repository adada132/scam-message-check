# scam-message-check

A free, open-source Claude skill that checks whether a text, chat message, email or DM is a scam: smishing, phishing, voice phishing or impersonation.

## What it does

1. You paste the suspicious message (or a screenshot), the sender, and where you got it.
2. Claude checks it for red flags: urgency, links or app installs, requests for money, codes or ID photos, family or agency impersonation, odd domains, too-good-to-be-true offers.
3. You get a verdict: **High risk / Caution / Looks normal**, and Claude says so honestly when it isn't sure.
4. You get next steps that fit your situation: nothing clicked yet, clicked a link, or already sent money.

## Safety rules built in

- Never opens links, attachments or app-install links from the message.
- Never tells you to call the number in the message.
- Always points you to official apps, websites you type in yourself, or the number on the back of your card.

## Where to report

The skill points you to the right place for your country and searches to confirm the numbers are current. For example:

- **South Korea:** 112 (police) or your bank to request a payment stop, 1332 (Financial Supervisory Service), 118 (KISA, spam and smishing)
- **United States:** your bank, reportfraud.ftc.gov, and forwarding spam texts to 7726
- **Elsewhere:** your bank, local police, and your national fraud reporting service

## Install

1. Download `SKILL.md` from this repo.
2. Upload it as a skill in Claude's settings, or put the folder in your Claude Code `skills/` directory.
3. Ask Claude: "Is this message a scam?" and paste
