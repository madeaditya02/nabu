# Nabu Product Requirements Document

**Product:** Nabu  
**Document type:** Product Requirements Document (PRD)  
**Release:** v1.0.0 only  
**UI language:** English  
**Currency:** Indonesian Rupiah (IDR) only  
**Status:** Agreed scope for v1.0.0

This document describes only the v1.0.0 release. Features, versions, and plans outside the agreed v1.0.0 list are out of scope.

---

## Table of contents

1. [Summary & Problem](#1-summary--problem)
2. [Goals & Non-goals](#2-goals--non-goals)
3. [Persona](#3-persona)
4. [User stories](#4-user-stories)
5. [Functional requirements](#5-functional-requirements)
6. [Non-functional requirements](#6-non-functional-requirements)
7. [Architecture & Stack summary](#7-architecture--stack-summary)
8. [Zero-cost constraints](#8-zero-cost-constraints)
9. [Risks & Mitigations](#9-risks--mitigations)
10. [Release plan](#10-release-plan)
11. [Open questions](#11-open-questions)

---

## 1. Summary & Problem

### 1.1 Summary

Nabu is a web-based personal finance tracker. A signed-in user records money movement by typing a free-text sentence or by submitting a receipt photo, a photo taken with a phone camera, or a PDF / e-receipt. The system extracts one or more transactions, shows them on a confirmation screen, and saves them only after the user reviews and, if needed, corrects each item.

Nabu keeps a single balance in IDR, uses a fixed set of built-in categories, and presents monthly dashboard figures, a transaction table, and account settings. The product is designed to run at zero cost on free-tier services.

### 1.2 Problem

Manual bookkeeping is tedious. People start recording expenses, then stop because each entry takes too many steps.

AI-assisted trackers can reduce that effort, but they are often slow, paid, or blocked by usage limits. Users then face a choice between a fast paid tool and a free tool that is too slow or too limited to keep using.

Nabu addresses this by making capture as short as writing a sentence or photographing a receipt, returning a result quickly, and always letting the user correct the result before it is saved, at no cost to the user.

### 1.3 Product principles for v1.0.0

- Capture first: text or a receipt is enough to start a record.
- Confirm before save: AI output is never written to the ledger until the user confirms it.
- Correctable results: every extracted item can be edited or removed before save.
- Single ledger: one balance, IDR only, built-in categories only.
- Zero cost: the product must stay within free-tier limits of the chosen services.
- Backend owns business logic: the Next.js app is presentation only; Express owns all business rules.

---

## 2. Goals & Non-goals

### 2.1 Goals

| ID | Goal |
| --- | --- |
| G1 | Let a verified user record one or more transactions from free text in a single submission. |
| G2 | Let a verified user record transactions from one receipt image, a phone-camera photo, or one PDF / e-receipt. |
| G3 | Always show AI results on a confirmation screen where each item can be edited or deleted before save. |
| G4 | Keep capture fast enough that daily logging stays practical. |
| G5 | Give the user a monthly view of balance, income, expense, daily spending limit, category spend, and a four-week income-versus-expense chart. |
| G6 | Let the user search, filter, sort, paginate, add, edit, and delete transactions, including bulk delete. |
| G7 | Protect accounts with email-and-password auth, mandatory email verification, password reset, hashed passwords, database sessions, and per-user data isolation. |
| G8 | Enforce a backend quota of 50 AI inputs per user per calendar day. |
| G9 | Ship v1.0.0 on free tiers only, with no paid plan required for the agreed scope. |
| G10 | Document a stable API contract and keep all business logic in the Express backend. |

### 2.2 Non-goals

The following are out of scope for v1.0.0:

- Multi-currency
- Multiple wallets
- Custom categories
- LLM Q&A over user data
- Dark mode
- Google login
- Storing receipt images
- Any authentication method other than email and password
- Any UI language other than English
- Any dashboard period other than a calendar month
- Displaying remaining AI quota to the user
- Recurring transactions, budgets other than the daily spending limit, bank sync, CSV import/export, shared accounts, notifications, and native mobile apps

---

## 3. Persona

### 3.1 Primary persona: Raka, young Indonesian student / early-career worker

| Field | Description |
| --- | --- |
| Name | Raka Pratama |
| Age | 22 |
| Location | Indonesia |
| Role | University student who also works part-time, or a young worker in the first years of employment |
| Income pattern | Monthly allowance, salary, or irregular transfers and top-ups |
| Spending pattern | Daily food, transport, bills, health, and small entertainment costs |
| Devices | Laptop for longer sessions; phone for capturing receipts on the go |
| Money unit | Thinks and spends in Rupiah; uses informal amounts such as `15rb` and `20rb` |

**Goals**

- Record spending in seconds, without filling a long form every time.
- Photograph a receipt or e-receipt instead of typing every line.
- See whether this month’s spending is under control.
- Keep a simple daily spending limit so “safe to spend” is obvious.

**Frustrations**

- Manual forms feel slow, so logging stops after a few days.
- AI tools that are slow, paid, or rate-limited interrupt the habit.
- Wrong AI guesses are worse than no guess if they cannot be corrected before save.

**Success for Raka**

Raka can type `makan 15rb, bensin 20rb`, review two expense rows, fix a category if needed, and save. Later the same day, Raka can photograph a receipt, confirm the extracted items, and see the updated monthly dashboard.

---

## 4. User stories

### 4.1 Auth

| ID | Story |
| --- | --- |
| US-AUTH-01 | As a guest, I want to register with email and password so that I can create a Nabu account. |
| US-AUTH-02 | As a newly registered user, I want to verify my email before I can use the app so that the account is tied to an inbox I control. |
| US-AUTH-03 | As a verified user, I want to log in with email and password so that I can access my own data. |
| US-AUTH-04 | As a signed-in user, I want to log out so that my session ends on this browser. |
| US-AUTH-05 | As a user who forgot my password, I want a reset link by email so that I can set a new password. |
| US-AUTH-06 | As an unverified user, I want to be blocked from app features until I verify my email. |

### 4.2 Home / Input

| ID | Story |
| --- | --- |
| US-HOME-01 | As a guest, I want to see a landing page with product information and a call to register. |
| US-HOME-02 | As a signed-in verified user, I want two input tabs, Text and Receipt, so that I can choose how to capture transactions. |
| US-HOME-03 | As a signed-in verified user, I want to type a free-text sentence that may contain several transactions so that I can log more than one item at once. |
| US-HOME-04 | As a signed-in verified user, I want to upload one photo, take a photo with my phone camera, or submit a PDF / e-receipt so that I can log spending from a receipt. |
| US-HOME-05 | As a signed-in verified user, I want AI results to appear on a confirmation screen first so that nothing is saved until I approve it. |
| US-HOME-06 | As a signed-in verified user, I want to edit or delete each extracted item before save so that mistakes do not enter my ledger. |
| US-HOME-07 | As a signed-in verified user, I want a clear error if AI fails or my daily AI quota is used up, without seeing remaining quota. |

### 4.3 Dashboard

| ID | Story |
| --- | --- |
| US-DASH-01 | As a signed-in verified user, I want monthly cards for balance, income, and expense, each compared with the previous month. |
| US-DASH-02 | As a signed-in verified user, I want a daily spending limit (safe to spend) that I set myself, editable from the dashboard widget and from Settings. |
| US-DASH-03 | As a signed-in verified user, I want a donut chart of expenses by category for the selected month. |
| US-DASH-04 | As a signed-in verified user, I want a grouped bar chart of income versus expense for four weeks. |

### 4.4 Transactions

| ID | Story |
| --- | --- |
| US-TX-01 | As a signed-in verified user, I want a transaction table with text search. |
| US-TX-02 | As a signed-in verified user, I want to filter by date, type, and category. |
| US-TX-03 | As a signed-in verified user, I want to sort by date and by amount. |
| US-TX-04 | As a signed-in verified user, I want a totals summary that matches the current filtered result. |
| US-TX-05 | As a signed-in verified user, I want numbered pagination and a choice of rows per page. |
| US-TX-06 | As a signed-in verified user, I want to select many rows and delete them together, after a confirmation dialog. |
| US-TX-07 | As a signed-in verified user, I want an Add button that opens a side panel for manual entry without AI. |
| US-TX-08 | As a signed-in verified user, I want the same side panel to edit an existing transaction. |
| US-TX-09 | As a signed-in verified user, I want every delete, single or bulk, to ask for confirmation first. |

### 4.5 Settings

| ID | Story |
| --- | --- |
| US-SET-01 | As a signed-in verified user, I want to edit my profile name and photo. |
| US-SET-02 | As a signed-in verified user, I want to change my password. |
| US-SET-03 | As a signed-in verified user, I want to set my daily spending limit. |
| US-SET-04 | As a signed-in verified user, I want to permanently delete my account after confirming my password. |

---

## 5. Functional requirements

Each requirement has acceptance criteria that can be checked. Criteria use Given / When / Then or a checklist.

Shared rules used by later sections:

- A **verified user** is a registered user whose email has been verified and who has a valid session.
- An **AI input** is one successful submission of the Text tab or the Receipt tab that reaches the backend parse step. One AI input may produce several transactions.
- Transaction fields are: date, type (`income` or `expense`), category, amount, and description.
- Built-in expense categories: `Makan & Minum`, `Transportasi`, `Tagihan`, `Kesehatan`, `Hiburan`, `Lainnya`.
- Built-in income categories: `Gaji`, `Transfer & Top Up`.
- Amounts are stored and displayed in IDR.
- The app uses one balance per user.

### 5.1 Auth & account

#### FR-AUTH-01 Register with email and password

The system shall allow a guest to register with email and password only.

**Acceptance criteria**

- Given a guest on the register page, when they submit a valid unused email and a password that meets the password rules, then an account is created, a verification email is sent, and the user is told to verify the email before using the app.
- Given a guest, when they submit an email that is already registered, then the account is not created and an error is shown.
- Given a guest, when they submit an invalid email or a password that fails validation, then the account is not created and field errors are shown.
- Checklist: registration accepts email and password only. No Google login and no other identity provider is offered.

#### FR-AUTH-02 Mandatory email verification

The system shall require email verification before the user can use the application.

**Acceptance criteria**

- Given a registered user whose email is not verified, when they try to open Home, Dashboard, Transactions, or Settings, then access is denied and they are directed to complete verification.
- Given a valid, unused, unexpired verification token, when the user opens the verification link, then the email is marked verified and the token cannot be used again.
- Given an expired or already used verification token, when the user opens the link, then verification fails and a clear error is shown.
- Given an unverified user, when they request a new verification email, then a new single-use token is issued and the previous unused token is invalidated.

#### FR-AUTH-03 Login

The system shall allow a verified user to log in with email and password.

**Acceptance criteria**

- Given a verified user with the correct email and password, when they log in, then a database session is created, an httpOnly cookie is set, and the user reaches the signed-in Home view.
- Given an unverified user with the correct email and password, when they log in, then no application session for app use is granted and they are told to verify email first.
- Given a wrong password or unknown email, when they log in, then login fails with a generic error that does not reveal whether the email exists.
- Checklist: login uses email and password only.

#### FR-AUTH-04 Logout

The system shall allow a signed-in user to log out.

**Acceptance criteria**

- Given a signed-in user, when they log out, then the server session is invalidated, the session cookie is cleared, and protected pages redirect to login or the landing page.
- Given a logged-out browser, when a protected API is called with the old cookie, then the API returns unauthorized.

#### FR-AUTH-05 Forgot password

The system shall allow a user to reset a password through a single-use email link.

**Acceptance criteria**

- Given a registered email, when the user requests a password reset, then a reset email with a single-use, time-limited link is sent.
- Given an unknown email, when a reset is requested, then the UI shows the same generic confirmation as for a known email, and no account existence is revealed.
- Given a valid unused unexpired reset token, when the user sets a new valid password, then the password is updated, the token is consumed, and existing sessions for that user are invalidated.
- Given an expired or already used reset token, when the user opens the link or submits a new password, then the reset fails and a clear error is shown.

#### FR-AUTH-06 Password rules

The system shall validate passwords on register, reset, and change.

**Acceptance criteria**

- Checklist: password minimum length is 8 characters.
- Checklist: password maximum length is 72 characters, matching bcrypt’s input limit.
- Given a password shorter than 8 or longer than 72 characters, when it is submitted, then the request is rejected with a validation error.

#### FR-AUTH-07 Session protection of app routes

The system shall treat Home (signed-in), Dashboard, Transactions, and Settings as authenticated, verified-user routes.

**Acceptance criteria**

- Given a guest, when they open a protected route, then they are redirected to login or the landing page and no private data is returned.
- Given a verified signed-in user, when they open a protected route, then the page loads their own data only.

### 5.2 Home / Input

#### FR-HOME-01 Guest landing page

Guests shall see only a landing page with product information and a call to register.

**Acceptance criteria**

- Given a guest, when they open the site root, then they see a landing page with product information and a register call to action.
- Given a guest, when they open the site root, then they do not see the Text or Receipt input tabs, dashboard figures, or transaction data.
- Checklist: the landing page UI is in English.

#### FR-HOME-02 Signed-in Home with two input tabs

A verified signed-in user shall see Home with two input tabs: Text and Receipt.

**Acceptance criteria**

- Given a verified signed-in user, when they open Home, then they see the Text tab and the Receipt tab.
- Given a verified signed-in user, when they switch tabs, then the other tab’s input is shown without leaving Home.

#### FR-HOME-03 Text input of free-form sentences

The Text tab shall accept a free-text sentence that may contain several transactions.

**Acceptance criteria**

- Given a verified user on the Text tab, when they submit `makan 15rb, bensin 20rb`, then the backend parse step is invoked and the confirmation screen lists the extracted items.
- Given a verified user, when they submit empty or whitespace-only text, then the request is rejected and no AI call is made.
- Given a verified user, when they submit text longer than the documented maximum length, then the request is rejected with a validation error and no AI call is made.
- Checklist: one text submission counts as one AI input, even if several transactions are extracted.

#### FR-HOME-04 Receipt input

The Receipt tab shall accept one photo upload, one photo taken with a phone camera, or one PDF / e-receipt.

**Acceptance criteria**

- Given a verified user on the Receipt tab, when they upload one image file of an allowed type, then the file is read in the browser and the extracted text is sent to the backend for parse.
- Given a verified user on a phone, when they capture one photo with the device camera, then the same receipt flow runs.
- Given a verified user, when they submit one PDF / e-receipt, then the PDF is read in the browser with pdf.js and the extracted text is sent to the backend for parse.
- Given a verified user, when they try to submit more than one file in a single receipt input, then the extra files are rejected.
- Given a verified user, when they submit an unsupported file type or a file over the documented size limit, then the input is rejected with an error and no AI call is made.
- Checklist: one receipt submission counts as one AI input.
- Checklist: after the receipt is read, the image or PDF is discarded. Only extracted transaction data may be stored. Receipt files are not stored.

#### FR-HOME-05 Confirmation screen before save

AI results shall always appear on a confirmation screen before any transaction is saved.

**Acceptance criteria**

- Given a successful AI parse, when the response returns, then the user sees a confirmation screen listing every extracted item with date, type, category, amount, and description.
- Given a confirmation screen, when the user has not confirmed save, then no transaction from that parse is written to the database.
- Given a confirmation screen, when the user confirms save, then only the items still present on the screen, with their current edited values, are saved.
- Given a confirmation screen, when the user cancels, then no transaction from that parse is saved.

#### FR-HOME-06 Edit or delete each extracted item

Each confirmation item shall be editable and deletable before save.

**Acceptance criteria**

- Given a confirmation item, when the user changes date, type, category, amount, or description to valid values, then the edited values are what get saved.
- Given a confirmation item, when the user deletes that item, then it is removed from the confirmation list and is not saved.
- Given a confirmation item, when the user sets an invalid amount, a category that does not match the type, or an empty required field, then save is blocked for that item until it is corrected or removed.
- Checklist: category choices are limited to the built-in list for the selected type.

#### FR-HOME-07 Daily AI quota and error messages

The system shall allow 50 AI inputs per user per calendar day. If AI fails or the quota is exhausted, the UI shall show an error message only. Remaining quota shall not be displayed.

**Acceptance criteria**

- Given a user who has already completed 50 AI inputs on the current calendar day, when they submit another Text or Receipt AI input, then the backend rejects the request, no Groq parse is performed, and the UI shows an error message.
- Given a user under the daily quota, when Groq or the parse step fails, then the UI shows an error message and no confirmation save occurs.
- Given any quota or AI failure, when the error is shown, then the UI does not display remaining quota, used quota, or a quota counter.
- Checklist: the 50-per-day limit is enforced in the backend, not only in the frontend.
- Checklist: manual transaction create and edit do not consume AI quota.
- Checklist: calendar day for quota uses the timezone defined in open questions until that question is closed; the chosen timezone is applied consistently in backend enforcement.

#### FR-HOME-08 Receipt images are not stored

The system shall not persist receipt images or PDFs.

**Acceptance criteria**

- Given a completed or failed receipt input, when storage is inspected, then no receipt image or PDF blob is stored in the database or object storage.
- Checklist: only parsed transaction fields may be saved after user confirmation.

### 5.3 Data model (product rules)

#### FR-DATA-01 Transaction fields

Every saved transaction shall have date, type, category, amount, and description.

**Acceptance criteria**

- Checklist: type is only `income` or `expense`.
- Checklist: category must belong to the built-in list for that type.
- Checklist: amount is a positive IDR value.
- Checklist: date is required.
- Checklist: description is required and stored as text.
- Given a create or update with a missing field, an unknown category, a category that does not match the type, or a non-positive amount, when the request is submitted, then the backend rejects it.

#### FR-DATA-02 Single balance and IDR only

The system shall keep one balance per user and use IDR only.

**Acceptance criteria**

- Checklist: the product has no wallet selector and no second balance.
- Checklist: the product has no currency selector. All amounts are IDR.
- Given a user’s saved transactions, when balance is calculated, then balance equals total income minus total expense for that user.

#### FR-DATA-03 Built-in categories only

The system shall offer only the built-in categories.

**Acceptance criteria**

- Checklist: expense categories are exactly `Makan & Minum`, `Transportasi`, `Tagihan`, `Kesehatan`, `Hiburan`, `Lainnya`.
- Checklist: income categories are exactly `Gaji`, `Transfer & Top Up`.
- Checklist: Settings and transaction forms provide no control to create, rename, or delete categories.

#### FR-DATA-04 Per-user data isolation

Each user shall access only their own profile, settings, quota, and transactions.

**Acceptance criteria**

- Given user A and user B, when user A requests, updates, or deletes a transaction, then only user A’s rows are visible or mutable.
- Given user A, when they send another user’s transaction id, then the API returns not found or forbidden and does not change user B’s data.

### 5.4 Dashboard

#### FR-DASH-01 Month period only

The Dashboard shall use a calendar-month period only.

**Acceptance criteria**

- Given a verified user on Dashboard, when the page loads, then figures are scoped to a selected calendar month.
- Checklist: the period control offers months only. Week, year, and custom ranges are not offered.
- Given a selected month, when the user changes the month, then cards, donut, and related monthly figures update to that month.

#### FR-DASH-02 Balance, income, and expense cards with previous-month comparison

The Dashboard shall show cards for balance, income, and expense, each with a comparison to the previous month.

**Acceptance criteria**

- Given a selected month, when Dashboard loads, then the income card shows total income for that month and the change versus the previous month.
- Given a selected month, when Dashboard loads, then the expense card shows total expense for that month and the change versus the previous month.
- Given a selected month, when Dashboard loads, then the balance card shows the user’s balance and a comparison with the previous month, using the same comparison method documented in the API contract.
- Given no transactions in the selected month, when Dashboard loads, then the cards show zero values and an empty-state treatment rather than an error.

#### FR-DASH-03 Daily spending limit (safe to spend)

The user shall set a daily spending limit manually. The Dashboard widget shall show safe-to-spend based on that limit. The limit shall be editable from the widget and from Settings.

**Acceptance criteria**

- Given a user with no daily limit set, when Dashboard loads, then the widget asks the user to set a daily spending limit and does not invent a default spend allowance.
- Given a user who sets a daily limit from the Dashboard widget, when the value is saved, then Settings shows the same value.
- Given a user who sets a daily limit from Settings, when Dashboard is opened, then the widget uses the same value.
- Given a daily limit and today’s expenses, when the widget is shown, then safe to spend equals the daily limit minus today’s expenses, and the formula is documented in the API contract.
- Given an invalid limit (empty, negative, or non-numeric), when the user saves it, then the value is rejected.

#### FR-DASH-04 Donut of expenses by category

The Dashboard shall show a donut chart of expenses by category for the selected month.

**Acceptance criteria**

- Given expense transactions in the selected month, when Dashboard loads, then the donut shows each built-in expense category that has spend, with amounts in IDR.
- Given no expenses in the selected month, when Dashboard loads, then the donut area shows an empty state.
- Checklist: income categories are not included in the expense donut.

#### FR-DASH-05 Grouped bar chart, income versus expense, four weeks

The Dashboard shall show a grouped bar chart of income versus expense for four weeks.

**Acceptance criteria**

- Given a verified user on Dashboard, when the page loads, then a grouped bar chart shows income and expense for four weeks.
- Given weeks with no transactions, when the chart is shown, then those weeks appear as zero rather than being omitted.
- Checklist: the chart uses IDR amounts.
- Checklist: the four-week window definition is documented in the API contract and applied consistently.

### 5.5 Transactions

#### FR-TX-01 Table with text search

The Transactions page shall show a table and a text search.

**Acceptance criteria**

- Given a verified user with transactions, when they open Transactions, then a table lists their transactions with date, type, category, amount, and description.
- Given a search string, when the user searches, then the table shows only that user’s transactions whose searchable text matches the query.
- Given a search with no matches, when results return, then an empty state is shown.

#### FR-TX-02 Filters

The table shall filter by date, type, and category.

**Acceptance criteria**

- Given a date filter, when it is applied, then only transactions in that date range are listed.
- Given a type filter of income or expense, when it is applied, then only that type is listed.
- Given a category filter, when it is applied, then only that category is listed.
- Given combined filters and search, when they are applied together, then the table shows the intersection of all active constraints.

#### FR-TX-03 Sort by column

The table shall sort by date and by amount.

**Acceptance criteria**

- Given the date column sort control, when the user sorts ascending or descending, then rows reorder by date in that direction.
- Given the amount column sort control, when the user sorts ascending or descending, then rows reorder by amount in that direction.
- Checklist: sort works together with the current search and filters.

#### FR-TX-04 Totals for the filtered result

The page shall show a totals summary that matches the current filtered result.

**Acceptance criteria**

- Given an active search or filter, when the table updates, then the summary totals are computed from all matching rows, not only the current page.
- Given no matching rows, when the summary is shown, then totals are zero.

#### FR-TX-05 Numbered pagination and page size

The table shall use numbered pagination and a rows-per-page choice.

**Acceptance criteria**

- Given more rows than the current page size, when the user opens another page number, then that page of the current result set is shown.
- Given a change of rows per page, when the user selects a new size, then the table reloads with that page size and pagination updates.
- Checklist: page size options are documented in the UI and API contract.

#### FR-TX-06 Bulk select and delete

The user shall be able to select many rows and delete them together after confirmation.

**Acceptance criteria**

- Given several selected rows, when the user chooses delete, then a confirmation dialog appears before any row is removed.
- Given the confirmation dialog, when the user confirms, then only the selected rows owned by that user are deleted.
- Given the confirmation dialog, when the user cancels, then no row is deleted.
- Checklist: bulk delete of another user’s ids does not delete those rows.

#### FR-TX-07 Manual add via side panel

An Add button shall open a side panel for manual entry without AI.

**Acceptance criteria**

- Given a verified user on Transactions, when they click Add, then a panel slides in from the side with fields for date, type, category, amount, and description.
- Given valid manual input, when the user saves, then the transaction is stored without calling Groq and without consuming AI quota.
- Given invalid manual input, when the user saves, then the panel stays open and validation errors are shown.

#### FR-TX-08 Edit via the same side panel

The same side panel shall be used to edit a transaction.

**Acceptance criteria**

- Given an existing transaction, when the user opens edit, then the same side panel appears, filled with that transaction’s current values.
- Given valid edits, when the user saves, then the transaction is updated and the table reflects the new values.
- Given a transaction id that does not belong to the user, when edit is attempted, then the update is rejected.

#### FR-TX-09 Delete confirmation

Every delete shall be preceded by a confirmation dialog.

**Acceptance criteria**

- Given a single-row delete, when the user clicks delete, then a confirmation dialog appears and the row is removed only after confirm.
- Given a cancelled confirmation, when the dialog closes, then the transaction remains.
- Checklist: there is no delete path, single or bulk, that skips confirmation.

### 5.6 Settings

#### FR-SET-01 Edit profile name and photo

Settings shall allow the user to edit profile name and photo.

**Acceptance criteria**

- Given a verified user, when they save a valid display name, then the new name is stored and shown in the UI.
- Given a verified user, when they upload a valid profile photo, then the photo is stored and shown.
- Given an invalid name or an unsupported / oversized photo, when they save, then the change is rejected with an error.
- Checklist: profile photo storage is separate from receipt handling. Receipt files are still never stored.

#### FR-SET-02 Change password

Settings shall allow the user to change password.

**Acceptance criteria**

- Given the correct current password and a valid new password, when the user submits the form, then the password hash is updated and the new password works on the next login.
- Given a wrong current password, when the user submits the form, then the password is not changed.
- Given a new password that fails the password rules, when the user submits the form, then the password is not changed.

#### FR-SET-03 Daily spending limit in Settings

Settings shall allow the user to set the daily spending limit.

**Acceptance criteria**

- Given a verified user, when they save a valid daily spending limit in Settings, then Dashboard safe-to-spend uses that value.
- Given an invalid limit, when they save, then the value is rejected.

#### FR-SET-04 Permanent account deletion

Settings shall allow permanent account deletion after password confirmation.

**Acceptance criteria**

- Given a verified user, when they start delete account, then the UI requires the current password and an explicit confirmation.
- Given the correct password and confirmation, when deletion completes, then the user record, sessions, tokens, quota records, and transactions are permanently removed, the session cookie is cleared, and the user cannot log in with that account.
- Given a wrong password, when deletion is submitted, then the account is not deleted.
- Checklist: deletion is permanent. There is no restore path in v1.0.0.

### 5.7 General UI

#### FR-UI-01 English, light mode, desktop-first layout

The UI shall be English only and light mode only. Layout is desktop-first, with a sidebar that becomes a drawer on phones.

**Acceptance criteria**

- Checklist: all user-facing copy is English.
- Checklist: there is no dark-mode toggle and no dark theme.
- Given a desktop viewport, when a signed-in user opens the app, then a sidebar is visible.
- Given a phone viewport, when a signed-in user opens the app, then the sidebar is a drawer that can be opened and closed.

#### FR-UI-02 Empty, loading, error, and 404 states

The app shall provide empty, loading, and error states, and a 404 page.

**Acceptance criteria**

- Given a page that is fetching data, when the request is in flight, then a loading state is shown.
- Given a page with no data, when the request succeeds, then an empty state is shown.
- Given a failed request, when the page cannot load data, then an error state is shown.
- Given an unknown route, when the user opens it, then a 404 page is shown.

---

## 6. Non-functional requirements

### 6.1 Security

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-SEC-01 | Passwords are hashed with bcrypt. | Checklist: stored password values are bcrypt hashes. Plaintext passwords are not stored or logged. |
| NFR-SEC-02 | Sessions are stored in the database and sent as an httpOnly cookie. Auth is built in-house, without an auth library. | Checklist: session records live in PostgreSQL. The session cookie is `HttpOnly`. No third-party auth library is used. |
| NFR-SEC-03 | Email verification and password-reset tokens are single-use and expire. | Given a used or expired token, when it is submitted, then it is rejected. Given a successful use, when the same token is submitted again, then it is rejected. |
| NFR-SEC-04 | Every API endpoint has rate limiting and input validation. | Checklist: each documented `/api` endpoint validates input and applies a rate limit. Invalid input returns a 4xx error. Excess traffic returns a rate-limit error. |
| NFR-SEC-05 | Data is isolated per user. | Given two users, when either user calls list, read, update, or delete APIs, then only that user’s rows are returned or changed. |
| NFR-SEC-06 | Session cookies are suitable for a same-domain web app. | Checklist: cookie flags include `HttpOnly`, `Secure` in production, and an appropriate `SameSite` value documented in the API contract. |

### 6.2 Quota

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-QTA-01 | Each user may perform 50 AI inputs per calendar day. | Given 50 AI inputs already counted for that user on that day, when a 51st AI input is attempted, then the backend rejects it. |
| NFR-QTA-02 | Quota is enforced in the backend. | Given a modified frontend that skips any client check, when a 51st AI input is sent, then the backend still rejects it. |
| NFR-QTA-03 | Remaining quota is not shown. | Checklist: no screen displays remaining, used, or total daily AI quota. |

### 6.3 Performance

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-PERF-01 | Text AI input response time target: p95 ≤ 5 seconds from submit to confirmation screen, measured on the production deployment under normal free-tier load, excluding user think time. | Checklist: a timed sample of text AI inputs on production meets p95 ≤ 5 seconds, or the miss is recorded as a release blocker with cause. |
| NFR-PERF-02 | Receipt AI input response time target: p95 ≤ 12 seconds from file submit to confirmation screen, including in-browser OCR or PDF text extraction and backend parse, under the same conditions. | Checklist: a timed sample of receipt AI inputs meets p95 ≤ 12 seconds, or the miss is recorded as a release blocker with cause. |
| NFR-PERF-03 | Non-AI authenticated reads (dashboard, transaction list) target p95 ≤ 1.5 seconds on production under normal free-tier load. | Checklist: a timed sample of those reads meets the target, or the miss is recorded with cause. |

### 6.4 Browser support

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-BRW-01 | Support current and previous major versions of Chrome, Edge, Firefox, and Safari, on desktop and on Android Chrome / iOS Safari. | Checklist: the v1.0.0 flows in section 5 can be completed on those browsers. |
| NFR-BRW-02 | Receipt camera capture works on a phone browser that exposes camera file capture. | Checklist: on a supported phone browser, the user can take a photo and reach the confirmation screen. |

### 6.5 Architecture principles

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-ARC-01 | The API contract (endpoint list, request, response) is documented and stable. | Checklist: a contract document lists every `/api` endpoint with method, path, auth requirement, request shape, and response shape. Breaking changes are not made without a contract update. |
| NFR-ARC-02 | All business logic lives in the Express backend. The Next.js frontend is presentation only. | Checklist: quota enforcement, auth, validation, balance math, category rules, and persistence are implemented in `api/`. `web/` does not contain a second copy of those rules as the source of truth. |
| NFR-ARC-03 | All Express routes use the `/api` prefix. | Checklist: every backend HTTP route is under `/api`. |

### 6.6 Reliability and operability

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-REL-01 | AI, OCR, email, or database failure returns a controlled error to the user. | Given a dependency failure, when the user performs the related action, then the UI shows an error state or error message and does not save partial AI results without confirmation. |
| NFR-REL-02 | CI runs lint, type check, and test on GitHub Actions. | Checklist: pull requests run lint, type check, and Vitest unit tests. |
| NFR-REL-03 | Each pull request gets a Vercel preview deployment. | Checklist: opening a PR produces a preview URL for that change. |

### 6.7 Privacy

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-PRV-01 | Receipt images and PDFs are not stored. | Checklist: after read, receipt files are discarded. Only confirmed transaction data is stored. |
| NFR-PRV-02 | Account deletion removes the user’s personal data. | Checklist: after confirmed deletion, the user’s profile, sessions, tokens, and transactions are gone. |

---

## 7. Architecture & Stack summary

### 7.1 Repository and deploy

- One repository, two folders:
  - `web/`: Next.js + TypeScript
  - `api/`: Express + TypeScript
- Deployed as one Vercel project using Vercel Services (beta), on one domain.
- All Express routes use the `/api` prefix.
- Vercel rewrites send `/api` traffic to the Express service and other paths to the Next.js service.

### 7.2 Runtime pieces

| Layer | Choice | Role in v1.0.0 |
| --- | --- | --- |
| Frontend | Next.js + TypeScript | UI only: landing, auth screens, Home input, confirmation, Dashboard, Transactions, Settings |
| Backend | Express + TypeScript | Auth, sessions, validation, quota, transactions, dashboard aggregates, settings, email triggers |
| Database | Neon PostgreSQL | Users, sessions, tokens, transactions, daily limits, AI quota counters |
| ORM | Prisma | Schema and queries from the Express backend |
| Receipt OCR | PaddleOCR.js in the browser | Reads one receipt image or camera photo in the client |
| PDF text | pdf.js in the browser | Reads one PDF / e-receipt in the client |
| Parse | Groq, model `gpt-oss-20b` | Backend sends OCR or user text to Groq and receives transaction JSON |
| Email | Gmail SMTP with an app password | Verification and password-reset messages |
| Tests | Vitest | Unit tests |
| CI | GitHub Actions | Lint, type check, test |
| Preview | Vercel | Preview deploy per pull request |

### 7.3 Request flow

**Text input**

1. Verified user submits free text from Home.
2. Frontend sends the text to an Express `/api` endpoint.
3. Backend checks session, verification, validation, rate limit, and daily AI quota.
4. Backend calls Groq `gpt-oss-20b` and maps the result to transaction JSON.
5. Frontend shows the confirmation screen.
6. User edits or deletes items, then confirms.
7. Backend validates and saves the confirmed transactions.

**Receipt input**

1. Verified user submits one image, camera photo, or PDF.
2. Browser runs PaddleOCR.js or pdf.js and obtains text.
3. Receipt file is discarded in the client after read.
4. Frontend sends the extracted text to the backend.
5. The same quota, parse, confirmation, and save flow as text input then runs.

**Manual add / edit**

1. User opens the Transactions side panel.
2. Frontend sends the form to Express.
3. Backend validates and saves. Groq is not called. AI quota is not consumed.

### 7.4 Architecture rules

- API contract is documented: endpoints, requests, and responses.
- Business logic lives only in Express.
- Next.js does not own persistence, quota, or auth decisions.
- Multi-user isolation is enforced in backend queries.
- Auth is implemented in Express with bcrypt and database sessions. No auth library.

### 7.5 Engineering practices for v1.0.0

- GitHub Projects for issues, labels, and milestones
- One branch per issue
- Pull request with `Closes #N`
- Conventional Commits
- GitHub Actions CI: lint, type check, test
- Vercel preview deploy per PR
- Semantic versioning, CHANGELOG, and a release tag
- Unit tests with Vitest

---

## 8. Zero-cost constraints

Nabu v1.0.0 must run without paid plans. Limits below were checked against public vendor pages on 2 January 2027. Vendors can change free tiers. Any figure that could not be confirmed on an official page is marked **TBD – verify**.

### 8.1 Product-enforced limits

| Constraint | Limit | Notes |
| --- | --- | --- |
| AI inputs per user per day | 50 | Enforced by the Nabu backend |
| Receipt files per AI input | 1 | Image, camera photo, or PDF |
| Wallets | 1 | Single balance |
| Currencies | IDR only | |
| Categories | Built-in lists only | |

### 8.2 Groq free tier (`openai/gpt-oss-20b`)

Source: [Groq rate limits](https://console.groq.com/docs/rate-limits). Groq states that the table is a high-level summary and that exact organization limits are on the account Limits page.

| Limit | Published value | Status |
| --- | --- | --- |
| Requests per minute | 10 | Verify on the project’s Groq Limits page before release |
| Requests per day | 100 | Verify on the project’s Groq Limits page before release |
| Tokens per minute | 8,000 | Verify on the project’s Groq Limits page before release |
| Tokens per day | 200,000 | Verify on the project’s Groq Limits page before release |
| Scope | Organization, not per API key | Confirmed on the Groq rate-limit page |
| Shared across Nabu users | Yes | One Groq organization serves all Nabu users |

Implication: the product quota of 50 AI inputs per user per day can exceed Groq’s published 100 requests per day as soon as more than two users are active. See Risks.

### 8.3 Neon Free plan

Source: [Neon plans](https://neon.com/docs/introduction/plans) and [Neon pricing](https://neon.com/pricing).

| Limit | Published value |
| --- | --- |
| Projects | 100 |
| Branches per project | 10 |
| Compute | 100 CU-hours per project per month |
| Postgres storage | 1 GB per project, 20 GB total across projects |
| Public network transfer | 5 GB per project per month |
| Scale to zero | After 5 minutes idle; cannot be disabled on Free |
| Instant restore history | 6 hours, capped at 1 GB of change history |
| Manual snapshots | 1 |

When monthly compute or transfer is exhausted, Neon suspends compute until the next billing period. When storage is full, writes that increase storage fail.

### 8.4 Vercel Hobby plan

Source: [Vercel Hobby plan](https://vercel.com/docs/plans/hobby) and [Vercel limits](https://vercel.com/docs/limits/overview).

| Limit | Published value |
| --- | --- |
| Fast Data Transfer | 100 GB per month |
| Fast Origin Transfer | 10 GB per month |
| CDN requests | 1,000,000 per month |
| Function invocations | 1,000,000 per month |
| Active CPU | 4 CPU-hours per month |
| Provisioned Memory | 360 GB-hours per month |
| Function max duration | 300 seconds |
| Function memory | 2 GB / 1 vCPU |
| Deployments per day | 100 |
| Builds per hour | 100 |
| Runtime logs | 1 hour |
| Projects | 200 |

Hobby usage cannot be topped up. Exceeding a limit pauses the affected feature, in most cases until 30 days have passed.

### 8.5 Vercel Services (beta)

Source: [Vercel Services](https://vercel.com/docs/services).

| Item | Value |
| --- | --- |
| Availability | Beta on all plans, including Hobby |
| Numeric beta quota unique to Services | TBD – verify |
| Routing rule relevant to Nabu | Top-level rewrites choose the service; `/api` traffic must be rewritten to the Express service |

### 8.6 Gmail SMTP with app password

Source: [Gmail sending limits](https://support.google.com/mail/answer/22839?hl=en).

| Limit | Published value | Status |
| --- | --- | --- |
| Messages / recipients per day (consumer Gmail) | 500 | Confirmed on Gmail Help: more than 500 emails sent in a day, or more than 500 recipients in a single email, hits the sending limit |
| SMTP-specific recipients per message | TBD – verify | Not stated on the Gmail Help page above |
| App password requirement | 2-Step Verification on the Google account | TBD – verify against current Google account documentation at setup time |
| SMTP host, port, TLS | TBD – verify | Confirm `smtp.gmail.com` settings at setup time |

### 8.7 GitHub Free (CI)

Source: [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions).

| Limit | Published value |
| --- | --- |
| Standard runners in public repositories | Free |
| Included compute for private repositories on GitHub Free | $12 USD per month |
| Artifact storage on GitHub Free | 500 MB |
| Cache storage | 10 GB per repository |

If the Nabu repository is private, CI must stay within the GitHub Free included compute. Exact minute equivalent: TBD – verify from the billing dashboard, because GitHub now expresses included compute as a dollar amount.

### 8.8 Client-side libraries

| Library | Cost | Limit |
| --- | --- | --- |
| PaddleOCR.js | Runs in the browser | Model download size and device memory: TBD – verify |
| pdf.js | Runs in the browser | Practical PDF size / page limit: TBD – verify |

### 8.9 Zero-cost operating rules

- Do not enable a paid Groq, Neon, Vercel, Google Workspace, or GitHub plan for v1.0.0.
- Keep receipt files out of storage so Neon’s 1 GB cap is used for structured data only.
- Treat Groq’s organization-wide daily request cap as the real shared ceiling, independent of the per-user quota of 50.
- Re-check every vendor limit on the official page at release time. If a published number has changed, update this section before tagging v1.0.0.

---

## 9. Risks & Mitigations

| ID | Risk | Impact | Mitigation |
| --- | --- | --- | --- |
| R1 | Groq free quota is exhausted. The published free cap is organization-wide and shared by all Nabu users. | AI text and receipt parse fail for every user until the Groq window resets. | Enforce the per-user daily quota in the backend. Keep prompts small. Show a generic AI error when Groq returns 429 or another failure. Do not display remaining quota. Re-check Groq limits before release. Document that v1.0.0 capacity is bounded by the shared Groq free tier. |
| R2 | OCR misreads a receipt. | Wrong amount, merchant, or date appears in the draft. | Always show the confirmation screen. Allow edit and delete per item. Never save OCR output without confirmation. Discard the image after read so a bad file is not kept as a source of truth. |
| R3 | pdf.js or a low-quality photo yields empty or messy text. | Parse fails or returns poor drafts. | Reject empty extracted text with an error. Let the user fall back to Text input or manual add. Keep confirmation mandatory. |
| R4 | Groq returns invalid JSON or a category outside the built-in lists. | Confirmation cannot be trusted, or save would break category rules. | Backend validates Groq output against the transaction schema. Invalid parse is an AI failure and shows an error. On confirmation, backend re-validates every field before save. |
| R5 | Vercel Services is still beta. | Routing, local `vercel dev`, or deploy behavior may change or break. | Pin the documented `services` configuration. Test `/api` rewrites on preview deploys. Keep Express routes prefixed with `/api`. Treat a Services regression as a release blocker. |
| R6 | Neon Free compute, storage, or transfer limits are hit. | API and auth fail, or writes fail. | Store no receipt files. Keep the schema small. Use Neon scale-to-zero. Watch Neon usage. If compute is suspended, show a generic error. |
| R7 | Vercel Hobby function, CPU, memory, or deployment limits are hit. | Preview or production deploys pause; API calls fail. | Keep CI and preview deploys within 100 deploys per day. Avoid large server work on the request path beyond Groq parse. Watch Hobby usage. |
| R8 | Gmail SMTP daily sending limit is hit, or app-password mail is blocked. | Users cannot verify email or reset passwords. | Send mail only for verification and reset. Rate-limit those endpoints. Show a generic error if send fails. Re-verify the 500-per-day Gmail cap at release. |
| R9 | Informal Indonesian amounts (`15rb`, `20rb`) are parsed incorrectly. | Wrong IDR amounts on the confirmation screen. | Confirmation is mandatory. Amount is editable. Backend rejects non-positive amounts on save. |
| R10 | Session or token handling bugs leak another user’s data. | Privacy and integrity failure. | Database sessions, httpOnly cookies, per-user query filters, and API tests for cross-user access. |
| R11 | In-browser OCR is slow or too heavy on a low-end phone. | Receipt capture misses the response-time target. | Measure p95 on a phone browser. If OCR fails, show an error and leave Text input and manual add available. |
| R12 | Profile photo storage is unspecified and could consume Neon or Vercel limits. | Storage pressure or an accidental paid add-on. | Resolve the open question before implementation. Do not store receipt images under any photo decision. |

---

## 10. Release plan

This plan covers **v1.0.0 only**.

### 10.1 Milestone

| Field | Value |
| --- | --- |
| Milestone name | v1.0.0 |
| Scope | Every functional requirement in section 5 and every non-functional requirement in section 6 |
| Tracking | GitHub Projects milestone `v1.0.0`, with issues and labels |
| Delivery unit | One branch per issue, one PR per issue, `Closes #N` |
| Versioning | Semantic version `1.0.0`, CHANGELOG entry, git tag `v1.0.0` |

### 10.2 Release criteria

v1.0.0 may be tagged only when all of the following are true:

1. All FR and NFR items in this PRD have passing acceptance checks.
2. Guests see only the landing page. Verified users can register, verify email, log in, log out, and reset a password.
3. Unverified users cannot use Home input, Dashboard, Transactions, or Settings.
4. Text input accepts multi-transaction sentences, including the example `makan 15rb, bensin 20rb`.
5. Receipt input accepts one image upload, one phone-camera photo, and one PDF / e-receipt.
6. Receipt files are discarded after read and are not stored.
7. AI results always open the confirmation screen. Each item can be edited or deleted. Save writes only confirmed items.
8. The backend rejects the 51st AI input of the day for a user. The UI shows an error and does not show remaining quota.
9. AI failure shows an error message.
10. Dashboard month view shows balance, income, expense with previous-month comparison, daily spending limit / safe to spend, category donut, and the four-week income-versus-expense chart.
11. Daily spending limit can be set from the Dashboard widget and from Settings, and both stay in sync.
12. Transactions supports search, date / type / category filters, sort by date and amount, filtered totals, numbered pagination, page-size choice, bulk delete with confirmation, manual add, edit in the same side panel, and single delete with confirmation.
13. Settings supports profile name and photo, password change, daily spending limit, and permanent account deletion after password confirmation.
14. UI is English, light mode only, desktop sidebar, phone drawer, with empty, loading, error, and 404 states.
15. Passwords are bcrypt hashes. Sessions are in the database with an httpOnly cookie. Auth is in-house. Tokens are single-use and expire. API endpoints have rate limiting and validation. Users cannot read or change another user’s data.
16. API contract is documented and matches the deployed `/api` routes.
17. Business logic is in Express. Next.js is presentation only.
18. CI is green: lint, type check, and Vitest.
19. Production deploy on Vercel Services serves `web/` and `api/` on one domain, with Express under `/api`.
20. Vendor free-tier limits in section 8 have been re-checked. Any **TBD – verify** item that blocks a release criterion is resolved or explicitly accepted in the release notes.
21. CHANGELOG contains v1.0.0. Tag `v1.0.0` is created.

### 10.3 Out of this release

Anything listed as a non-goal, and any feature not written in this PRD, is not part of the v1.0.0 milestone.

---

## 11. Open questions

These questions must be closed before or during v1.0.0 implementation. They do not add scope beyond this PRD.

| ID | Question | Why it matters |
| --- | --- | --- |
| Q1 | Which timezone defines “calendar day” for the 50 AI-input quota and “today” for safe to spend? | Quota reset and daily spend must use one clock. |
| Q2 | What is the exact four-week window on the Dashboard chart: last four ISO weeks, last 28 days grouped by week, or four weeks inside the selected month? | The chart requirement says four weeks; the Dashboard period is a month. |
| Q3 | How is previous-month comparison calculated for the balance card: month-end balance versus previous month-end, or another documented formula? | The card must show a comparison, and the formula must be stable. |
| Q4 | What are the maximum text length, receipt file size, PDF page count, and allowed image MIME types? | Needed for validation and free-tier safety. |
| Q5 | What are the session lifetime, verification-token lifetime, and reset-token lifetime? | Tokens must expire; durations are not yet specified. |
| Q6 | Where is the profile photo stored, given that receipt images must not be stored and Neon Free has a 1 GB cap? | Profile photo is in scope; the storage location is not. |
| Q7 | What numbered page-size options does the Transactions table offer? | Pagination must include a rows-per-page choice. |
| Q8 | Which fields does transaction text search cover: description only, or also category and amount? | Search behavior must be testable. |
| Q9 | If Groq parse succeeds but the user cancels confirmation, does that attempt still count toward the 50 daily AI inputs? | Quota accounting must be defined. |
| Q10 | If the user submits a receipt and in-browser OCR fails before any backend call, does that count as an AI input? | Quota accounting must be defined. |
| Q11 | What exact English error copy is shown for AI failure and for quota exhaustion? | The UI must show an error and must not show remaining quota. |
| Q12 | What are the current Groq organization limits on the project’s Limits page, and do they still match the published 10 RPM / 100 RPD / 8K TPM / 200K TPD figures? | Free-tier numbers must be verified, not assumed. |
| Q13 | What Gmail SMTP host, port, TLS mode, and app-password rules apply to the sending account at setup time? | Email verification and reset depend on this. |
| Q14 | Will the GitHub repository be public or private, and does GitHub Free compute cover the planned CI load? | CI must stay at zero cost. |
| Q15 | What Vercel Services beta limits, if any, apply beyond the Hobby plan table? | Services is required for the one-project deploy. |
| Q16 | What cookie `SameSite` value and session cookie name will the API contract freeze? | Needed for a stable auth contract on one domain. |

---

*End of PRD for Nabu v1.0.0.*
