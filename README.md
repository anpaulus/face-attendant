# 👁 Face Attendance System — Google Apps Script

A browser-based face recognition attendance system that runs entirely in Google Apps Script with Google Sheets as the database.

---

## 📁 Files

| File | Purpose |
|------|---------|
| `Code.gs` | Server-side GAS: Sheet management, attendance logic, employee CRUD |
| `Index.html` | Full frontend: Camera, face recognition UI, records table |

---

## 🚀 Setup (5 minutes)

### Step 1 — Create Google Apps Script Project

1. Go to [script.google.com](https://script.google.com)
2. Click **New Project**
3. Rename it to `Face Attendance System`

### Step 2 — Add the Files

**Code.gs** (auto-created):
- Delete the default `myFunction()` code
- Paste the entire contents of `Code.gs`

**Index.html** (new file):
- Click the **+** next to Files → **HTML**
- Name it exactly `Index` (no extension)
- Paste the entire contents of `Index.html`

### Step 3 — Link to Google Sheets

**Option A — Use Active Spreadsheet** (recommended):
1. Open [sheets.google.com](https://sheets.google.com) → create a new sheet
2. Click **Extensions → Apps Script**
3. This auto-links Code.gs to that sheet — the `SHEET_ID` line uses `getActiveSpreadsheet()` automatically

**Option B — Standalone Script**:
- Replace `SpreadsheetApp.getActiveSpreadsheet().getId()` in `Code.gs` line 7 with `'YOUR_SHEET_ID'`

### Step 4 — Deploy as Web App

1. Click **Deploy → New Deployment**
2. Select type: **Web App**
3. Settings:
   - Description: `Face Attendance v1`
   - Execute as: **Me**
   - Who has access: **Anyone** (or restrict to your org)
4. Click **Deploy** → Authorize permissions
5. Copy the **Web App URL**

### Step 5 — Use It

Open the Web App URL in any modern browser with a webcam.

---

## 🗂 Google Sheets Structure

The system auto-creates 3 sheets:

### Employees Sheet
| Column | Description |
|--------|-------------|
| ID | Unique employee ID (e.g. EMP-1234567890) |
| Name | Full name |
| Department | Department name |
| Descriptor | JSON face embedding array |
| Photo | Base64 thumbnail (for display) |
| RegisteredAt | ISO timestamp |

### Attendance Sheet
| Column | Description |
|--------|-------------|
| ID | Unique attendance record ID |
| EmployeeID | Reference to Employees.ID |
| Name | Employee name (denormalized) |
| Department | Department |
| Date | YYYY-MM-DD |
| TimeIn | HH:mm:ss |
| TimeOut | HH:mm:ss (filled on second scan) |
| Status | "On Time" or "Late" |

### Settings Sheet
Reserved for future configuration (e.g. work hours, late cutoff time).

---

## ✨ Features

- **Real-time face detection** using face-api.js (TinyFaceDetector)
- **Auto check-in/check-out**: First scan = Check In, second scan same day = Check Out
- **On Time / Late** status based on 9:00 AM cutoff
- **10-second cooldown** per person to prevent duplicate records
- **Employee management**: Register, view, delete employees
- **Attendance records**: Filter by date, view all records
- **Stats dashboard**: Total, Present, Late, Absent counts
- **Direct link** to your Google Sheet from the app

---

## ⚙️ Configuration

In `Index.html`, adjust these constants near the top of the `<script>` section:

```javascript
const MATCH_THRESHOLD  = 0.5;   // Lower = stricter (0.4–0.6 recommended)
const DETECTION_INTERVAL = 800; // ms between face scans
const COOLDOWN_MS = 10000;      // 10s cooldown per recognized person
```

In `Code.gs`, adjust the late cutoff:

```javascript
function getAttendanceStatus(timeStr) {
  const cutoff = 9 * 60; // Change to e.g. 8 * 60 + 30 for 8:30 AM
  ...
}
```

---

## 🔒 Permissions Required

- **Spreadsheets** (read/write) — store employee & attendance data
- **Script properties** — none used (data in Sheets)

Camera access is requested by the browser directly (not a GAS permission).

---

## 📝 Tips for Best Recognition

1. **Register 5+ face captures** per employee (different angles, lighting)
2. **Good lighting** is critical — avoid backlighting
3. **Consistent camera position** helps
4. Lower `MATCH_THRESHOLD` to `0.4` for stricter matching
5. Re-register if recognition is inconsistent

---

## 🛠 Troubleshooting

| Issue | Solution |
|-------|---------|
| "Failed to load models" | Check internet connection; models load from CDN |
| Camera not working | Allow camera permission in browser; use HTTPS |
| Low recognition accuracy | Register more face captures; improve lighting |
| "No face detected" | Ensure face is centered and well-lit |
| Deploy error | Re-authorize under Deploy settings |

---

## 📦 Tech Stack

- **Google Apps Script** — backend & hosting
- **Google Sheets** — database
- **face-api.js** — face detection & recognition (runs in browser)
- **TinyFaceDetector** — lightweight, fast model
- **FaceRecognitionNet** — 128-dimension face embedding
