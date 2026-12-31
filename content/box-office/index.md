---
title: Box Office, a request page you can just talk to
short_title: Box Office
summary: A page where you type what you want to watch the way you'd text a friend. An AI model reads it, fixed rules
  check it, and nothing gets added unless both agree it's the right thing.
icon: 🎟️
highlights:
- Type it in plain words, several titles at once
- The AI and fixed rules must both agree
- Wrong or unsure? It asks one simple question
status: live
area: software
rank: 2
started: 2026-12
role: Solo; product, server, page and testing
cover_alt: The Box Office page with example requests for old films, showing what each one is doing
stack:
- Python
- FastAPI
- SQLite
- JavaScript
- Gemini API
- Docker
- Jellyfin
- Cloudflare Tunnel
focus:
- fullstack
- infra
tags:
- Python
- Docker
- Jellyfin
- Automation
- Cloudflare
- Security
- Self-hosting
timeline:
- date: 2026-12
  text: First version. Type a request in plain words and it finds, checks and queues it, with sign-in through [Jellyfin](/media-stack/).
- date: 2026-12
  text: About 100 test requests against the real services, which found most of the bugs on this page.
- date: 2026-12
  text: 4K movies get their own library, picked automatically and removed a week after someone watches them.
- date: 2026-12
  text: Opened outside the apartment, behind the same Jellyfin accounts.
---

My [media server](/media-stack/) already had a request page. It works, but you search for one title at a time, and if
something can't be found it mostly sits there. I wanted a box where you type "Nosferatu, Metropolis and anything with
Buster Keaton" and it sorts it out, or tells you plainly why it can't.

The hard part is trust. An AI model reading requests is easy. An AI model deciding what gets added to a server
other people use needs something checking it.

## How it works

1. **Read.** A model turns the message into a list: titles, seasons, a specific cut, 4K. That's the only thing it does
   at this step.
2. **Look up.** Each title is matched against a movie and TV database. If two films share a name, it asks which one,
   unless your own words already settle it.
3. **Check what's there.** Already have it? It says so and offers another version. Not out yet? It says when it's
   expected and keeps checking.
4. **Match.** Fixed rules compare every available copy: exact name, right year or season, sensible size, decent
   quality.
5. **Ask the model again.** It gets the one the rules picked and has to agree it's the right thing. If they disagree,
   nothing happens until a person says yes.
6. **Check the files.** If something in there isn't a video, like a program, it's deleted and never reaches the library.

Descriptions work too. "The one where the guy is stuck on Mars" finds a film, but it always shows you the title first.

| If this happens | It does this |
|---|---|
| Rules and model agree | Gets it, no questions |
| They don't | One yes or no question, in plain words |
| The model is down | Waits and retries. Nothing is ever queued unchecked |
| Someone asks for a huge series | An admin approves it first |
| Nothing good exists | Says so, and keeps looking |

## 4K without the homework

My first version of 4K showed a popup with a list of files to choose from. I tried it once and realized most people
using this couldn't tell those files apart, and shouldn't have to. Now it scores them itself: big enough to look
good, small enough to stream, and in a format our TVs should handle.

A 4K copy is added next to the normal one instead of replacing it, so nobody's older TV gets stuck with a file it can't
play. It's removed a week after someone finishes it. If a device can't show 4K and the server has to convert it, a small
message says the normal copy would work better, on apps that can show one. The Roku app can't.

## Opening it to the internet

People already had Jellyfin accounts, so those are the logins. There are no open ports: a tunnel connects outward, and
the page limits password guesses, both per visitor and overall. Everything the page shows is treated as untrusted text,
because titles and file names come from outside.

## What went wrong / what I learned

- **"The AI is busy" was my bug.** The first real request failed with that message. The service was fine. I had sent
  it a blank option it doesn't accept, and my code called every error "busy". Now it says which one it is.
- **Then it really was busy.** Free models do get overloaded, so there are three backups to fall through.
- **The safety check never ran.** The unsafe-file check needed the download's folder, and it turns out that isn't reported
  until the very end. It passed my tests because my fake server was nicer than the real one.
- **Double taps counted three times.** Tapping Yes twice on a slow phone queued the same thing three times. Each
  request can now only be claimed once.
- **"The original trilogy" got one movie.** So did a few other ways of asking for a set. Trying about 100 real
  requests found more than the automated tests did.
- **"Done" wasn't done.** The first 4K movie finished, the page said it was ready, and it wasn't in the library.
  The media server wasn't watching the new folder and might not have looked for hours.
- **It almost forgot who asked.** The [cleanup rules](/media-stack/) delete things after the person who asked has watched
  them. They didn't know about this page, so a movie could have gone before that person got to it.

There are 69 automated tests now.

## Next

- A proper 4K HDR movie night on the living room TV
- Music, by the album
- Games I own or that are free to share
