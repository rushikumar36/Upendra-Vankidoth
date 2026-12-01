# NEXLOCK — deployment and ESP32 integration

This is a Node.js + Express website with:
- Login page and role-based access (admin / team member)
- Admin user management (up to 10 team members + initial admin)
- Door lock/unlock commands
- RFID, ESP32 and Blynk status dashboard
- English browser voice announcement **after ESP32 reports a confirmed state change**

## 1. Deploy to Render
1. Create a GitHub repository and upload all files in this folder.
2. In Render choose **New + → Blueprint**, connect that repository, and deploy.
3. In Render Environment, set `ADMIN_PASSWORD` to a strong password (at least 12 characters). `ADMIN_USERNAME` defaults to `admin`.
4. Render generates `JWT_SECRET` and `DEVICE_TOKEN` from `render.yaml`. Keep `DEVICE_TOKEN` secret.
5. Open the Render URL. Sign in using `admin` and the password you set.
6. Add team members from Admin Console. The initial admin is created on first startup when `ADMIN_PASSWORD` is present.

## 2. Important database note
The included `data.json` is a simple starter JSON database. Render's ordinary local filesystem may be ephemeral, and this JSON file is not suitable for production multi-instance use. For persistent deployment, attach a Render persistent disk and set `DB_FILE` to a path on that disk, or replace this JSON store with a managed database. Do not treat this starter as production-grade access-control infrastructure.

## 3. ESP32 integration contract
Set these in your ESP32 sketch:
- `SERVER_URL` = your Render URL, e.g. `https://your-service.onrender.com`
- `DEVICE_TOKEN` = the secret Render environment variable value (never publish it)

Every few seconds, ESP32 should:
- GET `/api/device/command` with header `X-Device-Token: DEVICE_TOKEN`; JSON response: `{"desiredLock":"locked"}` or `{"desiredLock":"unlocked"}`.
- Apply the command to the relay safely, then POST `/api/device/report` with the same header and JSON body, e.g. `{"actualLock":"locked","rfid":"Authorized card","esp32Online":true,"blynkConnected":true}`.
- When an RFID card is read, report a useful status string such as `Authorized RFID` or `Unauthorized RFID`.
- Report `actualLock` only after verifying the output/door state as far as your hardware permits. A relay command alone is not proof that the physical door locked.

The browser polls status every 3 seconds. It speaks “Door Locked” or “Door Unlocked” only when the reported `actualLock` changes. Browser speech requires the dashboard tab to remain open and the browser/device to permit speech. Some browsers require a user interaction before speech can play.

## 4. Security before using a real door
Use HTTPS, strong unique passwords, a persistent database, rate limiting, audit logs, and a fail-safe manual exit. Do not expose ESP32 device tokens in browser JavaScript or GitHub. Test with the solenoid disconnected first. A web dashboard must not be the only means of emergency egress.

## 5. API overview
- `POST /api/login` — `{ "username": "...", "password": "..." }`
- `GET /api/status` — logged-in user
- `POST /api/door` — logged-in user, `{ "state": "locked" | "unlocked" }`
- `POST /api/users` — admin only, `{ "username": "...", "password": "...", "role": "member" | "admin" }`
- `PATCH /api/users/:username` — admin only, `{ "active": true | false }`
- `GET /api/device/command` — device token header
- `POST /api/device/report` — device token header
