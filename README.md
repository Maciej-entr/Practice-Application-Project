# Email monitoring

A Python program that watches a mailbox, and the website that presents it. Made as an application project.

## What is inside

- **Program:** checks a mailbox over IMAP on a schedule, finds messages with `[RED]` in the subject, saves their attachments and copies them to the `OLD-RED` folder. It is packed in `email-monitoring/src/assets/Email-Filtering-Program.zip`, with a description in Polish
- **Website:** home, licence, contact and download pages in `email-monitoring/src`

## Run it

Needs Node.js.

```
cd email-monitoring
npm install
npm start
```

Then open http://localhost:3000.

`node_modules/` and `build/` are stored in this repository. The source code is in `email-monitoring/src/`.

**Built with:** React, React Router, Python (`imaplib`, `schedule`)
