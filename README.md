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
