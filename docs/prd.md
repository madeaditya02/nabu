# Nabu Product Requirements Document

**Product:** Nabu  
**Document type:** Product Requirements Document (PRD)  
**Release:** v1.0.0 only  
**UI language:** English, with the eight built-in category names kept in Indonesian  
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

Nabu is a web-based personal finance tracker. After registration, email verification, and a one-time initial balance setup, a signed-in user records money movement by typing a free-text sentence or by submitting a receipt photo, a photo taken with a phone camera, or a PDF / e-receipt. The system extracts one or more transactions, shows them on a confirmation screen, and saves them only after the user reviews and, if needed, corrects each item.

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
- One-time starting point: initial balance is set once after verification, cannot be changed, and is not a transaction.
- Zero cost: the product must stay within free-tier limits of the chosen services.
- Backend owns business logic: the Next.js app is presentation only; Express owns all business rules.

---

## 2. Goals & Non-goals

### 2.1 Goals

| ID | Goal |
| --- | --- |
| G1 | Let an onboarded user record one or more transactions from free text in a single submission. |
| G2 | Let an onboarded user record transactions from one receipt image, a phone-camera photo, or one PDF / e-receipt. |
| G3 | Always show AI results on a confirmation screen where each item can be edited or deleted before save. |
| G4 | Keep capture fast enough that daily logging stays practical. |
| G5 | Give the user a monthly view of cumulative balance, income, expense, daily spending limit, category spend, and weekly income versus expense in the selected month. |
| G6 | Let the user search, filter, sort, paginate, add, edit, and delete transactions, including bulk delete. |
| G7 | Protect accounts with email-and-password auth, mandatory email verification, password reset, hashed passwords, database sessions, and per-user data isolation. |
| G8 | Enforce a backend quota of 50 AI inputs per user per calendar day in GMT+8, including under parallel requests. |
| G9 | Ship v1.0.0 on free tiers only, with no paid plan required for the agreed scope. |
| G10 | Document a stable API contract and keep all business logic in the Express backend. |
| G11 | Require a one-time initial balance after email verification, before the user can use app pages. |

### 2.2 Non-goals

The following are out of scope for v1.0.0:

- Multi-currency
- Multiple wallets
- Custom categories
- LLM Q&A over user data
- Dark mode
- Google login
- Storing receipt images
- Profile photo upload
- Any authentication method other than email and password
- Any UI language other than English, except the eight built-in category names, which stay in Indonesian
- Any dashboard period other than a calendar month
- Displaying remaining AI quota to the user
- Changing the initial balance after setup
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
- Start from the cash already on hand, without turning that starting amount into a fake income row.

**Frustrations**

- Manual forms feel slow, so logging stops after a few days.
- AI tools that are slow, paid, or rate-limited interrupt the habit.
- Wrong AI guesses are worse than no guess if they cannot be corrected before save.

**Success for Raka**

After verifying email, Raka enters an initial balance once. Raka can then type `makan 15rb, bensin 20rb`, review two expense rows, fix a category if needed, and save. Later the same day, Raka can photograph a receipt, confirm the extracted items, and see the updated monthly dashboard, including cumulative balance.

---

## 4. User stories

### 4.1 Auth

| ID | Story |
| --- | --- |
| US-AUTH-01 | As a guest, I want to register with email and password so that I can create a Nabu account. |
| US-AUTH-02 | As a newly registered user, I want to verify my email before I can use the app so that the account is tied to an inbox I control. |
| US-AUTH-03 | As a verified user, I want to log in with email and password so that I can continue setup or access my own data. |
| US-AUTH-04 | As a signed-in user, I want to log out so that my session ends on this browser. |
| US-AUTH-05 | As a user who forgot my password, I want a reset link by email so that I can set a new password. |
| US-AUTH-06 | As an unverified user, I want to be blocked from app features until I verify my email. |

### 4.2 Onboarding

| ID | Story |
| --- | --- |
| US-ONB-01 | As a newly verified user, I want to enter my initial balance once so that Nabu can track my money from a real starting point. |
| US-ONB-02 | As a verified user who has not set an initial balance, I want to be sent to the initial-balance screen whenever I try to open the app, so that I cannot skip setup. |

### 4.3 Home / Input

| ID | Story |
| --- | --- |
| US-HOME-01 | As a guest, I want to see a landing page with product information and a call to register. |
| US-HOME-02 | As an onboarded user, I want two input tabs, Text and Receipt, so that I can choose how to capture transactions. |
| US-HOME-03 | As an onboarded user, I want to type a free-text sentence that may contain several transactions so that I can log more than one item at once. |
| US-HOME-04 | As an onboarded user, I want to upload one photo, take a photo with my phone camera, or submit a PDF / e-receipt so that I can log spending from a receipt. |
| US-HOME-05 | As an onboarded user, I want AI results to appear on a confirmation screen first so that nothing is saved until I approve it. |
| US-HOME-06 | As an onboarded user, I want to edit or delete each extracted item before save so that mistakes do not enter my ledger. |
| US-HOME-07 | As an onboarded user, I want a clear error if AI fails or my daily AI quota is used up, without seeing remaining quota. |

### 4.4 Dashboard

| ID | Story |
| --- | --- |
| US-DASH-01 | As an onboarded user, I want monthly cards for cumulative balance, income, and expense, each compared with the previous month. |
| US-DASH-02 | As an onboarded user, I want a daily spending limit (safe to spend) that I set myself, editable from the dashboard widget and from Settings. |
| US-DASH-03 | As an onboarded user, I want a donut chart of expenses by category for the selected month. |
| US-DASH-04 | As an onboarded user, I want a grouped bar chart of weekly income versus expense in the selected month. |

### 4.5 Transactions

| ID | Story |
| --- | --- |
| US-TX-01 | As an onboarded user, I want a transaction table with text search on description. |
| US-TX-02 | As an onboarded user, I want to filter by date, type, and category. |
| US-TX-03 | As an onboarded user, I want to sort by date and by amount. |
| US-TX-04 | As an onboarded user, I want a totals summary that matches the current filtered result. |
| US-TX-05 | As an onboarded user, I want numbered pagination and a choice of 10, 25, or 50 rows per page. |
| US-TX-06 | As an onboarded user, I want to select many saved rows and delete them together, after a confirmation dialog. |
| US-TX-07 | As an onboarded user, I want an Add button that opens a side panel for manual entry without AI. |
| US-TX-08 | As an onboarded user, I want the same side panel to edit an existing transaction. |
| US-TX-09 | As an onboarded user, I want every delete of a saved transaction, single or bulk, to ask for confirmation first. |

### 4.6 Settings

| ID | Story |
| --- | --- |
| US-SET-01 | As an onboarded user, I want to edit my profile name and see an avatar made from my name initials. |
| US-SET-02 | As an onboarded user, I want to change my password. |
| US-SET-03 | As an onboarded user, I want to set my daily spending limit. |
| US-SET-04 | As an onboarded user, I want to permanently delete my account after confirming my password. |

---

## 5. Functional requirements

Each requirement has acceptance criteria that can be checked. Criteria use Given / When / Then or a checklist.

Shared rules used by later sections:

- A **verified user** is a registered user whose email has been verified and who has a valid session.
- An **onboarded user** is a verified user who has saved an initial balance.
- **App pages** are Home input, Dashboard, Transactions, and Settings.
- **App API endpoints** are the `/api` endpoints that serve Home input, Dashboard, Transactions, and Settings.
- An **AI input** is one Text-tab or Receipt-tab submission that the backend forwards to Groq. One AI input may produce several transactions. The input counts as 1 toward the daily quota whether Groq succeeds, Groq fails, or the user later cancels the confirmation screen. A submission rejected before it is forwarded to Groq, including failed or empty browser OCR / PDF text extraction, does not count.
- The AI quota day resets at 00:00 GMT+8 (UTC+8) for every user. The backend computes this day. Browser timezone does not affect quota reset.
- “Today” for the daily spending-limit widget, and the default date for an AI transaction item with no date, follow the user’s browser timezone.
- Transaction fields are: date, type (`income` or `expense`), category, amount, and description.
- Transaction amounts are positive integers in IDR.
- Built-in expense categories: `Makan & Minum`, `Transportasi`, `Tagihan`, `Kesehatan`, `Hiburan`, `Lainnya`.
- Built-in income categories: `Gaji`, `Transfer & Top Up`.
- Amounts are stored and displayed in IDR.
- The app uses one balance per user.
- **Balance** = initial balance + total income − total expense for that user.
- Initial balance is not a transaction. It is saved once and cannot be changed.

### 5.1 Auth & account

#### FR-AUTH-01 Register with email and password

The system shall allow a guest to register with email and password only.

**Acceptance criteria**

- Given a guest on the register page, when they submit a valid unused email and a password that meets the password rules, then an account is created, a verification email is sent, and the user is told to verify the email before using the app.
- Given a guest, when they submit an email that is already registered, then the account is not created and an error is shown.
- Given a guest, when they submit an invalid email or a password that fails validation, then the account is not created and field errors are shown.
- Checklist: registration accepts email and password only. No Google login and no other identity provider is offered.

#### FR-AUTH-02 Mandatory email verification

The system shall require email verification before the user can continue to initial-balance setup or use the application. A verification token expires 24 hours after it is issued.

**Acceptance criteria**

- Given a registered user whose email is not verified, when they try to open Home, Dashboard, Transactions, Settings, or the initial-balance setup screen as an app user, then access is denied and they are directed to complete verification.
- Given a registered user whose email is not verified, when they call an app API endpoint, then the API rejects the request and returns no private app data.
- Given a valid, unused verification token issued less than 24 hours earlier, when the user opens the verification link, then the email is marked verified and the token cannot be used again.
- Given a successful email verification and no saved initial balance, when verification completes, then the user is directed to the initial-balance setup screen and cannot open app pages yet.
- Given a verification token that is expired or already used, when the user opens the link, then verification fails and a clear error is shown.
- Given an unverified user, when they request a new verification email, then a new single-use token is issued with a 24-hour lifetime and the previous unused token is invalidated.

#### FR-AUTH-03 Login

The system shall allow a verified user to log in with email and password. A successful login creates a database session that lasts 30 days and sets the `nabu_session` cookie.

**Acceptance criteria**

- Given a verified user with a saved initial balance and the correct email and password, when they log in, then a database session is created, the `nabu_session` cookie is set, and the user reaches the signed-in Home view.
- Given a verified user with no saved initial balance and the correct email and password, when they log in, then a database session is created and the user is directed to the initial-balance setup screen.
- Given an unverified user with the correct email and password, when they log in, then no application session for app use is granted and they are told to verify email first.
- Given a wrong password or unknown email, when they log in, then login fails with a generic error that does not reveal whether the email exists.
- Given a session older than 30 days, when the user opens an app page or calls a protected API, then the session is rejected.
- Checklist: login uses email and password only.
- Checklist: the session cookie is named `nabu_session` and uses `HttpOnly`, `Secure`, and `SameSite=Lax`.

#### FR-AUTH-04 Logout

The system shall allow a signed-in user to log out.

**Acceptance criteria**

- Given a signed-in user, when they log out, then the server session is invalidated, the `nabu_session` cookie is cleared, and protected pages redirect to login or the landing page.
- Given a logged-out browser, when a protected API is called with the old cookie, then the API returns unauthorized.

#### FR-AUTH-05 Forgot password

The system shall allow a user to reset a password through a single-use email link. A reset token expires 30 minutes after it is issued.

**Acceptance criteria**

- Given a registered email, when the user requests a password reset, then a reset email with a single-use link that expires in 30 minutes is sent.
- Given an unknown email, when a reset is requested, then the UI shows the same generic confirmation as for a known email, and no account existence is revealed.
- Given a valid unused reset token issued less than 30 minutes earlier, when the user sets a new valid password, then the password is updated, the token is consumed, and existing sessions for that user are invalidated.
- Given a reset token that is expired or already used, when the user opens the link or submits a new password, then the reset fails and a clear error is shown.

#### FR-AUTH-06 Password rules

The system shall validate passwords on register, reset, and change.

**Acceptance criteria**

- Checklist: password minimum length is 8 characters.
- Checklist: password maximum length is 72 UTF-8 bytes, matching bcrypt’s input limit.
- Given a password shorter than 8 characters, when it is submitted, then the request is rejected with a validation error.
- Given a password whose UTF-8 encoding is longer than 72 bytes, when it is submitted, then the request is rejected with a validation error.

#### FR-AUTH-07 Session protection of app routes

The system shall treat app pages as available only to an onboarded user: signed in, email verified, and initial balance saved.

**Acceptance criteria**

- Given a guest, when they open an app page, then they are redirected to login or the landing page and no private data is returned.
- Given a guest, when they call an app API endpoint, then the API rejects the request as unauthorized.
- Given a signed-in user whose email is not verified, when they open an app page or call an app API endpoint, then access is denied.
- Given a verified signed-in user who has not saved an initial balance, when they open an app page, then they are redirected to the initial-balance setup screen.
- Given a verified signed-in user who has not saved an initial balance, when they call an app API endpoint, then the API rejects the request.
- Given an onboarded user, when they open an app page, then the page loads their own data only.

### 5.2 Onboarding

#### FR-ONB-01 Initial balance setup

After successful registration and email verification, the user shall enter an initial balance before they can use the application. The value is saved once and cannot be changed at all.

**Acceptance criteria**

- Given a user who has just verified email and has no saved initial balance, when they continue, then they see the initial-balance setup screen and cannot open Home input, Dashboard, Transactions, or Settings.
- Given a verified user with no saved initial balance, when they try to open any app page, then they are always redirected to the initial-balance setup screen.
- Given a verified user with no saved initial balance, when they call an app API endpoint, then the API rejects the request.
- Given a verified user on the setup screen, when they submit an integer IDR value of 0 or more, then the initial balance is saved and the user can open app pages.
- Given a verified user on the setup screen, when they submit a negative number, a decimal, or an empty value, then the value is rejected and an error message is shown.
- Given a user whose initial balance is already saved, when they open Settings or any other app page, then no control is offered to change the initial balance.
- Given a user whose initial balance is already saved, when a request tries to change the initial balance, then the backend rejects the change.
- Checklist: initial balance is stored on the user record, not as a transaction.
- Checklist: initial balance does not appear in the Transactions table.
- Checklist: initial balance is not counted as income.
- Checklist: initial balance is not included in the category donut or the weekly income-versus-expense chart.
- Checklist: saving the initial balance does not call Groq and does not consume AI quota.
- Checklist: there is no later correction path for a wrong initial balance in v1.0.0.

### 5.3 Home / Input

#### FR-HOME-01 Guest landing page

Guests shall see only a landing page with product information and a call to register.

**Acceptance criteria**

- Given a guest, when they open the site root, then they see a landing page with product information and a register call to action.
- Given a guest, when they open the site root, then they do not see the Text or Receipt input tabs, dashboard figures, or transaction data.
- Checklist: the landing page UI is in English.

#### FR-HOME-02 Signed-in Home with two input tabs

An onboarded user shall see Home with two input tabs: Text and Receipt.

**Acceptance criteria**

- Given an onboarded user, when they open Home, then they see the Text tab and the Receipt tab.
- Given an onboarded user, when they switch tabs, then the other tab’s input is shown without leaving Home.
- Given a verified user who has not saved an initial balance, when they open Home, then they are redirected to the initial-balance setup screen and do not see the input tabs.

#### FR-HOME-03 Text input of free-form sentences

The Text tab shall accept a free-text sentence that may contain several transactions. Text input is limited to 1000 characters.

**Acceptance criteria**

- Given an onboarded user on the Text tab, when they submit `makan 15rb, bensin 20rb`, then the backend forwards the text to Groq and, on a successful parse with at least one transaction, the confirmation screen lists the extracted items.
- Given an onboarded user, when they submit empty or whitespace-only text, then the request is rejected, no Groq call is made, and the daily AI quota is not consumed.
- Given an onboarded user, when they submit text longer than 1000 characters, then the request is rejected, no Groq call is made, the daily AI quota is not consumed, and the UI shows: `That text is too long. Please keep it to 1000 characters or fewer.`
- Given an onboarded user, when they submit text of 1000 characters or fewer that is otherwise valid, then the backend may forward it to Groq.
- Checklist: one text submission that the backend forwards to Groq counts as 1 AI input, even if several transactions are extracted, Groq fails, or the user later cancels confirmation.

#### FR-HOME-04 Receipt input

The Receipt tab shall accept one photo upload, one photo taken with a phone camera, or one PDF / e-receipt. Accepted receipt images are JPG, JPEG, PNG, and WEBP, each limited to 5 MB. A PDF is limited to 5 MB and 1 page.

**Acceptance criteria**

- Given an onboarded user on the Receipt tab, when they upload one JPG, JPEG, PNG, or WEBP file of 5 MB or smaller, then the file is read in the browser and, if extracted text is non-empty, that text is sent to the backend for parse.
- Given an onboarded user on a phone, when they capture one photo with the device camera, then the same receipt flow runs, including the 5 MB image limit.
- Given an onboarded user, when they submit one PDF / e-receipt of 5 MB or smaller, with 1 page and readable text, then the PDF is read in the browser with pdf.js and the extracted text is sent to the backend for parse.
- Given an onboarded user, when they submit a PDF with more than 1 page, then the input is rejected, no Groq call is made, the daily AI quota is not consumed, and the UI shows: `This PDF has more than one page. Please upload a 1-page PDF.`
- Given an onboarded user, when they submit a PDF with no readable text, then the UI shows `We couldn't read any text from that file. Try a clearer photo or a different PDF.`, no Groq call is made, and the daily AI quota is not consumed.
- Given an onboarded user, when browser OCR or PDF extraction fails or returns empty text, then the UI shows `We couldn't read any text from that file. Try a clearer photo or a different PDF.`, no Groq call is made, and the daily AI quota is not consumed.
- Given an onboarded user, when they try to submit more than one file in a single receipt input, then the extra files are rejected, no Groq call is made, and the daily AI quota is not consumed.
- Given an onboarded user, when they submit an unsupported file type, an image larger than 5 MB, or a PDF larger than 5 MB, then the input is rejected, no Groq call is made, the daily AI quota is not consumed, and the UI shows: `That file can't be used. Please upload a JPG, PNG, or WEBP image up to 5 MB, or a 1-page PDF up to 5 MB.`
- Checklist: one receipt submission that the backend forwards to Groq counts as 1 AI input, whether Groq succeeds, Groq fails, or the user later cancels confirmation.
- Checklist: after the receipt is read, the image or PDF is discarded. Only extracted transaction data may be stored. Receipt files are not stored.

#### FR-HOME-05 Confirmation screen before save

AI results shall always appear on a confirmation screen before any transaction is saved. Incomplete AI results follow the rules below.

**Acceptance criteria**

- Given a successful AI parse that returns at least one transaction, when the response returns, then the user sees a confirmation screen listing every extracted item with date, type, category, amount, and description.
- Given an extracted item with no date, when the confirmation screen is shown, then that item’s date is set to today in the user’s browser timezone.
- Given an AI parse that finds no transactions, when the response returns, then the UI shows `We couldn't find any transactions in that input. Try rephrasing, or use a clearer receipt.`, no confirmation save occurs, and nothing is stored.
- Given an extracted item with no description, when the user tries to save, then save is blocked until the user fills the description or removes the item.
- Given a confirmation screen, when the user has not confirmed save, then no transaction from that parse is written to the database.
- Given a confirmation screen, when the user confirms save, then only the items still present on the screen, with their current edited values, are saved.
- Given a confirmation screen, when the user cancels, then no transaction from that parse is saved, and the AI input still counts toward the daily quota because the backend already forwarded it to Groq.

#### FR-HOME-06 Edit or delete each extracted item

Each confirmation item shall be editable and deletable before save. Removing a draft item on the confirmation screen does not require a confirmation dialog.

**Acceptance criteria**

- Given a confirmation item, when the user changes date, type, category, amount, or description to valid values, then the edited values are what get saved.
- Given a confirmation item, when the user deletes that draft item, then it is removed from the confirmation list immediately, no confirmation dialog is shown, and the item is not saved.
- Given a confirmation item, when the user sets an invalid amount, a category that does not match the type, an empty date, or an empty description, then save is blocked until that item is corrected or removed.
- Given a confirmation list that still contains any invalid item, when the user tries to save, then nothing from that list is saved.
- Given a confirmation save, when save succeeds, then only the items still present on the screen are saved.
- Checklist: category choices are limited to the built-in list for the selected type.
- Checklist: amount on a confirmation item must be a positive integer IDR value.

#### FR-HOME-07 Daily AI quota and error messages

The system shall allow 50 AI inputs per user per calendar day. The quota day resets at 00:00 GMT+8 (UTC+8) for every user, is counted on the backend, and does not depend on the browser timezone. If AI fails or the quota is exhausted, the UI shall show an error message only. Remaining quota shall not be displayed.

**Acceptance criteria**

- Given a user who already has 50 counted AI inputs on the current GMT+8 calendar day, when they submit another Text or Receipt input that would be forwarded to Groq, then the backend rejects the request, no Groq parse is performed, the daily AI quota is not increased, and the UI shows: `You've reached today's capture limit. You can still add a transaction manually.`
- Given a user under the daily quota, when the backend forwards an input to Groq, then that input counts as 1, whether Groq succeeds, Groq fails, or the user later cancels confirmation.
- Given a user under the daily quota, when Groq or the parse step fails, then the UI shows `We couldn't read that just now. Please try again.`, and no confirmation save occurs.
- Given a submission rejected before the backend forwards it to Groq, including empty text, text longer than 1000 characters, failed or empty browser OCR, a PDF with no readable text, an unsupported file type, an image larger than 5 MB, a PDF larger than 5 MB, or a PDF longer than 1 page, when the rejection happens, then the daily AI quota is not consumed.
- Given two or more AI-input requests from the same user that arrive in parallel, when the backend processes them, then the counted total for that user on that GMT+8 calendar day cannot exceed 50.
- Given any quota or AI failure, when the error is shown, then the UI does not display remaining quota, used quota, or a quota counter.
- Given two users in different browser timezones, when the clock reaches 00:00 GMT+8, then both users’ daily AI quotas reset, regardless of each browser’s local midnight.
- Checklist: the 50-per-day limit is enforced in the backend, not only in the frontend.
- Checklist: manual transaction create and edit do not consume AI quota.
- Checklist: initial-balance setup does not consume AI quota.

#### FR-HOME-08 Receipt images are not stored

The system shall not persist receipt images or PDFs.

**Acceptance criteria**

- Given a completed or failed receipt input, when storage is inspected, then no receipt image or PDF blob is stored in the database or object storage.
- Checklist: only parsed transaction fields may be saved after user confirmation.

### 5.4 Data model (product rules)

#### FR-DATA-01 Transaction fields

Every saved transaction shall have date, type, category, amount, and description.

**Acceptance criteria**

- Checklist: type is only `income` or `expense`.
- Checklist: category must belong to the built-in list for that type.
- Checklist: amount is a positive integer IDR value.
- Checklist: date is required.
- Checklist: description is required and stored as text.
- Given a create or update with a missing field, an unknown category, a category that does not match the type, a non-positive amount, or a non-integer amount, when the request is submitted, then the backend rejects it.

#### FR-DATA-02 Single balance, initial balance, and IDR only

The system shall keep one balance per user and use IDR only. Balance equals initial balance plus total income minus total expense for that user.

**Acceptance criteria**

- Checklist: the product has no wallet selector and no second balance.
- Checklist: the product has no currency selector. All amounts are IDR.
- Given a user with a saved initial balance and saved transactions, when balance is calculated, then balance equals initial balance + total income − total expense for that user.
- Given a user with a saved initial balance and no transactions, when balance is calculated, then balance equals the initial balance.
- Checklist: initial balance is not stored as a transaction and is not included in income totals.
- Checklist: initial balance cannot be updated after it is saved.

#### FR-DATA-03 Built-in categories only

The system shall offer only the built-in categories. Category names stay in Indonesian.

**Acceptance criteria**

- Checklist: expense categories are exactly `Makan & Minum`, `Transportasi`, `Tagihan`, `Kesehatan`, `Hiburan`, `Lainnya`.
- Checklist: income categories are exactly `Gaji`, `Transfer & Top Up`.
- Checklist: Settings and transaction forms provide no control to create, rename, or delete categories.

#### FR-DATA-04 Per-user data isolation

Each user shall access only their own profile, settings, initial balance, quota, and transactions.

**Acceptance criteria**

- Given user A and user B, when user A requests, updates, or deletes a transaction, then only user A’s rows are visible or mutable.
- Given user A, when they send another user’s transaction id, then the API returns not found or forbidden and does not change user B’s data.
- Given user A, when they request dashboard or balance figures, then the result uses only user A’s initial balance and transactions.

#### FR-DATA-05 Initial balance is not a transaction

The saved initial balance shall remain a user-level starting value.

**Acceptance criteria**

- Checklist: the Transactions table never lists the initial balance.
- Checklist: income cards, income totals, the category donut, and the weekly income-versus-expense chart ignore the initial balance.
- Checklist: the initial balance is included only in balance calculations.

### 5.5 Dashboard

#### FR-DASH-01 Month period only

The Dashboard shall use a calendar-month period only. Income, expense, the category donut, and the weekly income-versus-expense chart are scoped to the selected month. The balance card uses cumulative balance through the end of the selected month, including the initial balance.

**Acceptance criteria**

- Given an onboarded user on Dashboard, when the page loads, then income, expense, category figures, and the weekly chart are scoped to a selected calendar month.
- Checklist: the period control offers months only. Week, year, and custom ranges are not offered.
- Given a selected month, when the user changes the month, then cards, donut, weekly chart, and related figures update for that month, with balance remaining a cumulative figure through the end of that month.
- Given a selected month, when balance is calculated for the balance card, then it equals initial balance + income dated on or before the last day of the selected month − expense dated on or before the last day of the selected month.

#### FR-DASH-02 Balance, income, and expense cards with previous-month comparison

The Dashboard shall show cards for balance, income, and expense, each with a comparison to the previous month.

**Acceptance criteria**

- Given a selected month, when Dashboard loads, then the income card shows total income for that month and the change versus the previous month.
- Given a selected month, when Dashboard loads, then the expense card shows total expense for that month and the change versus the previous month.
- Given a selected month, when Dashboard loads, then the balance card shows cumulative balance through the end of the selected month, including the initial balance, compared with cumulative balance through the end of the previous month.
- Given a selected month with no transactions, when Dashboard loads, then the income card and the expense card show 0. The balance card still shows cumulative balance through the end of that month, including the initial balance.
- Checklist: previous-month comparison for the balance card uses cumulative end-of-month balance, not that month’s income or expense alone.

#### FR-DASH-03 Daily spending limit (safe to spend)

The user shall set a daily spending limit manually. The Dashboard widget shall show safe-to-spend based on that limit. The limit shall be editable from the widget and from Settings. “Today” for this widget follows the user’s browser timezone.

**Acceptance criteria**

- Given a user with no daily limit set, when Dashboard loads, then the widget asks the user to set a daily spending limit and does not invent a default spend allowance.
- Given a user who sets a daily limit from the Dashboard widget, when the value is saved, then Settings shows the same value.
- Given a user who sets a daily limit from Settings, when Dashboard is opened, then the widget uses the same value.
- Given a daily limit and today’s expenses, when the widget is shown, then safe to spend equals the daily limit minus today’s expenses, and the formula is documented in the API contract. “Today” is the current date in the user’s browser timezone.
- Given two browser timezones that currently fall on different local dates, when the widget is shown, then each session uses its own browser-local “today” for expenses.
- Given an invalid limit (empty, negative, or non-numeric), when the user saves it, then the value is rejected.

#### FR-DASH-04 Donut of expenses by category

The Dashboard shall show a donut chart of expenses by category for the selected month.

**Acceptance criteria**

- Given expense transactions in the selected month, when Dashboard loads, then the donut shows each built-in expense category that has spend, with amounts in IDR.
- Given no expenses in the selected month, when Dashboard loads, then the donut area shows an empty state.
- Checklist: income categories are not included in the expense donut.
- Checklist: initial balance is not included in the expense donut.

#### FR-DASH-05 Weekly income vs expense in the selected month

Weeks are split by date: 1–7, 8–14, 15–21, and 22 to the end of the month. The chart always has 4 bars, labeled by date range (for example "22–31")

**Acceptance criteria**

- Given an onboarded user on Dashboard, when the page loads, then a grouped bar chart shows income and expense for each date-based week (1–7, 8–14, 15–21, 22–28, 22–end) inside the selected month.
- Given a selected month, when the chart is shown, then it always contains exactly 4 bars, in every month.
- Given a week in the selected month with no transactions, when the chart is shown, then that week appears as zero rather than being omitted.
- Checklist: the chart uses IDR amounts.
- Checklist: initial balance is not included in the chart.
- Checklist: only transactions dated in the selected month are included in that month’s week bars.
- Checklist: week number = min(ceil(day of month / 7), 4). The API contract documents this week rule.

### 5.6 Transactions

#### FR-TX-01 Table with text search

The Transactions page shall show a table and a text search. Search matches the description field only.

**Acceptance criteria**

- Given an onboarded user with transactions, when they open Transactions, then a table lists their transactions with date, type, category, amount, and description.
- Given a search string, when the user searches, then the table shows only that user’s transactions whose description matches the query.
- Given a search string that matches a category or amount but not a description, when the user searches, then those rows are not returned by search alone.
- Given a search with no matches, when results return, then an empty state is shown.
- Checklist: the initial balance is not a table row.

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

The page shall show a totals summary that matches the current filtered result. Totals are total income, total expense, and the difference between them, computed from the entire filtered result.

**Acceptance criteria**

- Given an active search or filter, when the table updates, then the summary shows total income, total expense, and income minus expense for all matching rows, not only the current page.
- Given no matching rows, when the summary is shown, then income total, expense total, and the difference are zero.
- Checklist: initial balance is not included in these totals.

#### FR-TX-05 Numbered pagination and page size

The table shall use numbered pagination and a rows-per-page choice of 10, 25, or 50. The default page size is 10.

**Acceptance criteria**

- Given a first visit to Transactions, when the table loads, then it shows 10 rows per page unless the user has already chosen another allowed size in that view.
- Given more rows than the current page size, when the user opens another page number, then that page of the current result set is shown.
- Given a change of rows per page to 10, 25, or 50, when the user selects a new size, then the table reloads with that page size and pagination updates.
- Given a page-size value other than 10, 25, or 50, when it is requested, then the request is rejected or ignored in favor of an allowed size, as documented in the API contract.

#### FR-TX-06 Bulk select and delete

The user shall be able to select many saved rows and delete them together after confirmation.

**Acceptance criteria**

- Given several selected saved rows, when the user chooses delete, then a confirmation dialog appears before any row is removed.
- Given the confirmation dialog, when the user confirms, then only the selected saved rows owned by that user are deleted.
- Given the confirmation dialog, when the user cancels, then no row is deleted.
- Checklist: bulk delete of another user’s ids does not delete those rows.

#### FR-TX-07 Manual add via side panel

An Add button shall open a side panel for manual entry without AI.

**Acceptance criteria**

- Given an onboarded user on Transactions, when they click Add, then a panel slides in from the side with fields for date, type, category, amount, and description.
- Given valid manual input, when the user saves, then the transaction is stored without calling Groq and without consuming AI quota.
- Given invalid manual input, including a non-integer or non-positive amount, when the user saves, then the panel stays open and validation errors are shown.

#### FR-TX-08 Edit via the same side panel

The same side panel shall be used to edit a transaction.

**Acceptance criteria**

- Given an existing transaction, when the user opens edit, then the same side panel appears, filled with that transaction’s current values.
- Given valid edits, when the user saves, then the transaction is updated and the table reflects the new values.
- Given a transaction id that does not belong to the user, when edit is attempted, then the update is rejected.

#### FR-TX-09 Delete confirmation

Every delete of a saved transaction, single or bulk, shall be preceded by a confirmation dialog. This rule applies to saved transactions on the Transactions page. It does not apply to removing a draft item on the AI confirmation screen.

**Acceptance criteria**

- Given a single saved-row delete, when the user clicks delete, then a confirmation dialog appears and the row is removed only after confirm.
- Given a bulk delete of saved rows, when the user clicks delete, then a confirmation dialog appears and the rows are removed only after confirm.
- Given a cancelled confirmation, when the dialog closes, then the saved transaction remains.
- Checklist: there is no saved-transaction delete path, single or bulk, that skips confirmation.

### 5.7 Settings

#### FR-SET-01 Edit profile name

Settings shall allow the user to edit profile name only. The product sets no maximum name length. The name is required and cannot be only spaces. The UI shows an avatar made from the name initials. Settings shall not allow the user to change the initial balance.

**Acceptance criteria**

- Given an onboarded user, when they save a display name that is not empty and not only spaces, then the full name is stored and shown in the UI.
- Given an empty name or a name that is only spaces, when they save, then the change is rejected with an error.
- Checklist: the product does not reject a name for being too long.
- Given a saved name that is too long for the available layout, when the UI shows that name, then the visible text is truncated with an ellipsis and the layout is not broken.
- Given a name with two or more words, when the avatar is shown, then it displays the first letter of the first two words, in capitals. Example: `Made Aditya` → `MA`.
- Given a name with only one word, when the avatar is shown, then it displays the first letter of that word, in capitals.
- Checklist: Settings has no initial-balance field.
- Checklist: receipt files are never stored.

#### FR-SET-02 Change password

Settings shall allow the user to change password.

**Acceptance criteria**

- Given the correct current password and a valid new password, when the user submits the form, then the password hash is updated and the new password works on the next login.
- Given a wrong current password, when the user submits the form, then the password is not changed.
- Given a new password that fails the password rules, when the user submits the form, then the password is not changed.

#### FR-SET-03 Daily spending limit in Settings

Settings shall allow the user to set the daily spending limit.

**Acceptance criteria**

- Given an onboarded user, when they save a valid daily spending limit in Settings, then Dashboard safe-to-spend uses that value.
- Given an invalid limit, when they save, then the value is rejected.

#### FR-SET-04 Permanent account deletion

Settings shall allow permanent account deletion after password confirmation.

**Acceptance criteria**

- Given an onboarded user, when they start delete account, then the UI requires the current password and an explicit confirmation.
- Given the correct password and confirmation, when deletion completes, then the user record, sessions, tokens, quota records, initial balance, and transactions are permanently removed, the `nabu_session` cookie is cleared, and the user cannot log in with that account.
- Given a wrong password, when deletion is submitted, then the account is not deleted.
- Checklist: deletion is permanent. There is no restore path in v1.0.0.

### 5.8 General UI

#### FR-UI-01 English, light mode, desktop-first layout

The UI shall be English and light mode only, with one exception: the eight built-in category names stay in Indonesian as specified in FR-DATA-03. Layout is desktop-first, with a sidebar that becomes a drawer on phones.

**Acceptance criteria**

- Checklist: all user-facing copy is English, except the eight built-in category names: `Makan & Minum`, `Transportasi`, `Tagihan`, `Kesehatan`, `Hiburan`, `Lainnya`, `Gaji`, and `Transfer & Top Up`.
- Checklist: there is no dark-mode toggle and no dark theme.
- Given a desktop viewport, when an onboarded user opens the app, then a sidebar is visible.
- Given a phone viewport, when an onboarded user opens the app, then the sidebar is a drawer that can be opened and closed.

#### FR-UI-02 Empty, loading, error, and 404 states

The app shall provide empty, loading, and error states, and a 404 page.

**Acceptance criteria**

- Given a page that is fetching data, when the request is in flight, then a loading state is shown.
- Given a page with no data, when the request succeeds, then an empty state is shown.
- Given a failed request, when the page cannot load data, then an error state is shown.
- Given an unknown route, when the user opens it, then a 404 page is shown.

#### FR-UI-03 User-facing error messages

Capture and quota errors shall use the English copy below. Messages are short, clear, and friendly. They do not show remaining AI quota.

| Case | Message |
| --- | --- |
| AI failed | We couldn't read that just now. Please try again. |
| OCR / PDF empty or unreadable | We couldn't read any text from that file. Try a clearer photo or a different PDF. |
| No transactions detected | We couldn't find any transactions in that input. Try rephrasing, or use a clearer receipt. |
| File too large or unsupported format | That file can't be used. Please upload a JPG, PNG, or WEBP image up to 5 MB, or a 1-page PDF up to 5 MB. |
| PDF has more than 1 page | This PDF has more than one page. Please upload a 1-page PDF. |
| Text longer than 1000 characters | That text is too long. Please keep it to 1000 characters or fewer. |
| Daily AI quota exhausted | You've reached today's capture limit. You can still add a transaction manually. |

**Acceptance criteria**

- Given each case in the table, when that error occurs, then the UI shows the matching message.
- Checklist: none of these messages display remaining, used, or total daily AI quota.
- Checklist: after any of these errors, the Text tab and manual transaction input remain available as usual.

---

## 6. Non-functional requirements

### 6.1 Security

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-SEC-01 | Passwords are hashed with bcrypt. Passwords longer than 72 UTF-8 bytes are rejected. | Checklist: stored password values are bcrypt hashes. Plaintext passwords are not stored or logged. Given a password longer than 72 UTF-8 bytes, when it is submitted, then it is rejected. |
| NFR-SEC-02 | Sessions are stored in the database and sent as the `nabu_session` cookie. Auth is built in-house, without an auth library. Session lifetime is 30 days. | Checklist: session records live in PostgreSQL. The session cookie is named `nabu_session` and is `HttpOnly`. No third-party auth library is used. Given a session older than 30 days, when it is used, then it is rejected. |
| NFR-SEC-03 | Email verification and password-reset tokens are single-use and expire. Verification tokens expire after 24 hours. Reset tokens expire after 30 minutes. | Given a used or expired token, when it is submitted, then it is rejected. Given a successful use, when the same token is submitted again, then it is rejected. Given a verification token older than 24 hours, or a reset token older than 30 minutes, when it is submitted, then it is rejected. |
| NFR-SEC-04 | Every API endpoint has rate limiting and input validation. | Checklist: each documented `/api` endpoint validates input and applies a rate limit. Invalid input returns a 4xx error. Excess traffic returns a rate-limit error. Text input longer than 1000 characters is rejected. Receipt images must be JPG, JPEG, PNG, or WEBP and at most 5 MB. PDFs must be at most 5 MB and 1 page. Display name is required and cannot be only spaces. Profile name longer than 100 characters is rejected |
| NFR-SEC-05 | Data is isolated per user. | Given two users, when either user calls list, read, update, or delete APIs, then only that user’s rows, initial balance, and profile data are returned or changed. |
| NFR-SEC-06 | Session cookies are suitable for a same-domain web app. | Checklist: the `nabu_session` cookie uses `HttpOnly`, `Secure`, and `SameSite=Lax`, and those attributes are documented in the API contract. |
| NFR-SEC-07 | App API endpoints reject callers who are not logged in, whose email is not verified, or who have not saved an initial balance. | Given any of those three states, when an app API endpoint is called, then the request is rejected and no private app data is returned. |

### 6.2 Quota

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-QTA-01 | Each user may perform 50 AI inputs per calendar day. An AI input is one Text or Receipt submission that the backend forwards to Groq. The quota day resets at 00:00 GMT+8 (UTC+8) for every user. | Given 50 counted AI inputs for that user on that GMT+8 day, when a further input would be forwarded to Groq, then the backend rejects it. |
| NFR-QTA-02 | Quota is enforced in the backend and does not depend on browser timezone. | Given a modified frontend that skips any client check, or a browser in a timezone other than GMT+8, when a 51st countable AI input is sent, then the backend still rejects it using the GMT+8 day. |
| NFR-QTA-03 | Remaining quota is not shown. | Checklist: no screen displays remaining, used, or total daily AI quota. |
| NFR-QTA-04 | A forwarded Groq call always counts, including Groq failure and later user cancel. A rejection before Groq does not count, including failed or empty browser OCR / PDF extraction. | Checklist: quota records match this counting rule for success, Groq failure, confirmation cancel, and pre-Groq rejection. |
| NFR-QTA-05 | Parallel requests cannot exceed 50 counted AI inputs per user per GMT+8 calendar day. | Given concurrent AI-input requests from one user, when they are processed, then the counted daily total for that user is never greater than 50. |
| NFR-QTA-06 | Quota reset is global at 00:00 GMT+8. | Given any user, when the backend clock reaches 00:00 GMT+8, then that user’s counted AI inputs for the new day start from 0. |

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
| NFR-ARC-01 | The API contract (endpoint list, request, response) is documented and stable. | Checklist: a contract document lists every `/api` endpoint with method, path, auth requirement, verification requirement, initial-balance requirement, request shape, and response shape. The contract includes the initial-balance setup endpoint and states that the value cannot be updated later. The contract documents `nabu_session`, the 30-day session lifetime, 24-hour verification tokens, 30-minute reset tokens, 1000-character text input, JPG / JPEG / PNG / WEBP receipt images up to 5 MB, PDFs up to 5 MB and 1 page, description-only search, page sizes 10 / 25 / 50 with default 10, date-based weeks (1–7, 8–14, 15–21, 22–28, 22–end) on the Dashboard chart, GMT+8 quota reset, and browser-timezone “today” for the spending widget and AI default dates. Breaking changes are not made without a contract update. |
| NFR-ARC-02 | All business logic lives in the Express backend. The Next.js frontend is presentation only. | Checklist: quota enforcement, GMT+8 quota-day calculation, auth, validation, initial-balance rules, balance math, category rules, and persistence are implemented in `api/`. `web/` does not contain a second copy of those rules as the source of truth. Browser timezone is used only for display rules that this PRD assigns to the browser. |
| NFR-ARC-03 | All Express routes use the `/api` prefix. | Checklist: every backend HTTP route is under `/api`. |

### 6.6 Reliability and operability

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-REL-01 | AI, OCR, email, or database failure returns a controlled error to the user. | Given an AI or OCR failure, when the user performs the related action, then the UI shows only the matching FR-UI-03 message. The Text tab and manual transaction input remain available as usual. No extra fallback flow is added. No partial AI result is saved without confirmation. |
| NFR-REL-02 | CI runs lint, type check, and test on GitHub Actions. The repository is public, so standard GitHub-hosted runners for this CI are free. | Checklist: pull requests run lint, type check, and Vitest unit tests on the public repository. |
| NFR-REL-03 | Each pull request gets a Vercel preview deployment. | Checklist: opening a PR produces a preview URL for that change. |

### 6.7 Privacy

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| NFR-PRV-01 | Receipt images and PDFs are not stored. | Checklist: after read, receipt files are discarded. Only confirmed transaction data is stored. |
| NFR-PRV-02 | Account deletion removes the user’s personal data. | Checklist: after confirmed deletion, the user’s profile, initial balance, sessions, tokens, quota records, and transactions are gone. |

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
| Frontend | Next.js + TypeScript | UI only: landing, auth screens, initial-balance setup, Home input, confirmation, Dashboard, Transactions, Settings |
| Backend | Express + TypeScript | Auth, sessions, validation, initial balance, quota, transactions, dashboard aggregates, settings, email triggers |
| Database | Neon PostgreSQL | Users, initial balance, sessions, tokens, transactions, daily limits, AI quota counters |
| ORM | Prisma | Schema and queries from the Express backend |
| Receipt OCR | PaddleOCR.js in the browser | Reads one receipt image or camera photo in the client |
| PDF text | pdf.js in the browser | Reads one PDF / e-receipt of at most 5 MB and 1 page in the client |
| Parse | Groq, model `gpt-oss-20b` | Backend sends OCR or user text to Groq and receives transaction JSON |
| Email | Gmail SMTP with an app password | Verification and password-reset messages |
| Tests | Vitest | Unit tests |
| CI | GitHub Actions | Lint, type check, test |
| Preview | Vercel | Preview deploy per pull request |

### 7.3 Data model summary

- User: email, password hash, verification state, profile name, initial balance, daily spending limit.
- Initial balance: integer IDR ≥ 0, stored on the user, written once, never updated.
- Transaction: date, type, category, positive integer amount, description, owned by one user.
- Session: owned by one user, lifetime 30 days, referenced by the `nabu_session` cookie.
- Verification token: single-use, lifetime 24 hours.
- Reset token: single-use, lifetime 30 minutes.
- Daily AI quota counter: owned by one user, keyed by the GMT+8 calendar day.
- Balance is derived: initial balance + sum of that user’s income − sum of that user’s expense.

### 7.4 Request flow

**Onboarding**

1. Guest registers with email and password.
2. User verifies email through the single-use link, which expires after 24 hours.
3. Verified user with no initial balance is sent to the initial-balance setup screen.
4. User submits an integer IDR value of 0 or more.
5. Backend saves the initial balance once. The value cannot be changed later. App pages and app API endpoints then become available.

**Text input**

1. Onboarded user submits free text from Home, at most 1000 characters.
2. Frontend sends the text to an Express `/api` endpoint.
3. Backend checks session, verification, initial balance, validation, rate limit, and daily AI quota for the current GMT+8 day.
4. If the request is accepted for parse, the backend counts 1 AI input and calls Groq `gpt-oss-20b`.
5. If Groq returns at least one transaction, the frontend shows the confirmation screen. Missing dates default to today in the browser timezone. Missing descriptions must be filled by the user.
6. If Groq fails or finds no transactions, the UI shows only the matching FR-UI-03 message. The counted quota is not reversed.
7. User edits or deletes draft items, then confirms. Only remaining valid items are saved. If any remaining item is invalid, nothing is saved.

**Receipt input**

1. Onboarded user submits one JPG, JPEG, PNG, or WEBP image of at most 5 MB, one camera photo, or one PDF of at most 5 MB and 1 page.
2. Browser runs PaddleOCR.js or pdf.js and obtains text.
3. Receipt file is discarded in the client after read.
4. If extraction fails or returns empty text, the UI shows only the FR-UI-03 message. The backend does not call Groq and the quota is not consumed.
5. If extracted text is non-empty, the frontend sends it to the backend.
6. The same quota, parse, confirmation, and save flow as text input then runs.

**Manual add / edit**

1. User opens the Transactions side panel.
2. Frontend sends the form to Express.
3. Backend validates and saves. Groq is not called. AI quota is not consumed.

### 7.5 API contract notes

The API contract shall document, at minimum:

- Auth endpoints for register, login, logout, email verification, resend verification, forgot password, and reset password.
- Session cookie `nabu_session` with `HttpOnly`, `Secure`, and `SameSite=Lax`; session lifetime 30 days.
- Verification token lifetime 24 hours; reset token lifetime 30 minutes.
- Initial-balance setup: create once; reject a second write; reject negative, decimal, or empty values.
- App endpoints for Home AI input, confirmation save, Dashboard, Transactions, and Settings.
- For each app endpoint: reject unauthenticated, unverified, and not-yet-onboarded callers.
- Text input maximum 1000 characters; receipt images JPG, JPEG, PNG, or WEBP up to 5 MB; PDF up to 5 MB and 1 page.
- Dashboard balance response: cumulative balance through the end of the selected month, including initial balance, compared with cumulative balance at the end of the previous month.
- Dashboard weekly chart: income versus expense for the date-based weeks (1–7, 8–14, 15–21, 22–28, 22–end) inside the selected month, always 4 bars.
- Daily spending widget: “today” uses the browser timezone.
- AI confirmation: a missing date defaults to today in the browser timezone.
- Transaction list: description-only search; page sizes 10, 25, and 50; default 10; totals of income, expense, and difference for the full filtered result.
- Quota behavior: count on forward to Groq; do not count pre-Groq rejection; enforce 50 under concurrency; reset at 00:00 GMT+8 on the backend.
- Settings profile update: name only. Name is required, cannot be only spaces, and has no product maximum length. The backend enforces a technical limit of 100 characters to prevent abuse
- User-facing capture and quota errors use the copy in FR-UI-03.

Exact paths and payload fields remain to be written in the contract.

### 7.6 Architecture rules

- API contract is documented: endpoints, requests, and responses.
- Business logic lives only in Express.
- Next.js does not own persistence, quota, initial-balance rules, or auth decisions.
- Multi-user isolation is enforced in backend queries.
- Auth is implemented in Express with bcrypt and database sessions. No auth library.
- AI quota day is computed on the backend in GMT+8.
- Browser timezone is used for the daily spending widget’s “today” and for default dates on AI confirmation items.

### 7.7 Engineering practices for v1.0.0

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
| AI inputs per user per day | 50 | Enforced by the Nabu backend, including parallel requests; day resets at 00:00 GMT+8 |
| Text input length | 1000 characters | Rejected before Groq; does not consume quota |
| Receipt image types | JPG, JPEG, PNG, WEBP | Other types rejected before Groq; do not consume quota |
| Receipt image size | 5 MB | Rejected before Groq; does not consume quota |
| PDF size | 5 MB | Rejected before Groq; does not consume quota |
| PDF length | 1 page | Rejected before Groq; does not consume quota |
| Display name length | No product maximum; backend technical limit 100 characters | Name is required and cannot be only spaces |
| Receipt files per AI input | 1 | Image, camera photo, or PDF |
| Transaction page sizes | 10, 25, 50 | Default 10 |
| Wallets | 1 | Single balance |
| Currencies | IDR only | |
| Categories | Built-in lists only | |
| Initial balance writes | 1 per user | Set once at setup; cannot be changed; not an AI input |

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

The Nabu repository is public. Standard GitHub-hosted runners in a public repository are free, so CI for v1.0.0 does not consume the private-repository included compute.

### 8.8 Client-side libraries

| Library | Cost | Limit |
| --- | --- | --- |
| PaddleOCR.js | Runs in the browser | Model download size and device memory: TBD – verify |
| pdf.js | Runs in the browser | Product rule: PDF input is limited to 5 MB and 1 page. Library memory behavior on low-end devices: TBD – verify |

### 8.9 Zero-cost operating rules

- Do not enable a paid Groq, Neon, Vercel, Google Workspace, or GitHub plan for v1.0.0.
- Keep receipt files out of storage so Neon’s 1 GB cap is used for structured data only.
- Treat Groq’s organization-wide daily request cap as the real shared ceiling, independent of the per-user quota of 50.
- Re-check every vendor limit on the official page at release time. If a published number has changed, update this section before tagging v1.0.0.

---

## 9. Risks & Mitigations

| ID | Risk | Impact | Mitigation |
| --- | --- | --- | --- |
| R1 | Groq free quota is exhausted. The published free cap is organization-wide and shared by all Nabu users. | AI text and receipt parse fail for every user until the Groq window resets. | Enforce the per-user daily quota in the backend, including parallel requests. Count a quota unit when the backend forwards the input to Groq. Reset the product quota at 00:00 GMT+8. Keep prompts small. Show only the FR-UI-03 AI-failure or quota message when Groq returns 429 or another failure. Do not display remaining quota. Re-check Groq limits before release. Document that v1.0.0 capacity is bounded by the shared Groq free tier. |
| R2 | OCR misreads a receipt. | Wrong amount, merchant, or date appears in the draft. | Always show the confirmation screen. Allow edit and delete per item. Never save OCR output without confirmation. Discard the image after read so a bad file is not kept as a source of truth. |
| R3 | pdf.js or a low-quality photo yields empty or messy text. | Parse fails or returns poor drafts. | If OCR or PDF extraction fails or returns empty text, the UI shows only the FR-UI-03 message. The Text tab and manual transaction input remain available as usual. No extra fallback flow is added. If messy text still reaches Groq and produces drafts, confirmation remains mandatory. |
| R4 | Groq returns invalid JSON, no transactions, or a category outside the built-in lists. | Confirmation cannot be trusted, or save would break category rules. | Backend validates Groq output against the transaction schema. A failed parse or a parse with no transactions is an AI failure: the UI shows only the matching FR-UI-03 message and nothing is saved. On confirmation, backend re-validates every remaining field before save and rejects the whole save if any remaining item is invalid. |
| R5 | Vercel Services is still beta. | Routing, local `vercel dev`, or deploy behavior may change or break. | Pin the documented `services` configuration. Test `/api` rewrites on preview deploys. Keep Express routes prefixed with `/api`. Treat a Services regression as a release blocker. |
| R6 | Neon Free compute, storage, or transfer limits are hit. | API and auth fail, or writes fail. | Store no receipt files. Keep the schema small. Use Neon scale-to-zero. Watch Neon usage. If compute is suspended, show a generic error. |
| R7 | Vercel Hobby function, CPU, memory, or deployment limits are hit. | Preview or production deploys pause; API calls fail. | Keep CI and preview deploys within 100 deploys per day. Avoid large server work on the request path beyond Groq parse. Watch Hobby usage. |
| R8 | Gmail SMTP daily sending limit is hit, or app-password mail is blocked. | Users cannot verify email or reset passwords. | Send mail only for verification and reset. Rate-limit those endpoints. Show a generic error if send fails. Re-verify the 500-per-day Gmail cap at release. |
| R9 | Informal Indonesian amounts (`15rb`, `20rb`) are parsed incorrectly. | Wrong IDR amounts on the confirmation screen. | Confirmation is mandatory. Amount is editable. Backend rejects amounts that are not positive integers on save. |
| R10 | Session or token handling bugs leak another user’s data. | Privacy and integrity failure. | Database sessions, `nabu_session` cookie with `HttpOnly`, `Secure`, and `SameSite=Lax`, per-user query filters, and API tests for cross-user access. App APIs also reject unverified and not-yet-onboarded callers. |
| R11 | In-browser OCR is slow or too heavy on a low-end phone. | Receipt capture misses the response-time target, or OCR fails. | Measure p95 on a phone browser. If OCR fails, the UI shows only the FR-UI-03 message. The Text tab and manual transaction input remain available as usual. No extra fallback flow is added. |
| R12 | Initial balance entered incorrectly cannot be corrected. | A wrong starting balance permanently skews the user’s cumulative balance. | This risk is known and accepted for v1.0.0. Initial balance is saved once and cannot be changed. Setup validation still rejects negative, decimal, and empty values. |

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
2. Product open questions are closed. Technical-verification questions in section 11 are checked during implementation.
3. Guests see only the landing page. Users can register, verify email, log in, log out, and reset a password. Verification tokens expire after 24 hours. Reset tokens expire after 30 minutes. Sessions last 30 days.
4. Unverified users cannot use Home input, Dashboard, Transactions, or Settings. App API endpoints reject unauthenticated and unverified callers.
5. After email verification, the user must save an initial balance before using the app. App pages redirect to setup until that value exists. App API endpoints reject callers who have not saved an initial balance.
6. Initial balance accepts only an integer IDR value of 0 or more, is saved once, cannot be changed at all, is absent from Settings, is not a transaction, and does not consume AI quota.
7. Text input accepts multi-transaction sentences, including the example `makan 15rb, bensin 20rb`, and rejects text longer than 1000 characters without consuming quota, using the FR-UI-03 message.
8. Receipt input accepts one JPG, JPEG, PNG, or WEBP image of at most 5 MB, one phone-camera photo, and one PDF / e-receipt of at most 5 MB and 1 page. Unsupported, oversized, empty, unreadable, or multi-page files show the matching FR-UI-03 message and do not consume quota.
9. Receipt files are discarded after read and are not stored.
10. AI results always open the confirmation screen when at least one transaction is found. Missing dates default to today in the browser timezone. Missing descriptions must be filled before save. Each item can be edited or deleted without a draft-delete dialog. Save writes only remaining items, and writes nothing if any remaining item is invalid. If AI finds no transactions, the UI shows the FR-UI-03 message and saves nothing.
11. The backend counts 1 quota unit when it forwards a Text or Receipt input to Groq, including Groq failure and later confirmation cancel. Pre-Groq rejection, including failed or empty browser OCR, does not count. The backend rejects a 51st counted input of the GMT+8 day, including under parallel requests. Quota reset at 00:00 GMT+8 does not depend on browser timezone. The UI shows the FR-UI-03 quota message and does not show remaining quota.
12. AI or OCR failure shows only the matching FR-UI-03 message. The Text tab and manual input remain available as usual, with no extra fallback flow.
13. Dashboard month view shows cumulative balance through the end of the selected month, including initial balance, compared with cumulative balance at the end of the previous month; income and expense with previous-month comparison; daily spending limit / safe to spend using the browser timezone for “today”; category donut; and weekly income versus expense for the date-based weeks (1–7, 8–14, 15–21, 22–28, 29-end) inside the selected month, with 4 to 5 bars. If the selected month has no transactions, only the income and expense cards are 0.
14. Daily spending limit can be set from the Dashboard widget and from Settings, and both stay in sync.
15. Transactions supports description-only search, date / type / category filters, sort by date and amount, filtered totals of income, expense, and difference, numbered pagination, page sizes 10 / 25 / 50 with default 10, bulk delete with confirmation, manual add, edit in the same side panel, and single delete of a saved transaction with confirmation. Initial balance does not appear in the table or in those totals.
16. Settings supports profile name edit with a name-initials avatar, password change, daily spending limit, and permanent account deletion after password confirmation. Name is required, cannot be only spaces, has no product maximum length, and is truncated with an ellipsis in the UI when needed. Avatar initials follow FR-SET-01.
17. UI is English, except the eight built-in Indonesian category names; light mode only; desktop sidebar; phone drawer; with empty, loading, error, and 404 states.
18. Passwords are bcrypt hashes and are rejected when longer than 72 UTF-8 bytes. Sessions are in the database. The session cookie is `nabu_session` with `HttpOnly`, `Secure`, and `SameSite=Lax`. Auth is in-house. Tokens are single-use and expire. API endpoints have rate limiting and validation. Users cannot read or change another user’s data.
19. API contract is documented and matches the deployed `/api` routes, including initial-balance setup, onboarded-user checks, cookie attributes, token lifetimes, input limits, search, and page sizes.
20. Business logic is in Express. Next.js is presentation only.
21. CI is green: lint, type check, and Vitest. The repository is public, so this CI uses free standard GitHub-hosted runners.
22. Production deploy on Vercel Services serves `web/` and `api/` on one domain, with Express under `/api`.
23. Vendor free-tier limits in section 8 have been re-checked. Any **TBD – verify** item that blocks a release criterion is resolved or explicitly accepted in the release notes.
24. CHANGELOG contains v1.0.0. Tag `v1.0.0` is created.

### 10.3 Out of this release

Anything listed as a non-goal, and any feature not written in this PRD, is not part of the v1.0.0 milestone.

---

## 11. Open questions

Product open questions are closed. The remaining items are technical verification only. They are checked during implementation and re-checked before tagging v1.0.0. They do not add scope beyond this PRD.

Closed in this revision:

- Receipt image types are closed: JPG, JPEG, PNG, and WEBP.
- PDF limits are closed: 5 MB and 1 page.
- Dashboard week start is closed: date-based weeks (1–7, 8–14, 15–21, 22–28, 22–end).
- Display-name length is closed: no product maximum. The name is required and cannot be only spaces. Long names are truncated with an ellipsis in the UI.
- Avatar initials are closed: first letter of the first two words, in capitals; one letter if the name has one word.
- Capture and quota error copy is closed in FR-UI-03.
- Repository visibility is closed: the repo is public, so GitHub Actions CI on standard runners is free.

| ID | Type | Question | Why it matters |
| --- | --- | --- | --- |
| Q1 | Technical verification | What are the current Groq organization limits on the project’s Limits page, and do they still match the published 10 RPM / 100 RPD / 8K TPM / 200K TPD figures? | Free-tier numbers must be verified during implementation, not assumed. |
| Q2 | Technical verification | What Gmail SMTP host, port, TLS mode, and app-password rules apply to the sending account at setup time? | Email verification and reset depend on this check during implementation. |
| Q3 | Technical verification | What Vercel Services beta limits, if any, apply beyond the Hobby plan table? | Services is required for the one-project deploy. |
| Q4 | Technical verification | What are the PaddleOCR.js model download size and device-memory needs on supported browsers? | Receipt OCR must stay usable on the supported browser set. |

---

*End of PRD for Nabu v1.0.0.*
