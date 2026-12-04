---
name: "job-board-compare"
description: "Use when the user wants their applied jobs compared against a company's job board, or asks whether they already applied to a specific role: status, pay ranges, and the highest-paying roles they haven't applied to."
---

# Job board compare

The user wants one view of: every job they applied to, its real status, its pay range, and the highest-paying open roles they have NOT applied to yet. This skill is built for companies that hire through Greenhouse.

Cloud shells and simple web fetchers often can't reach Greenhouse (proxy and robots blocks), so do all fetching in the **built-in browser** on the user's computer (load the built-in-browser skill first, and its tools with one ToolSearch call).

## Step 1: Their applications (MyGreenhouse)

1. Open `https://my.greenhouse.io/applications` in the built-in browser.
2. If it lands on `/users/sign_in`, call `browser.show()` and ask the user to sign in themselves. Never type sign-ins or codes yourself. Wait for their "done".
3. The page lazy-loads only ~6 cards, so don't scroll-scrape. Read the JSON the page itself uses, from inside the page with `page.evaluate` and a same-origin `fetch`:
   - `/applications.json?page=N&active_only=true` → `j.active.applications` (loop pages until you have `j.total_applications`)
   - `/applications.json?page=1&inactive_only=true` → `j.inactive.applications`
   - Useful fields: `company_name`, `job_title`, `job_post_id`, `job_post_url`, `applied_at`, `inactive`, `sharingStatus`, `stages`. Drop `description` and `company_logo_url` before printing (too long).
4. `stages` is usually empty and the page says "Not sharing updates". That means the company doesn't share status there. It does NOT mean the user is still in the running.

## Step 2: Real status from Gmail

Follow the accuracy rules in the job-email-watch skill: report only what emails literally say; any rejection wording means rejected; template phrases aren't proof of interviews.

- Rejections: `after:<earliest applied date> from:greenhouse-mail.io ("not to move forward" OR "won't be proceeding" OR "other candidates" OR unfortunately OR regret OR "not moving forward")`. Open each thread with `get_thread` and match it to a role by name.
- Per-candidate limits: some companies send a follow-up saying they only review a limited number of applications per candidate in a set period. These emails often name no role. Count them and compare their dates with the user's applications to that company (they usually arrive soon after each application). If the counts line up, say the matching applications are likely not being reviewed. Make clear this is your inference, not what the email says.
- Also search companies that don't use Greenhouse, by their recruiting sender address.

## Step 3: "Did I already apply to this one?" (email double-check)

Run this whenever the user names a specific role, and for every role you're about to list as "not applied". MyGreenhouse alone isn't enough: an application can be missing there but still be in Gmail.

1. Gmail, with `includeTrash: true`:
   - the exact title in quotes, and its distinctive part on its own (e.g. `"Research Engineer, RL Engineering"` and `"RL Engineering"`)
   - the job post id in quotes (e.g. `"4952051008"`)
   - Greenhouse confirmations are often grouped several to a thread, with the role named only in the body, so open the thread with `get_thread` and read every message.
2. Check the MyGreenhouse list from Step 1 for the same `job_post_id`.
3. Look for a rejection for that role too. If they were already rejected, say so first, so they don't resend too fast.
4. Answer plainly: **applied** (date and time, user's time zone), **rejected** (date), or **not found**. With not found, say: (a) which similar-named roles they DID apply to, since similar titles are easy to mix up; and (b) that it could be under another email address you can't check.
5. If the company has sent a limit email (see Step 2), add that a new application probably won't be reviewed right now.

## Step 4: Pay and openings from the job board

1. In the built-in browser open `https://boards-api.greenhouse.io/v1/boards/<board>/jobs?content=true` (the board is the slug in `job-boards.greenhouse.io/<board>`). Don't print the tab snapshot (too large); work through `page.evaluate`.
2. In the page: `JSON.parse(document.body.innerText)`, then for each job decode `content` **twice** (it's double HTML-encoded; decode with a textarea's innerHTML→value), strip the tags, and pull the salary with:
   `/\$\s?([\d,]{5,})\s*(?:USD)?\s*(?:[-–—]|to)\s*\$?\s?([\d,]{5,})/g`, keeping the range with the highest top number ≥ 50,000.
3. Compare by `job_post_id`. Applied ids that aren't on the board → "no longer posted".
4. Before calling any role "not applied", run the Step 3 email check on it (at least the top roles you list).
5. Job links: `https://job-boards.greenhouse.io/<board>/jobs/<id>`.

## Output

Plain and short, in this order:
1. One headline line (how many applied, how many rejected, any yes, any limit warning).
2. **⚠️ Warnings** first (e.g. an application limit).
3. **❌ Rejected**: table with role, company, rejection-email date.
4. **Applied, highest pay first**: role and pay range; list "no longer posted" roles separately.
5. **⏳ Waiting**: roles with no reply, grouped by company, with applied date.
6. **Highest-paying roles not applied to** (email-checked): grouped by pay range with links, then the highest-paying non-research roles.
7. One honest, concrete next step. Say plainly when top-paying roles need senior experience the user doesn't have, or when a company's limit means new applications probably won't be reviewed. Don't push more applications to the same company after a limit email.

For a single "did I apply to X?" question, answer with Step 3 alone; no full report.

Rules:
- Pay = the posted annual salary range on the job post, read today. Say that.
- Use the user's time zone.
- Read-only: never reply to, label, archive or send emails; never change anything in the user's Greenhouse account (no marking, no withdrawals).
- Close the board-API tab when done; leave the user's MyGreenhouse sign-in alone.
