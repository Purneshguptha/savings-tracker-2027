# 2027 Flexible Savings Tracker (₹1 – ₹365)

An interactive web app to track the 2027 **₹1 to ₹365** savings challenge (**₹66,795** total goal) using the flexible method — pick any amount on any day and cross it off as you save.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Purneshguptha/savings-tracker-2027)

## Features

- **Live Cutoff Number Display:** Tracks your next **Low Cutoff** (`₹1` upward), **High Cutoff** (`₹365` downward), an editable **Split Cutoff** (`₹183` default), and a visual `₹1–₹365` coverage bar.
- **Smart Cross-Off Amount Bar:**
  - Enter an available number (`₹1–₹365`) to cross it off immediately with today's date.
  - Enter a number that's **already crossed off** to get exact-sum 2-number combos and the closest unpaid numbers.
  - Enter an amount **over `₹365`** to auto-split across unpaid numbers (Highest-first or Lowest-first).
- **Clean 1–365 Board:** Tap any unpaid number to open with today's date auto-filled; mark paid to cross it off with a green strikethrough and date paid underneath.
- **Daily Reminder (default 11:00 AM):** In-app reminder banner plus optional browser notifications while open.
- **Payment Log & Monthly Summary:** Full history table, running totals, monthly bar chart vs. the ~`₹5,566/mo` flat pace.
- **Backup & Export:** Automatic `localStorage` persistence, Undo support, CSV export, and JSON backup/restore.
- **Light & Dark Mode:** Follows your system theme with a header toggle.
