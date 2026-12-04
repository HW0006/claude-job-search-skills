---
name: "find-my-document"
description: "Use when the user asks to find, locate or pull up a document, file, attachment, link or past message (e.g. 'find my resume', 'where's that PDF from Lambda', '找那個文件')."
---

# Find My Document

Search every connected source automatically, all at once, and return the best match with a direct link. Don't ask which app it's in.

## 1. Pull keywords from the request
- Topic words (resume, portfolio, notebook, invoice, cover letter…)
- Person or company
- Time hints ("last week" → date filter)
- File type (PDF, slides, Colab, sheet)
Requests may come in more than one language, so search both when the topic is bilingual.

## 2. Search all sources in parallel (one turn)
**Google Drive** (`search_files`)
- `title contains '<kw>'` OR `fullText contains '<kw>'`
- Add `mimeType` for the type (Docs: application/vnd.google-apps.document, Slides: ...presentation, PDF: application/pdf, Colab: contains 'colab' or 'ipynb').
- `orderBy: modifiedTime desc`, `excludeContentSnippets: true` on the first pass.
- Include `sharedWithMe = true` when someone else may have sent it.

**Gmail** (`search_threads`, view THREAD_VIEW_SUMMARY)
- `<kw> (has:attachment OR has:drive OR has:document)`
- Use `filename:pdf` / `filename:<kw>` for attachments, `from:` / `to:` for people, and `newer_than:` for time.
- Also search `in:sent <kw>` (things the user sent out, like applications and resumes).
- To get the actual attachment or link, call `get_thread` on the best hit. Copy email addresses only from get_thread, never from previews.

**Slack** (`slack_search_public_and_private`)
- Keywords + `has:file` or `has:link`.

**Claude artifacts** (`list_artifacts` with `query`)
- Resumes, cover letters and docs made in earlier Claude chats.

**Computer folders**: only if a folder is connected (`device_list_dir`).

## 3. If nothing matches
Broaden once: drop the date and type filters, try synonyms (CV ↔ resume, deck ↔ slides, 履歷 ↔ resume), and search fullText instead of title. Then say plainly what was searched and that nothing turned up.

## 4. Answer format
- **Best match first**: name, where it is (Drive / Gmail from X on date / Slack / artifact), last-modified date, and a clickable link.
- Then up to 3 other candidates, one line each.
- If there are several versions (e.g. multiple resumes), say which is newest.
- Optional: list any "canonical" documents here (e.g. the user's main portfolio link) so they always win.

## Rules
- Read-only: never move, trash, share, forward or reply while finding.
- Skip automated codes and sign-in emails.
- Be direct; skip the long account of the searching.
