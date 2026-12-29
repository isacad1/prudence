# Prudence — Personal and Home Finance

A private web app for running a household's money: daily spending, bills on the 15th and 30th cutoffs, loans and their payoff timeline, salary with payroll deductions, money owed to you, and shared utilities.

Every entry is written as a row in a **Prudence** Google Sheet in your own Google Drive. The app has no server or database of its own; your data goes straight between your browser and Google.

Live site: https://isacad1.github.io/prudence/

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `config.js` | Your Google OAuth client ID |
| `sw.js` | Lets the app open offline |
| `manifest.webmanifest`, `icon*.png`, `icon.svg` | Add-to-home-screen name and icons |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Setup

1. Create a Google Cloud project, enable the **Google Sheets API** and **Google Drive API**, set up the OAuth consent screen (External, add yourself as a test user) and create an **OAuth client ID** of type *Web application* with:
   - Authorized JavaScript origin: `https://isacad1.github.io`
   - Authorized redirect URI: `https://isacad1.github.io/prudence/`
2. Paste the client ID into `config.js`.
3. Upload these files to the `prudence` repository and turn on GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).
4. Open the site and sign in with Google. Prudence creates the **Prudence** spreadsheet on first sign-in.

## Permissions

Prudence asks only for `drive.file`: it can see and edit files it created itself, nothing else in your Drive.

## Overview

Overview is all time: net worth today, total income, total spent and what you've kept since your first entry; income by month (salary and other income side by side, with the month's total over each pair); income vs spending; debt over time; a treemap of where your money went; your goals; and balances.

## Salary and payslip

On the Salary tab, **Your payslip** holds your pay structure: position, grade and step, each earning per payday (basic pay, PERA, rice allowance, medical…), the regular deductions (GSIS, Pag-IBIG, PhilHealth, withholding tax, plus any regular coop or HMO), your employer's monthly share, yearly bonuses with the month they usually arrive, and notes such as leave credits. It also sets your two paydays (for example the 10th and 25th); bill and loan cutoffs follow them across the app. **Log payday** fills in every line from the payslip, shows whether the take-home matches it, and has fields for one-offs like tardiness or a coop loan. Bonuses can be logged in one tap, and bonuses due before a debt-free date are shown in the goal plan.

## Receipts

Bill payments, utility months and work expenses can have receipts attached (photos, screenshots or PDFs). Photos are shrunk before upload. Files are saved in a **Prudence Receipts** folder in your Google Drive and linked from the sheet.

## Goals and coach

On the **Goals** tab, set a goal: debt-free by a date, or save an amount by a date. Prudence works out your usual month from the last 3 full months (take-home, bills, scheduled loan payments, daily spending), tells you whether the date is reachable, how much extra to pay each month and cutoff, which debt to attack first (smallest balance), and your daily and weekly spending budget. A chart compares your debt with the path to your goal.

The **Coach** gives a weekly and a monthly rundown of your daily spending: a verdict (Disciplined, On track, Overspent or Reckless) against your goal's budget, what your habits show (category spikes against your own usual, small-purchase leaks, weekend and payday splurges, spending on credit, big one-off buys, no-spend days), and a short to-do list for the next week or the rest of the month, including when you've earned a treat. All of it is computed in your browser from what you've logged.

## Daily spending charts

The Daily tab shows **Spending by day**, a bar chart of the week (use ‹ › for earlier weeks) compared with the same days the week before, and **Where it went**, a treemap of the month's daily spending by category. Tap a box to filter your spending log to that category. Bills and loan payments aren't included.

## Owed to me

Each person has a full **History**: their starting balance, every amount lent and paid back, and the running balance after each one. Tap an entry to fix or delete it, and save the history as an image or PDF statement to send them. When you record **Lent** or **Paid back**, choose the account the money left or arrived in (for example GCash) and that account's balance updates. Lending and repayments aren't counted as spending or income.

## Reimbursements

Track work expenses until your employer pays you back: meeting meals (with a per-person cap, ₱150 by default), subscriptions, Grab rides and more. Toggle **Claimed** per item. If a meal goes over the cap and isn't covered, the excess is split equally among everyone who ate and each staff member's share is added to **Owed to me**.

## Housemate billing

On the House tab, **Housemate billing** shows each housemate's share of the month's rent, electricity, water and internet. Each month can have the electricity rate per kWh from the bill (up to 4 decimals); without it, Prudence uses bill ÷ kWh. Set each person's rent split under Housemates & splits (for example 1/2); the month's rent carries over from the previous month when you log a new one. Tap a name to see the computation (for example ₱2,262.63 ÷ 3 = ₱754.21), copy a ready-to-send message, save the statement as an image or PDF to send (on a phone this opens the share sheet for Messenger, Viber or Photos), and mark it paid. Marking paid asks which account the money went into, so that account's balance goes up. A housemate's payment isn't counted as income: it's money back on bills you paid, so it comes off your spending for those bills. Shares marked paid in older versions without an account are listed so you can add them. Splits accept fractions like 1/3, so shares match an exact three-way split.

## Loans and credit cards

When you add a loan, choose the account the money went into and enter the amount you actually received. If fees were taken out, Prudence records the smaller amount in the account and keeps the full loan as your debt. "Paid straight to a seller" records the loan without an account. Editing or deleting the loan updates its account entry too.

On the Accounts tab each account is a tile. For a credit card or credit line, enter its **credit limit** (it's stored as a positive number) to see how much you owe and how much credit is still available.

## House per-day figures

Each electricity and water panel on the House tab shows the average daily cost and average daily use. Each month's bill is divided by the days in its billing period (for example "Sep 16 – Oct 15" is 30 days), or by the calendar month if no period is entered.

## Charts and breakdowns

Tap or click any bar, point, box or chart on the Overview, Daily, Income, House and Accounts tabs to see the numbers behind it: the totals by category or month, and each entry. On the Daily tab, "Show in spending log" takes you to that category's entries.

## Income and categories

The Salary tab is now the **Income** tab. Income types are Salary, 13th month & bonus, Reimbursement, Side income, Cashback, Savings interest and Other income. Subscriptions is an expense category, next to Entertainment.

## Account registers

Tap any account on the Accounts tab (bank, e-wallet, card, savings or investment) to see every transaction in and out of it, newest first, with the running balance after each one. Switch between all time and the current month, and tap a line to open it. For savings and investments, statement values appear as their own lines.

## Transfers

Move money between your own accounts with **Transfer money** (Accounts tab, or from Daily). Transfers don't count as spending; an optional fee is recorded as a Bank fees expense. Prudence remembers the fee for each pair of accounts, so a route with a fee fills it in and a free one stays blank. When you log a payday you can also choose **Then move it to**, for example salary from Landbank to MariBank.

## Savings and investment values

For savings and investment accounts (a VUL, MP2, coop equity), use **Update value** on the Accounts tab with the figure from your statement. Prudence keeps the history and shows how much the fund itself gained or lost, separate from money you added or withdrew. A withdrawal can be sent to one of your accounts so its balance goes up too.

For insurance with an investment fund (a VUL), tap **Track premiums** on that account. Set the monthly premium and the date of your first one, then **Fill in past premiums** to add every month since then in one go. Past premiums aren't taken from any account, so your balances stay right. New premiums can be paid from an account (recorded as an Insurance expense), or link the plan to the bill you already pay on the Bills tab so each payment counts automatically. A chart compares total premiums paid with the fund's value over time.

## The spreadsheet

One tab per area: Transactions, Bills, Loans, Accounts, Owed to me, Owed history, Utilities, Reimbursements, Account values, Premiums, Settings, plus a Read me tab. Older sheets are upgraded automatically: missing tabs and columns are added at the end, and existing rows are left alone. Read, filter and chart freely; don't rename tabs or headings, and make edits in the app so the two stay in step. Download for Excel any time with File → Download → Microsoft Excel (.xlsx).
