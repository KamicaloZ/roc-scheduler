# ROC Workstation Scheduler — Deployment Guide

## What You Have

A single-file HTML scheduler (`roc-scheduler.html`) with:

- **5 operator consoles** bookable in 30-minute increments across a full 24-hour day
- **5 teams** pre-configured with color coding: Wheel Loader, Dozer, Compactor, Articulating Dump Truck, Articulating Water Truck
- **Admin PIN** — only the admin can edit or delete any reservation; team members can only manage their own
- **Conflict detection** — the system blocks double-bookings automatically
- **SharePoint REST API** integration — ready to plug in, no additional code needed
- **CSV export and print** view
- **Keyboard shortcuts** (← → for day navigation, N for new reservation, T for today)
- **Expandable** — add more teams or consoles by editing two arrays at the top of the script

---

## Option 1: Microsoft Teams Tab (Recommended)

This is the simplest path. A Teams Tab is a web page pinned inside a Teams channel — everyone on the team sees the same live scheduler when they open the tab.

### Steps

1. **Host the file** on a web server your org controls. Good options:
   - SharePoint Document Library (free, already in your tenant)
   - Azure Static Web Apps (free tier, ~5 min setup)
   - Any IIS/Apache server behind your firewall

2. **Add as a Teams Tab**:
   - Open the channel where you want the scheduler
   - Click **+** next to the tab bar → choose **Website**
   - Paste the URL to your hosted file
   - Name it "ROC Scheduler" → Save

3. **Pin it** so it stays visible at the top of the channel.

> **Important for multi-user use**: a plain hosted file uses each user's browser storage independently. To share reservations across all users, connect SharePoint as the backend (see Option 2).

---

## Option 2: SharePoint List as Shared Backend

This gives you a true shared database — every team member sees the same reservations in real time.

### Step 1 — Create the SharePoint List

In your SharePoint site, go to **Site contents → New → List → Blank list** and name it `ROCSchedule`.

Add these columns (exact names matter):

| Column Name     | Type                    |
|-----------------|-------------------------|
| Team            | Single line of text     |
| Workstation     | Number                  |
| ResDate         | Single line of text     |
| StartSlot       | Number                  |
| EndSlot         | Number                  |
| Notes           | Multiple lines of text  |
| CreatedByTeam   | Single line of text     |

### Step 2 — Update the config in the HTML file

Open `roc-scheduler.html` in a text editor and find this block near the top of the `<script>`:

```javascript
const CONFIG = {
  adminPin: '4321',           // ← Change this!
  storageMode: 'local',       // ← Change to: 'sharepoint'
  sharePointSiteUrl: 'https://YOURTENANT.sharepoint.com/sites/YOURSITE',
  sharePointListName: 'ROCSchedule',
};
```

Change `storageMode` to `'sharepoint'` and fill in your site URL.

### Step 3 — Embed in SharePoint or Teams

- **SharePoint page**: Add an **Embed** web part to a modern page and paste the file URL
- **Teams Tab**: Follow Option 1 steps above, pointing to the SharePoint-hosted file

### Permissions

SharePoint handles authentication automatically — users are identified by their Microsoft 365 login. The `CreatedByTeam` field tracks which team made each booking. The admin PIN controls the in-app admin override.

---

## Option 3: Teams Bot (Advanced)

A Teams bot lets users type commands in a chat to make reservations, e.g.:
- `@ROCBot reserve Console 2 for Dozer 14:00–16:30 today`
- `@ROCBot show schedule`

This requires:
1. **Azure Bot Service** registration (free tier available)
2. **Azure App Service** or Azure Functions to host the bot logic (~$5–15/month)
3. **Bot Framework SDK** (Node.js or Python)
4. A SharePoint List (as above) as the shared data store

**Recommended path**: Start with the Teams Tab (Option 1 + 2) now — it's fully functional and zero additional cost. The bot can be layered on top later using the same SharePoint List as the data source, so nothing is wasted.

---

## Changing the Admin PIN

Find this line in `roc-scheduler.html` and change `'4321'` to your own PIN:

```javascript
adminPin: '4321',
```

Keep this file secure — anyone who can read the HTML source can see the PIN. For production, move the PIN check to a server-side endpoint.

---

## Adding More Teams

Find the `TEAMS` array in the script and add an entry:

```javascript
const TEAMS = [
  { id: 'wheel-loader',  name: 'Wheel Loader',             color: '#22c55e' },
  // ... existing teams ...
  { id: 'grader',        name: 'Motor Grader',             color: '#ec4899' },  // ← new
];
```

Pick any hex color. No other changes needed — the scheduler, legend, and forms update automatically.

---

## Adding More Consoles

Find the `WORKSTATIONS` array:

```javascript
const WORKSTATIONS = [
  { id: 1, name: 'Console 1' },
  // ...
  { id: 6, name: 'Console 6' },  // ← new
];
```

---

## Extending to Field Machine Scheduling

The architecture is identical to physical machine scheduling. When you're ready:

1. Replace `WORKSTATIONS` with your machine fleet (e.g. `{ id: 'WL-001', name: 'Wheel Loader #1' }`)
2. Replace `TEAMS` with operator crews or shift groups
3. Add a `location` or `GPS zone` field to the reservation model for field-site tracking
4. The conflict detection, SharePoint backend, and Teams tab integration all carry over unchanged

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `←` / `→` | Previous / next day |
| `T` | Jump to today |
| `N` | Open new reservation dialog |

---

## Support

The scheduler is fully self-contained — no external dependencies, no CDN calls, no frameworks. Any web developer familiar with HTML/JavaScript can extend it. The SharePoint integration uses only standard Microsoft Graph-compatible REST APIs.
