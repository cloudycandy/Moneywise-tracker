# 💸 MoneyWise: Pocket Money and Savings Tracker

**UpGrad IAIB 2026 · Screening Project**

MoneyWise is a simple, colourful, browser-based money tracker for students. It helps you record pocket money and expenses, see where your money goes, and make steady progress towards a savings goal with a target date.

- **Live app:** `(https://cloudycandy.github.io/Moneywise-tracker/)`
- **Explanation video:** `PASTE YOUR UNLISTED YOUTUBE / DRIVE LINK HERE`
- **Built by:** `DAANYA T R `

> All data in the app is sample or fictional. No real personal details are collected, and nothing ever leaves your browser.

---

## 🎯 The problem

Pocket money disappears quickly, and saving for something important is hard without a clear picture of spending. MoneyWise gives students that picture and tells them exactly how much to save each day.

**Example journey:** Kabir wants to save ₹2,000 for headphones by 31 January. He logs pocket money and expenses like snacks and travel. MoneyWise shows his balance, spending by category and goal progress, and tells him how much to save per day.

## 👥 Who it helps

School and college students who receive pocket money and want to build a saving habit, without needing an account, a bank link or any setup.

---

## ✨ Features

### Six required features

| # | Feature | How MoneyWise does it |
|---|---------|-----------------------|
| F1 | **Add an entry** | Form with date, money in/out, category, amount (₹) and optional note. Rejects blank fields, zero or negative amounts, amounts with more than 2 decimals, impossible dates and future dates. Shows a clear error message. |
| F2 | **Saved history** | All records listed newest first. Saved in the browser's `localStorage`, so they remain after refresh or reopening the browser. No login or server. |
| F3 | **Edit and delete** | Every record has Edit and Delete (with a two-tap "Sure?" confirmation). Totals, chart, progress and alerts update instantly. |
| F4 | **Filter and search** | Filter by category and date range, and search notes by text. Shows "Showing X of Y entries". |
| F5 | **Goal and dashboard** | Set a goal name, target amount and target date. Dashboard shows total received, total spent, current balance, a spending-by-category donut chart and a goal progress bar. |
| F6 | **Smart alerts** | Alerts recalculate whenever data changes (see below). |

### Smart alerts

- **Daily saving amount (date based):** "Save ₹55 a day to reach your goal in 20 days." It is calculated from the amount still needed (`target − balance`) divided by the days remaining until the target date. It also handles a reached goal, a goal date of today and a goal date in the past.
- **Category share:** "Food and snacks is 45% of your spending." It is calculated from the user's recorded expenses.
- **Weekly comparison:** spending in the last 7 days (today plus the 6 days before) compared with the 7 days before that.
- **Inactivity warning (date based):** warns when no entry has been logged for 3 or more days.
- **Budget and balance warnings:** monthly budget usage, and a warning if spending exceeds money received.

### 🌟 Bonus features

- **Monthly spending budget** with a progress bar that turns red when exceeded.
- **No-spend streak:** counts days since the last expense.
- **Milestone badges:** first entry, 7 entries, 3-day no-spend streak, 25% / 50% / 75% of goal, and goal reached.
- **Money coach tips:** rule-based suggestions from the user's own data, for example how much cutting 20% of the biggest spending category would free up for the goal. This is simple logic in the app, not an AI model.

### 📋 Monthly summary sheet (month-end report)

- **Month picker** with a one-page summary: received, spent, net saved, savings rate, average spend per day, no-spend days, entry count and biggest expense.
- **Month grade (A to D)** from the savings rate, and a **money personality** label (for example Snack Lover, Explorer, Super Saver) based on spending habits.
- **Spending calendar heatmap:** purple days show spending (darker means more), green days are no-spend days.
- **Insights:** top category, biggest single expense, comparison with the previous month, budget usage.
- **Month-end alert** in the Smart alerts card during the last 3 days of each month.
- **Print / Save as PDF** and **Download CSV** for the selected month (these work on the hosted site or the downloaded file).

### Design and usability

- Vibrant gradient theme with automatic light and dark mode.
- Mobile-first responsive layout, tested for small phone screens, with large tap targets.
- **Load sample data** fills the app with 12 demo entries and a demo goal. Clicking it again replaces the sample set instead of adding duplicates. **Remove sample entries** deletes only the demo entries, and **Delete all data** clears everything.
- Accessible labels, progress bar roles and live error messages.

---

## 🖼️ Screenshots

Add your screenshots to a `screenshots/` folder and update the file names below.

| Dashboard (laptop) | Dashboard (phone) |
|---|---|
| ![Dashboard laptop](screenshots/dashboard-laptop.png) | ![Dashboard phone](screenshots/dashboard-phone.png) |

| Add / edit entry | History and filters |
|---|---|
| ![Add entry](screenshots/add-entry.png) | ![History](screenshots/history.png) |

---

## 🚀 How to run

No installation, build step or backend is needed.

1. Download or clone this repository.
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).
3. Click **Load sample data** to explore.

To host it free, upload the repo to GitHub Pages (Settings → Pages → deploy from the `main` branch).

> **Note:** If your main file is named `moneywise.html`, rename it to `index.html` so hosting services open it automatically.

---

## 🛠️ How it was built

- **Single file app:** one `index.html` containing HTML, CSS and JavaScript.
- **Storage:** browser `localStorage` under the key `moneywise.v1`. It holds the entries, the goal and the monthly budget.
- **Chart:** a donut chart drawn with plain SVG circles. No chart library.
- **Dates:** handled in local time with strict `YYYY-MM-DD` parsing, so invalid dates like 31 February are rejected.
- **Safety:** user notes are HTML-escaped before display. There are no secrets, API keys or external requests in the code.

### Challenge solved

Calculating "days remaining" reliably. Subtracting dates directly can be off by one around midnight and daylight saving changes, so the app parses dates as local calendar days and rounds the day difference.

---

## 🧰 Tools, libraries and AI used

| Type | Name | Use |
|------|------|-----|
| AI assistant | **Claude (Anthropic)** | Helped design and write the app code and this README |
| Languages | HTML5, CSS3, vanilla JavaScript | The whole app |
| Browser APIs | `localStorage`, SVG | Saving data and drawing the chart |
| Libraries / frameworks | **None** | No third-party libraries, no external fonts or CDNs |
| Hosting | `ADD YOURS: e.g. GitHub Pages / Netlify` | Live link |
| Other tools | `ADD YOURS: e.g. VS Code, screen recorder, editor for video` | |

---

## ✅ Testing checklist

- [ ] Add money-in and money-out entries; invalid inputs show errors
- [ ] Refresh and reopen the browser: data is still there
- [ ] Edit an entry: totals, chart, goal progress and alerts update
- [ ] Delete an entry: everything updates
- [ ] Filter by category, date range and search text
- [ ] Set a goal: the daily saving alert appears and changes with data
- [ ] Works on a small phone screen and in an incognito window with no login

## ⚠️ Known limitations

- Data is stored per browser and device. Clearing site data or switching browsers starts fresh.
- The app is built for rupees (₹) only.

## 🔮 What I would add next

- Export and import data as CSV
- Recurring pocket money entries
- Shareable goal cards and weekly summary reports
- A real AI money coach that suggests next steps from the user's own data

---

## 🔒 Privacy

MoneyWise runs entirely in your browser. There is no account, no server and no tracking. Use sample or fictional data only.

## 📄 Licence

Created for the UpGrad IAIB 2026 screening round.
