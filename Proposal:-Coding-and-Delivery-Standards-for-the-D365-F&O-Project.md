
* Status: Draft for discussion
* Owner: Mohammed Ahad
* Scope: Git workflow, commit and PR conventions, pipeline checks, and release notes for the D365 Finance & Operations repo (Azure DevOps).
* Commit format: [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)

## 1. Why

Commit history and PR titles are what the release notes, the change record, and the next developer read. Right now they vary a lot. Some examples from the `test` branch:

- Good: "Fix build: remove reference to missing DCFPSAProjInvoice report"
- Good: "Merged PR 47: Exclude purchase agreement POs from received-not-invoiced cost"
- Weak: "Updated PrintMgmtReportFormatPopulator_DCF_Extension.xml"
- Weak: "cosmetic chnages" (typo, no detail)
- No work item link on most commits

The effect: release notes can't be generated cleanly, changes are hard to trace to tickets, and a bad change can reach `test` before anyone checks it.

Goal: make every change to `test` and `main` traceable, readable, and built before it merges, with the minimum process that does this.

## 2. Proposed standards

### 2.1 Branches
- `main` is production-ready. `test` is the UAT branch. Both are protected.
- Work happens on short-lived branches named `feature/<work-item>-<short-description>` or `fix/<work-item>-<short-description>`.
- Delete branches after merge.

### 2.2 Pull requests
- Every change to `test` or `main` goes through a PR. No direct pushes.
- Merge with **squash merge**, so one PR becomes one commit on the branch.
- PR title is the commit message. Write it as the change, not the file name.
- At least one reviewer approves before merge (a second person for PRs touching X++ objects that other teams use, if that applies).

### 2.3 PR title format
We follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). Read that page for the full rules. This section lists only the choices made for this project.

Pattern: `<type>(<scope>)<!>: <subject> (#<work item>)`

- **Types** (use only these): `feat`, `fix`, `perf`, `refactor`, `build`, `revert`, `docs`, `test`, `chore`.
  - Release notes group `feat` as Features, `fix` as Fixes, `perf` as Performance, `refactor` as Maintenance, `build` as Build, and `revert` as Reverts. `docs`, `test`, and `chore` are hidden by default.
  - If unsure between `fix` and `refactor`, use `fix` when a user would notice a difference.
- **Scope** is the X++ model the change belongs to, for example `(DUCO_FHF)` or `(ProjMargin)`. Scopes must match the model list in the solution. Team to confirm the list (see section 6).
- **Subject** is imperative, 72 characters or fewer, lowercase after the colon, no full stop.
- **Work item** in parentheses at the end, for example `(#510)`. Required for every PR.
- **Breaking changes** get `!` after the type or scope, and a `BREAKING CHANGE:` footer in the description explaining the manual step.
- Examples:
  - `fix(ProjMargin): exclude agreement POs from received-not-invoiced cost (#47)`
  - `feat(DCFPSA): add certified-to-date column to project invoice report (#510)`
  - `fix(DCFPSA)!: change posting period key, requires data upgrade (#530)`
- Avoid naming only a file. Example to avoid: `Updated PrintMgmtReportFormatPopulator_DCF_Extension.xml`.

### 2.4 Commit messages
Commits inside a PR are free-form, but the subject follows the same format as a PR title (section 2.3). Squash merging means the PR title is what reaches the branch.

- Body (optional): why the change was needed, and anything a reviewer must know.
- Breaking changes: add a `BREAKING CHANGE:` footer in the body.

### 2.5 Work items
- Every PR links to a work item. The Azure DevOps "Required work item" branch policy enforces this.
- Work item IDs appear in branch names, PR titles, and commits. This is how release notes link back to tickets.

### 2.6 Build and validation
- A PR validation pipeline builds each PR before it can merge. It fails the PR if the X++ build breaks.
- A PR title check runs in the same pipeline. It fails the PR if the title doesn't match section 2.3.
- Both checks are set as required status checks on `test` and `main`.

### 2.7 Release notes
- The release build creates `RELEASE_NOTES.md` from the merged PR titles since the last build tag.
- The notes are published as an artifact and attached to the LCS asset and the change record.
- Each build is tagged `build/<build number>` so the next notes start from there.

Why release notes are needed:
- **Change control.** They show what went to UAT and PROD, and when. Approvers and auditors need this record.
- **Targeted testing.** Testers know which areas to retest instead of the whole system.
- **Rollback decisions.** When PROD breaks, the notes show which build introduced which change.
- **Communication.** Users and support hear about changes before they see them.
- **Traceability.** Each note links to a work item and a PR.

Why generated notes are better than hand-written ones:
- **Complete.** Nothing is forgotten, because the notes come from the merged history.
- **Consistent.** Every release has the same structure.
- **Fast.** The notes are ready when the build finishes, with no manual editing.
- **Accurate.** They reflect what merged, not what someone remembers.

Generated notes are only as good as the titles, which is why sections 2.3 and 2.10 matter.

### 2.8 Code conventions (to be agreed)
This section needs input from the team. Suggested topics, not decided yet:
- X++ naming (classes, methods, labels, table fields).
- Where custom objects go (model names, extension prefixes).
- Label and translation use.
- Error handling and logging.
- Report and form changes that affect other models.

### 2.9 D365 impact flags
Some changes need work outside the code. The PR template asks the author to tick these, and the release note line carries them forward so the person deploying knows what to do after the update:
- Data upgrade or manual data fix needed
- Security role, privilege, or duty change (roles must be re-assigned)
- New or changed labels (translation work)
- Number sequence, parameter, or setup change
- Integration or endpoint change (Retail, Dataverse, data entities)
- Post-deployment configuration needed (see below)

**Post-deployment configuration:** list every setting, parameter, or task that must be done after the update is applied, for example "set the new posting profile in Ledger parameters" or "enable the batch job for the margin refresh". Put each one in the PR's release note line, so the person deploying knows what to do and can tick it off.

Conventional Commits with X++ model scopes is used rather than semantic versioning, because LCS packages are versioned by build name and date, not by a product version the team controls.

### 2.10 Pull request template
Every PR opens with the same template, stored in `.azuredevops/pull_request_template.md` (full text in Appendix A). The template is there because:

- **Reviewers get the same information every time.** Without it, a PR can arrive with no test steps, no ticket, and no context, and the reviewer has to ask.
- **The release note is written once, by the author.** The author knows what changed and what to tell testers. Asking for the release note line in the PR means the notes are complete when the build runs, with no chasing at release time.
- **D365 impact is caught before merge.** The checklist asks about data upgrades, role changes, and labels (section 2.9), so these don't surface for the first time in PROD.
- **Testing is recorded, not assumed.** A PR states how it was tested, so UAT knows what to repeat and what is already covered.
- **It costs little.** A few checkboxes take a minute to fill in, and they save the longer back-and-forth that comes later.

The template is a starting point. It should change when the team finds a field that is always blank or a question nobody answers.

## 3. Rollout

| Phase | What | Effort | Why this order |
|---|---|---|---|
| 1 | Branch policies: require PRs, squash merge, required work item | Low (settings only) | Fixes most of the traceability gap immediately |
| 2 | PR title check in a pipeline, set as required | Low (one small pipeline) | Keeps titles readable for notes |
| 3 | PR validation build (build before merge) | Medium | Stops broken builds reaching `test` |
| 4 | Release notes and build tagging | Medium | Needs phases 1 and 2 to produce clean notes |
| 5 | Fix the nightly schedule (it targets `master`) | Low | Current schedule may never run |
| 6 | Code conventions (section 2.8) | Ongoing | Needs team agreement first |

Phases 1 and 2 can start this week. Phases 3 and 4 follow once the team has used the title rules for a sprint.

## 4. What this does not change
- Existing history stays as it is. The rules apply from the first PR after rollout.
- Developers can still use any commit style inside a branch. Only the squash-merged PR title must follow the format.

## 5. Success measures
- Share of PRs with a work item link (target: 100% after phase 1).
- Share of PR titles that pass the format check (target: 100% after phase 2).
- Release notes generated without manual editing (target: first release after phase 4).
- Broken builds caught before merge (count of PRs that fail the validation build).

## 6. Open questions for the team
1. Should PRs need one reviewer or two?
2. Who can change branch policies?
3. Is the nightly build still wanted? If so, which branch should it build?
4. Which work item type do you use for bugs versus features, and does the title format need to differ?
5. Who owns the code conventions section (2.8)?
6. Should the PR title check reject titles without a type, and do we need the `revert` type or a separate rule for reverted PRs?
7. Which model names become the scopes (section 2.3), and who keeps the list current when a model is added?
8. Should `docs`, `test`, and `chore` appear in release notes, or stay hidden?
9. Do breaking changes need a separate sign-off from the business owner?

## 7. Decision requested
Approve phases 1 and 2 to start this week, and assign an owner for the code conventions section.

## Appendix A: Pull request template

Save as `.azuredevops/pull_request_template.md` in the repo.

```markdown
## Work item
#

## Summary
<!-- One or two sentences on what changed and why. -->

## Release note
<!-- Write the line that should appear in the release notes. -->

## Checklist
- [ ] PR title follows the commit convention (section 2.3)
- [ ] Work item linked
- [ ] Built locally or passed the PR validation build
- [ ] Tested in UAT, or test steps are below
- [ ] Breaking change noted in the description (if any)
- [ ] Data upgrade or manual step documented (if any)
- [ ] D365 impact checked: roles, labels, number sequences, integrations (section 2.9)
- [ ] Post-deployment configuration listed in the release note (section 2.9)

## Test steps
<!-- How a tester can confirm the change. -->
```
