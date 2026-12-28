# DigiParat CRM: project overview

A web platform for leads, follow-ups and email workflows in small service businesses, built with PHP and MySQL.

**Status: in development.** It has no customers and is not ready for commercial use. Public sign-up, live payments, campaign sending and AI for customers are switched off.

> This repository contains documentation only. The source code is private, and I can show it in a meeting.

![Dashboard with today's meetings, follow-ups and pipeline](images/dashboard.png)

*All screenshots come from a local copy with invented people and companies.*

## The problem

Small service businesses often keep leads in inboxes, notes and spreadsheets, so follow-up depends on memory.

## What is built

| Area | Functions |
|---|---|
| Leads | Stages, owner, timeline, notes and voice notes |
| Follow-up | A daily list of meetings, calls and overdue tasks |
| Import | CSV files, with duplicates and errors shown before anything is saved |
| Automation | Rules such as "when a lead is lost, stop the campaign". New rules always start switched off |
| Email campaigns | Built. Sending is switched off |
| AI drafts | Built. Switched off for customers |
| Privacy | Tools to find, export and erase the data of one person, and rules for how long data is kept |
| Access | Password, six-digit code and roles. Each organisation only sees its own data |
| Payments | Tested in the Stripe sandbox only |

| Lead page | Automation rules |
|---|---|
| ![A lead with stage, contact details and activity](images/lead-page.png) | ![Three automation rules, all switched off](images/automation-rules.png) |

## Architecture

```mermaid
flowchart TB
  U[Browser] --> P[PHP 8.3 pages, no framework]
  F[Website form] --> P
  P --> D[(MySQL / MariaDB)]
  J[Background jobs] --> D
  J -.switched off.-> E[Email sending]
  P -.test mode.-> S[Stripe]
  P -.switched off for customers.-> AI[AI drafts]
```

- **Application:** PHP pages made on the server, with plain JavaScript and CSS.
- **Database:** changes are numbered steps, so test and production are changed in the same order.
- **Background work:** reminders, imports and automation rules run on a schedule.
- **Releases:** a separate branch, a pull request, a test site, and then my written approval.

## Business rules

- Each organisation only sees its own data.
- Imports are checked before anything is saved.
- New automation rules start switched off.
- Campaigns and AI drafts need a person's approval.

## Testing

| Test | Result |
|---|---|
| Latest full run, 23 December 2026 | **Not passed.** 1,828 of 1,833 checks passed, 1 failed and 4 were skipped |
| The failed check | It only works during Danish office hours, and is still open |
| Restore from backup, 19 December 2026 | 53 of 53 database tables matched |
| External security test | Not done |

The tests use invented data, and real email is blocked while they run.

## What is missing

- Legal, tax and external security review. A lawyer has not reviewed the privacy tools
- A fix for the failed check, and a new full run
- A pilot with a small group of users

## Who did what

**Babar Sohail:** product owner. I set the requirements and business rules, prioritised the work, tested the screens in the browser and approved each release. I also decided what had to stay switched off.
**Claude Code (AI):** wrote most of the application code, the automated tests and the technical reports.

**Technologies:** PHP 8.3, MySQL/MariaDB, JavaScript, CSS, GitHub, Hostinger, Claude Code

[Full case study](https://sohail.digiparat.com/en/digiparat-crm/) | [What I learned](https://sohail.digiparat.com/en/insights/building-a-crm-with-ai-coding-tools/) | [Portfolio](https://sohail.digiparat.com/en/)
