---
title: TurnHub Privacy Policy
permalink: /
---

# TurnHub Privacy Policy

Effective 23 December 2026. This policy covers the TurnHub Android app
(`com.turnhub.android`) and its Wear OS companion.

## The short version

The app has no ads, analytics, tracking or automatic crash reporting, and
TurnHub runs no app servers. Game and player data stays on your phone or
tablet unless you share it or Android's own backup copies it. The main way to share is a Play together game:
joining one with a saved player copies that player and their match history
between your device and the host's. Details are below.

## What the app stores and where

- **On your phone or tablet.** Players you add on the device (name,
  color, avatar or a picture you choose, saved commanders and their pictures,
  an optional PIN or password stored hashed), game settings, the game in
  progress, game history and statistics are saved in the app's private storage.
  Players and games that other devices share with you, as described below, are
  saved there too.
- **Backup.** If you have Android's own backup or device transfer turned on, it
  may copy this data, including hashed PINs, to your Google account or your new
  device. Play together room access is excluded.
- **Sharing from the app.** Sharing a result, a player's statistics or a match
  spreadsheet (CSV) hands it to the app you pick. These can include player names,
  and the spreadsheet includes profile IDs.
- Uninstalling the app or clearing its storage removes everything it saved on
  that device. It does not remove copies already on other devices.

## Permissions

- **Camera:** scans TurnHub QR codes to join a game or copy an account. Images are
  processed on the phone and never stored or sent.
- **Pictures:** player and commander pictures are chosen with Android's photo
  picker, so the app sees only the picture you pick. It is cropped, compressed
  and stored with that player or game.
- **Nearby devices / local network and Wi-Fi state:** finds, hosts or joins
  a shared game, or copies an account, on your current Wi-Fi.
- **Notifications and foreground service:** shows whose turn it is,
  including player names, and keeps a shared game connected for a short time
  after you leave the app. The turn notification can appear on your lock screen.
- **Internet:** used to fetch card art and Planechase or Archenemy cards
  (see below).

## Shared games on your Wi-Fi (Play together)

Play together sends data directly between the host's device and the joined
devices on the same Wi-Fi, over encrypted connections. It does not go through
the internet or any TurnHub server.

**Finding a game.** While you host, your device announces the game on the local
Wi-Fi: the room name if you set one, your device model, the game type, how guests
may join, a room number and the connection's certificate fingerprint. The join
code is not announced. This happens in every joining mode, including QR-only.

**Who can join.** You choose Open (anyone on the Wi-Fi), PIN (anyone with the room
PIN or join code) or QR-only (anyone with the QR invitation). Anyone who
meets that rule can see what the host sends, even before choosing a player, so
use Open only on a Wi-Fi network you trust.

**What the host sends to joined devices:**

- The current game: player names and profile IDs, commanders, life totals,
  counters, turns, timers and the game's action log.
- Each seated player's color, avatar, player picture and tile background, and any
  custom commander pictures in the game. Pictures too large to send are left out.
- The list of players saved on the host, so guests can pick theirs: name,
  profile ID, color, preset avatar and whether the player has a PIN.
- The names of saved game setups (with their game type and player names) and saved
  guest names, and the names and device models of the connected screens.

Saved PINs and passwords, hashed or not, are not sent by the host. Guests keep the
game view and its pictures in memory and do not save them.

**What a joining device sends to the host:** its device model and, when you join with
a player saved on your device, that player's name, profile ID, color, avatar,
picture, creation and last-change times, and hashed PIN or password if it has one.
Entering a PIN or password sends it over the encrypted connection so the host can
check it. The host saves the player as one of its own players.

**Match history sync.** When you join with a player saved on your device, your
device and the host automatically exchange that player's finished games, and
each saves the ones it was missing. This happens when you join, when a game
ends and when the host's history changes. Those records include the names,
profile IDs and results of everyone in those games, including games played
elsewhere. Player details are kept in step too: the newest name, color, avatar and
picture are saved on both devices, and if the host knows you under another profile
ID, the two IDs may be linked.

**Moving the host.** If you hand hosting to a joined device, the whole current game,
including custom commander pictures, moves to that device and is saved there.

**What stays afterwards.** Saved players and match history stay on each device that
received them after the game ends. Deleting them on one device does not delete
them on the others.

**Saved room access.** So you can reconnect after closing the app, a joined device
saves its invitation and access token, and the host saves the room's access keys and
its list of joined devices (including their tokens, player names and device models).
These are encrypted with a key that stays on the device and are left out of Android
backup. A guest's copy is deleted when it leaves, or when it next reaches the host
and finds it was removed or the room has ended. The host's is deleted when it stops
hosting.

You can disconnect guests or stop sharing at any time. A room code or invitation you copy
can remain on Android's clipboard or in an app you paste it into.

## Copying an account to another device

Choosing to use an account on another device shows a one-time QR code. The device
that scans it receives that player over an encrypted connection on the same Wi-Fi: name,
profile IDs, color, avatar, pictures, saved commanders, hashed PIN or password, and
that player's match history, which includes the other players in those games.

## Wear OS companion

If you install TurnHub on a Wear OS watch paired with your phone, the phone
sends the watch what it needs to show your own seat while a game runs: the
game's phase, the active player's name, whether it is your turn, the turn
number and timer, your seat's name and life total, and your commander's art
(or the picture you chose for it) as a small image. The watch sends back only the life
changes and Pass you tap on it. This uses Google Play services' Wearable data
layer between your own paired devices; TurnHub sends none of it to us. Google
may relay it through its servers when the watch is not directly connected to
the phone, under [Google's privacy policy](https://policies.google.com/privacy).
The watch keeps only the current picture and clears it when the game ends.

## Commander and tile card art

When a player names their commander in a Commander game, or picks a card for
their tile in any game, the app asks that card game's database for the card's
art and shows it on the player's tile: [Scryfall](https://scryfall.com) for
Magic, [TCGdex](https://tcgdex.dev) for Pokémon, [Lorcast](https://lorcast.com)
for Lorcana and [YGOPRODeck](https://ygoprodeck.com) for Yu-Gi-Oh!. Only the
card name typed in or the chosen card's public ID (or a request for a random card)
and the app's version are sent; each service receives the request (including your
IP address) under its own privacy policy,
for example [Scryfall's](https://scryfall.com/docs/privacy). The art is kept in
the app's cache so each card is looked up once. Choosing a card is optional,
and **Commander card art** in Settings turns the lookups off. While you type a
card name, what you have typed so far is sent to suggest cards, and choosing a
Magic card lists its printings so you can pick the art.

**Card rulings** come from [Scryfall](https://scryfall.com) only when someone
opens them: the commander's name, or the card name typed in **Search card
rulings** (including what you have typed so far, to suggest cards), is sent with
the app's version. The answer is kept in the app's cache. This works whether or
not **Commander card art** is on.

## Planechase and Archenemy cards

When a player turns on Planechase with the digital deck, the app downloads the
list of planes and phenomena (names, rules text, release membership and art) from
[Scryfall](https://scryfall.com) once, and each face-up plane's art when it
is first shown or previewed in the deck browser. Custom deck names are not
uploaded. Card lookups identify the requested cards by their public card IDs;
complete decks, player profiles and game history are not sent. Nothing
about the players is sent; Scryfall receives the
requests (including your IP address and the app's version) under
[Scryfall's privacy policy](https://scryfall.com/docs/privacy). The cards are
kept on the phone. Playing with your own physical cards causes
no downloads. Setting up an Archenemy game downloads its scheme cards the same
way.

## Optional bug reports

Choosing **Report a bug** opens a Google Form in your browser. Its editable
defaults include the installed app version/build, phone/tablet type,
manufacturer/model, Android version, display size and the current screen/game
context when known.
The app does not include player names, profile identifiers, passwords, session
tokens or device serial numbers.

Google receives the prefilled details when the browser opens the link. You can
review and change the answers before explicitly submitting them. The form
collects your signed-in Google-account email address, your answers and any file
you choose to upload; these are available to the TurnHub developer for reviewing
the report. The app sends no report automatically. Google handles the form under
[Google's privacy policy](https://policies.google.com/privacy).

## Links that leave the app

Official rules links open in your browser only when you
tap them. Those sites handle what you do there under their own policies.

## Children

TurnHub is not directed at children under 13 and does not knowingly collect
personal information from anyone.

## Changes and contact

Changes to this policy are published here, with a new effective date. Questions
go to the developer contact email on TurnHub's Google Play listing, or open an
issue at <https://github.com/rickethyo/turnhub-privacy/issues>.

## Change record

- **23 December 2026:** added Magic card rulings, looked up on Scryfall only when someone opens them.
- **23 December 2026:** the support and donation page and its PayPal and Cash App links were removed from the app; the policy no longer refers to them.
- **11 December 2026:** policy rewritten for the standalone app, Play together and the Wear OS companion.
