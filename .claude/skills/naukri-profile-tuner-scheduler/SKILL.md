---
name: naukri-profile-tuner-scheduler
description: Sets up and runs a recurring Naukri profile check every Monday, Wednesday and Thursday at 10:00 AM local time, using the naukri-profile-tuner skill. Each run prepares drafts and waits for approval. Use when the user types /naukri-profile-tuner-scheduler, or asks to schedule, pause, change or stop their Naukri profile check.
argument-hint: "[setup | run | status | pause | resume | change | stop]"
---

# Naukri Profile Tuner Scheduler

Requested action: $ARGUMENTS

Runs the `naukri-profile-tuner` skill on a schedule. That skill holds all the review and writing rules; this one covers only the schedule and what an unattended run may do.

**Default schedule:** Monday, Wednesday and Thursday at 10:00 AM, in the computer's local time. Cron: `0 10 * * 1,3,4`

## Rules

1. **A scheduled run never saves anything to Naukri.** It prepares drafts. Saving starts only after the user approves named sections in reply to that draft. An earlier approval does not cover a later draft.
2. **No change is a valid result.** Never reword text only to make the profile look recently updated.
3. **Private files stay private.** Everything is kept in `~/naukri-profile-tuner-data/`. Never put this folder in a Git repository. Never store passwords, OTPs or cookies.

## Choose the action

| Action | What to do |
|---|---|
| empty or `setup` | If the task already exists, show its status and offer changes. Otherwise follow **Setup** |
| `run` | Follow **Scheduled run** |
| `status` | Show the schedule, active or paused, last result, and any draft waiting for approval |
| `pause`, `resume` | Pause or resume the task |
| `change` | Ask for the new days or time, update the task, and confirm |
| `stop` | Confirm once, then delete the task. Keep the data folder and tell the user where it is |

## Setup

**1. Check the requirements.** Stop and explain if one is missing.

- The `naukri-profile-tuner` skill is installed.
- This is a local session in the Claude desktop app (Code tab). Use a **local** scheduled task. A cloud task cannot use the browser sign-in or files on this computer, and `/loop` stops when its session closes and expires.
- A browser tool is available. Without one, a run cannot read the live profile; offer a resume-only check instead.

**2. Collect the inputs in one message:** Naukri profile URL, path to the resume file, target role(s) and location(s). The resume must be a file on this computer, because a scheduled run starts with no conversation history.

**3. Save them** in `~/naukri-profile-tuner-data/config.md`:

```markdown
profile_url:
resume_path:
target_roles:
target_locations:
```

**4. Create one local recurring task** with the app's scheduled-task tool:

- Name: `naukri-profile-tuner`
- Schedule: `0 10 * * 1,3,4`
- Folder: `~/naukri-profile-tuner-data/`
- Instructions: `Use the naukri-profile-tuner-scheduler skill with the action "run".`

If no such tool is available, give the user these values and steps: **Code tab > Scheduled > New task**, turn on **Only on this computer** under Advanced settings, choose the folder, and create the task. Then open **Edit**, set the schedule to **Custom**, and enter the cron expression. Labels can differ between app versions.

**5. Confirm.** Read the task back and check its days, time and folder. Never say it is scheduled if you could not check. Then tell the user:

- The next run's day, date and time.
- A run can start a few minutes after 10:00.
- The app must be open and the computer awake. After a missed run, the app does one catch-up run when it is available again.
- They should click **Run now** once while present, to sign in to Naukri and answer permission prompts. Allow reading and drafting permanently, but not saving to Naukri.

## Scheduled run

Assume the user is away. Do not stop to ask questions; put them in the draft.

1. Read `config.md`. If it or the resume is missing, report that and end.
2. If a run already finished today, end without repeating it.
3. Follow Steps 1 to 3 of `naukri-profile-tuner`, taking the inputs from `config.md`. If Naukri needs a sign-in, OTP or CAPTCHA, report "Sign-in needed" and end. Never guess what the profile contains.
4. Compare with the last run in `history.md` and look for:
   - the resume changed
   - the profile changed, or an approved text is no longer there
   - a section is weak or empty
   - current job postings for the target role repeat a term that the resume supports and the profile lacks
   - notice period, current job or total experience is out of date
5. If nothing needs a change, add a line to `history.md`, report "No change needed" with one sentence why, and end.
6. Otherwise follow Steps 4 to 6 of `naukri-profile-tuner`, but only for the affected sections. Save the report as `drafts/YYYY-MM-DD.md`, including the current text of each section. If an older draft is still waiting, merge what still applies and mark the old one "Replaced". Do not propose again a change the user rejected, unless the facts changed.
7. Add a line to `history.md`: date, result, sections, and `Waiting for approval`.
8. End with this message:

```markdown
**Naukri check, [day, date]:** [number] sections have new drafts.
**Most important:** [one sentence]
**Your input needed:** [questions, or "None"]
Reply with the sections to update: all, some, or none.
```

## After the user replies

1. Re-read the live sections. If one changed since the draft was made, show the difference and ask again for that section.
2. Follow Step 7 of `naukri-profile-tuner` for the approved sections only.
3. Record each section in `history.md` as Updated, Rejected or Failed.
