# laptop-trigger

A single static page that sends a "start" command to a laptop over
[ntfy.sh](https://ntfy.sh), used together with
[remote-bat-runner](https://github.com/me-suzy/remote-bat-runner).

The page itself is generic and contains **no secrets**. The ntfy topic and the
trigger secret live only in the URL hash you bookmark:

```
https://<user>.github.io/laptop-trigger/#<topic>:<secret>
```

The hash is never sent to the server, so the public repo and GitHub logs never
see your topic or secret. Treat the full bookmarked URL like a password.

## How it works

```
Phone (this page)  ──POST──▶  ntfy.sh/<topic>  ──long-poll──▶  watcher.py on laptop  ──▶  start.bat
```

A small `watcher.py` on the laptop subscribes to the ntfy topic (outbound only,
no port forwarding). When it receives a message whose body equals the secret,
it launches the server. See the watcher in the `remote-bat-runner` project.

## Setup

1. Enable GitHub Pages for this repo (Settings → Pages → Deploy from branch → `main` / root).
2. Pick a long random topic and secret. On the laptop, put them in `watcher.py`.
3. On your phone, open:
   `https://<user>.github.io/laptop-trigger/#<topic>:<secret>`
4. Add to Home Screen. One tap on the icon → one tap on **START LAPTOP**.

## Security

Anyone who has your full URL (topic + secret) can start your server. That only
*starts* the process; actually using it still requires the separate ngrok
`?k=` secret. Keep the bookmarked URL private.
