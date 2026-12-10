# LiveCount

**Pour les lieux qui comptent.** LiveCount tells bars, clubs, lounges and event organisers how many people are inside, live, and keeps every night as numbers they can come back to.

The staff counts at the door with a small clicker. The manager sees the number move on a phone during the night, and finds every past night the next morning: how it filled up, how long people stayed, how it compares with the same weekday.

I co-founded LiveCount. The startup is part of the Pépite PON student entrepreneur program (2026-2027).

> This repository is a showcase. The product's source code is private. All the numbers in the screenshots are fictional demo data.

<p align="center">
  <img src="docs/direct.jpg" width="31%" alt="Live view on a phone">
  &nbsp;
  <img src="docs/nights.jpg" width="31%" alt="Every night kept, month by month">
  &nbsp;
  <img src="docs/venues.jpg" width="31%" alt="All venues live">
</p>

## The idea

A venue manager already knows their room. LiveCount does not replace that know-how: it puts a number on it.

- **Live**: how many people are inside right now, against a reference the venue sets itself.
- **Every night kept**: nothing to fill in. Each night is saved with its shape, entries, length, estimated stay and turnover.
- **Compared**: a Friday against the last four Fridays, or two nights side by side.
- **Shared**: a one-page report to send to partners the next morning, or a live link for an organiser, no account needed.

## The clicker

<table>
<tr>
<td width="38%"><img src="docs/counter.png" alt="The LiveCount clicker"></td>
<td>

Two buttons, a screen readable in the dark, USB-C, more than 72 hours of battery, 85 g. Each click is sent instantly over Wi-Fi, and kept in the clicker if the Wi-Fi drops.

- The screen shows the same number as the app: people inside, plus the night's entries and exits for the whole venue.
- Wi-Fi setup from the clicker's own page: scan a QR code, choose the network, done. Up to 5 networks remembered.
- The two buttons can count entries and exits, or split entries in two (paying / free, VIP / others, or names the venue picks).
- Starter kit of 2 clickers. Clickers are identified by the code printed under them.

</td>
</tr>
</table>

## The app

### A night, the next morning

The night's shape against your reference, compared with your last four same weekdays, entries per clicker, estimated stay, turnover. With a till connected, sales and spend per person.

![Night view on a laptop](docs/night-desktop.jpg)

### Compare two nights

The same numbers as the night view, side by side, with the gap in colour.

![Compare two nights](docs/compare-desktop.jpg)

### One page to send

A report of the night, sent as a link and a PDF to partners, the venue owner or an event's client. They don't need an account.

<p align="center">
  <img src="docs/report.jpg" width="70%" alt="Night report">
</p>

### Live, shared, light or dark

<p align="center">
  <img src="docs/direct-light.jpg" width="31%" alt="Live view, light theme">
  &nbsp;
  <img src="docs/share-live.jpg" width="45%" alt="Share the live count with a link">
</p>

- **Live**: people inside, entries and exits, a reference the venue sets (never a hard "full" gauge), one alert on the phone when it gets close.
- **Nights**: every night kept automatically, by month, with what stood out.
- **Venues**: several venues live on one screen.
- **Events**: event and security agencies create an event, put their clickers at the doors and share a live link with their client.
- Mobile first, works on a laptop too. Light, dark or automatic theme.

## How it's sold

- The clickers are bought once: a starter kit of 2, then one more at a time. Live counting is included, for good.
- A single night's report can be bought on its own and stays yours.
- Optional monthly plans to look back over every night, export, compare nights and follow several venues.

## Under the hood

- **ESP32** clickers with an OLED screen, own firmware (Wi-Fi setup page, clicks kept offline and sent when the Wi-Fi is back)
- **FastAPI** backend with SQLAlchemy and PostgreSQL, hosted in France
- **React + Vite + TypeScript** web app, installable on the phone's home screen, with push alerts
- **Stripe** for orders and plans, transactional e-mails on the product's own domain
- Site in French

[livecount.app](https://livecount.app)

© 2026 LiveCount. All rights reserved.
