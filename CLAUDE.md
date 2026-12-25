# CLAUDE.md

A static ski trip planner (`index.html`, `routes.json`, `borders.json`), a guide (`guide.html`) and a catalog of customised plans (`catalog.html`, `plans/`). It has no build step and is served by GitHub Pages from `main`.

## Privacy rules (always)

- No personal information in any file, commit, plan or catalog entry: names, emails, phone numbers, social media profiles, booking references, home addresses. Group size and ages are fine.
- Commit only with the repo's local identity, which is already set in `.git/config` and enforced by a pre-commit hook. Don't change or override it.
- Commit trailers: only `Co-Authored-By: Claude <noreply@anthropic.com>`. **Never add a `Claude-Session:` link** or any other link to a conversation.
- Push with `git push origin main`. The remote uses an SSH alias with a deploy key. Don't use `gh` to write to this repo, because it is logged in as a different account.

## Creating a plan from a request

When asked to "make a plan from issue #N" (or from pasted request text):

1. **Read the request.** Get the issue with `curl -s https://api.github.com/repos/random-bits-drawer/ski/issues/N` (public, no auth). If it contains personal information, stop and tell the user before doing anything else.
2. **Propose first.** Summarise the request and propose a plan:
   - the id: short, no names, e.g. `ath-dolomites-feb-2027`
   - airports, resorts and dates
   - what changes in the page

   Wait for the user's OK.
3. **Copy the planner.** `mkdir plans/<id> && cp index.html routes.json borders.json plans/<id>/`, then edit only the copy.
   - Keep Greek and English in step (`I18N`, `GR`).
   - Update the title, subtitle and the `og:` tags (`og:url` = `https://random-bits-drawer.github.io/ski/plans/<id>/`).
   - Every resort needs a route from every airport in `routes.json`, or the page breaks. Get routes from the public OSRM router (`router.project-osrm.org`), one request per second, and avoid passes that close in winter.
   - Every price, flight and time needs a source and the date it was checked. Mark estimates as estimates. Never invent flights.
4. **Test.** Run `python3 -m http.server` from the repo root and open `/plans/<id>/`. Check:
   - both languages
   - the map loads
   - every airport and resort combination renders
   - no console errors
5. **Add it to the catalog.** Add an entry to `plans/plans.json`, using the first entry as the template:
   - `url`: `plans/<id>/`
   - `added`: today's date
   - `issue`: the issue number
   - `from`, `month`, `countries`, `days`, `level`
   - `title`, `summary`, `group`, `when` and `prompt`: each in `el` and `en`

   `prompt` is the request rewritten as a general, reusable prompt.
6. **Commit and push** after the user's OK. Then give the user the plan URL and a short comment to paste on the issue in Greek and English. Claude can't comment on the issue.

See `plans/README.md` for the same steps written for people.
