---
name: "greenhouse-apply-autofill"
description: "Use when the user sends job links (often Greenhouse job boards) and wants a tailored resume, a warm cover letter, and the online application auto-filled in the built-in browser, stopping before Submit."
---

# Greenhouse apply + autofill

The user sends one or more job links and says something like "write a resume based on these JDs and fill in my info for me". Do the whole flow below, one job at a time, and **never press Submit, never attach files, never send anything**. The user checks each form themselves, then says "next".

> **Setup:** fill in the `<PLACEHOLDERS>` in the "Your profile" box below once, with your own real details.

## Your profile (fill in once)

```
Name (as on forms):  <FIRST NAME> <LAST NAME>
Location line:       <CITY, STATE>
Phone:               <PHONE>
Email:               <EMAIL>
Portfolio link:      <PORTFOLIO URL>
GitHub:              <GITHUB URL>
Education:           <DEGREE, SCHOOL, YEAR, GPA, LICENSES>
Standard experience: <ROLE, ORG, DATES: one approved line each>
Languages:           <LANGUAGES AND LEVELS>
Always-include project: <A PROJECT THAT GOES ON EVERY RESUME>
Address for "where will you work": <CITY. RELOCATION PREFERENCE>
```

## 1. Before writing: did they already apply?
- Follow the job-board-compare skill, Step 3 (Gmail search by exact title, the distinctive part of the title, and the job post id; read every message in grouped "Thank you for applying" threads).
- Also check for a rejection, and for any company email about a per-candidate application limit. If you find one, tell the user plainly before writing anything.

## 2. Resume and cover letter
- One resume and one cover letter per job, each fitted to that JD. Title them like `<Name> Resume – <Company> <Role>` / `<Name> Cover Letter – <Company> <Role>` (no style labels such as "warm version").
- Resume: use a clean, standard format (for example the Harvard FAS master's resume guide). Header: `<City, State> · <Phone> · <Email> · Portfolio · GitHub`.
  - Use the profile box above for education, standard experience lines, languages and the always-include project.
- Cover letter: warm and personal, short plain sentences. Open with why *this* job, include one real personal moment, close honestly but hopefully, and sign off "Warmly,\n<Name>".
- **Never invent or overclaim.** Rephrasing real experience to fit the job is fine. If you're unsure whether something happened, ask or leave it out.

### Telling the user's story
- Ask the user once for their real path into the field and the themes they want to come through, then reuse them. Don't open with a cliché ("A year ago I was a…").
- Use small, real builds from their own repos and portfolio as proof. Nothing made up.
- Emoji: at most one, at the very end, if the user likes that.

## 3. Autofill the Greenhouse form (built-in browser)
Load the built-in-browser skill first. Use `browser_repl`, and open each job in its own tab: `let t = await browser.tabs.create(url,{active:true}); const pg = t.page;`. If access is refused, request site access for job-boards.greenhouse.io (scope "site").

First list the labels on the page, then fill:
- First Name / Last Name / Email from the profile. Greenhouse sometimes doubles the first name: after filling, check `inputValue()`, and if it's wrong, `clear()` then `fill`.
- Country: use `pg.locator("#country")` (the role locator matches 2 elements). Click it, fill "United States" (or the user's country), then click the option `/^United States/`. Then fill the phone.
- Website = portfolio link; GitHub URL = GitHub link. Leave LinkedIn and Publications empty unless the user gives them.
- "Why <Company>?" = the latest essay the user approved (200–400 words).
- Additional Information = this job's cover letter text (plain text).
- Technical questions (e.g. "most complex thing you've built with an LLM"): use only real projects from the user's resume and repos. Flag any line they should double-check.
- Dropdowns: click the combobox by its exact name, click the option by regex, and check the result via `[class*=single-value]`. Answer only what the user has told you is true. Never answer Yes just to get through ("Interviewed here before?" is No unless they say otherwise).
- Visa sponsorship, start date and voluntary self-ID (gender, race, veteran): fill only from what the user says in the current chat. Otherwise leave them blank for the user.
- Re-read every value after filling and report it.

## 4. Stop and report
- List exactly what you filled and what's left for the user: attaching the resume (and the cover letter file if there's an upload), anything unanswered, then **Submit**. That click is theirs, never yours.
- Watch for "user clicked or pressed keys" warnings: they may be editing, so don't overwrite their changes.
- Wait for "checked / next" before moving to the next job.
