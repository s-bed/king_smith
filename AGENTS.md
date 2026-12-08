# Development builds

For integration changes, branch from the latest `main` using `codex/`, run the relevant tests and lint checks, commit, push the branch, and open a draft pull request against `main` unless the user requests a different target or PR status.

The push runs the Release workflow and publishes a HACS-installable development prerelease. Add changelog notes for the manifest version, bump the version for a new release after a stable tag, and verify that the prerelease and `king_smith.zip` were published. Include links to the build and pull request in the handoff.
