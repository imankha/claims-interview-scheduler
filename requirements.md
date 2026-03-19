# Interview Scheduling Platform — Requirements Document

**Based on:** Discovery call between Iman K (software developer) and Ellie Vilendrer (attorney/neutral coordinator)

---

## 1. Overview

A scheduling platform to automate mass interview coordination between **neutrals** (interviewers) and **claimants/plaintiffs** (interviewees) in legal claims processing contexts. The system replaces a highly manual process currently prone to no-shows, bad contact info, and unscalable coordination overhead.

---

## 2. Scale & Participants

| Role | Volume |
|---|---|
| Neutrals | 10–100 |
| Claimants/Plaintiffs | Hundreds to ~20,000 |
| Supervising Attorneys/Lawyers | Variable; notified of interviews |

---

## 3. User Roles

- **Claimant/Plaintiff** — the person being interviewed
- **Neutral** — the interviewer
- **Case Manager / Admin** — Ellie's team; oversees operations, handles exceptions
- **Plaintiff's Attorney** — must be notified of scheduled interviews; may attend

---

## 4. Claimant Onboarding & Data

### 4.1 Data Source
- Claimant data (name, phone, email, case facts) comes from a **claims processor portal** managed by large plaintiff law firms.
- Admin pulls a report from the claims processor to identify claimants who:
  - Have a signed **attorney-client privilege waiver**
  - Have valid contact information

### 4.2 Eligibility Gate
- Only claimants with a **signed waiver** may be invited to schedule an interview.
- The system must enforce this gate — no scheduling invitations without waiver confirmation.

### 4.3 Data Import
- Admin imports claimant records (name, phone, email) from the claims processor export.
- No web form required for initial data ingestion — bulk upload from existing data.

---

## 5. Communication Channels

### 5.1 Supported Channels
- **Email** — used for confirmations, scheduling links, reminders
- **SMS/Text** — primary channel for many claimants; used for confirmations, scheduling, reminders, and check-ins

### 5.2 Channel Rules
- **Both** email and SMS must be sent for every confirmation; never rely on one alone.
- System must detect and flag **email bounces** and **SMS delivery failures** so staff can follow up with corrected contact info.
- Preferred channel per claimant should be tracked based on which channel they responded through.

### 5.3 Phone Call Fallback (Human-Assisted)
- If a claimant has not confirmed their appointment within a defined window (e.g., 24 hours), they are added to a **phone call queue**.
- A staff member calls the claimant and logs the confirmation result in the dashboard.
- The system then treats that claimant as confirmed via phone; the staff member acts as an intermediary and can perform scheduling actions on their behalf.

---

## 6. Scheduling

### 6.1 Self-Scheduling (Preferred Flow)
- Claimants receive a link (web) or SMS-based guided flow to choose their own appointment.
- Available slots are drawn from **neutral availability** with **round-robin** distribution to ensure fair load balancing across neutrals.

### 6.2 Admin-Assisted Scheduling
- Estimated ~90% of claimants may be unable to self-schedule via web.
- Staff can schedule appointments on behalf of claimants (via phone or in-person interaction).
- Admin dashboard must support override/manual booking.

### 6.3 Interview Formats
- **Zoom (remote)** — default remote option; system generates and sends Zoom links
- **In-person (on-site)** — claimant attends a physical location
- **Virtual walk-in** — claimant texts in to check in; system notifies neutral; neutral reviews case; system sends Zoom link *(post-MVP)*
- **Physical walk-in** — claimant arrives in person without a prescheduled slot *(post-MVP)*

Claimant format preference (Zoom vs. in-person) should be captured and honored where feasible.

---

## 7. Neutral Availability & Matching

- Neutrals submit their availability (including weekends).
- System must match claimant appointments across neutral slots using **round-robin** — no single neutral should be overloaded.
- Neutrals must be able to view their upcoming calendar and make adjustments.
- If a claimant's interview is incomplete and they need to return:
  - Prefer the **same neutral** if the file is lengthy or the interview was substantive.
  - A different neutral is acceptable for short files or interviews that barely started.

---

## 8. Confirmations & Reminders

- Upon scheduling, send **confirmation via both email and SMS**.
- Plaintiff's attorney must also be copied/notified of the scheduled interview.
- Send **reminders at configurable intervals** (e.g., 48 hours, 24 hours, 1 hour before).
- Claimant must **confirm receipt** of the appointment notification (reply "Yes" via SMS or email).
- If no confirmation within the defined window → move to phone call queue (see 5.3).

---

## 9. Cancellations & Rescheduling

- Claimants may reschedule, but **no last-minute cancellations** — a minimum cancellation/reschedule window must be enforced (exact window TBD).
- Each claimant is allowed a **maximum of 2 reschedule/cancellation opportunities**. After that, they are locked out from requesting further interviews.
- Rescheduling can be done via:
  - Web form (link sent via email)
  - SMS-guided flow
  - Staff on behalf of claimant (phone call / admin override)

---

## 10. Interview Status Tracking

Each claimant record must track:

| Status | Description |
|---|---|
| Pending | Not yet invited or scheduled |
| Invited | Invitation sent; not yet scheduled |
| Scheduled | Appointment booked; awaiting confirmation |
| Confirmed | Claimant confirmed receipt |
| Complete | Interview finished |
| Incomplete | Interview started but not finished; may need to return |
| No Show | Did not appear for scheduled interview |
| Canceled | Appointment canceled |
| Locked Out | Exceeded reschedule limit |
| Waiver Missing | Cannot be scheduled; no signed waiver on file |

---

## 11. Admin Dashboard & Reporting

### 11.1 Operational Views
- List of all claimants with current status
- Upcoming schedule per neutral
- Phone call queue (unconfirmed claimants needing manual follow-up)
- Claimants who failed to complete waiver or couldn't be reached

### 11.2 Per-Claimant Audit Trail
- Date invited
- Date of availability submission (if applicable)
- Scheduling history (reschedule/cancel events with timestamps)
- Interview date, time, and neutral
- Confirmation history (email bounce, SMS delivery failure, phone call log)
- Interview outcome (complete, incomplete, no show)

### 11.3 Aggregate Statistics
- Total interviews completed
- Total remaining to be scheduled
- No-show count and rate
- Cancellation count
- Reschedule count
- Population coverage rate (% of eligible claimants interviewed)

---

## 12. Key Business Rules

1. **Eligibility gate:** Waiver required before any scheduling invitation.
2. **Round-robin:** Neutral assignments must be balanced.
3. **Dual-channel confirmation:** Always send both email and SMS.
4. **Bounce/failure alerts:** Flag bad contact info immediately.
5. **Cancellation window:** No cancellations within a defined period before the interview.
6. **Reschedule limit:** Maximum 2 opportunities per claimant.
7. **No duplicate interviews:** System must prevent a completed claimant from being re-invited.
8. **Attorney notification:** Plaintiff's attorney must be notified of every scheduled interview.
9. **Incomplete interviews:** Track separately; allow return (preferably with same neutral for long files).

---

## 13. MVP Scope (Confirmed Out-of-Scope for V1)

- Virtual walk-in flow (check-in via SMS → neutral assignment → send link in real time)
- Physical walk-in queue management

These were done manually in the prior engagement and are not required for the initial build.

---

## 14. Key Performance Indicators

- **No-show rate** — target significantly below the prior ~20–25% baseline
- **Population coverage** — % of eligible claimants successfully interviewed (target: 100%)
- **Confirmation rate** — % of scheduled claimants who confirmed via email/SMS without requiring a phone call
- **Reschedule rate** — track frequency and cause
