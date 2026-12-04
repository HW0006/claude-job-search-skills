---
name: "job-email-watch"
description: "Use when the user asks about a job application email, whether they already applied or were rejected, or wants their job-email alerts set up, checked or changed."
---

# Job email watch

The user applies to many jobs. This skill covers three jobs: answering "did I apply to X?", reading a job email accurately, and keeping two alert tasks running. It needs a connected Gmail.

## 1. Accuracy rules (most important)

Template emails are easy to over-read. Always:

- Report only what the email literally says. Add no encouragement or claims the email doesn't support (e.g. "you made it far", "most applicants don't").
- Template phrases are not facts. "Thank you for interviewing" or "we considered you closely" in a rejection do NOT prove an interview happened. Only say the user interviewed if Gmail has a real interview invite or scheduling email for that same role. Otherwise say: "The email mentions interviewing, but I found no interview invite, so this is likely template wording."
- Any rejection wording means it's a rejection, even if the rest sounds warm: "disappointing news", "sorry", "we're sorry to say", "unfortunately", "regret", "not pursuing your candidacy", "not moving forward", "other candidates", "not selected", "position has been filled", "no longer under consideration", "not a match at this time", "wish you the best in your search", "encourage you to apply to other positions".
- If you're unsure what an email means, quote the key line (under 15 words) and say you're unsure.
- Be direct. Don't soften bad news.

## 2. "Did I already apply to X?"

1. If the user keeps a list of applications (in memory or a doc), read it.
2. Search Gmail. Role titles are usually only in the email body, not the subject:
   - `"<exact role title>"`
   - `("thank you for applying" OR "application received" OR "your application") newer_than:90d`
   - Greenhouse confirmations come from `no-reply@us.greenhouse-mail.io` and are often grouped into one thread. Open the thread with `get_thread` and read every message.
   - Other systems (Workday, Oracle, Lever) have their own senders; search those too.
3. Also search for a rejection for that role (rejection words above). If they were already rejected, say so before writing any resume, so they don't resend too fast.
4. Answer plainly: applied (date and time in the user's time zone) / not found / rejected. Mention if it could have been sent from another email address.

## 3. Summarizing a job email the user pastes

- One-line bottom line first (e.g. "Rejected for <role> at <company>").
- Then 2–4 bullets of what it literally says.
- Check Gmail before claiming anything about stage (interviewed, shortlisted).
- One concrete next step.

## 4. The two alert tasks (scheduled tasks)

The idea: hear about a YES the first moment possible; hear about rejections only at a few set inbox-check times. Use `list_triggers` to find existing tasks before creating new ones. Never duplicate.

| Task | Schedule | Reports |
|---|---|---|
| **Job YES instant alert** | hourly (fastest allowed) | Only yeses: interview invite, availability request, recruiter wants to talk, phone screen, assessment, offer. Push notification starting "🎉 YES:". Silent otherwise. |
| **Job application update alert** | e.g. `CRON_TZ=<Your/Timezone> 55 8,12,17 * * *` (~9 AM, 1 PM, 6 PM) | Rejections ("❌ Rejected:") and other status changes, plus yeses as a backup. Looks back to the previous check plus 15 min overlap. Silent if nothing. |

Both prompts must include the accuracy rules and rejection word list above, be read-only (never reply, archive, label, delete or send), and have push notifications on. Each notification item: company, role, what happened, what the user must do, any deadline, Gmail link.

Notes:
- How loud the push is gets set on the phone (iPhone: Settings → Notifications → Claude → Sounds, Time Sensitive, Persistent banners; Android: High/Urgent importance, override Do Not Disturb).
- If the user changes times or rules, update the existing task with `update_trigger` (keep its full prompt; replace the whole text).
