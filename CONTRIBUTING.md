# Contributing to WP Release Check

WP Release Check focuses on mistakes a plugin maintainer can catch in the distribution ZIP, before a site owner installs the update.

## Report a problem

Start with a [GitHub issue](https://github.com/HafizMohsinRaza/wp-release-check/issues). Include the tool version or commit, Python version, operating system, exact command, finding code, and the result you expected. A minimal synthetic example is best. Replace commercial code, internal addresses, customer details and any credentials with made-up values before sharing.

A useful test case might show a plugin shipping a translation directory with a file name that behaves differently on Windows. A useful compatibility report might show why a minimum version warning is incorrect.

## Submit a change

1. Fork the repository, create a branch and run `python -m unittest -v` on Python 3.10 or later.
2. Reproduce the behavior in `test_wp_release_check.py`. Use `self.bundle` for a small release ZIP or `self.folder` for a build. Keep fixtures local, synthetic and disposable.
3. Keep the CLI self-contained. Add a concise finding with a stable code, suggested fix and appropriate severity. Reserve errors for release blockers, warnings for review and exit status 2 for usage or input errors.
4. Test success, failure, and strict mode where relevant. Keep JSON output parseable and escape any user-controlled text added to HTML.
5. Update the check reference and include before-and-after command output in the pull request. Explain changes to defaults and existing exit codes.

The test workflow runs on Linux and Windows. A change to `action.yml` should also be exercised by the sample ZIP step in that workflow. Pull requests never need publish credentials.

## First-year maintenance plan

These are proposed milestones, measured from the first public release. Feedback from plugin maintainers will determine priorities.

| Period | Planned work | How to verify it |
| --- | --- | --- |
| Months 1–3 | Collect edge cases from real plugin packaging workflows. Add opt-in exclusions for monorepos and Composer projects. | Publish a synthetic regression fixture for each confirmed layout issue. Verify required runtime dependencies stay in the ZIP. |
| Months 4–6 | Add optional changelog and translation checks. Document handling of release candidates and private distribution. | Check both valid and invalid sample releases and show suggested fixes with stable finding codes. |
| Months 7–9 | Add machine-readable report versioning and optional GitHub job summaries. Evaluate multisite and multilingual plugin layouts. | Run compatibility tests against previous JSON samples and review summaries on a sample pull request. |
| Months 10–12 | Review adoption feedback, stability of existing checks and platform support. Decide whether the CLI is ready for a 1.0 compatibility commitment. | Publish the compatibility matrix and migration notes for any breaking changes. |

## Release checklist

- Review open issues and behavior changes. Document known limitations and any new flags.
- Run the test suite from a clean checkout. Inspect the Linux and Windows results and run the sample action.
- Build the same fixture twice with the same toolchain and compare the binary output.
- Check a previous version against a new version and read both the JSON and HTML reports.
- Tag the tested commit. Use a new version tag for corrections so existing pins keep their meaning.
