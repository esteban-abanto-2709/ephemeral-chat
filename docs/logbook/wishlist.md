# Wishlist

Possible ideas and improvements, no commitment (maybe never). Code `WL-###` (never reused).
If an idea is promoted, it's deleted from here and a new `RM` is born.

**Format:** title + the idea in 1–2 lines, no fields.

---

## [WL-010] Liquid glass avatars
Avatars drawn as small glass lenses instead of flat tinted circles. The WebGL layer draws up to 8 lenses and a room holds 50 people, so it needs another approach (one lens for the list, or CSS glass).

## [WL-012] Installable app (PWA)
A manifest and icons so the app installs to the home screen and opens full screen, without a service worker. Dropped from v0.3: it pays off now that v0.4 keeps several chats in one page, since iOS opens shared links in Safari, not in the installed app.

## [WL-020] Swipe to reply
On a phone, dragging a message sideways starts a reply, as in WhatsApp. Today a tap shows the Reply button beside the bubble.

## [WL-023] Read receipts in groups
Extend WL-015's double check to groups of up to 50: decide what "read" means there (everyone present when it was sent, or "seen by 3 of 5") before building. The server would relay `read` in groups too; the sender's tab knows who was in from `joined`/`left` and counts the readers itself.

## [WL-024] Security headers
A Content-Security-Policy, `X-Content-Type-Options: nosniff` and a rule against being framed, sent by the Go server with the web build. Defense in depth: nothing is known to be exploitable without them.

## [WL-025] Names without invisible characters
Refuse or strip zero-width and control characters in nicknames and group names, so nobody enters with a name that looks blank or imitates another.

## [WL-026] Slow tabs keep chatting
Instead of dropping a tab that falls far behind on files, stop sending it files and keep the text, telling it a file wasn't delivered because of its connection. Kinder than RM-023's drop, but the server must tell slow from fast and the web must show what it missed.

## [WL-027] Files waiting to send
Show that picked files are still queued (e.g. "3 files waiting") while RM-019's queue paces them at one every 2 seconds, so ten photos don't look stuck. Tried on `/design` first.

## [WL-028] A new message shows in the tab title
When the page is in a background browser tab, a new message changes nothing you can see: the unread count grows in the list only. Show the count in the tab title (and maybe a soft sound).

## [WL-029] Reloading keeps you in the chat
The address goes back to `/` once you are in, so reloading a private chat loses its link and the other side sees "left". Keep the chat's address so a reload can ask to come back. Related to RM-020.

## [WL-030] CI starts the image
The CI builds the production image but never runs it. A short step that starts it and asks for `/api/health` and `/` would catch an image that builds but does not serve.

## [WL-031] A README for someone reviewing the code
A "Design decisions" section in the root README (no database on purpose, one mailbox per tab and slow tabs dropped, the 128 MiB budget for files, replies by sequence number, one container without CORS), each linked to its code, and a Mermaid diagram of the concurrency model in `apps/api/README.md` above "Code layout", with the lock order under it. The numbers come from RM-021.
