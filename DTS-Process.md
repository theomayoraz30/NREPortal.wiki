# DTS Process (Defect Tracking System)

This process describes the life cycle of a bug, from report to closure. It reuses the states defined in Azure DevOps (Issue work item type of the Agile_2026 process) and applies them in GitHub.

## Tools

- **Reporting**: *Bug report* form (`.github/ISSUE_TEMPLATE/bug_report.yml`), which adds the `bug` label
- **Tracking**: **Bugs** view of the board, with one column per value of the *Bug state* field
- **Automation**: every `label:bug` issue is automatically added to the board

## States

| State | Who | Action |
|---|---|---|
| New | Anyone | Report the bug with the Bug report form |
| Active | Support | Take it in charge, try to reproduce it, ask for missing information |
| Accepted | Product Owner | Confirm the bug, assign a developer and a milestone |
| Fixing | Developer | Create a `fix/<no>` branch, write a test that reproduces the bug, fix it, open a PR (`Refs #<no>`) |
| Testing | Tester | Check that CI is green, review the PR, test the fix |
| Ready | Tester | Approve the PR: the fix is ready to be merged |
| Pending for next release | Product Owner | Fix merged into `develop`, waiting for the next release |
| Fixed | Automatic | Merged into `main`, deployed to production by GitHub Actions |
| Closed | Support / reporter | Verify in production and close the issue (*completed*) |
| Bug unreproducible | Support | Close the issue (*not planned*): bug cannot be reproduced |
| Cancel - not enough info | Support | Close the issue (*not planned*): information missing |

## Transitions

| From | To | Reason |
|---|---|---|
| New | Active | Taken in charge by support |
| Active | Accepted | Bug reproduced and confirmed |
| Active | Bug unreproducible | Bug cannot be reproduced |
| Active | Cancel - not enough info | No answer from the reporter |
| Accepted | Fixing | Assigned to a developer |
| Fixing | Testing | Fix done, pull request opened |
| Testing | Fixing | Test failed or changes requested |
| Testing | Ready | Fix validated, pull request approved |
| Ready | Fixed | Merged into `main` and deployed (hotfix) |
| Ready | Pending for next release | Merged into `develop` |
| Pending for next release | Fixed | Released to production |
| Fixed | Closed | Verified in production |
| Fixed | Fixing | Not working in production (reopened) |
| Closed | Active | Regression detected (reopened) |
| Bug unreproducible | Active | New information provided |
| Cancel - not enough info | Active | Missing information provided |

Full example: issue #87.