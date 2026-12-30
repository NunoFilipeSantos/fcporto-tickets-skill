# FC Porto tickets skill

A Claude skill that helps you find and buy FC Porto tickets on [bilhetes.fcporto.pt](https://bilhetes.fcporto.pt), using your own signed-in Chrome through Claude in Chrome.

## What it does

- Reads who your account is authorized to buy for and asks who the tickets are for.
- Checks which matches and sports your account can buy now, which open later, and which are not available.
- **Fast mode:** after a short brief, buys the cheapest option with no interruptions and pays with MB WAY.
- **Careful mode:** asks about ticket type, sector and seats, and waits for your yes before confirming.
- You choose when to enter the queue. It never refreshes or leaves the waiting room.

## Install

Copy the fcporto-tickets folder into your Claude skills, or download it and upload SKILL.md as a skill.

## Requirements

- Claude with the Claude in Chrome extension connected.
- A Chrome signed in to bilhetes.fcporto.pt (you sign in yourself).
- MB WAY on your phone to approve the payment.

## Safety

It never enters passwords, card numbers or one-time codes, never solves CAPTCHAs or evades blocks, buys only for the people you choose, and never for resale.

## Disclaimer

Unofficial, not affiliated with FC Porto. The site can change at any time and you are responsible for what is bought. Follow the site's terms.
