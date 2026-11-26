# AGENTS.md

Rules for any AI coding agent working in this repository.

**This is a PUBLIC repository.** Everything you commit is immediately world-visible. When in doubt, leave it out.

## Commit messages

- Short, imperative **English** subject line only (e.g. `Add inventory tools section to setup guide`). No body unless truly necessary, no attribution footers.
- One logical change per commit: a content update and its matching changelog entry belong in the same commit.

## Confidentiality — hard rules

Never commit, in any file, anything from this list:

- **Credentials**: access keys (`ak_…`), secrets, tokens, passwords, customer email addresses. Example keys in docs must be obviously fictional (`ak_xxxxxxxx` or `ak_9xK4m************`), never a real credential.
- **Customer-identifying data**: customer/company names, emails, account or client IDs, order/invoice/PO numbers.
- **Internal infrastructure**: internal IPs, ports, hostnames, deploy paths, internal repository names or paths, internal tooling URLs.
- **Internal working material**: task notes, AI session transcripts, scratch files, internal document titles or knowledge-base links, WIP drafts.

## Scope discipline

- Commit only files that serve the external reader (setup guide, changelog, indexes, reference docs).
- Before committing, review `git diff --staged` hunk by hunk; if anything reveals internal information or unrelated work, remove it before committing.
- Keep repo root clean: no generated helper scripts, no editor artifacts, no OS junk files.

## Publishing a change

1. Update the affected document(s).
2. Add an entry at the top of `CHANGELOG.md` (date + Added / Changed / Removed / Fixed).
3. If the setup guide changed, bump its version footer.
4. Sync `llms.txt` when files or links change.
5. Branch + PR into `master` per house rules; `master` is what the public audience reads, so never push broken or partial states.
