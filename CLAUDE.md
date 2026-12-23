# lazerg/lazerg

GitHub profile README. `README.md` is the only content that matters, it renders on https://github.com/lazerg.

## Rules

- "Latest contributions" is three HTML tables, each one row of three columns (`<th width="33%"><code>owner/repo</code></th>`
  headings, then `<td valign="top">` cells holding a markdown list with a blank line before and after it). One column
  per watched repo, in this fixed order:
  - Row 1:
    1. `php/php-src`: the 10 most recently merged PRs by this account, hard cap of 10.
    2. `symfony/*`: the 10 most recently merged PRs by this account across `symfony/symfony` and every other
       `symfony/*` package (e.g. `symfony/ai`), hard cap of 10. Entries from a non-core package use `symfony/pkg#N` as
       link text.
    3. `laravel/framework`: the 10 most recently merged PRs by this account, hard cap of 10.
  - Row 2:
    1. `grafana/grafana`: the 10 most recently merged PRs by this account, hard cap of 10.
    2. `ClickHouse/ClickHouse`: the 10 most recently merged PRs by this account, hard cap of 10.
    3. `prisma/orm`: the 10 most recently merged PRs by this account, hard cap of 10.
  - Row 3:
    1. `nodejs/node`: the 10 most recently merged PRs by this account, hard cap of 10.
    2. `vuejs/core`: the 10 most recently merged PRs by this account, hard cap of 10.
    3. `react/*`: the 10 most recently merged PRs by this account across `react/react` and `react/react-native`, hard
       cap of 10. Entries from `react/react-native` use `react/react-native#N` as link text.
- Sort each section by merge date, newest first. That is the only sort key.
- Format per entry: `- [#N](url): title`.
- To refresh a section: `gh search prs --author=lazerg --repo=<owner/repo> --merged --json number,title,url`, then
  `gh pr view <n> --repo <owner/repo> --json mergedAt` per PR to get the real sort key (search results' `updatedAt`
  is not reliable for ordering).
- Keep the rest of the file (intro, contact line, profile-view badge) as-is unless explicitly asked to change it.
