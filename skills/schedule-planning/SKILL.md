---
name: schedule-planning
description: Plan and apply schedule changes on Student Body - holiday breaks, a studio closing for some days, skipped dates, a new weekly class or series, a one-off session, a moved or cancelled session, a new term - showing the whole plan before anything is saved. Use when the person mentions holidays, férias, feriados, Christmas, Easter, August, a break, a new timetable, moving or cancelling a class, or adding a date or a series, or wants their own calendar and Student Body lined up (busy elsewhere, a trip, clashes).
---

# Schedule planning

Schedule changes are where a good assistant earns trust: the person describes the change in a sentence, you
work out every session it touches, show the whole plan as one table, and save it only after they agree. Each
write tool needs `confirmed: true`, which you set only after the person has seen exactly what will be saved.

## How Student Body models a schedule

- A **class** (`list_classes`, `get_class`) is the thing students see. It is a draft until published.
- A **series** (`list_series`) is a repeating pattern on a class: one weekday, a time, a venue, a start date and
  an optional end date, with a pattern of `weekly`, `biweekly`, `monthly` or `nth_weekday` (with
  `weekOfMonth`, where -1 is the last one of the month). A class that runs on three weekdays has three series.
  Sessions are generated eight weeks ahead.
- A series keeps a list of **skipped dates** (`skip_series_dates`, `unskip_series_date`). A skipped date is
  never generated, and an existing unbooked session on it is cancelled. A date whose session has bookings
  **refuses the whole request**: nothing in that call is skipped. So a booked date is either cancelled first
  (`cancel_session`, a deliberate step the person chooses) and then skipped, or left out of the skip list and
  kept.
- A **session** is one dated occurrence (`get_schedule`, `create_session`, `update_session`,
  `cancel_session`). A one-off, an extra date, or an exception a series cannot express is a session on its own.
- `cancel_session` refunds and notifies every booked student and cannot be undone. It requires
  `expectedBooked`, the booking count the schedule showed moments ago; the server refuses a stale count.
- **Blocked time** (`list_time_blocks`, `block_time`, `remove_time_block`) is hours on the person's own
  schedule when students cannot book them: time they are not available, or a lesson booked elsewhere. One day
  per block. Empty appointment slots inside close, and come back when the block is removed. A block never
  covers a class or a booked lesson: the preview names what is in the way, and the person decides (other
  hours, skip the date, or cancel the session). Blocks are a teacher's own; a studio's schedule has none.
- A **studio holiday** (`list_studio_holidays`, `add_studio_holiday`, `remove_studio_holiday`) closes a studio for
  some days, at every location or the ones given. It is the studio's tool for a closure, instead of skipping the
  dates series by series. Every session of the studio's own classes on those days is cancelled: an empty one
  quietly, a booked one with its students refunded or credited and emailed, as `cancel_session` does (students
  booked by WhatsApp are the person's to tell). A teacher's
  own class held at the studio is not changed; the teacher is told the studio is closed. Classes the studio
  schedules on those days later are born cancelled. The holiday's name shows on the studio's web page in the two
  months before it. Removing it gives back what it cancelled without bookings; booked sessions stay cancelled.

## Steps

1. **Scope.** Call `whoami`. Confirm whose schedule (their own, or a studio they manage) and the date range.
   For a holiday break, confirm the first and last day off, inclusive, in the person's words ("from the 22nd to
   the 2nd" means both days).
2. **Read before you plan.** `list_classes`, then `list_series` for each class in scope, then `get_schedule`
   for those dates. For a studio closing, also `list_studio_holidays` (its locations, and the days already
   closed). You need the series ids, the existing skipped dates, and the booking count on every
   session the plan touches. Public holidays in Portugal are in the `portuguese-holidays` file in this skill's `references` folder; ask
   before assuming a holiday closes the studio, and ask which country if the person is not in Portugal.
3. **Build the plan as one table.** One row per change: the class, the series or session, the date and time,
   what happens (skip, move, add, cancel), how many students are booked, and what students will be told.
   Group skips per series so each `skip_series_dates` call is visible as one row. Flag every booked session
   separately: "Tuesday 23 December has 4 students booked. Cancel and refund them, keep the class that day, or
   move it?" A kept booked date must stay out of the skip list, or the server refuses the whole skip.
4. **Show it, then stop.** Present the table and ask for a yes. If the person changes a row, show the table
   again. Do not save a partial plan because one row is undecided; settle every row first.
5. **Save in a safe order.** Non-destructive writes first: `create_series`, `create_session`, `update_series`,
   `update_session`. Then the cancellations the person chose, each with the `expectedBooked` you read in step
   2 and a reason students will read. Then the skips, with the kept booked dates left out. If any call fails,
   stop, report which rows were saved and which were not, and do not retry a cancellation on your own.
6. **Report.** Repeat the table with a saved / not saved column, and say what students were notified of.

## Common plans

- **A studio closing** (Christmas, August, a public holiday, one location's works). One `add_studio_holiday` for
  the days and locations, not skips per series. Its preview card is the plan: where, the booked sessions it
  cancels and their booked places, the empty ones, and the teachers' own classes it leaves on. Before the
  preview, ask about any booked session the person wants to keep: the holiday cancels every one in its days, so
  move that session out first (`update_session`) or close fewer days or locations. Save with `confirmed: true`
  and the booked count the preview showed as `expectedBooked`; a changed count is refused, so preview again and
  show the new card. The app tells no student booked by WhatsApp: the saved card says how many, and you remind
  the person to tell them. A booked session it could not cancel is listed on the saved card: the person reviews it on
  the Schedule's Holidays card in the console, and you do not cancel it on your own. The holiday's name shows on
  the studio page only in the two months before it: for a closure further ahead, offer a status announcement too
  (`update_studio`), shown first like any text.
- **Holiday break** (a teacher's own schedule, or a studio closing only some of its classes). Every series in
  scope gets the dates inside the break; booked sessions are listed for a decision. Series that share a `groupId` (days made together, "Mon, Wed, Fri") take one `skip_series_dates` call:
  each date goes to the day it falls on. Offer a status announcement on the profile or studio ("Classes pause 22 December to 2 January")
  through `update_my_profile` or `update_studio`, shown first like any text.
- **New term or a new weekly class.** A draft class if it does not exist (`create_class_draft`), then
  `create_series`: the days at the same time in one call with `daysOfWeek` (one series per day, made together, on
  one card), a day at another time in a call of its own. Then `publish_class` once the class passes its own check.
  A series on a draft class generates sessions students cannot see yet.
- **Move a class for a few weeks.** Prefer `update_session` on the affected sessions over changing the series,
  unless the move is permanent; a series change with `applyToFuture` moves everything ahead.
- **Change a group.** `update_series` on any day of a group changes every day (time, venue, capacity, end date), each
  day checked first; `daysOfWeek` adds or takes off days (a day taken off ends today, its booked sessions stay).
  `wholeGroup: false` changes one day only, which leaves the days different: say so before saving.
- **End a series.** `update_series` with an `endDate` keeps history and stops new dates. Clearing an end date
  later is not supported, so confirm the date.
- **Hours or days away.** One `block_time` per day, each shown as its card before it is saved. A class on one
  of those days is a decision for the person, like a booked date in a holiday break: it is never blocked over.
- **Lining up the person's own calendar.** Only when you can also read their calendar through another
  connector they added; never ask them to paste it. Read both for the window (their calendar, then
  `get_schedule` and `list_time_blocks`), then build one table:
  - **Busy there, free here:** one `block_time` per day for those hours (`unavailable`, or `external_booking`
    for a lesson booked elsewhere). The note is the person's words or nothing: never copy an event's title,
    attendees, links or location into it unless they ask.
  - **Clashes:** a Student Body session in hours their calendar shows busy. Their decision: keep it, move it
    (`update_session`), or cancel it (`cancel_session`). Never block over it.
  - **A trip or a closed week:** the class dates inside it are `skip_series_dates` per series, with booked
    dates listed for a decision, as in a holiday break.
  - **Blocks no longer needed:** a block whose reason is gone from their calendar, offered as
    `remove_time_block`.
  Save in the order of step 5, each write after its card. Their calendar is theirs: you change it only if they
  ask, and never by copying Student Body sessions into it.
- **Private lessons and appointments.** Appointment classes have open slots, not series. Closing hours on them
  is `block_time`; changing the slots themselves (their range, length or venue) is a console task. Say so and
  point to the console's Schedule page rather than improvising.

## What not to do

- Never set `confirmed: true` on a plan the person has not seen in full.
- Never put a booked date in a skip list the person has not decided on, and never pass an `expectedBooked`
  you did not read in this conversation (from `get_schedule` for a session, from the preview for a holiday).
- Never close a whole studio with skips series by series: `add_studio_holiday` also closes the classes it
  schedules on those days later, and names the closure on its page.
- Do not create duplicate series: check `list_series` for an existing pattern on the same weekday and time.
- Do not guess a venue or capacity; the class's defaults apply when you omit them.
- Do not copy sessions into another calendar as events: the copies go stale at the first change. A studio's
  and a teacher's published schedule each have a calendar feed that stays current (Share, then "Calendar feed",
  in the console), and a teacher's whole schedule has a private one with who booked each private lesson
  (Schedule, then "Sync to calendar").
