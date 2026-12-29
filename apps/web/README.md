# wiiwooh web app

React, Vite and TypeScript app for the host screen and the phone controller.

## Routes

| Route | Purpose | Available |
|---|---|---|
| `/host` | Host screen: room code, QR code and player slots | Always |
| `/play` | Phone controller: join, motion permission, calibration and play | Always |
| `/dev/mock` | Game view driven by mouse and keyboard | Dev server only |
| `/dev/controller` | Preview of controller screens | Dev server only |

Any other path redirects to `/host`.

## More

- [Project README](../../README.md): what is built and what is planned
- [SETUP](../../SETUP.md): install, run and test on a phone
