# Security

ROLLEE's classroom server runs on the teacher's laptop. Students join over the school Wi-Fi with a browser. It is built for a trusted local network, not for the open internet: don't forward its port from your router.

## What the server does to protect a class

- **Only ROLLEE's own pages can change things.**
  - Every request must name this laptop as its host. This stops DNS rebinding.
  - Changes must be sent as JSON, from a page on this server.
  - So a web page open in the teacher's browser can't send commands to the class (cross-site requests).
- **Teacher and students are kept apart.**
  - The dashboard and teacher routes only answer the laptop itself, or a device that opened the private teacher link. That link sets an HttpOnly, SameSite cookie, compared in constant time.
  - Students are identified by a random token and can only change their own work.
- **Class PIN:** after 10 wrong PINs, a device must wait a minute.
- **Limits:**
  - request size (300 kB), text lengths, and the number of students per class;
  - 12 live connections per device;
  - timeouts for slow connections.
- **Pages:** student and teacher text is escaped before it is shown. Pages can't be framed by other sites, and links don't leak the teacher key (`Referrer-Policy: no-referrer`).
- **Files:** only the app's own files are served (no path traversal). Class data lives in a JSON file on the laptop and is never sent anywhere.
- **Windows desktop app:**
  - the window only shows this laptop's ROLLEE server, with Node.js disabled in the page (context isolation, sandbox);
  - other links open in your normal browser;
  - camera, microphone, location and notification requests are denied;
  - developer tools are off.

Automatic security checks test all of this before every release.

## Known limits of the beta

- **No encryption on the Wi-Fi.** The classroom uses plain HTTP on the local network, like most classroom tools that need no internet. Use it on a network you trust, such as the school's own Wi-Fi, not a public hotspot.
- **The installer is not code-signed yet.** Windows SmartScreen shows a warning the first time. Download it only from this repository's Releases page.

## Reporting a problem

Please don't post security problems in public issues. Use **[Report a vulnerability](https://github.com/crepe34/ROLLEE-ROBO-LAB/security/advisories/new)** on GitHub (private), with the steps to reproduce it. You'll get an answer as soon as possible.
