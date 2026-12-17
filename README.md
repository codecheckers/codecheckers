# Codecheckers Team

This repo collects all information about people conducting CODECHECKs as part of the [CODECHECK community](https://codecheck.org.uk/guide/community-workflow).

## Find a codechecker

You can take a look at the codecheckers table, [`codecheckers.csv`](codecheckers.csv) to find a suitable codechecker.
GitHub even provides a nice [search function](https://help.github.com/en/github/managing-files-in-a-repository/rendering-csv-and-tsv-data) for the file.
Consider skills earlier in the list to be more advanced, later ones to be less strong.
If you have a good candidate, please check the codechecker is currently not busy with too many CODECHECKs already (see assigned issues in the [CODECHECK register](https://github.com/codecheckers/register/)).

Alternatively, you can @-mention the codecheckers team with [`@codecheckers/codecheckers`](https://github.com/orgs/codecheckers/teams/codecheckers) in the issue for managing the codecheck and ask around for interested codecheckers by adding `@codecheckers/codecheckers` to an issue comment.

Finally, you can ask the author for recommendations, start an open call for codecheckers on Twitter, et cetera.

## Early career researcher (ECR) status

The last two columns of [`codecheckers.csv`](codecheckers.csv) record whether someone is an early career researcher, i.e., within eight years of the award of their PhD and not yet transitioned to an independent researcher.
We track it because some programmes and funders ask us to involve ECRs, and because it is a moving target: nobody's ECR status is permanent, so a plain yes/no goes stale silently.

Instead of a boolean, we record **when the status ends** and **when we last established it**:

| Column | Meaning |
| --- | --- |
| `ecr_until` | `YYYY-MM` - the month the eight-year window closes. Somebody is currently an ECR if this is in the future. |
| | `open` - is an ECR, but no end date can be determined yet, e.g., because the PhD is still ongoing. |
| | `expired` - is not an ECR, but no date is available to say since when. This includes people without a PhD who do not plan one. |
| | `NA` - unknown, we have never established it. **`NA` never means "no".** |
| `ecr_checked` | `<YYYY-MM>;<source URL>` - when the value was last established and what it is based on, either the person's ORCID profile (which carries the PhD date) or their registration issue (where they told us themselves). `NA` if never established. |

So "who is currently an ECR?" is `ecr_until` being `open` or a month in the future, and "whose entry needs a fresh look?" is `ecr_until` being `NA`, or an `ecr_checked` date that is more than a year old.
Note that the eight-year window is a guideline, not a rule: career breaks such as parental leave normally extend it, so a date in `ecr_until` may be adjusted by hand - please just tell us.

## Fediverse accounts

All three lists have an optional `fediverse` column with the person's Mastodon or other fediverse account, written `@user@instance`, e.g. `@codecheck@fediscience.org`, the CODECHECK account.
When a CODECHECK certificate is announced on the fediverse, the people who worked on it are mentioned by this account (see [codecheckers/register#217](https://github.com/codecheckers/register/issues/217)).
The column is empty unless the person told us their account; to add or change yours, open an issue or a pull request.

## Institutional codecheckers

Not everybody in the [Codecheckers Team](https://github.com/orgs/codecheckers/teams/codecheckers) is a volunteer.
Some people conduct CODECHECKs as part of their job, e.g., as research software engineers or as part of an institutional reproducibility programme, and they are members of the organisation so they can take on and submit checks for their institution.
They are recorded in [`institutional-codecheckers.csv`](institutional-codecheckers.csv) with their name, GitHub handle, ORCID and the institution they codecheck for - the file exists so that org membership without a corresponding entry in `codecheckers.csv` is documented rather than confusing.
The ORCID is what connects a row to the person's checks in the [CODECHECK register](https://codecheck.org.uk/register/), which identifies codecheckers by ORCID, not by GitHub handle.

Institutional codecheckers do not go through the volunteer sign-up below; they are usually onboarded as part of setting up the collaboration with their institution.
Someone can be in both lists, e.g., when they registered as a volunteer and later also codecheck as part of their role.
Please do not contact institutional codecheckers with requests for volunteer checks - they pick up the work assigned within their institution.

## AGILE codecheckers

The [Reproducible AGILE](https://reproducible-agile.github.io/) initiative runs the reproducibility reviews for the annual [AGILE conference](https://agile-online.org/).
Its reviewers conduct CODECHECKs as part of that programme rather than as volunteers, so most of them never sign up via the process below.
They are recorded in [`agile-codecheckers.csv`](agile-codecheckers.csv) with their name, GitHub handle and ORCID.

As with the institutional list, overlap with `codecheckers.csv` is allowed and expected, and the ORCID is what links a row to that person's certificates in the register.
Please do not contact AGILE codecheckers with requests for volunteer checks - they review the submissions assigned to them by the initiative.
New reviewers are onboarded by the Reproducible AGILE team, see the [`reproducible-agile`](https://github.com/reproducible-agile) organisation.

## Checks on changes to the lists

Every pull request, and every push to `master`, that touches one of the three lists is checked by the [check lists](.github/workflows/check-lists.yml) workflow.
Only the rows that are new or changed are checked.
To check every row of the three lists, start the workflow by hand: *Actions*, *check lists*, *Run workflow*.
The check fails for a row that is insufficient or contradicts itself or another row, e.g., an `ecr_until` without the source in `ecr_checked`, an empty `fields` column, a handle or ORCID that does not exist, or a second row for the same person.
What it found is in the summary of the workflow run.

The workflow runs [chekhov](https://github.com/codecheckers/chekhov) as a command line tool, so you can run the same check yourself, from a chekhov checkout:

```bash
go run ./cmd/chekhov lists check --online <path to this repository>
```

Without `--base <old checkout>` this checks every row, as a run started by hand does.

## Sign up

If you want to [get involved](https://codecheck.org.uk/get-involved) as a codechecker, we need to run through the following steps:

1. Codechecker (you!) opens an issue **[using this link](https://github.com/codecheckers/codecheckers/issues/new?assignees=nuest&labels=registration&template=codechecker-registration.md&title=Register+as+codechecker)** (with an issue template)
2. Community manager makes sure all required information is there
3. Community manager invites the new codechecker to the [Codecheckers Team](https://github.com/orgs/codecheckers/teams/codecheckers) (Note: the team page is not public)
4. Communtiy manager welcomes the new codechecker
5. Communtiy manager saves information in the "database" and closes the issue with the commit

------

[About CODECHECK](https://codecheck.org.uk/)
