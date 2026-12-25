# Plans

Customised copies of the planner, one folder per plan, listed in [`plans.json`](plans.json) and shown on the [catalog page](https://random-bits-drawer.github.io/ski/catalog.html).

## From request to plan

1. **Get the request.**
   - **From a GitHub issue** (the "Request a ski plan" form): read it and remove any personal information before you go on. To remove it, edit the issue, or hide the comment if someone else wrote it.
   - **From a message** (Facebook or elsewhere): open the issue yourself and copy in only the trip details. Leave out the sender's name and profile, and anything else that could identify them.
2. **Make the folder.** Pick a short id with no names in it, for example `ath-dolomites-feb-2027` or `skg-family-tyrol-mar-2027`. Then:

   ```sh
   mkdir plans/<id>
   cp index.html routes.json borders.json plans/<id>/
   ```

3. **Customise it.** Open an AI tool in `plans/<id>/`. Give it the first message from the [guide](../guide.html) and then the request. Check the plan it proposes before it changes anything. Every price and flight it adds needs a source and a date.
4. **Test it** with `python3 -m http.server` from the repo root, at `http://localhost:8000/plans/<id>/`. Check:
   - both languages work
   - the map loads
   - the totals add up
   - the browser console shows no errors
5. **Add it to the catalog.** Add an entry to `plans.json`, using the first entry as the template:
   - `id`
   - `url`: `plans/<id>/`
   - `added`: the date
   - `issue`: the issue number
   - `from`: IATA code
   - `month`: `YYYY-MM`
   - `countries`: ISO codes
   - `days`
   - `level`: `beginner`, `intermediate`, `advanced` or `mixed`
   - `title`, `summary`, `group`, `when` and `prompt`: each in `el` and `en`

   `prompt` is the request as a reusable prompt that others can copy. Write it in general terms, without names or anything else personal.
6. **Commit and push**, then post the link in the issue and close it.

## Rules

- No personal information anywhere: names, emails, phone numbers, social media profiles, booking references, home addresses, or photos of people. Ages and group size are fine.
- Prices are snapshots. Each plan says when its prices were checked.
- Don't change a plan after it's published, except to fix errors or remove personal information. A new trip gets a new plan.
