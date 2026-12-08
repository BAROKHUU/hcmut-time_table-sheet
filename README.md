# HCMUT Timetable Maker

A single-page tool that turns the HCMUT course registration page into a color-coded weekly timetable.

- Paste the registration page and get a timetable grid with a course list below it.
- Warns about schedule clashes, campus changes on the same day, and credit count mismatches.
- Export: copy to Google Sheets, download `.xlsx`, or add a new tab to your own Google Sheet.
- All parsing happens in the browser. Nothing is sent anywhere except to Google, and only when you use the Google Sheets button.

## How to use

1. Open the course registration page, press **Ctrl+A**, then **Ctrl+C**.
2. Paste into the text box and click **Tạo thời khóa biểu**.
3. Optional: set a tab name for the Google Sheets export.

## Setup

Requirements: Node.js 20.12 or newer (only used to generate the config file).

1. Create an OAuth client ID in [Google Cloud Console](https://console.cloud.google.com/apis/credentials):
   - Type: **Web application**
   - Authorized JavaScript origins: the URL where you host the page (e.g. `http://localhost:8000`)
   - Enable the **Google Sheets API** and **Google Drive API** for the project.
2. Create your `.env` file and fill in the client ID:
   ```bash
   cp .env.example .env
   ```
3. Generate `config.js` from `.env`:
   ```bash
   node scripts/build-config.mjs
   ```
4. Serve the folder (the Google sign-in does not work from `file://`):
   ```bash
   python3 -m http.server 8000
   ```
   Then open http://localhost:8000.

When you deploy, upload `config.js` together with `index.html`.

## About the client ID

`.env` and `config.js` are git-ignored, so the client ID stays out of the repository. It is still visible to anyone who opens the page, which is normal: a Google OAuth client ID is public by design. What actually protects it is the **Authorized JavaScript origins** list, so keep that limited to your own domains.

The app only asks for the `drive.file` scope, so it can only see files it created itself.

## Project structure

```
index.html                 The whole app (UI, parser, exporters)
scripts/build-config.mjs   Reads .env and writes config.js
.env.example               Template for .env
```
