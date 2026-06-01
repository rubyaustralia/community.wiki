# Mentored Contributions Coordinator

This page documents how to run the Ruby Australia [Mentored Contributions Program &nearr;](https://ruby.org.au/mentored_contributions). It is written for the next coordinator. Public-facing information about the program lives on the Ruby Australia website; this page covers only what an operator needs to know.

The program has recently completed a trial phase. Administration is deliberately light. Where this page describes a "process" that is really just "the current coordinator does this in their head", it says so honestly.

---

## Your first week

Before doing anything else:

1. Get the President (`president@ruby.org.au`) to share the registration form and responses spreadsheet with you (see [Systems](#systems) below).
2. Open the Google Form responses page, click the three-dot menu, and select **Get email notifications for new responses**. Without this, registrations will silently land in the spreadsheet and you won't know.
3. Get added as an admin to the Ruby Australia [Admin Dashboard &nearr;](https://ruby.org.au/admin/dashboard) so you can verify members.
4. Get added as a Slack admin at [https://rubyau.slack.com/admin &nearr;](https://rubyau.slack.com/admin) so you can verify Slack membership and manage the `#mentored-contributions` channel.
5. Read through the Assignments sheet to see who is currently matched.
6. Introduce yourself in `#mentored-contributions` on Slack.
7. Send a short note to each currently active mentor letting them know you've taken over and how to reach you.

---

## Systems

Everything the program runs on. For each: what it is, where it lives, and who owns it.

### Registration form (Google Form)

- **URL (public):** [https://ruby.org.au/mentored-contributions-form &nearr;](https://ruby.org.au/mentored-contributions-form) (embedded on the Ruby Australia site)
- **URL (admin):** [https://docs.google.com/forms/d/171BRlOmE7GkN-Bi0_hK03QPekjx1sdKQLPbeCXTn3B0/edit &nearr;](https://docs.google.com/forms/d/171BRlOmE7GkN-Bi0_hK03QPekjx1sdKQLPbeCXTn3B0/edit)
- **Owner:** the Ruby Australia President (`president@ruby.org.au`). Ask them to share editor access with you.
- **Notifications:** opt-in per editor. Turn this on (see Your First Week, step 2).

### Responses spreadsheet (Google Sheet)

- **URL:** [https://docs.google.com/spreadsheets/d/1sI1eAEIk5Iw-P4b2Db_mGGmSzJP9on4kq0P5SyKpzGE/edit &nearr;](https://docs.google.com/spreadsheets/d/1sI1eAEIk5Iw-P4b2Db_mGGmSzJP9on4kq0P5SyKpzGE/edit)
- **Sheets:**
  - **Form Responses** — one row per submission. Columns mirror the form questions.
  - **Assignments** — two columns: "Mentor name" and "Mentee name". The source of truth for who is currently paired.

### Ruby Australia Admin Dashboard

- **URL:** [https://ruby.org.au/admin/dashboard &nearr;](https://ruby.org.au/admin/dashboard)
- **Used for:** verifying that a registrant is a Ruby Australia member (User Management section).

### Slack

- **Workspace admin:** [https://rubyau.slack.com/admin &nearr;](https://rubyau.slack.com/admin) — used to verify Slack membership.
- **`#mentored-contributions`** — the program's home channel. For program announcements, recognition, and general questions.
- **`#org-web`** — the channel that maintains the Ruby Australia website repo. Mentors are directed here when they need clarity on the scope of a coding task.

### GitHub

- **Project board:** [https://github.com/orgs/rubyaustralia/projects/14 &nearr;](https://github.com/orgs/rubyaustralia/projects/14) — where contribution issues are surfaced for mentees.
- **Primary repo:** [https://github.com/rubyaustralia/ruby_au &nearr;](https://github.com/rubyaustralia/ruby_au) — the Ruby Australia website, where most current contribution tasks live.

### Email

There is currently **no Ruby Australia email alias for the program**. The current coordinator sends from a personal address. This is functional but fragile — replies go to a personal inbox, and handover means changing the "from" address that mentors and mentees have learned to recognise. See [Open questions](#open-questions).

---

## When a new registration arrives

This is the most frequent piece of work and the most important to get right. The flow is the same for both mentors and mentees.

### 1. Acknowledge quickly

Send a short acknowledgement email so the registrant knows their submission was received. Don't wait until you've made a match — there can be delays.

See [Templates → Acknowledgement of registration](#acknowledgement-of-registration).

### 2. Verify

Check the registrant:

- is a registered Ruby Australia member (via the [Admin Dashboard &nearr;](https://ruby.org.au/admin/dashboard) → User Management),
- has supplied an active and valid GitHub account,
- has joined the Ruby Australia Slack (via [Slack admin &nearr;](https://rubyau.slack.com/admin).

If any of these are missing, assume it's a mistake on our end and give them a chance to clarify or fix it. See [Templates → Verification follow-up](#verification-follow-up).

### 3. Decide whether you can match them

Open the responses spreadsheet. Cross-reference:

- For a new **mentee**: scan the unmatched **mentors** for an alignment between the mentee's "What kind of contributions are you most interested in?" and the mentor's "What areas are you comfortable mentoring in?".
- For a new **mentor**: scan the unmatched **mentees** for the same alignment.

The Assignments sheet tells you who is currently unmatched. To date there have always been more mentors than mentees, so a new mentee can usually be matched immediately, while a new mentor often joins a holding pattern.

### 4a. If you can match them

- Send the [mentor email](#new-match-mentor) and [mentee email](#new-match-mentee).
- Add the pair to the Assignments sheet.
- The convention is that **the mentor reaches out to the mentee first**. The mentee email currently doesn't tell the mentee to expect this — worth either updating the template or being aware that mentees may sit waiting if their mentor is slow to make contact.

### 4b. If you can't match them yet

- Send the [holding email](#holding-no-match-yet).
- Make a mental (or, better, written) note to revisit them when a match becomes possible.
- For unmatched **mentors**, plan to check in monthly to make sure they're still keen — see [Recurring tasks](#recurring-tasks).

---

## Recurring tasks

Things that happen on no particular schedule, or on a loose monthly rhythm.

### Monthly check-in with unmatched mentors

There can be long delays between a mentor signing up and a mentee becoming available. A monthly nudge keeps unmatched mentors warm and gives them a chance to bow out gracefully if their availability has changed.

Currently this is managed informally — the coordinator keeps it in their head. If the program grows, a "last contacted" column on the Assignments sheet (or a separate "Unmatched Mentors" sheet) would make this trackable. See [Templates → Monthly check-in with unmatched mentor](#monthly-check-in-with-unmatched-mentor).

### Recognition

Some participants have requested to be publicly recognised for their work. Each month, you should collaborate with the [Community Outreach Lead 🔒](https://github.com/rubyaustralia/committee/wiki/CommitteeCommunityOutreachLead) to find ways to highlight participants.

### Mentor pairing exceptions

A mentee can have more than one mentor if needed. This has never been required to date, but the option exists and is mentioned in the mentor onboarding email.

---

## Edge cases

### The registrant doesn't appear to be a Ruby Australia member, or isn't on Slack

Send the [verification follow-up template](#verification-follow-up). Assume the mistake is ours.

### A mentor goes quiet

Reach out gently. People's lives change and a mentor stepping back is not a failure of the program. If they need to bow out, thank them, mark them as inactive in your tracking, and look for a replacement for any mentee they were paired with.

### A mentee goes quiet

Similar. The program is volunteer-driven and life happens. Reach out once, and if there's no response after a reasonable time, mark them inactive. Don't chase.

### A mentor wants to take on a second mentee, or a mentee needs a second mentor

Both are fine. Add a row to the Assignments sheet for each pairing.

### A Code of Conduct concern arises

Escalate to the committee per the [Ruby Australia Code of Conduct &nearr;](https://ruby.org.au/policies/code-of-conduct). This is not the coordinator's call to make alone.

### A pull request from a mentee sits unreviewed

The coordinator can nudge in `#org-web` on behalf of the mentee. This is one of the small but important services the role provides — mentees often won't push for themselves.

---

## Templates

These are starting points, not scripts. Adapt them in your own voice. The current tone across all program emails is warm, slightly informal, emoji-light, and collaborative — the program is a partnership with mentors and mentees, not a service being delivered to them.

A general note: replace the bracketed `{placeholders}` before sending. It's embarrassingly easy to send `Hey {first name}` to a real human.

### Acknowledgement of registration

Sent immediately on receiving a new registration, before verification or matching.

```
Hey {first name} 👋

Thanks for signing up to the Ruby Australia Mentored Contributions program — really glad to have you on board.

I've received your registration and I'll be in touch shortly, either with a match or to let you know we're holding your details until a good pairing comes along.

In the meantime, if you haven't already, please make sure you've:
• Registered as a member of Ruby Australia: https://ruby.org.au/users/sign_up
• Joined the Ruby Australia Slack: https://ruby.org.au/slack
• Said hello in the #mentored-contributions channel

Talk soon!
```

### Verification follow-up

Sent when the registrant doesn't appear to be a Ruby Australia member or isn't on Slack. Frame it as our mistake.

```
Hey {first name} 👋

Thanks for signing up to the Mentored Contributions program!

Before I match you up, I just wanted to double-check a couple of things — I can't see you in our records as a Ruby Australia member / on our Slack workspace, but it's very possible I'm looking under a different name or email.

Could you confirm:
• The email address you used to register as a Ruby Australia member (if different from the one you used on the form)
• Your Slack handle on https://rubyau.slack.com

If you haven't joined yet, no worries — you can sign up here:
• Membership: https://ruby.org.au/users/sign_up
• Slack: https://ruby.org.au/slack

Once we've got that sorted I'll get you matched up.

Cheers!
```

### Holding (no match yet)

Sent when there's no aligned mentor/mentee available at the time of registration.

```
Hey {first name} 👋

Thanks again for signing up to the Mentored Contributions program.

We don't currently have a {mentor / mentee} whose interests align with yours, but I've added you to our list and I'll reach out as soon as a good match comes along.

These pairings can sometimes take a little while — please don't read silence as disinterest. I'll check in periodically to make sure you're still keen, and you're welcome to ping me any time at {your email} or on Slack.

In the meantime, you're very welcome in #mentored-contributions on Slack — come say hi.

Cheers!
```

### Monthly check-in with unmatched mentor

Sent to mentors who've been waiting a while.

```
Hey {first name} 👋

Just a quick check-in — you're still on our list of mentors waiting for a match in the Mentored Contributions program, and I wanted to make sure you're still keen.

No pressure either way. If your availability has changed and you'd like to step back (temporarily or otherwise), just let me know. If you're still happy to wait, you don't need to do anything.

Thanks again for putting your hand up.
```

### New match — mentor

Sent to a mentor when a mentee has been matched to them.

```
Hey {mentor's first name} 👋

Thanks again for putting your hand up to mentor — I really appreciate it.

I wanted to let you know that I've matched you with your mentee for the Mentored Contributions trial:
Mentee: {mentee's full name}
Slack: {mentee's Slack handle}
Email: {mentee's email address}

A bit of context that might help:
• {mentee's first name} rates themselves as "{mentee's skill level}"
• They will be looking to commit {mentee's available time} hours per week to development tasks

They're happy to work on:
• {list of mentee's tasks of interest}

{Has the mentee contributed to open source in the past?}

They have said: "{mentee's response to What would you most like to learn or achieve through this program?}"

They would also like you to know: "{mentee's response to Is there anything else we should know when pairing you with a mentor?}"

There are many tasks available on the Ruby Australia website repository: https://github.com/rubyaustralia/ruby_au/issues
There is a #mentored-contributions Slack channel for discussing anything related to the program including what mentees should work on.
While we groom the backlog to ensure tickets have clear scope and directions, should you need clarity on a coding task, please ask in the #org-web Slack channel.

At the moment, coding tasks are the highest priority, but we're very open to other kinds of contributions if something feels like a better fit or a good confidence builder.

Separately, I'd really love to treat this as a collaboration with mentors like you — not just pairing people up, but continually improving:
• the program structure;
• mentor/mentee onboarding; and
• any supporting docs or guidance.

Mentors are expected to offer around 1 hour of support per month. If you feel that this is not enough time, please let me know. Apart from adjusting the expectation, we have spare mentors and I would be happy to allocate a second mentor to {mentee's first name}.

So if you notice anything that feels unclear, clunky, or could work better as you go, please let me know. Your feedback will directly shape how this evolves beyond the trial.

Thanks again — and let me know if there's anything you need to get started 🙏
```

> **Note:** the line "we have spare mentors" assumes there are spare mentors at the time of writing. Check the Assignments sheet before sending — if supply has shifted, soften this line.

### New match — mentee

Sent to a mentee when they've been matched with a mentor.

```
Hey {mentee's first name} 👋

I'm pleased to let you know that you've been matched with one of our mentors, {mentor's first name}.

Mentor: {mentor's full name}
Slack: {mentor's Slack handle}
Email: {mentor's email address}

{mentor's first name} will be in touch shortly to introduce themselves and help you get oriented.

To help you get started, most contribution tasks live in the Ruby Australia website repository here:
👉 https://github.com/rubyaustralia/ruby_au/issues

At the moment, coding-related tasks are the highest priority, but we're very open to other forms of contribution as well — including documentation, accessibility or UX improvements, content, and event-related support.

We generally encourage starting with small, achievable tasks to build confidence with the workflow, then scaling up as you feel comfortable.

If you have any questions, concerns, or things you'd like us to be mindful of as you begin, please feel free to reply — this program is very much a collaboration, and your feedback will help shape how it evolves.

Welcome again, and I'm really looking forward to seeing what you work on!
```

---

## Handing over to the next coordinator

When you're ready to step down:

1. Identify your successor (in consultation with the committee).
2. Walk them through this wiki page in real time, ideally over a call.
3. Ask the President to share editor access on the registration form and responses spreadsheet with the new coordinator.
4. Add them as an admin on the Ruby Australia Admin Dashboard and Slack admin.
5. Introduce them in `#mentored-contributions` on Slack.
6. Email all currently active mentors and mentees introducing the new coordinator and the new email address to reply to.
7. Update this wiki with anything you learned that wasn't captured here.
8. Remove your own access to the form, spreadsheet, and admin tools.

---

## Open questions

Things the trial hasn't yet resolved, or that a future coordinator may want to revisit:

- **Should the program have its own email alias** (e.g. `mentoring@ruby.org.au`)? Currently sent from a personal email, which makes handover awkward and replies harder to track.
- **Should unmatched mentor tracking be formalised?** Currently mental — fine at current volume, fragile if the program grows.
- **Should the credit model be refined?** Currently it isn't formally tracked.
- **Should the mentee email explicitly say "your mentor will reach out"?** The current convention is mentor-initiates, but it's not stated to mentees.

---

## Contacts

- **President:** `president@ruby.org.au` — owns the registration form.
- **Committee:** see [CommitteeRoles 🔒](https://github.com/rubyaustralia/committee/wiki).
- **`#mentored-contributions` on Slack** — program channel.
- **`#org-web` on Slack** — for questions about specific issues on the Ruby Australia website repo.
