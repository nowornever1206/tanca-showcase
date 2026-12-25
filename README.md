# TANCA: construction-site attendance

A mobile web app (PWA) for attendance and leave on construction sites.

This repository is an overview. Source code: [nowornever1206/tanca-source](https://github.com/nowornever1206/tanca-source).

## Screenshots

Demo data, Vietnamese interface.

| Worker | Foreman QR | Office: attendance |
| --- | --- | --- |
| <img src="docs/worker.png" width="200" alt="Worker home with check-in button and leave balance"> | <img src="docs/foreman-qr.png" width="200" alt="Time-limited attendance QR code"> | <img src="docs/attendance.png" width="480" alt="Monthly attendance calendar and daily list"> |

## Features

- Workers scan the foreman's QR code, share their location and take a photo on site
- Foremen issue a QR code that expires after 60 minutes
- The office reviews attendance with photo evidence, approves leave, manages sites and exports Excel

## Stack

Next.js · TypeScript · PostgreSQL · Drizzle · Better Auth
