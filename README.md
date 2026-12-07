# Mail helper

A one-page helper that opens your phone's email app with a message already filled in.

Some web viewers drop `mailto:` links. They do let ordinary `https://` links through, so a page can link here instead. This page then opens the email app, with buttons for Apple Mail, Outlook and Gmail, a copy of the text, and a copy button.

## Link format

```
https://<this site>/#to=<address>&s=<subject>&b=<body>
```

Each value is URL-encoded (`encodeURIComponent`).

## Privacy

- **Nothing is stored here.** The address, subject and message travel after the `#` in the link. Browsers never send that part to the server, so the host only sees that the page was loaded.
- **Nothing loads from anywhere else:** no outside scripts or fonts, no analytics, no cookies, no storage.
- This repo holds only `index.html` and this README.

## Text mode (2026-11-18): LIVE since 2026-11-19

A second mode for the Hub's water page: `https://<this site>/#t=1&b=<text>&n=<phone>` shows a text message with **Copy the text** (keeps every line break) and **Open in Messages** (`sms:`); nothing opens by itself. It holds no data, same as above (the text and number ride in the `#` fragment).

Published to `gh-pages` on 2026-11-19 with Mitchell's OK (commit 7385025); `TEXT_MODE_LIVE = true` in `AUTOMATION\hub.js`. 2026-12-07: the main button is now **Open in Messages** (text typed in, nothing to copy); Copy is the second button and says so when the phone blocks it (it used to say "Copied" even when it was not). Still to do: one phone test.
